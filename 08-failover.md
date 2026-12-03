# 8. Failover entre dois links

> 📋 **Status de validação:** revisado com a documentação oficial do RouterOS 7 (*Failover (WAN Backup)*, *IP Routing*, *NAT*, *DHCP*), consultada em 03/12/2026. **Ainda não validado em equipamento.** Os tempos de troca abaixo são os esperados pela configuração; os tempos reais serão medidos em bancada.

O objetivo: se a internet do **Link1** cair, a rede passa a sair pelo **Link2** sozinha e volta para o Link1 quando ele se recuperar.

Este capítulo traz dois métodos:

| | Método básico | Método avançado |
|---|---|---|
| Como funciona | Roteamento recursivo com `check-gateway` | Script com contadores, agendado a cada 10 s |
| Scripts | Nenhum | Um script e um agendamento |
| Falhas para desativar um link | 2 seguidas (fixo) | 3 seguidas (ajustável) |
| Respostas para reativar | 1 | 3 seguidas e tempo mínimo fora (ajustável) |
| Proteção contra oscilação | Não | Sim |
| Logs | Pelo Netwatch ([capítulo 9](09-monitoramento.md)) | O próprio script registra cada troca |
| Recomendado para | A maioria das redes | Links instáveis, que caem e voltam várias vezes |

Use **um** dos dois, nunca os dois ao mesmo tempo.

## Por que não basta a distância da rota

