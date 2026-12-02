# 4. Configuração básica do MikroTik

Aqui o roteador ganha nome, acesso seguro, horário certo, DNS, internet e um ponto de retorno. As VLANs vêm no [capítulo 5](05-vlan.md) e o firewall no [capítulo 6](06-firewall.md).

> 📋 **Status de validação:** revisado com a documentação oficial do RouterOS 7 (consultada em 02/12/2026). **Ainda não validado em equipamento.** A versão exata do RouterOS testada será registrada aqui após o teste em bancada.

> ⚠️ Parta de um RB4011 **sem a configuração de fábrica** e com o RouterOS 7.x. Conecte o notebook na `ether9`.

> 🔌 **Deixe os cabos das operadoras desligados** da `ether1` e da `ether2` até a seção 4.7. O roteador só deve ver a internet depois que a proteção provisória da seção 4.6 estiver ativa.

## Antes de começar: como usar o Safe Mode

Com o **Safe Mode** ligado, o RouterOS desfaz as mudanças se a sessão cair. Ele protege contra um comando que corta o seu próprio acesso. Mas ele também desfaz o que você queria manter se for usado do jeito errado.

Neste manual ele é usado em **blocos curtos**, sempre nesta ordem:

1. **Ligue** antes do bloco: `Ctrl+X` no terminal ou botão **Safe Mode** no Winbox. O terminal mostra `[Safe Mode taken]`.
2. **Aplique** os comandos do bloco.
3. **Teste** abrindo uma **nova** conexão com o roteador, sem fechar a atual.
4. **Confirme**: `Ctrl+X` de novo no terminal ou clique outra vez no botão do Winbox. As mudanças ficam.
5. Só **depois** de confirmar: feche a sessão, troque de usuário, reconecte ou reinicie.

O que **desfaz** tudo o que foi feito no bloco:

- a sessão terminar de forma anormal, por exemplo quando a conexão cai (a reversão pode levar alguns minutos para acontecer);
- sair com `Ctrl+D`.

Trate fechar a janela do Winbox ou do terminal com o Safe Mode ligado como perda do bloco: confirme sempre antes de fechar. Para encerrar a sessão sem desfazer, use `/quit` depois de confirmar.

> ⚠️ O Safe Mode guarda no máximo **100 ações**. Passando disso, o roteador **sai do Safe Mode sozinho, sem avisar e sem desfazer nada**, e você fica sem proteção. Por isso os blocos são curtos.

Neste capítulo, o Safe Mode é usado nas seções 4.3 e 4.4 (um bloco) e na seção 4.6. As outras seções não cortam o acesso ou exigem trocar de sessão, por isso são feitas **sem** Safe Mode.

## 4.1 Porta de manutenção

*Sem Safe Mode.*

Sem a configuração de fábrica, o roteador ainda não tem IP. O primeiro acesso é pelo **Winbox via endereço MAC**: abra o Winbox no notebook ligado na `ether9`, aba **Neighbors**, e conecte pelo MAC do roteador com o usuário `admin`.

Crie um acesso por IP que não depende de bridge nem de VLAN:

```routeros
/ip address add address=192.168.88.1/24 interface=ether9 comment="Manutencao"
```

Configure o notebook com o IP `192.168.88.10/24` e reconecte o Winbox pelo IP `192.168.88.1`.

