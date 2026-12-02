# 4. Configuração básica do MikroTik

Aqui o roteador ganha nome, acesso seguro, horário certo, DNS e internet. As VLANs vêm no [capítulo 5](05-vlan.md) e o firewall no [capítulo 6](06-firewall.md).

> ⚠️ Parta de um RB4011 **sem a configuração de fábrica** e com o RouterOS 7.x. Conecte o notebook na `ether9` e ative o **Safe Mode** (`Ctrl+X` no terminal) antes de começar.

> 🔌 **Deixe os cabos das operadoras desligados** da `ether1` e da `ether2` até a seção 4.7. O roteador só deve ver a internet depois que a proteção provisória da seção 4.6 estiver ativa.

## 4.1 Porta de manutenção

Sem a configuração de fábrica, o roteador ainda não tem IP. O primeiro acesso é pelo **Winbox via endereço MAC**: abra o Winbox no notebook ligado na `ether9`, aba **Neighbors**, e conecte pelo MAC do roteador.

Em seguida, crie um acesso por IP que não depende de bridge nem de VLAN:

```routeros
/ip address add address=192.168.88.1/24 interface=ether9 comment="Manutencao"
```

Configure o notebook com o IP `192.168.88.10/24` e acesse o roteador por `192.168.88.1`.

## 4.2 Identidade e usuário

```routeros
/system identity set name=RB4011-Matriz

# Crie o seu usuário com uma senha forte
/user add name=suporte group=full password="TroqueEstaSenha!"
```

Saia, entre com o usuário `suporte` e, se o acesso funcionar, desative o `admin`:

```routeros
/user disable admin
```

A atualização do RouterOS precisa de internet, por isso fica para a seção 4.8.

## 4.3 Listas de interfaces

As listas da [topologia](02-topologia.md) são criadas agora. Os membros da `LAN` entram no capítulo 5, quando as VLANs existirem.

```routeros
/interface list
add name=WAN comment="Links de internet"
add name=LAN comment="Redes internas"
add name=MGMT comment="Redes de gestao"

/interface list member
add list=WAN interface=ether1
add list=WAN interface=ether2
add list=MGMT interface=ether9
```

## 4.4 Serviços de acesso

Desative o que não for usado e limite o resto à gestão:

```routeros
/ip service
set [find name~"^(telnet|ftp|www|www-ssl|api|api-ssl)$"] disabled=yes
set ssh address=192.168.99.0/24,192.168.88.0/24
set winbox address=192.168.99.0/24,192.168.88.0/24

/tool mac-server set allowed-interface-list=MGMT
/tool mac-server mac-winbox set allowed-interface-list=MGMT
/ip neighbor discovery-settings set discover-interface-list=MGMT
/tool bandwidth-server set enabled=no
```

## 4.5 Horário e DNS

O horário certo é essencial para logs, certificados e agendamentos.

```routeros
/system clock set time-zone-name=America/Cuiaba
/system ntp client set enabled=yes
/system ntp client servers
add address=a.st1.ntp.br
add address=b.st1.ntp.br

/ip dns set servers=1.1.1.1,8.8.8.8 allow-remote-requests=yes
```

> `allow-remote-requests=yes` faz o roteador responder DNS para a rede interna. Sem firewall, ele responderia também para a internet e viraria um servidor DNS aberto. Por isso a próxima seção vem **antes** de conectar as operadoras.

## 4.6 Proteção provisória antes da internet

Até o firewall definitivo do [capítulo 6](06-firewall.md), estas quatro regras bloqueiam tudo o que chega pela internet, menos as respostas ao que o próprio roteador e a rede pediram:

```routeros
/ip firewall filter
add chain=input action=accept connection-state=established,related comment="PROV: respostas para o roteador"
add chain=input action=drop in-interface-list=WAN comment="PROV: bloqueia acesso pela internet"
add chain=forward action=accept connection-state=established,related comment="PROV: respostas para a rede"
add chain=forward action=drop in-interface-list=WAN comment="PROV: bloqueia entrada pela internet"
```

Confira antes de seguir:

```routeros
/ip firewall filter print where comment~"^PROV:"
```

As regras usam a lista `WAN` da seção 4.3, por isso valem para a `ether1` e a `ether2` assim que os cabos forem ligados. O prefixo `PROV:` serve para removê-las de uma vez no capítulo 6.

## 4.7 Links de internet

Agora sim, **ligue os cabos das operadoras** na `ether1` e na `ether2`.

Endereços dos dois links (exemplo da [topologia](02-topologia.md)):

```routeros
/ip address
add address=203.0.113.2/30 interface=ether1 comment="WAN1"
add address=198.51.100.2/30 interface=ether2 comment="WAN2"
```

Rotas padrão. O **comentário** (`Link1`, `Link2`) e a **distância** são usados pelo failover do [capítulo 8](08-failover.md):

```routeros
/ip route
add dst-address=0.0.0.0/0 gateway=203.0.113.1 distance=1 comment=Link1
add dst-address=0.0.0.0/0 gateway=198.51.100.1 distance=2 comment=Link2
```

> Se a operadora entrega IP por DHCP, use `/ip dhcp-client add interface=ether1 add-default-route=no` e crie a rota com o gateway que ela informar.

NAT para as redes internas saírem para a internet por qualquer um dos links:

```routeros
/ip firewall nat
add chain=srcnat out-interface-list=WAN action=masquerade comment="NAT para a internet"
```

Teste a saída pelo roteador antes de seguir:

```routeros
/ping 1.1.1.1 count=5
/ping google.com count=5
```

## 4.8 Atualização do RouterOS e do firmware

Com internet e com a proteção provisória ativa, atualize.

> ⚠️ **Saia do Safe Mode** (`Ctrl+X`) antes de atualizar. A atualização reinicia o roteador, e se o Safe Mode ainda estiver ativo, as mudanças feitas até aqui podem ser desfeitas.

```routeros
/system package update set channel=stable
/system package update check-for-updates
/system package update install
```

O roteador reinicia sozinho. Reconecte pela `ether9` (`192.168.88.1`) e atualize o firmware da placa (RouterBOOT), que só é aplicado depois de mais uma reinicialização:

```routeros
/system routerboard upgrade
/system reboot
```

Confira as versões:

```routeros
/system resource print
/system routerboard print
```

Em `/system routerboard print`, os campos `current-firmware` e `upgrade-firmware` devem mostrar a mesma versão.

## 4.9 Primeiro backup

Guarde a configuração antes de seguir:

```routeros
/export file=04-configuracao-basica
```

Baixe o arquivo pelo Winbox (menu **Files**) e guarde com a documentação da rede.

## Checklist do capítulo

- [ ] Acesso pela `ether9` funcionando
- [ ] Usuário `admin` desativado
- [ ] Regras provisórias `PROV:` ativas **antes** de ligar as operadoras
- [ ] RouterOS e firmware atualizados
- [ ] Serviços desnecessários desativados
- [ ] Horário correto (`/system clock print`)
- [ ] `ping 1.1.1.1` e `ping google.com` respondendo a partir do roteador

---

[⬅️ Segurança física](03-seguranca-fisica.md) · [Sumário](README.md) · [VLANs ➡️](05-vlan.md)