No [capítulo 4](04-configuracao-basica.md#47-links-de-internet), as rotas `Link1` (distância 1) e `Link2` (distância 2) já existem. Mas o RouterOS só desativa a rota do Link1 se o **cabo** da `ether1` cair. Na maioria das quedas, o modem da operadora continua ligado e respondendo, só que sem internet. O roteador não percebe e a rede fica parada.

A solução é testar **endereços na internet** através de cada link.

## 8.1 Destinos de monitoramento

Cada link é testado com **dois** destinos, de empresas diferentes. Assim, se um serviço sair do ar, o link não é dado como caído por engano. A MikroTik recomenda mais de um destino por link para melhorar a confiabilidade da detecção.

| Link | Destino A | Destino B |
|---|---|---|
| Link1 | `9.9.9.9` (Quad9) | `208.67.220.220` (OpenDNS) |
| Link2 | `208.67.222.222` (OpenDNS) | `149.112.112.112` (Quad9) |

Cuidados:

- Os destinos **não podem** ser os servidores DNS do capítulo 4 (`1.1.1.1` e `8.8.8.8`). Cada destino fica preso a um link; se fosse o DNS, o DNS cairia junto com o link.
- Pelo mesmo motivo, um computador da rede que use um desses endereços como DNS manual só o alcança pelo link correspondente.
- Os destinos precisam responder a ping. Se um deles deixar de responder por muito tempo, troque por outro.

### Sondas presas ao link

Uma sonda do Link1 nunca pode sair pelo Link2: se saísse, o Link1 pareceria funcionando sem estar. Estas regras garantem isso para o próprio roteador (cadeia **output**):

```routeros
/ip firewall address-list
add list=MONITOR-LINK1 address=9.9.9.9 comment="Sonda do Link1"
add list=MONITOR-LINK1 address=208.67.220.220 comment="Sonda do Link1"
add list=MONITOR-LINK2 address=208.67.222.222 comment="Sonda do Link2"
add list=MONITOR-LINK2 address=149.112.112.112 comment="Sonda do Link2"

/ip firewall filter
add chain=output action=drop dst-address-list=MONITOR-LINK1 out-interface=!ether1 comment="FO: sonda do Link1 so sai pela ether1"
add chain=output action=drop dst-address-list=MONITOR-LINK2 out-interface=!ether2 comment="FO: sonda do Link2 so sai pela ether2"
```

Com PPPoE, troque `ether1`/`ether2` pelo nome da interface PPPoE (seção 8.5).

## 8.2 Método básico: roteamento recursivo

### Como funciona

1. Cada destino de monitoramento ganha uma rota `/32` que só passa pelo seu link (`scope=10`).
2. A rota padrão de cada link usa o **destino** como gateway, e não o modem. O RouterOS descobre o caminho até esse gateway pela rota `/32` (`target-scope=11`). Isso é o **roteamento recursivo**.
3. Com `check-gateway=ping`, o RouterOS testa o gateway. Pelos valores padrão da documentação (teste a cada 10 s, espera de 1 s, 2 falhas), a rota é desativada depois de cerca de **20 segundos** sem resposta.
4. Com dois destinos, o link tem **duas** rotas padrão. Ele só sai de uso quando os **dois** destinos param de responder.
5. A **distância** decide quem é usado: com o Link1 de pé, valem as rotas de distância 1; sem elas, as de distância 2.

### Configuração

Remova as rotas simples do capítulo 4:

```routeros
/ip route remove [find comment~"^Link[12]$"]
```

Crie as rotas dos destinos e as rotas padrão recursivas:

```routeros
/ip route
# Destinos de monitoramento, cada um preso a um link
add dst-address=9.9.9.9/32 gateway=203.0.113.1 scope=10 comment="Monitor Link1"
add dst-address=208.67.220.220/32 gateway=203.0.113.1 scope=10 comment="Monitor Link1"
add dst-address=208.67.222.222/32 gateway=198.51.100.1 scope=10 comment="Monitor Link2"
add dst-address=149.112.112.112/32 gateway=198.51.100.1 scope=10 comment="Monitor Link2"

# Rotas padrão que dependem do monitoramento
add dst-address=0.0.0.0/0 gateway=9.9.9.9 target-scope=11 check-gateway=ping distance=1 comment=Link1
add dst-address=0.0.0.0/0 gateway=208.67.220.220 target-scope=11 check-gateway=ping distance=1 comment=Link1
add dst-address=0.0.0.0/0 gateway=208.67.222.222 target-scope=11 check-gateway=ping distance=2 comment=Link2
add dst-address=0.0.0.0/0 gateway=149.112.112.112 target-scope=11 check-gateway=ping distance=2 comment=Link2
```

> Com as duas rotas do Link1 ativas, o RouterOS divide as conexões entre elas (ECMP). As duas saem pelo mesmo modem, então isso não muda nada para o usuário.

### Conferir

```routeros
/ip route print where dst-address=0.0.0.0/0
```

Em funcionamento normal, as duas rotas `Link1` aparecem **ativas** (flag `A`) e as `Link2` ficam em espera.

## 8.3 Método avançado: script com contadores

O método básico é simples, mas troca de link na primeira sequência curta de falhas e volta assim que o destino responde. Em links instáveis, isso faz a rede ficar pulando de um link para o outro. O método avançado resolve com três parâmetros:

| Parâmetro | Valor inicial | O que faz |
|---|---|---|
| `limiteFalhas` | 3 | Rodadas seguidas sem nenhuma resposta para desativar o link |
| `limiteSucessos` | 3 | Rodadas seguidas com resposta para reativar o link |
| `esperaMinima` | 60 s | Tempo mínimo fora antes de poder voltar (anti-oscilação) |

Com o agendamento a cada 10 s, os tempos **esperados** são:
- troca para o Link2: entre 20 e 30 s depois da queda, mais o tempo dos pings;
- volta para o Link1: pelo menos 60 s depois da queda e 30 s depois de o link voltar.

Os tempos reais são medidos no [roteiro de validação](10-validacao.md#failover).

O script também **nunca desativa o último link ativo**. Se todos os destinos pararem de responder ao mesmo tempo (por exemplo, por uma regra errada no firewall), ele registra o erro e mantém a rede como está.

### Rotas

As rotas dos destinos são as mesmas do método básico. As rotas padrão apontam direto para o modem, **sem** `check-gateway`: quem liga e desliga é o script.

```routeros
/ip route remove [find comment~"^Link[12]$"]

/ip route
add dst-address=9.9.9.9/32 gateway=203.0.113.1 comment="Monitor Link1"
add dst-address=208.67.220.220/32 gateway=203.0.113.1 comment="Monitor Link1"
add dst-address=208.67.222.222/32 gateway=198.51.100.1 comment="Monitor Link2"
add dst-address=149.112.112.112/32 gateway=198.51.100.1 comment="Monitor Link2"

add dst-address=0.0.0.0/0 gateway=203.0.113.1 distance=1 comment=Link1
add dst-address=0.0.0.0/0 gateway=198.51.100.1 distance=2 comment=Link2
```

Aplique também as regras de [sondas presas ao link](#sondas-presas-ao-link). Neste método elas são **obrigatórias**: se o cabo da `ether1` cair, a rota `/32` do Link1 sai de uso e, sem as regras, a sonda escaparia pela rota padrão do Link2.

### Script

```routeros
/system script
add name=failover policy=read,write,test source={
# ===== Parametros (ajuste aqui) =====
:local limiteFalhas 3
:local limiteSucessos 3
:local esperaMinima 60s
:local destinos {"Link1"="9.9.9.9,208.67.220.220";"Link2"="208.67.222.222,149.112.112.112"}
# ====================================
:global foFalhas
:global foSucessos
:global foQueda
:if ([:typeof $foFalhas] != "array") do={
  :set foFalhas [:toarray ""]
  :set foSucessos [:toarray ""]
  :set foQueda [:toarray ""]
}
:local agora [/system resource get uptime]

:foreach link,lista in=$destinos do={
  # Um ping por destino; basta um responder para a rodada contar como sucesso
  :local respostas 0
  :foreach destino in=[:toarray $lista] do={
    :set respostas ($respostas + [/ping address=$destino count=1])
  }

  :local falhas ($foFalhas->$link)
  :local sucessos ($foSucessos->$link)
  :if ([:typeof $falhas] != "num") do={ :set falhas 0 }
  :if ([:typeof $sucessos] != "num") do={ :set sucessos 0 }
  :if ($respostas = 0) do={
    :set falhas ($falhas + 1)
    :set sucessos 0
  } else={
    :set sucessos ($sucessos + 1)
    :set falhas 0
  }
  :set ($foFalhas->$link) $falhas
  :set ($foSucessos->$link) $sucessos

  :local rotas [/ip route find where comment=$link dst-address=0.0.0.0/0]
  :if ([:len $rotas] = 0) do={
    :log error ("FAILOVER: nenhuma rota padrao com o comentario " . $link)
  } else={
    :local desativada [/ip route get [:pick $rotas 0] disabled]

    # Queda: desativa, desde que reste outro link ativo
    :if ($falhas >= $limiteFalhas && !$desativada) do={
      :local outras [:len [/ip route find where dst-address=0.0.0.0/0 comment~"^Link" comment!=$link disabled=no]]
      :if ($outras > 0) do={
        /ip route disable $rotas
        :set ($foQueda->$link) $agora
        :log warning ("FAILOVER: " . $link . " desativado apos " . $falhas . " rodadas sem resposta")
      } else={
        :log error ("FAILOVER: " . $link . " sem resposta, mas e o ultimo link ativo e foi mantido")
      }
    }

    # Retorno: reativa apos respostas seguidas e tempo minimo fora
    :if ($sucessos >= $limiteSucessos && $desativada) do={
      :local queda ($foQueda->$link)
      :if ([:typeof $queda] != "time" || ($agora - $queda) >= $esperaMinima) do={
        /ip route enable $rotas
        :log warning ("FAILOVER: " . $link . " reativado apos " . $sucessos . " rodadas com resposta")
      }
    }
  }
}
}
```

Agendamento:

```routeros
/system scheduler
add name=failover interval=10s start-time=startup on-event=failover policy=read,write,test
```

### Logs e notificações

Cada troca gera uma mensagem `FAILOVER:` no log, com nível `warning` ou `error`. Pelo [capítulo 9](09-monitoramento.md#92-logs), essas mensagens também vão para o servidor syslog.

```routeros
/log print where message~"FAILOVER"
```

Para receber um e-mail, configure `/tool e-mail` ([capítulo 9](09-monitoramento.md)) e acrescente um `/tool e-mail send` ao lado de cada `:log warning` do script.

### Origem do script

Este método parte do script de failover por VRF da versão original deste manual (abril de 2025, no histórico do Git). Ele foi corrigido nestes pontos:

| Problema no script original | Correção |
|---|---|
| Criado com `source="..."` e variáveis `$` sem escape: ao colar no terminal, as variáveis eram trocadas por vazio na criação e o script ficava quebrado | `source={...}`, que mantém o texto como está |
| Teste por VRF sem interfaces: a rota de teste dificilmente resolve o gateway, e os pings tenderiam a falhar sempre (a confirmar em bancada) | Rotas `/32` por link e regras de output que prendem cada sonda ao seu link |
| Um único conjunto de 3 pings decidia a troca na hora | Contadores de rodadas seguidas para queda e retorno |
| Podia desativar todos os links | Nunca desativa o último link ativo |
| Sem anti-oscilação | `esperaMinima` antes de reativar |
| Variáveis `:global` para tudo e permissões amplas (`password`, `sensitive`, `sniff`, `romon`) | `:local` onde possível e só `read,write,test` |
| Destino `8.8.8.8` também usado como DNS | Destinos separados do DNS |
| Citava `ether3`, que neste manual é a porta do AP 1 | Interfaces da [topologia](02-topologia.md) |

## 8.4 Comportamento das conexões abertas

Ao trocar de link, **o endereço público de saída muda**. Por causa do NAT (`masquerade`), uma conexão aberta continua usando o endereço do link por onde começou:

- **Queda da operadora com o cabo ligado:** as conexões abertas pelo Link1 passam a sair pela `ether2`, ainda com o endereço do Link1. A operadora 2 não entrega esses pacotes. Elas ficam paradas até o aplicativo abrir uma conexão nova ou até expirarem.
- **Queda do cabo ou da interface:** segundo a documentação, o RouterOS apaga as conexões mascaradas daquela interface, e os pacotes seguintes formam conexões novas pelo outro link.
- **Volta do link:** acontece o mesmo no sentido contrário. As conexões abertas durante a contingência ficam presas ao endereço do Link2.

Na prática: navegação e a maioria dos aplicativos se recuperam sozinhos em segundos. Chamadas de voz e vídeo, VPNs e downloads longos podem cair e precisar ser refeitos. Isso é esperado em failover com NAT e deve ser comunicado aos usuários.

## 8.5 Cenários de link

### Dois links com IP fixo

É o cenário das seções 8.2 e 8.3, com os endereços da [topologia](02-topologia.md#links-de-internet).

### Link com IP por DHCP

Quando a operadora entrega o IP por DHCP, o gateway pode mudar. O cliente DHCP não cria a rota padrão sozinho (`add-default-route=no`): ele roda um script que atualiza o gateway das rotas do link. Exemplo para o Link2 na `ether2`:

```routeros
/ip dhcp-client
add interface=ether2 add-default-route=no use-peer-dns=no comment="Link2 por DHCP" \
    script=":if (\$bound=1) do={ /ip route set [find comment=\"Monitor Link2\"] gateway=\$\"gateway-address\" }"
```

- Antes, crie as rotas da seção 8.2 ou 8.3 usando o gateway mostrado em `/ip dhcp-client print detail`. Depois disso, o script as mantém atualizadas.
- Remova o endereço fixo da `ether2` (seção 4.7), porque ele vem do DHCP.
- **Método avançado:** a rota padrão `Link2` também aponta para o modem, e o script precisa atualizar as duas:

```routeros
/ip dhcp-client
add interface=ether2 add-default-route=no use-peer-dns=no comment="Link2 por DHCP" \
    script=":if (\$bound=1) do={ /ip route set [find where comment=\"Monitor Link2\" or comment=\"Link2\"] gateway=\$\"gateway-address\" }"
```

- **Dois links por DHCP:** repita para a `ether1`, com `Link1`.

### Link PPPoE

No PPPoE, o gateway é a própria interface PPPoE, e o endereço muda a cada conexão sem afetar as rotas:

```routeros
/interface pppoe-client
add name=pppoe-link1 interface=ether1 user="<USUARIO_PPPOE>" password="<SENHA_PPPOE>" \
    add-default-route=no use-peer-dns=no disabled=no comment="Link1 PPPoE"

/interface list member
add list=WAN interface=pppoe-link1
```

Nas rotas da seção 8.2 ou 8.3, use `gateway=pppoe-link1` no lugar do IP do modem do Link1. Nas regras de [sondas presas ao link](#sondas-presas-ao-link), troque `out-interface=!ether1` por `out-interface=!pppoe-link1`.

- A interface PPPoE **precisa** estar na lista `WAN`: o firewall do [capítulo 6](06-firewall.md) e o NAT do [capítulo 4](04-configuracao-basica.md#47-links-de-internet) usam essa lista.
- A documentação de NAT alerta que, quando a interface cai e volta (comum no PPPoE), conexões antigas podem sair pelo link principal **sem** NAT e vazar endereços internos. Ela indica uma rota *blackhole* como alternativa. A configuração exata para este cenário será definida no teste de bancada.

## 8.6 Testar

Teste cada tipo de falha separadamente e anote os tempos no [roteiro de validação](10-validacao.md#failover). Em todos, mantenha um computador da VLAN 10 com `ping -t 1.1.1.1` rodando e meça do início da falha até o ping voltar.

| Tipo de falha | Como simular | Esperado |
|---|---|---|
| Falha física | Desligar o cabo da `ether1` | Troca para o Link2 |
| Falha da operadora | Desligar o cabo que liga o modem 1 à operadora (não o da `ether1`) | Troca para o Link2 |
| Um destino fora do ar | Regra temporária `chain=output action=drop dst-address=9.9.9.9` no roteador | **Nenhuma** troca: o outro destino ainda responde |
| Recuperação | Desfazer a falha | Volta para o Link1 |

Remova a regra temporária ao final do teste.

## Para mais de dois links

Repita o padrão: dois destinos exclusivos para cada link, uma lista `MONITOR-LINKn`, uma regra de output e rotas padrão com distância 3, 4, etc. No método avançado, acrescente o link em `destinos`.

## Alerta de queda

O método básico troca o link em silêncio. Para saber que uma operadora caiu, configure o alerta do Netwatch no [capítulo 9](09-monitoramento.md).

---

[⬅️ Wi-Fi](07-wifi.md) · [Sumário](README.md) · [Monitoramento ➡️](09-monitoramento.md)