> A `ether9` fica ativa durante a implantação. Ao final, ela é desativada (ver o [capítulo 10](10-validacao.md#entrega)) e só volta a ser ligada quando houver manutenção.

## 4.2 Identidade e usuário

*Sem Safe Mode: este passo exige entrar com outro usuário, e isso desfaria o bloco.*

```routeros
/system identity set name=RB4011-Matriz

# Troque <SENHA_FORTE> por uma senha forte (sem os sinais < >)
/user add name=suporte group=full password="<SENHA_FORTE>"
```

Guarde a senha no cofre de senhas da empresa. **Sem fechar a sessão atual**, abra uma segunda janela do Winbox e entre em `192.168.88.1` com o usuário `suporte`.

Se o acesso funcionou, **nessa segunda janela** desative o `admin`:

```routeros
/user disable admin
```

Feche a primeira janela (a do `admin`) e continue com o `suporte`.

A atualização do RouterOS precisa de internet, por isso fica para a seção 4.8.

## 4.3 Listas de interfaces

*Bloco com Safe Mode: ligue agora (`Ctrl+X`). O bloco vai até o fim da seção 4.4.*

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

## 4.4 Serviços de acesso e portas sem uso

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

Desative também as portas livres da [topologia](02-topologia.md). Elas foram listadas no [capítulo 3](03-seguranca-fisica.md#portas-sem-uso):

```routeros
/interface ethernet
set [find name~"^ether(4|5|6|7|8|10)$"] disabled=yes
```

**Teste antes de confirmar.** Sem fechar a sessão atual, abra uma nova janela do Winbox e entre em `192.168.88.1` com o usuário `suporte`. Se entrar, confirme o bloco com `Ctrl+X`. Se não entrar, saia da sessão atual com `Ctrl+D`, **sem confirmar**: as mudanças do bloco são desfeitas.

## 4.5 Horário e DNS

*Sem Safe Mode.*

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

*Bloco com Safe Mode: ligue agora (`Ctrl+X`).*

Até o firewall definitivo do [capítulo 6](06-firewall.md), estas regras bloqueiam tudo o que chega pela internet, menos as respostas ao que o próprio roteador e a rede pediram. O IPv6 vem ativo no RouterOS 7 e tem firewall próprio, por isso ele também recebe regras provisórias:

```routeros
/ip firewall filter
add chain=input action=accept connection-state=established,related comment="PROV: respostas para o roteador"
add chain=input action=drop in-interface-list=WAN comment="PROV: bloqueia acesso pela internet"
add chain=forward action=accept connection-state=established,related comment="PROV: respostas para a rede"
add chain=forward action=drop in-interface-list=WAN comment="PROV: bloqueia entrada pela internet"

/ipv6 firewall filter
add chain=input action=accept connection-state=established,related comment="PROV: respostas para o roteador"
add chain=input action=accept protocol=icmpv6 comment="PROV: ICMPv6, necessario para o IPv6 funcionar"
add chain=input action=drop in-interface-list=WAN comment="PROV: bloqueia acesso pela internet"
add chain=forward action=accept connection-state=established,related comment="PROV: respostas para a rede"
add chain=forward action=drop in-interface-list=WAN comment="PROV: bloqueia entrada pela internet"
```

Confira:

```routeros
/ip firewall filter print where comment~"^PROV:"
/ipv6 firewall filter print where comment~"^PROV:"
```

Abra uma nova janela do Winbox em `192.168.88.1`. Se entrar, confirme o bloco com `Ctrl+X`.

As regras usam a lista `WAN` da seção 4.3, por isso valem para a `ether1` e a `ether2` assim que os cabos forem ligados. O prefixo `PROV:` serve para removê-las de uma vez no capítulo 6.

## 4.7 Links de internet

*Sem Safe Mode.*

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

*Sem Safe Mode.* Confira que o Safe Mode está desligado: o terminal não pode estar mostrando `[Safe Mode taken]`. Uma reinicialização com o Safe Mode ligado desfaz as mudanças ainda não confirmadas.

Com internet e com a proteção provisória ativa, procure atualizações:

```routeros
/system package update set channel=stable
/system package update check-for-updates
```

Veja o campo `status`:

- **`New version is available`**: instale. O roteador baixa a versão nova e **reinicia sozinho**.
- Qualquer outro status que indique que o sistema já está atualizado: o RouterOS já está na versão mais nova. Pule para o firmware.

```routeros
/system package update install
```

Depois da reinicialização, reconecte pela `ether9` (`192.168.88.1`) e confira o firmware da placa (RouterBOOT):

```routeros
/system routerboard print
```

Se `current-firmware` e `upgrade-firmware` mostrarem versões diferentes, atualize. O firmware novo só é aplicado depois de mais uma reinicialização:

```routeros
/system routerboard upgrade
/system reboot
```

Confira as versões e anote a versão do RouterOS na documentação da rede:

```routeros
/system resource print
/system routerboard print
```

## 4.9 Backup e ponto de retorno

*Sem Safe Mode.*

Guarde a configuração em **dois formatos**:

| | Export (`.rsc`) | Backup (`.backup`) |
|---|---|---|
| Formato | Texto, dá para ler e comparar | Binário |
| Senhas dos usuários | **Não** inclui | Inclui |
| Restaura em | Outro roteador (com ajustes) | **Este** roteador, de preferência na mesma versão do RouterOS |
| Uso | Documentação e conferência | Voltar a um ponto anterior |

```routeros
/export file=04-configuracao-basica
/system backup save name=04-configuracao-basica password="<SENHA_DO_BACKUP>"
```

> 🔒 O backup contém a configuração completa do roteador. Com `password`, ele é criptografado (AES-SHA256). **Sem `password`, o arquivo fica sem criptografia.** Guarde a senha do backup no cofre de senhas, separada do arquivo.

Baixe os dois arquivos pelo Winbox (menu **Files**) e guarde fora do roteador, junto com a documentação da rede. Repita o mesmo par de comandos no fim de cada capítulo seguinte, trocando o nome: cada par é um **ponto de retorno**.

## 4.10 Rollback e recuperação de acesso

### Desfazer o último comando

Fora do Safe Mode, o RouterOS também guarda o histórico de mudanças:

```routeros
/system history print
/undo
```

### Voltar a um capítulo anterior

Carregue o backup do ponto de retorno desejado. O roteador reinicia com aquela configuração:

```routeros
/system backup load name=04-configuracao-basica.backup password="<SENHA_DO_BACKUP>"
```

### Perdeu o acesso

Tente nesta ordem, da menos para a mais destrutiva:

1. **Porta de manutenção por IP:** notebook na `ether9` com `192.168.88.10/24`, Winbox em `192.168.88.1`.
2. **Porta de manutenção por MAC:** Winbox, aba **Neighbors**, conectando pelo MAC. Funciona mesmo se o IP da `ether9` for apagado, porque o MAC Server continua liberado na lista `MGMT`.
3. **Reset da configuração pelo botão:** com o roteador desligado, segure o botão de reset, ligue a energia e solte quando o LED **USR** começar a piscar. **Toda a configuração é apagada**, inclusive usuários e senhas. Depois, envie o último `.backup` pelo menu **Files** do Winbox e carregue-o como acima.
4. **Netinstall:** reinstala o RouterOS do zero. É o último recurso. Siga a [documentação oficial](https://help.mikrotik.com/docs/spaces/ROS/pages/24805390/Netinstall) e depois restaure o backup.

> ⚠️ Esquecer a senha não tem outra saída: o RouterOS não permite trocar só a senha, só zerar toda a configuração (passo 3). E se o *protected RouterBOOT* (ver o [capítulo 3](03-seguranca-fisica.md#botão-de-reset)) estiver ativo, o botão de reset **não funciona**. Por isso a senha precisa estar no cofre.

## Checklist do capítulo

- [ ] Acesso pela `ether9` funcionando com o usuário `suporte`
- [ ] Usuário `admin` desativado
- [ ] Regras provisórias `PROV:` (IPv4 e IPv6) ativas **antes** de ligar as operadoras
- [ ] Serviços desnecessários e portas sem uso desativados
- [ ] Horário correto (`/system clock print`)
- [ ] `ping 1.1.1.1` e `ping google.com` respondendo a partir do roteador
- [ ] RouterOS e firmware atualizados, versão anotada
- [ ] Safe Mode desligado ao final (`[Safe Mode taken]` não aparece)
- [ ] Export e backup salvos e copiados para fora do roteador
- [ ] Senhas do `suporte` e do backup guardadas no cofre

---

[⬅️ Segurança física](03-seguranca-fisica.md) · [Sumário](README.md) · [VLANs ➡️](05-vlan.md)
