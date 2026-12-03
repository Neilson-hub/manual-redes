# 6. Firewall

> 📋 **Status de validação:** revisado com a documentação oficial do RouterOS 7, tomando como base o exemplo *Building Advanced Firewall* da MikroTik (consultado em 02/12/2026). **Ainda não validado em equipamento.**

O firewall segue um princípio simples: **libera só o que é necessário e bloqueia o resto**. Este capítulo protege o IPv4 **e o IPv6**.

> ⚠️ Nenhum conjunto de regras garante segurança absoluta. O firewall reduz a exposição, mas não substitui senhas fortes, atualização do RouterOS, segurança física e monitoramento.

> ⚠️ Aplique conectado na `ether8` com **Safe Mode** ([como usar](04-configuracao-basica.md#antes-de-começar-como-usar-o-safe-mode)), uma seção por bloco. Se errar uma regra de input e perder o acesso, o Safe Mode desfaz o bloco, o que pode levar alguns minutos. Antes de confirmar cada bloco com `Ctrl+X`, abra uma nova janela do Winbox para testar o acesso.

## Firewall, NAT e roteamento

São três funções diferentes, e confundir uma com a outra é a origem de muitos erros:

| Função | Pergunta que responde | Onde fica no manual |
|---|---|---|
| **Roteamento** | Por qual caminho o pacote sai? | Rotas do [capítulo 4](04-configuracao-basica.md#47-links-de-internet) e failover do [capítulo 8](08-failover.md) |
| **NAT** | Com qual endereço o pacote sai? | `masquerade` do capítulo 4: troca o IP interno pelo IP do link |
| **Firewall** | O pacote pode passar? | Este capítulo |

O NAT **não é proteção**. Ele só troca endereços. No IPv6 nem existe NAT neste manual: cada aparelho pode ter um endereço público, e **só o firewall** impede que a internet chegue até ele.

## Como o RouterOS lê as regras

O firewall tem várias tabelas. Este manual usa apenas a tabela **filter**:

| Tabela | Uso neste manual |
|---|---|
| **filter** | Todas as regras deste capítulo |
| **nat** | Só o `masquerade` do capítulo 4 |
| **raw** | Não usada (ver a seção 6.6) |
| **mangle** | Não usada. Serve para marcar tráfego (filas, roteamento por política) |

Na tabela filter há três cadeias:

- **input**: pacotes destinados ao próprio roteador (Winbox, SSH, DNS, DHCP, SNMP);
- **forward**: pacotes que atravessam o roteador (internet, de uma VLAN para outra);
- **output**: pacotes que o próprio roteador gera (NTP, syslog, Netwatch, atualizações). Neste manual ela só tem as duas regras do [failover](08-failover.md#sondas-presas-ao-link), que prendem cada sonda de monitoramento ao seu link. O resto é liberado: o roteador é confiável e as respostas a ele entram pela regra de conexões estabelecidas.

O RouterOS lê as regras **de cima para baixo** e para na primeira que combinar. Por isso a ordem importa.

O **connection tracking** acompanha cada conexão e dá a ela um estado. As regras usam esses estados:

| Estado | Significado | O que o manual faz |
|---|---|---|
| `new` | Primeiro pacote de uma conexão | Decide pelas regras seguintes |
| `established` | Pacote de uma conexão já aceita | Aceita logo no início, sem reavaliar |
| `related` | Pacote ligado a uma conexão aceita (por exemplo, um erro ICMP) | Aceita logo no início |
| `invalid` | Pacote que não pertence a nenhuma conexão válida | Descarta |
| `untracked` | Pacote marcado para não ser acompanhado (só com regras raw) | Aceita, como no exemplo oficial |

## 6.1 Estações administrativas

A gerência do roteador fica restrita a **estações administrativas**, e não à VLAN 99 inteira. Um aparelho qualquer ligado na VLAN 99 (um AP, um switch ou um notebook plugado no cabo do AP) não abre o Winbox.

```routeros
/ip firewall address-list
add list=ADMIN address=192.168.88.0/24 comment="Notebook na porta de manutencao (ether8)"
add list=ADMIN address=192.168.99.30 comment="Estacao do tecnico na VLAN 99"
```

A estação `192.168.99.30` usa IP fixo, fora da faixa de DHCP ([topologia](02-topologia.md)). Para incluir outra estação, adicione o IP dela à lista `ADMIN`.

## 6.2 Proteção do roteador (input, IPv4)

```routeros
/ip firewall filter
add chain=input action=accept connection-state=established,related,untracked comment="IN: conexoes ja estabelecidas"
add chain=input action=drop connection-state=invalid comment="IN: descarta pacotes invalidos"
add chain=input action=accept protocol=icmp comment="IN: ping e mensagens ICMP"
add chain=input action=accept in-interface-list=MGMT src-address-list=ADMIN protocol=tcp dst-port=8291,22 comment="IN: Winbox e SSH so das estacoes ADMIN"
add chain=input action=accept in-interface=vlan99-gestao src-address=192.168.99.25 protocol=udp dst-port=161 comment="IN: SNMP so do servidor de monitoramento"
add chain=input action=accept in-interface-list=LAN protocol=udp dst-port=53,67 comment="IN: DNS e DHCP para a rede interna"
add chain=input action=accept in-interface-list=LAN protocol=tcp dst-port=53 comment="IN: DNS via TCP"
add chain=input action=drop comment="IN: bloqueia todo o resto"
```

Com isso:

- da internet, ninguém acessa Winbox, SSH, SNMP nem o DNS do roteador;
- as VLANs 10, 20 e 99 usam DNS e DHCP do roteador;
- só as estações da lista `ADMIN` gerenciam o roteador por IP;
- o ping ao roteador responde de qualquer origem, como no exemplo oficial. O kernel já limita a taxa de respostas ICMP.

> O **Winbox por MAC** não passa pelo firewall IP. Ele é limitado à lista `MGMT` na [seção 4.4](04-configuracao-basica.md#44-serviços-de-acesso-e-portas-sem-uso) e continua exigindo usuário e senha.

## 6.3 Tráfego entre redes (forward, IPv4)

```routeros
/ip firewall filter
add chain=forward action=fasttrack-connection connection-state=established,related comment="FWD: acelera conexoes estabelecidas"
add chain=forward action=accept connection-state=established,related,untracked comment="FWD: conexoes ja estabelecidas"
add chain=forward action=drop connection-state=invalid comment="FWD: descarta pacotes invalidos"
add chain=forward action=drop in-interface=vlan10-corp src-address=!192.168.10.0/24 comment="FWD: anti-spoofing VLAN 10"
add chain=forward action=drop in-interface=vlan20-visitantes src-address=!192.168.20.0/24 comment="FWD: anti-spoofing VLAN 20"
add chain=forward action=drop in-interface=vlan99-gestao src-address=!192.168.99.0/24 comment="FWD: anti-spoofing VLAN 99"
add chain=forward action=accept in-interface=vlan10-corp out-interface-list=WAN comment="FWD: corporativa para a internet"
add chain=forward action=accept in-interface=vlan20-visitantes out-interface-list=WAN comment="FWD: visitantes para a internet"
add chain=forward action=accept in-interface=vlan99-gestao src-address-list=ADMIN out-interface-list=LAN comment="FWD: estacoes ADMIN alcancam as redes internas"
add chain=forward action=drop comment="FWD: bloqueia todo o resto, inclusive entre VLANs"
```

**Anti-spoofing.** As três regras `anti-spoofing` descartam pacotes que entram por uma VLAN com IP de origem de outra rede. Assim, um aparelho não consegue se passar por outra rede para driblar as regras. Elas ficam depois das regras de conexões estabelecidas, para não pesar no processamento de cada pacote.

**FastTrack.** A primeira regra acelera as conexões já aceitas: os pacotes seguintes passam direto, sem percorrer o firewall inteiro, o que alivia o processador. Só conexões já aprovadas pelas regras de baixo são aceleradas. O tráfego acelerado não passa por filas (*queues*): se for limitar banda por VLAN, desative a primeira regra.

> O exemplo oficial da MikroTik usa FastTrack sem aceleração em hardware. A opção `hw-offload` só tem efeito nos equipamentos da lista de suporte a *L3 Hardware Offloading*, e o RB5009 (assim como o RB4011) não consta nessa lista. Por isso ela não é usada aqui.

A CloudKey+ precisa de internet para atualizar o UniFi e o firmware dos APs. Libere só ela, antes da regra final:

```routeros
/ip firewall filter
add chain=forward action=accept in-interface=vlan99-gestao src-address=192.168.99.20 out-interface-list=WAN \
    comment="FWD: CloudKey+ (controlador UniFi) para a internet" place-before=[find comment="FWD: bloqueia todo o resto, inclusive entre VLANs"]
```

## 6.4 Firewall IPv6

O RouterOS 7 já vem com o IPv6 ativo, e as regras IPv4 **não valem** para o IPv6. Mesmo antes de existir endereçamento IPv6 na rede, o roteador tem endereços IPv6 locais (*link-local*) em todas as interfaces, inclusive nas WAN.

Este manual ainda **não distribui IPv6** para as VLANs. As regras abaixo deixam o roteador protegido agora e já preparam as VLANs 10 e 20 para navegar em IPv6 quando o endereçamento for configurado.

Endereços que nunca devem ser encaminhados:

```routeros
/ipv6 firewall address-list
add list=no_forward_ipv6 address=fe80::/10 comment="RFC 6890: link-local"
add list=no_forward_ipv6 address=ff00::/8 comment="Multicast"
```

Proteção do roteador (input):

```routeros
/ipv6 firewall filter
add chain=input action=accept connection-state=established,related,untracked comment="IN6: conexoes ja estabelecidas"
add chain=input action=drop connection-state=invalid comment="IN6: descarta pacotes invalidos"
add chain=input action=accept protocol=icmpv6 comment="IN6: ICMPv6 (descoberta de vizinhos e PMTU)"
add chain=input action=accept protocol=udp dst-port=33434-33534 comment="IN6: traceroute UDP"
add chain=input action=accept protocol=udp dst-port=546 src-address=fe80::/10 comment="IN6: cliente DHCPv6 (prefixo da operadora)"
add chain=input action=drop comment="IN6: bloqueia todo o resto"
```

Tráfego entre redes (forward):

```routeros
/ipv6 firewall filter
add chain=forward action=accept connection-state=established,related,untracked comment="FWD6: conexoes ja estabelecidas"
add chain=forward action=drop connection-state=invalid comment="FWD6: descarta pacotes invalidos"
add chain=forward action=drop src-address-list=no_forward_ipv6 comment="FWD6: origem que nao pode ser encaminhada"
add chain=forward action=drop dst-address-list=no_forward_ipv6 comment="FWD6: destino que nao pode ser encaminhado"
add chain=forward action=drop protocol=icmpv6 hop-limit=equal:1 comment="FWD6: RFC 4890, ICMPv6 com hop-limit 1"
add chain=forward action=accept protocol=icmpv6 comment="FWD6: ICMPv6"
add chain=forward action=accept in-interface=vlan10-corp out-interface-list=WAN comment="FWD6: corporativa para a internet"
add chain=forward action=accept in-interface=vlan20-visitantes out-interface-list=WAN comment="FWD6: visitantes para a internet"
add chain=forward action=drop comment="FWD6: bloqueia todo o resto, inclusive entre VLANs"
```

Por que essas regras:

- **ICMPv6 é obrigatório.** Sem ele o IPv6 não funciona: a descoberta de vizinhos (o equivalente ao ARP) e o aviso de "pacote grande demais" (PMTU) usam ICMPv6. Bloquear tudo, como às vezes se faz com o ICMP no IPv4, quebra a rede. A filtragem segue a RFC 4890.
- **DHCPv6 na porta 546** é o meio usual de a operadora entregar um prefixo IPv6 ao roteador. A regra aceita só origens *link-local*, como no exemplo oficial.
- **Gerência por IPv6 fica fechada.** Winbox, SSH, DNS e SNMP não respondem por IPv6. Eles serão liberados, com as mesmas restrições do IPv4, quando o endereçamento IPv6 for documentado.
- **Sem NAT no IPv6**, a regra final do forward é o que impede a internet de alcançar os aparelhos da rede.

> O exemplo oficial também aceita IPsec (IKE, AH, ESP) e HIP. Este manual não usa VPN, então essas regras ficaram de fora, pelo princípio do menor privilégio.

## 6.5 Remover as regras provisórias

As regras definitivas já cobrem tudo o que as regras provisórias do [capítulo 4](04-configuracao-basica.md#46-proteção-provisória-antes-da-internet) faziam, no IPv4 e no IPv6. Agora elas podem sair:

```routeros
/ip firewall filter remove [find comment~"^PROV:"]
/ipv6 firewall filter remove [find comment~"^PROV:"]
```

## 6.6 O que ficou de fora

- **Tabela raw.** O exemplo oficial também descarta endereços inválidos (*bogons*) e pacotes TCP malformados na tabela raw, antes do connection tracking. Isso exige cuidado: muitas operadoras entregam o link com IP privado (modem em modo roteador) ou de CGNAT (`100.64.0.0/10`), e uma lista de bogons aplicada na WAN derrubaria esses links. Fica como melhoria opcional, a ser testada em bancada.
- **Mangle.** Só é necessária para filas por tipo de tráfego ou roteamento por política, que este manual não usa.
- **rp-filter.** O filtro de caminho reverso do RouterOS (`/ip settings rp-filter`) não é ligado. No modo `strict`, ele pode descartar tráfego legítimo com dois links de internet. O anti-spoofing é feito pelas regras da seção 6.3.

## 6.7 Matriz de comunicação

A matriz abaixo corresponde exatamente às regras das seções 6.2 a 6.4. Se uma regra mudar, a matriz muda junto.

### Entre redes (IPv4)

| Origem → destino | Internet | Corporativa (10) | Visitantes (20) | Gestão (99) |
|---|---|---|---|---|
| **Corporativa** (10) | ✅ | ✅ mesma rede | ❌ | ❌ |
| **Visitantes** (20) | ✅ | ❌ | ✅* mesma rede | ❌ |
| **Gestão: estações `ADMIN`** | ❌** | ✅ | ✅ | ✅ mesma rede |
| **Gestão: demais aparelhos** | ❌** | ❌ | ❌ | ✅ mesma rede |
| **Internet** | – | ❌ | ❌ | ❌ |

\* Entre visitantes, quem bloqueia é o isolamento de clientes do AP, que só vale dentro do mesmo AP. Entre APs diferentes, veja as opções do [capítulo 7](07-wifi.md#isolamento-de-visitantes-com-três-aps).
\*\* Exceto a CloudKey+ `192.168.99.20`, se a regra opcional da seção 6.3 for aplicada.

O tráfego dentro da mesma VLAN não passa pelo roteador e não depende do firewall.

### Para o próprio roteador (IPv4)

| Origem | Winbox e SSH | DNS e DHCP | SNMP | Ping |
|---|---|---|---|---|
| Estações `ADMIN` (`ether8` e `192.168.99.30`) | ✅ | ✅ VLAN 99 | ❌ | ✅ |
| Servidor de monitoramento `192.168.99.25` | ❌ | ✅ | ✅ | ✅ |
| Demais aparelhos da VLAN 99 | ❌ | ✅ | ❌ | ✅ |
| VLANs 10 e 20 | ❌ | ✅ | ❌ | ✅ |
| Internet | ❌ | ❌ | ❌ | ✅ |

### IPv6

| Origem → destino | Internet | Outras VLANs | Roteador |
|---|---|---|---|
| **Corporativa** (10) | ✅ quando houver endereçamento IPv6 | ❌ | Só ICMPv6 |
| **Visitantes** (20) | ✅ quando houver endereçamento IPv6 | ❌ | Só ICMPv6 |
| **Gestão** (99) | ❌ | ❌ | Só ICMPv6 |
| **Internet** | – | ❌ | ICMPv6, traceroute e DHCPv6 da operadora |

O ICMPv6 é encaminhado entre todas as redes, inclusive vindo da internet, como no exemplo oficial (exceto com hop-limit 1). Os ❌ da tabela valem para os demais protocolos.

## 6.8 Conferir as regras

```routeros
/ip firewall filter print stats
/ipv6 firewall filter print stats
```

A coluna de contadores mostra quantos pacotes cada regra pegou. Uma regra de bloqueio com contador alto vindo da internet é sinal de que o firewall está trabalhando.

## Liberando um serviço depois

Se um dia for preciso, por exemplo, deixar a corporativa imprimir em uma impressora da gestão, crie uma regra **específica** e coloque-a **antes** da regra final de bloqueio. Depois, atualize a matriz da seção 6.7:

```routeros
/ip firewall filter
add chain=forward action=accept in-interface=vlan10-corp dst-address=192.168.99.50 protocol=tcp dst-port=9100 \
    comment="FWD: corporativa imprime na 192.168.99.50" place-before=[find comment="FWD: bloqueia todo o resto, inclusive entre VLANs"]
```

## Checklist do capítulo

- [ ] Da VLAN 10, o ping para um aparelho da VLAN 20 **falha** e a internet funciona (o ping para o próprio roteador responde em qualquer VLAN, porque a regra de ICMP libera)
- [ ] Da VLAN 20, o Winbox em `192.168.20.1` **não** abre
- [ ] Da estação `192.168.99.30`, o Winbox abre normalmente
- [ ] De outro aparelho da VLAN 99 (fora da lista `ADMIN`), o Winbox por IP **não** abre
- [ ] `/ipv6 firewall filter print` mostra as regras `IN6` e `FWD6`
- [ ] Nenhuma regra `PROV:` restante em `/ip firewall filter` e `/ipv6 firewall filter`
- [ ] Safe Mode desligado ao final
- [ ] Ponto de retorno salvo ([seção 4.9](04-configuracao-basica.md#49-backup-e-ponto-de-retorno)): `/export file=06-firewall` e `/system backup save name=06-firewall password="<SENHA_DO_BACKUP>"`

---

[⬅️ VLANs](05-vlan.md) · [Sumário](README.md) · [Wi-Fi ➡️](07-wifi.md)
