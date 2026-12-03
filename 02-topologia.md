# 2. Topologia e plano de endereçamento

Este capítulo define **portas, VLANs e endereços usados em todo o manual**. Todos os comandos dos próximos capítulos seguem esta tabela. Se a sua rede for diferente, ajuste aqui primeiro e depois troque os valores nos comandos.

## Diagrama

```mermaid
flowchart TB
    ISP1["Operadora 1<br/>modem/ONT em bridge"] -->|ether1 · WAN1| RB
    ISP2["Operadora 2<br/>modem/ONT em bridge"] -->|ether2 · WAN2| RB
    RB["MikroTik RB5009<br/>roteador, firewall, DHCP e failover"]
    RB -->|"sfp-sfpplus1 · trunk<br/>VLAN 10 e 99 tagueadas"| SW["Switch gerenciável<br/>48 portas + uplink SFP+"]
    RB -->|"ether3, ether4, ether5<br/>VLAN 10 e 20 tagueadas · VLAN 99 nativa"| AP["3 × UniFi U7 Lite (Wi-Fi 7)<br/>fonte PoE própria"]
    RB -->|"ether6 · acesso VLAN 99"| CK["CloudKey+<br/>controlador UniFi"]
    SW -->|"portas de acesso · VLAN 10"| PCs["Até 48 computadores"]
    AP -.->|"SSID Empresa · VLAN 10"| WC["Notebooks e celulares da equipe"]
    AP -.->|"SSID Visitantes · VLAN 20"| WV["Dispositivos de visitantes"]
    MANUT["Notebook do técnico"] -->|"ether8 · porta de manutenção"| RB
```

## Portas do RB5009

O roteador de referência é o **MikroTik RB5009UG+S+IN**: 7 portas de 1 Gbit/s, 1 porta de 2,5 Gbit/s e 1 SFP+ de 10 Gbit/s, todas ligadas ao mesmo switch chip ([capítulo 5](05-vlan.md#57-switch-chip-cpu-e-hardware-offload)).

| Porta | Função | Observação |
|---|---|---|
| `ether1` | WAN1 (Link1) | Operadora principal |
| `ether2` | WAN2 (Link2) | Operadora de contingência |
| `ether3` | AP 1 (U7 Lite) | Híbrida: VLAN 99 sem tag (nativa) e VLANs 10 e 20 com tag |
| `ether4` | AP 2 (U7 Lite) | Igual à `ether3` |
| `ether5` | AP 3 (U7 Lite) | Igual à `ether3` |
| `ether6` | CloudKey+ | Acesso, VLAN 99 sem tag |
| `ether7` | Livre | Desativada no capítulo 4 |
| `ether8` | Porta de manutenção | Fora da bridge, `192.168.88.1/24`, para não perder o acesso durante a configuração |
| `sfp-sfpplus1` | Trunk para o switch | Uplink de até 10 Gbit/s, VLANs 10 e 99 com tag |

> **Alimentação.** O RB5009UG+S+IN **não tem saída PoE** (só entrada PoE na porta 1). Cada U7 Lite usa a sua fonte PoE (o AP consome até 13 W, entre 42,5 e 57 V), ligada entre a porta do roteador e o AP. A CloudKey+ usa a sua fonte PoE ou o carregador USB-C.

> **Porta de 2,5 Gbit/s.** Confira no equipamento qual é a porta de 2,5 Gbit/s (`/interface ethernet print`). Se o link principal passar de 1 Gbit/s, ligue-o nela e ajuste a tabela.

## VLANs e redes

| VLAN | Nome | Rede | Gateway | DHCP | Uso |
|---|---|---|---|---|---|
| 10 | Corporativa | `192.168.10.0/24` | `192.168.10.1` | `.100` a `.199` | Computadores e Wi-Fi da equipe |
| 20 | Visitantes | `192.168.20.0/24` | `192.168.20.1` | `.100` a `.250` | Somente internet, isolada das demais |
| 99 | Gestão | `192.168.99.0/24` | `192.168.99.1` | `.100` a `.120` | Roteador, switch, APs, CloudKey+ e servidor de monitoramento |

## Endereços fixos na VLAN 99

| Equipamento | Endereço |
|---|---|
| RB5009 | `192.168.99.1` |
| Switch | `192.168.99.2` |
| AP 1, AP 2 e AP 3 (U7 Lite) | `192.168.99.11`, `.12` e `.13` (reservas de DHCP) |
| CloudKey+ (controlador UniFi) | `192.168.99.20` (reserva de DHCP) |
| Servidor de monitoramento (syslog e SNMP) | `192.168.99.25` |
| Estação do técnico (lista `ADMIN` do [firewall](06-firewall.md#61-estações-administrativas)) | `192.168.99.30` |

## Outros endereços fixos usados no manual

| Equipamento | Endereço | Onde aparece |
|---|---|---|
| Notebook na porta de manutenção | `192.168.88.10` (rede `192.168.88.0/24` da `ether8`) | [Capítulo 4](04-configuracao-basica.md#41-porta-de-manutenção) |
| Servidor de teste de velocidade | `192.168.10.50` | [Capítulo 10](10-validacao.md) |
| Impressora (exemplo) | `192.168.99.50` | [Capítulo 6](06-firewall.md#liberando-um-serviço-depois) |

Todos ficam fora das faixas de DHCP.

## Links de internet

Os endereços abaixo são **exemplos** (faixas reservadas para documentação, RFC 5737). Troque pelos dados que a operadora entregar.

| Link | Interface | Endereço | Gateway | Distância |
|---|---|---|---|---|
| Link1 | `ether1` | `203.0.113.2/30` | `203.0.113.1` | 1 (principal) |
| Link2 | `ether2` | `198.51.100.2/30` | `198.51.100.1` | 2 (contingência) |

## Listas de interfaces

O firewall usa listas em vez de nomes de portas. Assim, trocar uma porta muda só a lista.

| Lista | Membros |
|---|---|
| `WAN` | `ether1`, `ether2` |
| `LAN` | `vlan10-corp`, `vlan20-visitantes`, `vlan99-gestao` |
| `MGMT` | `vlan99-gestao`, `ether8` |

---

[⬅️ Introdução](01-introducao.md) · [Sumário](README.md) · [Segurança física ➡️](03-seguranca-fisica.md)
