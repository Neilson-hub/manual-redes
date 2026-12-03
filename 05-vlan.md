# 5. VLANs e DHCP

> 📋 **Status de validação:** revisado com a documentação oficial do RouterOS 7 (*Bridging and Switching*, *Bridge VLAN Table*, *L3 Hardware Offloading*) e com as páginas oficiais dos produtos, consultadas em 03/12/2026. **Ainda não validado em equipamento.**

Neste capítulo o RB5009 passa a separar a rede em três VLANs ([tabela na topologia](02-topologia.md)) e a distribuir IPs em cada uma.

No RouterOS 7, o jeito recomendado é **uma bridge com VLAN filtering**: as portas trunk entram na bridge, e as VLANs são interfaces criadas sobre ela.

## Conceitos (IEEE 802.1Q)

| Termo | Significado | Neste manual |
|---|---|---|
| **Tag** | Marca de 4 bytes no quadro Ethernet que diz a qual VLAN ele pertence (padrão IEEE 802.1Q) | – |
| **Tagged** | A porta envia e recebe quadros **com** a marca | `sfp-sfpplus1` (VLANs 10 e 99) e portas dos APs (VLANs 10 e 20) |
| **Untagged** | A porta envia quadros **sem** a marca; o aparelho ligado nem sabe que existe VLAN | Portas dos APs e da CloudKey+ na VLAN 99 |
| **PVID** | VLAN em que entram os quadros recebidos **sem** marca | `ether3` a `ether6`: 99 |
| **Porta trunk** | Só tagged, várias VLANs | `sfp-sfpplus1` |
| **Porta de acesso** | Só untagged, uma VLAN | `ether6` (CloudKey+, VLAN 99) e portas dos computadores no switch (VLAN 10) |
| **Porta híbrida** | Untagged em uma VLAN e tagged em outras | `ether3`, `ether4` e `ether5`, as portas dos APs |
| **VLAN nativa** | Nome comum para a VLAN untagged de uma porta trunk ou híbrida | VLAN 99 nas portas dos APs |
| **VLAN de gerenciamento** | VLAN onde ficam os endereços de gerência dos equipamentos | VLAN 99 |
| **Frame types** | Quais quadros a porta aceita: todos, só com marca ou só sem marca | Ver seção 5.1 |
| **Ingress filtering** | Descarta, na entrada, quadros de VLANs das quais a porta não é membro | Ligado em todas as portas |
| **Porta da CPU** | A própria interface `bridge-lan`: é por ela que o tráfego chega às interfaces de VLAN do roteador | `bridge-lan` tagged nas três VLANs |

