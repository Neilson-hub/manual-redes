# 6. Firewall

O firewall segue um princípio simples: **libera só o que é necessário e bloqueia o resto**. São duas cadeias:

- **input**: tráfego destinado ao próprio roteador (Winbox, SSH, DNS, DHCP);
- **forward**: tráfego que atravessa o roteador (internet, de uma VLAN para outra).

A ordem das regras importa: o RouterOS lê de cima para baixo e para na primeira que combinar.

> ⚠️ Aplique conectado na `ether9` com **Safe Mode** ([como usar](04-configuracao-basica.md#antes-de-começar-como-usar-o-safe-mode)), uma seção por bloco. Se errar uma regra de input e perder o acesso, o Safe Mode desfaz o bloco, o que pode levar alguns minutos. Antes de confirmar cada bloco com `Ctrl+X`, abra uma nova janela do Winbox para testar o acesso.

## 6.1 Proteção do roteador (input)

```routeros
/ip firewall filter
add chain=input action=accept connection-state=established,related,untracked comment="IN: conexoes ja estabelecidas"
add chain=input action=drop connection-state=invalid comment="IN: descarta pacotes invalidos"
add chain=input action=accept protocol=icmp comment="IN: ping"
add chain=input action=accept in-interface-list=MGMT comment="IN: gestao (VLAN 99 e ether9)"
add chain=input action=accept in-interface-list=LAN protocol=udp dst-port=53,67 comment="IN: DNS e DHCP para a rede interna"
add chain=input action=accept in-interface-list=LAN protocol=tcp dst-port=53 comment="IN: DNS via TCP"
add chain=input action=drop comment="IN: bloqueia todo o resto"
```

Com isso:

- da internet, ninguém acessa Winbox, SSH nem o DNS do roteador;
- as VLANs 10 e 20 usam DNS e DHCP, mas **não** acessam a gerência;
- só a VLAN 99 e a porta de manutenção gerenciam o roteador.

## 6.2 Tráfego entre redes (forward)

```routeros
/ip firewall filter
add chain=forward action=fasttrack-connection connection-state=established,related hw-offload=yes comment="FWD: acelera conexoes estabelecidas"
add chain=forward action=accept connection-state=established,related,untracked comment="FWD: conexoes ja estabelecidas"
add chain=forward action=drop connection-state=invalid comment="FWD: descarta pacotes invalidos"
add chain=forward action=accept in-interface=vlan10-corp out-interface-list=WAN comment="FWD: corporativa para a internet"
add chain=forward action=accept in-interface=vlan20-visitantes out-interface-list=WAN comment="FWD: visitantes para a internet"
add chain=forward action=accept in-interface=vlan99-gestao out-interface-list=LAN comment="FWD: gestao alcanca as redes internas"
add chain=forward action=drop comment="FWD: bloqueia todo o resto, inclusive entre VLANs"
```

O resultado:

| Origem → destino | Internet | Corporativa | Visitantes | Gestão |
|---|---|---|---|---|
| **Corporativa** (10) | ✅ | ✅ (mesma rede) | ❌ | ❌ |
| **Visitantes** (20) | ✅ | ❌ | ✅* | ❌ |
| **Gestão** (99) | ❌** | ✅ | ✅ | ✅ |
| **Internet** | – | ❌ | ❌ | ❌ |

\* Entre visitantes, quem bloqueia é o isolamento de clientes do AP ([capítulo 7](07-wifi.md)).
\*\* A gestão não precisa navegar: a regra da VLAN 99 só libera o destino `LAN`, e o tráfego para a internet cai na regra final de bloqueio. Se o controlador UniFi precisar de internet para atualizações, libere só ele, antes da regra final:

```routeros
/ip firewall filter
add chain=forward action=accept src-address=192.168.99.20 out-interface-list=WAN \
    comment="FWD: controlador UniFi para a internet" place-before=[find comment="FWD: bloqueia todo o resto, inclusive entre VLANs"]
```

> O **FastTrack** deixa a navegação mais leve para o processador, mas o tráfego acelerado não passa por filas (*queues*). Se for limitar banda por VLAN, desative a primeira regra.

## 6.3 Remover as regras provisórias

As regras definitivas já cobrem tudo o que as regras provisórias do [capítulo 4](04-configuracao-basica.md#46-proteção-provisória-antes-da-internet) faziam. Agora elas podem sair:

```routeros
/ip firewall filter remove [find comment~"^PROV:"]
```

## 6.4 Conferir as regras

```routeros
/ip firewall filter print stats
```

A coluna de contadores mostra quantos pacotes cada regra pegou. Uma regra de bloqueio com contador alto vindo da internet é sinal de que o firewall está trabalhando.

## Liberando um serviço depois

Se um dia for preciso, por exemplo, deixar a corporativa imprimir em uma impressora da gestão, crie uma regra **específica** e coloque-a **antes** da regra final de bloqueio:

```routeros
/ip firewall filter
add chain=forward action=accept in-interface=vlan10-corp dst-address=192.168.99.50 protocol=tcp dst-port=9100 \
    comment="FWD: corporativa imprime na 192.168.99.50" place-before=[find comment="FWD: bloqueia todo o resto, inclusive entre VLANs"]
```

## Checklist do capítulo

- [ ] Da VLAN 10, o ping para um aparelho da VLAN 20 **falha** e a internet funciona (o ping para o próprio roteador responde em qualquer VLAN, porque a regra "IN: ping" libera)
- [ ] Da VLAN 20, o Winbox em `192.168.20.1` **não** abre
- [ ] Da VLAN 99, o Winbox abre normalmente
- [ ] Safe Mode desligado ao final
- [ ] Ponto de retorno salvo ([seção 4.9](04-configuracao-basica.md#49-backup-e-ponto-de-retorno)): `/export file=06-firewall` e `/system backup save name=06-firewall password="<SENHA_DO_BACKUP>"`

---

[⬅️ VLANs](05-vlan.md) · [Sumário](README.md) · [Wi-Fi ➡️](07-wifi.md)
