# 5. VLANs e DHCP

Neste capítulo o RB4011 passa a separar a rede em três VLANs ([tabela na topologia](02-topologia.md)) e a distribuir IPs em cada uma.

No RouterOS 7, o jeito recomendado é **uma bridge com VLAN filtering**: as portas trunk entram na bridge, e as VLANs são interfaces criadas sobre ela.

> ⚠️ Faça este capítulo conectado na `ether9`, usando o **Safe Mode** em blocos ([como usar](04-configuracao-basica.md#antes-de-começar-como-usar-o-safe-mode)): ligue no início de cada seção, teste e confirme com `Ctrl+X` no fim dela. O VLAN filtering só é ativado no último passo, depois de tudo pronto.

## 5.1 Bridge e portas trunk

```routeros
/interface bridge
add name=bridge-lan vlan-filtering=no comment="Bridge das VLANs"

/interface bridge port
# Uplink do switch: só tráfego com tag
add bridge=bridge-lan interface=sfp-sfpplus1 frame-types=admit-only-vlan-tagged
# AP UniFi: VLAN 99 sem tag (gestão do AP) e VLANs 10 e 20 com tag
add bridge=bridge-lan interface=ether3 pvid=99 frame-types=admit-all
```

## 5.2 Quais VLANs passam em cada porta

```routeros
/interface bridge vlan
add bridge=bridge-lan vlan-ids=10 tagged=bridge-lan,sfp-sfpplus1,ether3 comment="Corporativa"
add bridge=bridge-lan vlan-ids=20 tagged=bridge-lan,ether3 comment="Visitantes"
add bridge=bridge-lan vlan-ids=99 tagged=bridge-lan,sfp-sfpplus1 untagged=ether3 comment="Gestao"
```

A VLAN 20 só vai para o AP: visitantes não usam pontos de rede cabeados.

## 5.3 Interfaces e endereços das VLANs

```routeros
/interface vlan
add name=vlan10-corp interface=bridge-lan vlan-id=10
add name=vlan20-visitantes interface=bridge-lan vlan-id=20
add name=vlan99-gestao interface=bridge-lan vlan-id=99

/ip address
add address=192.168.10.1/24 interface=vlan10-corp comment="Corporativa"
add address=192.168.20.1/24 interface=vlan20-visitantes comment="Visitantes"
add address=192.168.99.1/24 interface=vlan99-gestao comment="Gestao"

/interface list member
add list=LAN interface=vlan10-corp
add list=LAN interface=vlan20-visitantes
add list=LAN interface=vlan99-gestao
add list=MGMT interface=vlan99-gestao
```

## 5.4 DHCP de cada VLAN

```routeros
/ip pool
add name=pool-corp ranges=192.168.10.100-192.168.10.199
add name=pool-visitantes ranges=192.168.20.100-192.168.20.250
add name=pool-gestao ranges=192.168.99.100-192.168.99.120

/ip dhcp-server
add name=dhcp-corp interface=vlan10-corp address-pool=pool-corp lease-time=8h
add name=dhcp-visitantes interface=vlan20-visitantes address-pool=pool-visitantes lease-time=2h
add name=dhcp-gestao interface=vlan99-gestao address-pool=pool-gestao lease-time=1d

/ip dhcp-server network
add address=192.168.10.0/24 gateway=192.168.10.1 dns-server=192.168.10.1
add address=192.168.20.0/24 gateway=192.168.20.1 dns-server=192.168.20.1
add address=192.168.99.0/24 gateway=192.168.99.1 dns-server=192.168.99.1
```

O lease curto na rede de visitantes libera os IPs mais rápido em ambientes com rotatividade.

Para o AP sempre receber o mesmo IP, crie uma reserva depois que ele aparecer em `/ip dhcp-server lease print`:

```routeros
# Troque "U6" pelo nome do AP que aparece na coluna HOST-NAME
/ip dhcp-server lease
make-static [find host-name~"U6"]
set [find host-name~"U6"] address=192.168.99.10 comment="AP UniFi"
```

## 5.5 Configuração do switch

Os menus mudam de fabricante para fabricante, mas a lógica é a mesma:

| Porta do switch | Modo | VLANs |
|---|---|---|
| Uplink SFP+ (para o RB4011) | Trunk | 10 e 99 com tag |
| Portas 1 a 48 (computadores) | Acesso | VLAN 10 sem tag |
| Interface de gerência | – | VLAN 99, IP `192.168.99.2/24`, gateway `192.168.99.1` |

## 5.6 Ativar o VLAN filtering

Confira tudo antes deste passo. Ele é o que realmente passa a separar as redes.

```routeros
/interface bridge set bridge-lan vlan-filtering=yes
```

Ligue o Safe Mode antes deste comando. Depois, abra uma nova janela do Winbox em `192.168.88.1`: se entrar, confirme com `Ctrl+X`.

## Checklist do capítulo

- [ ] Um computador no switch recebe IP `192.168.10.x`
- [ ] O AP recebe IP `192.168.99.x` (e depois a reserva `.10`)
- [ ] O switch responde em `192.168.99.2`
- [ ] `/interface bridge vlan print` mostra as portas corretas em cada VLAN
- [ ] Safe Mode desligado ao final
- [ ] Ponto de retorno salvo ([seção 4.9](04-configuracao-basica.md#49-backup-e-ponto-de-retorno)): `/export file=05-vlan` e `/system backup save name=05-vlan password="<SENHA_DO_BACKUP>"`

---

[⬅️ Configuração básica](04-configuracao-basica.md) · [Sumário](README.md) · [Firewall ➡️](06-firewall.md)
