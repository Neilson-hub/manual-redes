# 9. Monitoramento, backup e manutenção

> 📋 **Status de validação:** revisado com a documentação oficial do RouterOS 7 (*SNMP*, *Netwatch*, *Log*, *E-mail*), consultada em 03/12/2026. **Ainda não validado em equipamento.**

Uma rede entregue precisa avisar quando algo dá errado e ter como ser restaurada.

## 9.1 Servidor de monitoramento

Este capítulo usa um servidor na VLAN de gestão, em `192.168.99.25` ([topologia](02-topologia.md)), que recebe os logs (syslog) e lê o roteador por SNMP. Ele é separado da CloudKey+, que roda só os aplicativos UniFi.

O firewall do [capítulo 6](06-firewall.md#62-proteção-do-roteador-input-ipv4) só libera o SNMP para esse endereço. Se o servidor ficar em outro IP, ajuste a regra do firewall, a comunidade SNMP (seção 9.5) e o destino do syslog (seção 9.2).

## 9.2 Logs

O RouterOS guarda os logs na memória e **apaga tudo ao reiniciar**. Para consultar:

```routeros
/log print where topics~"warning|error|critical"
```

Para guardar o histórico fora do roteador, envie os avisos e erros ao servidor syslog:

```routeros
/system logging action
add name=syslog target=remote remote=192.168.99.25 src-address=192.168.99.1
/system logging
add topics=warning action=syslog
add topics=error action=syslog
add topics=critical action=syslog
```

- `src-address` faz os logs saírem sempre com o endereço do roteador na VLAN 99.
- O syslog padrão trafega **sem criptografia** (UDP 514). Por isso o servidor fica na VLAN de gestão, que só as estações administrativas alcançam.
- As mensagens do failover (`FAILOVER:`) e do Netwatch usam o nível `warning`, então também chegam ao servidor.

## 9.3 Envio de e-mail

Os alertas e o backup semanal deste capítulo são enviados por e-mail. Configure a conta SMTP da empresa:

```routeros
/tool e-mail
set server=smtp.empresa.com.br port=587 tls=starttls from="rb5009@empresa.com.br" \
    user="rb5009@empresa.com.br" password="<SENHA_DO_EMAIL>"
```

Teste:

```routeros
/tool e-mail send to="<EMAIL_DO_SUPORTE>" subject="Teste do RB5009" body="Envio de e-mail funcionando"
```

- Prefira uma conta exclusiva para o roteador. No Gmail e em serviços parecidos, use uma **senha de app**, e não a senha da conta.
- A documentação traz exemplos com `server=` e com `address=` para o servidor SMTP. Se a versão instalada recusar `server`, use `address`.
- A senha da conta é um dado sensível e não aparece no `/export`.

## 9.4 Alerta de queda de link (Netwatch)

O Netwatch testa um endereço e executa um comando quando ele para de responder ou volta. Aqui ele usa os **quatro** destinos de monitoramento do [failover](08-failover.md#81-destinos-de-monitoramento). As regras de [sondas presas ao link](08-failover.md#sondas-presas-ao-link) garantem que cada teste sai pelo link certo.

```routeros
/tool netwatch
add host=9.9.9.9 type=icmp interval=30s comment="Link1 destino A" \
    down-script=":log warning \"Link1: 9.9.9.9 sem resposta\"" \
    up-script=":log warning \"Link1: 9.9.9.9 voltou\""
add host=208.67.220.220 type=icmp interval=30s comment="Link1 destino B" \
    down-script=":log warning \"Link1: 208.67.220.220 sem resposta\"" \
    up-script=":log warning \"Link1: 208.67.220.220 voltou\""
add host=208.67.222.222 type=icmp interval=30s comment="Link2 destino A" \
    down-script=":log warning \"Link2: 208.67.222.222 sem resposta\"" \
    up-script=":log warning \"Link2: 208.67.222.222 voltou\""
add host=149.112.112.112 type=icmp interval=30s comment="Link2 destino B" \
    down-script=":log warning \"Link2: 149.112.112.112 sem resposta\"" \
    up-script=":log warning \"Link2: 149.112.112.112 voltou\""
```

Como ler os alertas:

- **Um destino** de um link sem resposta: provavelmente o serviço daquele destino. O link continua em uso.
- **Os dois destinos** de um link sem resposta: o link caiu. O failover já trocou ou vai trocar de link.

Para receber por e-mail, acrescente o envio ao lado do `:log` no `down-script`, por exemplo:

```routeros
/tool netwatch set [find comment="Link1 destino A"] \
    down-script=":log warning \"Link1: 9.9.9.9 sem resposta\"; /tool e-mail send to=\"<EMAIL_DO_SUPORTE>\" subject=\"RB5009: Link1 destino A sem resposta\""
```

> No [método avançado de failover](08-failover.md#83-método-avançado-script-com-contadores), o próprio script registra cada troca de link (`FAILOVER:`). O Netwatch continua útil para saber qual destino falhou.

## 9.5 SNMPv3

Para acompanhar o uso dos links, CPU, memória e temperatura ao longo do tempo, uma ferramenta de monitoramento lê o roteador por **SNMP**. A documentação da MikroTik indica o **SNMPv3** para produção: ele exige usuário e senha e criptografa o tráfego. A comunidade padrão `public` deve ser considerada insegura.

```routeros
/snmp community
# Comunidade padrao sem acesso
set [find default=yes] read-access=no

# Usuario SNMPv3: autenticacao e criptografia, so leitura, so do servidor
add name=monitor-v3 address=192.168.99.25/32 security=private \
    authentication-protocol=SHA1 authentication-password="<SENHA_AUTENTICACAO_SNMP>" \
    encryption-protocol=AES encryption-password="<SENHA_CRIPTOGRAFIA_SNMP>" \
    read-access=yes write-access=no

/snmp set enabled=yes contact="Suporte de TI" location="Rack principal"
```

- `security=private` exige autenticação **e** criptografia (o nível *authPriv* do SNMPv3).
- As duas senhas precisam ter **pelo menos 8 caracteres**. Use senhas diferentes e guarde no cofre.
- O RouterOS oferece SHA1 e AES (AES de 128 bits, RFC 3826) para SNMPv3. Não há opção mais forte; por isso o acesso também é limitado por endereço e por firewall.
- `write-access=no`: a ferramenta só lê, nunca altera o roteador.

Teste a partir do servidor `192.168.99.25` (pacote `snmp`/net-snmp no Linux):

```bash
snmpwalk -v3 -l authPriv -u monitor-v3 -a SHA -A '<SENHA_AUTENTICACAO_SNMP>' \
    -x AES -X '<SENHA_CRIPTOGRAFIA_SNMP>' 192.168.99.1 system
```

A resposta deve trazer o nome `RB5009-Matriz`. O mesmo teste com `-v2c -c public` **não** deve responder.

### SNMPv2c: só para compatibilidade

Use somente se a ferramenta de monitoramento não aceitar SNMPv3. Limitações:

- a comunidade funciona como uma senha, mas **trafega em texto puro**: qualquer aparelho que capture o tráfego da VLAN 99 a vê;
- não há criptografia dos dados lidos;
- a única proteção é a restrição por endereço e o firewall.

```routeros
/snmp community
add name="<COMUNIDADE_LONGA_E_ALEATORIA>" address=192.168.99.25/32 security=none read-access=yes write-access=no
```

## 9.6 O que monitorar

| Item | No RouterOS | Por SNMP | Quando se preocupar |
|---|---|---|---|
| CPU | `/system resource print` (`cpu-load`) | MIB padrão HOST-RESOURCES | Uso alto e constante em horário normal |
| Memória | `/system resource print` (`free-memory`) | MIB padrão HOST-RESOURCES | Memória livre caindo semana após semana |
| Temperatura | `/system health print` | MIB da MikroTik | Valores subindo em relação ao histórico da sala |
| Tráfego das interfaces | `/interface print stats` | MIB padrão IF-MIB | Link perto do contratado por longos períodos |
| Erros das interfaces | `/interface ethernet print stats` | MIB padrão IF-MIB | Erros de recepção ou de FCS aumentando |
| Links de internet | Logs `FAILOVER:` e do Netwatch | Syslog | Qualquer troca de link |

A MIB da MikroTik (temperatura e outros dados próprios do equipamento) pode ser baixada na [página de ferramentas da MikroTik](https://mikrotik.com/download/tools).

### Ferramentas

Todas leem o roteador por SNMP. Em qualquer uma, cadastre o RB5009 com os dados do SNMPv3 da seção 9.5:

| Campo | Valor |
|---|---|
| Endereço | `192.168.99.1` |
| Versão | SNMPv3 |
| Nível de segurança | authPriv |
| Usuário | `monitor-v3` |
| Autenticação | SHA (SHA1) e a senha de autenticação |
| Privacidade | AES (AES-128) e a senha de criptografia |

| Ferramenta | Licença | Observação |
|---|---|---|
| **Zabbix** | Livre | Tem templates para equipamentos MikroTik por SNMP; escolha na versão instalada o do RB5009 ou o genérico de MikroTik |
| **LibreNMS** | Livre | Reconhece o RouterOS sozinho ao cadastrar o equipamento |
| **PRTG** | Paga, com versão gratuita limitada | Cada métrica é um sensor; confira o limite de sensores da licença antes de adotar |
| **The Dude** | Gratuita, da própria MikroTik | Confira na documentação oficial os requisitos da versão atual |

Os nomes de menus e templates variam entre versões. Confira na documentação da ferramenta escolhida antes de documentar o procedimento da sua rede.

## 9.7 Ferramentas de diagnóstico do próprio RouterOS

| Situação | Ferramenta |
|---|---|
| Quem está consumindo a banda agora | `/tool torch interface=ether1` |
| Tráfego em tempo real de uma porta | `/interface monitor-traffic ether1` |
| Perda de pacotes e latência até um destino | `/tool traceroute 1.1.1.1` e `/ping 1.1.1.1 count=50` |
| Quais aparelhos pegaram IP | `/ip dhcp-server lease print` |
| Uso de CPU por processo | `/tool profile` |

## 9.8 Backup automático

O [capítulo 4](04-configuracao-basica.md#49-backup-e-ponto-de-retorno) explica os dois formatos: export (texto, sem senhas) e backup (binário, completo, com senha). Aqui eles têm rotinas diferentes.

### Export semanal, enviado por e-mail

O export não contém senhas, então pode ser gerado e enviado automaticamente. Assim, sempre há uma cópia fora do roteador:

```routeros
/system script
add name=export-semanal policy=read,write,test source={
/export file=backup-semanal
:delay 5s
/tool e-mail send to="<EMAIL_DO_SUPORTE>" \
    subject=("Export semanal " . [/system identity get name]) \
    body=("Gerado em " . [/system clock get date]) file=backup-semanal.rsc
}

/system scheduler
add name=export-semanal interval=7d start-time=03:00:00 on-event=export-semanal policy=read,write,test
```

Rode uma vez à mão para testar: `/system script run export-semanal`.

> O export mostra a estrutura da rede (endereços, VLANs, regras). Envie só para uma caixa de e-mail da equipe de suporte.

### Backup binário mensal, manual

O backup binário só é seguro com senha. Agendado, a senha teria de ficar escrita no script, e o texto dos scripts aparece no `/export`. Por isso ele é feito **à mão**, uma vez por mês e antes de qualquer mudança grande:

```routeros
/system backup save name=mensal password="<SENHA_DO_BACKUP>"
```

Baixe o arquivo `mensal.backup` pelo Winbox (menu **Files**) e guarde fora do roteador.

## 9.9 Manutenção preventiva

Grande parte das paradas vem de falhas que dão sinal antes: armazenamento cheio de arquivos antigos, nobreak com bateria fraca, cabo oxidado, firmware com falha conhecida. Um cronograma simples evita a maioria delas.

| Frequência | Item | Como verificar |
|---|---|---|
| **Semanal** | Alertas e logs | `/log print where topics~"warning\|error\|critical"` e o servidor syslog |
| | Os dois links funcionando | `/ip route print where dst-address=0.0.0.0/0` (rota `Link2` disponível em espera) |
| | Export semanal recebido | E-mail com o arquivo `backup-semanal.rsc` |
| **Mensal** | Backup binário | Seção 9.8, arquivo guardado fora do roteador |
| | Uso de CPU, memória e temperatura do RB5009 | Gráficos da ferramenta de monitoramento, ou `/system resource print` e `/system health print` |
| | Atualizações do RouterOS e do UniFi | `/system package update check-for-updates` e o painel do UniFi Network |
| | Erros nas portas | `/interface ethernet print stats` (colunas de erro de recepção e de FCS devem ficar em zero) |
| | Espaço livre no roteador | `/system resource print` (`free-hdd-space`); apague backups antigos em **Files** |
| | Medição de desempenho | Repetir os testes 16 a 18 do [roteiro de validação](10-validacao.md) e comparar com a entrega |
| **Semestral** | Nobreak | Teste de autonomia (desligar a energia) e data da bateria |
| | Rack e limpeza | Poeira, ventilação, cabos soltos e identificação |
| | Revisão do firewall e dos usuários | Remover regras e usuários que não são mais usados |
| | Senhas do SNMPv3 e da conta de e-mail | Trocar e atualizar no cofre e na ferramenta de monitoramento |
| | Varredura de portas no IP público | Repetir o teste 11 do roteiro de validação |
| | Canais do Wi-Fi | Nova varredura: os vizinhos mudam e o canal escolhido pode ter ficado congestionado |

Registre cada manutenção (data, o que foi feito, quem fez). Esse histórico mostra a evolução da rede e ajuda a justificar trocas de equipamento.

## Checklist do capítulo

- [ ] Logs de aviso e erro chegando ao servidor `192.168.99.25`
- [ ] E-mail de teste recebido
- [ ] Netwatch registra no log quando um destino para de responder (teste junto com o failover)
- [ ] `snmpwalk` com SNMPv3 responde do servidor `192.168.99.25`; com `public` não responde
- [ ] Ferramenta de monitoramento mostrando CPU, memória, temperatura e tráfego
- [ ] Export semanal testado e recebido por e-mail
- [ ] Primeiro backup binário mensal guardado fora do roteador
- [ ] Cronograma de manutenção preventiva combinado com o responsável pela rede

---

[⬅️ Failover](08-failover.md) · [Sumário](README.md) · [Validação ➡️](10-validacao.md)
