# 2. Topologia e plano de endereçamento

Este capítulo define **portas, VLANs e endereços usados em todo o manual**. Todos os comandos dos próximos capítulos seguem esta tabela. Se a sua rede for diferente, ajuste aqui primeiro e depois troque os valores nos comandos.

## Diagrama

```mermaid
flowchart TB
    ISP1["Operadora 1<br/>modem/ONT em bridge"] -->|ether1 · WAN1| RB
    ISP2["Operadora 2<br/>modem/ONT em bridge"] -->|ether2 · WAN2| RB
    RB["MikroTik RB4011<br/>roteador, firewall, DHCP e failover"]
    RB -->|"sfp-sfpplus1 · trunk<br/>VLAN 10 e 99 tagueadas"| SW["Switch gerenciável<br/>48 portas + uplink SFP+"]
    RB -->|"ether3 · trunk<br/>VLAN 10 e 20 tagueadas · VLAN 99 nativa"| AP["Access Point UniFi Wi-Fi 6"]
    SW -->|"portas de acesso · VLAN 10"| PCs["Até 48 computadores"]
    AP -.->|"SSID Empresa · VLAN 10"| WC["Notebooks e celulares da equipe"]
    AP -.->|"SSID Visitantes · VLAN 20"| WV["Dispositivos de visitantes"]
    MANUT["Notebook do técnico"] -->|"ether9 · porta de manutenção"| RB
```

## Portas do RB4011

| Porta | Função | Observação |
|---|---|---|
| `ether1` | WAN1 (Link1) | Operadora principal |
| `ether2` | WAN2 (Link2) | Operadora de contingência |
| `ether3` | Trunk para o AP UniFi | VLAN 99 sem tag (nativa) e VLANs 10 e 20 com tag |
| `ether4` a `ether8` | Livres | Desativadas no capítulo 3 |
| `ether9` | Porta de manutenção | Fora da bridge, `192.168.88.1/24`, para não perder o acesso durante a configuração |
| `ether10` | Livre | Desativada no capítulo 3 |
| `sfp-sfpplus1` | Trunk para o switch | Uplink de até 10 Gbit/s, VLANs 10 e 99 com tag |

> O AP é alimentado por um injetor PoE padrão 802.3af/at. Não use a saída PoE passiva da `ether10` do RB4011 no AP UniFi.

## VLANs e redes

| VLAN | Nome | Rede | Gateway | DHCP | Uso |
|---|---|---|---|---|---|
| 10 | Corporativa | `192.168.10.0/24` | `192.168.10.1` | `.100` a `.199` | Computadores e Wi-Fi da equipe |
| 20 | Visitantes | `192.168.20.0/24` | `192.168.20.1` | `.100` a `.250` | Somente internet, isolada das demais |
| 99 | Gestão | `192.168.99.0/24` | `192.168.99.1` | `.100` a `.120` | Roteador, switch, AP e controlador UniFi |

## Endereços fixos na VLAN 99

| Equipamento | Endereço |
|---|---|
| RB4011 | `192.168.99.1` |
| Switch | `192.168.99.2` |
| AP UniFi | `192.168.99.10` (reserva de DHCP) |
| Controlador UniFi, syslog e monitoramento SNMP | `192.168.99.20` |
| Estação do técnico (lista `ADMIN` do [firewall](06-firewall.md#61-estações-administrativas)) | `192.168.99.30` |

## Outros endereços fixos usados no manual

| Equipamento | Endereço | Onde aparece |
|---|---|---|
| Notebook na porta de manutenção | `192.168.88.10` (rede `192.168.88.0/24` da `ether9`) | [Capítulo 4](04-configuracao-basica.md#41-porta-de-manutenção) |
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
| `MGMT` | `vlan99-gestao`, `ether9` |

---

[⬅️ Introdução](01-introducao.md) · [Sumário](README.md) · [Segurança física ➡️](03-seguranca-fisica.md)