> ⚠️ Faça este capítulo conectado na `ether8`, usando o **Safe Mode** em blocos ([como usar](04-configuracao-basica.md#antes-de-começar-como-usar-o-safe-mode)): ligue no início de cada seção, teste e confirme com `Ctrl+X` no fim dela. O VLAN filtering só é ativado no último passo, depois de tudo pronto.

## 5.1 Bridge e portas trunk

```routeros
/interface bridge
add name=bridge-lan vlan-filtering=no protocol-mode=rstp frame-types=admit-only-vlan-tagged \
    comment="Bridge das VLANs"

/interface bridge port
# Uplink do switch (trunk): só tráfego com tag
add bridge=bridge-lan interface=sfp-sfpplus1 frame-types=admit-only-vlan-tagged ingress-filtering=yes
# APs U7 Lite (híbridas): VLAN 99 sem tag (gestão do AP) e VLANs 10 e 20 com tag
add bridge=bridge-lan interface=ether3 pvid=99 frame-types=admit-all ingress-filtering=yes comment="AP 1"
add bridge=bridge-lan interface=ether4 pvid=99 frame-types=admit-all ingress-filtering=yes comment="AP 2"
add bridge=bridge-lan interface=ether5 pvid=99 frame-types=admit-all ingress-filtering=yes comment="AP 3"
# CloudKey+ (acesso): só VLAN 99, sem tag
add bridge=bridge-lan interface=ether6 pvid=99 frame-types=admit-only-untagged-and-priority-tagged ingress-filtering=yes comment="CloudKey+"
```

O que cada opção faz:

- `frame-types=admit-only-vlan-tagged` **na bridge**: a porta da CPU só aceita tráfego com tag. Sem isso, quadros sem tag chegariam ao roteador pela VLAN 1, que este manual não usa. É o passo opcional de endurecimento indicado na documentação.
- `ingress-filtering=yes`: já é o padrão desde o RouterOS 7, mas fica escrito para não depender do padrão.
- `protocol-mode=rstp`: também é o padrão. O RSTP evita *loops* se alguém ligar dois cabos entre o switch e o roteador. Não desative.

> As opções `frame-types` e `ingress-filtering` só têm efeito depois que o VLAN filtering é ligado (seção 5.6).

## 5.2 Quais VLANs passam em cada porta

```routeros
/interface bridge vlan
add bridge=bridge-lan vlan-ids=10 tagged=bridge-lan,sfp-sfpplus1,ether3,ether4,ether5 comment="Corporativa"
add bridge=bridge-lan vlan-ids=20 tagged=bridge-lan,ether3,ether4,ether5 comment="Visitantes"
add bridge=bridge-lan vlan-ids=99 tagged=bridge-lan,sfp-sfpplus1 untagged=ether3,ether4,ether5,ether6 comment="Gestao"
```

A VLAN 20 só vai para os APs: visitantes não usam pontos de rede cabeados. A `ether6` aparece como untagged na VLAN 99; a documentação informa que portas com `frame-types=admit-only-untagged-and-priority-tagged` também entram sozinhas como untagged no PVID, então declarar aqui só deixa explícito.

> **VLAN de gestão sem tag nos APs.** Cada U7 Lite recebe o endereço de gerência pela VLAN 99 sem tag. Quem desligar um AP e ligar um notebook no cabo dele cai na VLAN 99. O firewall do [capítulo 6](06-firewall.md#61-estações-administrativas) limita esse risco: só as estações `ADMIN` gerenciam o roteador. A alternativa, passar a gestão do AP para uma VLAN com tag, depende da versão do UniFi e será tratada no [capítulo 7](07-wifi.md).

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

Para os APs e a CloudKey+ sempre receberem o mesmo IP, crie reservas pelo endereço MAC depois que eles aparecerem em `/ip dhcp-server lease print`. O MAC também vem na etiqueta de cada equipamento:

```routeros
# Troque cada AA:BB:CC:DD:EE:0x pelo MAC do equipamento
/ip dhcp-server lease
add server=dhcp-gestao mac-address=AA:BB:CC:DD:EE:01 address=192.168.99.11 comment="AP 1 (ether3)"
add server=dhcp-gestao mac-address=AA:BB:CC:DD:EE:02 address=192.168.99.12 comment="AP 2 (ether4)"
add server=dhcp-gestao mac-address=AA:BB:CC:DD:EE:03 address=192.168.99.13 comment="AP 3 (ether5)"
add server=dhcp-gestao mac-address=AA:BB:CC:DD:EE:04 address=192.168.99.20 comment="CloudKey+ (ether6)"
```

Se o equipamento já tiver recebido outro IP, desligue e religue a porta dele (ou reinicie o equipamento) para pegar o endereço reservado.

## 5.5 Configuração do switch

Os menus mudam de fabricante para fabricante, mas a lógica é a mesma:

| Porta do switch | Modo | VLANs |
|---|---|---|
| Uplink SFP+ (para o RB5009) | Trunk | 10 e 99 com tag |
| Portas 1 a 48 (computadores) | Acesso | VLAN 10 sem tag |
| Interface de gerência | – | VLAN 99, IP `192.168.99.2/24`, gateway `192.168.99.1` |

## 5.6 Ativar o VLAN filtering

Confira tudo antes deste passo. Ele é o que realmente passa a separar as redes.

```routeros
/interface bridge set bridge-lan vlan-filtering=yes
```

Ligue o Safe Mode antes deste comando. Depois, abra uma nova janela do Winbox em `192.168.88.1`: se entrar, confirme com `Ctrl+X`.

## 5.7 Switch chip, CPU e hardware offload

### Duas formas de encaminhar um pacote

- **Switching em hardware:** o *switch chip* da placa repassa o quadro de uma porta para outra sozinho, na velocidade das portas, sem usar o processador. O RouterOS chama isso de *bridge hardware offloading*.
- **Processamento pela CPU:** o processador recebe o pacote, aplica bridge, firewall, NAT e roteamento e o envia. É mais flexível, mas o limite passa a ser a capacidade do processador.

O switch chip só cuida da camada 2 (quadros dentro de uma VLAN). **Roteamento entre VLANs, firewall e NAT** só acontecem no switch chip em equipamentos com *L3 Hardware Offloading*, que a MikroTik lista na documentação. Os roteadores RB3011, RB4011 e RB5009 **não** estão nessa lista.

### O que isso significa no RB5009 deste manual

- Segundo a página oficial do produto, **todas as portas** do RB5009 (as 7 de 1G, a de 2,5G e a SFP+) estão ligadas a um switch chip Marvell, que se comunica com a CPU por uma linha de **10 Gbit/s full-duplex**.
- A documentação indica que esse switch chip (88E6393X) consegue usar **VLAN filtering com hardware offload ao mesmo tempo**. Assim, o tráfego **dentro da mesma VLAN** entre portas do roteador (por exemplo, um notebook no Wi-Fi `Empresa` falando com um computador do switch, ou um AP falando com a CloudKey+) é repassado pelo switch chip, sem usar a CPU.
- **Todo o tráfego entre VLANs e para a internet passa pela CPU** (4 núcleos ARM de 64 bits). Por isso o FastTrack do [capítulo 6](06-firewall.md#63-tráfego-entre-redes-forward-ipv4) faz diferença. Os testes de desempenho devem medir o tráfego roteado separado do tráfego dentro da mesma VLAN; a metodologia completa vem na validação científica do projeto (Fase 2).
- O tráfego entre dois computadores da VLAN 10 fica no **switch externo** e nem chega ao RB5009.
- Confira no equipamento que as portas da bridge estão com hardware offload ativo:

```routeros
/interface ethernet switch print
/interface ethernet switch port print
/interface bridge port print
```

Na última, a flag **`H`** indica as portas da bridge com hardware offload ativo. Anote o resultado na documentação da rede.

### Comparação entre equipamentos

Dados das páginas oficiais dos produtos e das tabelas de *Bridge Hardware Offloading* e *L3 Hardware Offloading* da documentação do RouterOS, consultadas em 03/12/2026. **Não use os recursos de um modelo para outro:** o hardware offload depende do switch chip de cada equipamento.

| Modelo exato | Tipo | CPU | Switch chip | Portas | VLAN filtering com HW offload | L3 HW offload (roteamento no switch chip) |
|---|---|---|---|---|---|---|
| RB3011UiAS-RM | Roteador | IPQ-8064, 2 núcleos, 1,4 GHz, ARM 32 bits | QCA8337 | 10 × 1G, 1 × SFP | **Não**: ligar o VLAN filtering desativa o offload | Não |
| RB4011iGS+RM | Roteador | AL21400, 4 núcleos, até 1,9 GHz, ARM 32 bits | RTL8367SB | 10 × 1G, 1 × SFP+ | Sim (RouterOS 7) | Não |
| RB5009UG+S+IN | Roteador | 88F7040, 4 núcleos, até 1,4 GHz, ARM 64 bits | 88E6393 | 7 × 1G, 1 × 2,5G, 1 × SFP+ | Sim | Não |
| CRS326-24G-2S+RM | Switch | 98DX3236, 2 núcleos, 800 MHz | 98DX3236 (Marvell Prestera) | 24 × 1G, 2 × SFP+ | Sim | Sim, mas sem FastTrack/NAT em hardware (série 98DX3xxx) |
| CRS317-1G-16S+RM | Switch | 98DX8216, 2 núcleos, 800 MHz | 98DX8216 (Marvell Prestera) | 1 × 1G, 16 × SFP+ | Sim | Sim |

Leitura da tabela:

- **RB3011:** com VLAN filtering, a bridge passa a depender da CPU. Para VLANs com switching em hardware nesse modelo, a documentação indica outro método (configuração de VLAN pelo menu do switch).
- **RB4011 e RB5009:** fazem VLAN filtering no switch chip, mas roteiam pela CPU. O RB5009 é o roteador de referência deste manual; o RB4011 era o das versões anteriores, e os comandos servem para os dois, ajustando os nomes das portas. Para comparar o desempenho de roteamento entre os dois, use os testes da MikroTik publicados na página de cada produto ou, melhor, a bancada da Fase 2.
- **CRS326 e CRS317:** são switches. Podem rotear entre VLANs no próprio chip, mas o processador é fraco para firewall e NAT feitos pela CPU. Neste manual, o papel deles seria o de **switch** da rede, não o de roteador de borda.

> O prompt do projeto cita um "CRS316". Não há modelo com esse nome no catálogo atual da MikroTik. A tabela traz o **CRS317-1G-16S+RM**, o mais próximo, até o responsável confirmar o modelo pretendido. O CRS326 também tem outras versões (por exemplo CRS326-24S+2Q+RM e CRS326-4C+20G+2Q+RM, com switch chip 98DX8332), com recursos diferentes.

## Checklist do capítulo

- [ ] Um computador no switch recebe IP `192.168.10.x`
- [ ] Os 3 APs recebem os IPs reservados `192.168.99.11` a `.13`, e a CloudKey+ o `192.168.99.20`
- [ ] O switch responde em `192.168.99.2`
- [ ] `/interface bridge vlan print` mostra as portas corretas em cada VLAN
- [ ] `/interface bridge port print` conferido e portas com flag `H` (hardware offload) anotadas
- [ ] Safe Mode desligado ao final
- [ ] Ponto de retorno salvo ([seção 4.9](04-configuracao-basica.md#49-backup-e-ponto-de-retorno)): `/export file=05-vlan` e `/system backup save name=05-vlan password="<SENHA_DO_BACKUP>"`

---

[⬅️ Configuração básica](04-configuracao-basica.md) · [Sumário](README.md) · [Firewall ➡️](06-firewall.md)
