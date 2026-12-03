# 7. Wi-Fi com UniFi

> 📋 **Status de validação:** especificações do U7 Lite e da CloudKey+ conferidas nas páginas oficiais da Ubiquiti. Menus, adoção e isolamento conferidos na central de ajuda oficial da Ubiquiti (help.ui.com) em 03/12/2026, quando a versão oficial mais recente do UniFi Network era a **11.1.61**. Não validado em equipamento.

O Wi-Fi fica com **três Access Points UniFi U7 Lite**, gerenciados pelo **UniFi Network** rodando na **CloudKey+**. O MikroTik continua fazendo roteamento, DHCP e firewall: os APs só entregam cada SSID na VLAN certa.

## Equipamentos

| Equipamento | Dados oficiais relevantes |
|---|---|
| UniFi U7 Lite (×3) | Wi-Fi 7, rádios de 2,4 GHz e 5 GHz (2×2 cada), porta de 2,5 GbE, alimentação PoE (até 13 W, 42,5 a 57 V), cobertura de cerca de 115 m² cada, homologação Anatel 02143-25-08356. Exige **UniFi Network 9.0.114 ou mais novo** |
| CloudKey+ (UCK-G2-PLUS) | Roda o UniFi Network (e outros aplicativos UniFi), porta de 1 GbE, alimentação PoE ou USB-C, homologação Anatel 07458-19-08356 |

> O U7 Lite **não tem rádio de 6 GHz**. Os recursos do Wi-Fi 7 que dependem dessa faixa não se aplicam a ele.

## 7.1 CloudKey+

- Ligue a CloudKey+ na `ether6` do RB5009, alimentada pela fonte PoE própria ou pelo carregador USB-C. Ela recebe o IP reservado `192.168.99.20` ([capítulo 5](05-vlan.md#54-dhcp-de-cada-vlan)).
- Faça a configuração inicial e **mantenha o UniFi Network atualizado** antes de ligar os APs. O U7 Lite exige a versão 9.0.114 ou mais nova; com versões anteriores, ele não é adotado.
- **Anote a versão instalada** na documentação da rede a cada atualização. A interface do UniFi muda entre versões: se um menu deste capítulo não estiver no mesmo lugar, procure pelo nome da opção e registre a diferença.
- A CloudKey+ precisa de internet para atualizações. Libere só ela com a regra opcional do [capítulo 6](06-firewall.md#63-tráfego-entre-redes-forward-ipv4).

## 7.2 Adoção dos APs

- Ligue cada U7 Lite pela sua fonte PoE: AP 1 na `ether3`, AP 2 na `ether4`, AP 3 na `ether5`. Essas portas são de 1 Gbit/s; a porta de 2,5 GbE do AP funciona nelas, limitada a 1 Gbit/s.
- Cada AP recebe IP na VLAN 99, que é a VLAN sem tag dessas portas, e passa a usar o endereço reservado (`192.168.99.11` a `.13`).
- A CloudKey+ e os APs ficam na **mesma VLAN**. Nesse caso, segundo a Ubiquiti, o AP ligado aparece no UniFi Network como **Pending Adoption**. Clique nele para adotar.
- Se não aparecer, a Ubiquiti pede que **TCP 8080 e UDP 10001** estejam liberados entre a CloudKey+ e os APs. Aqui eles se falam dentro da bridge do RB5009, na mesma VLAN, sem passar pelo firewall do [capítulo 6](06-firewall.md).
- Último recurso: acesse o AP por SSH e indique o controlador. Antes da adoção, o SSH vem ativo nos APs, com usuário e senha padrão **`ui`/`ui`** (**`ubnt`/`ubnt`** em equipamentos mais antigos):

```bash
ssh ui@192.168.99.11
set-inform http://192.168.99.20:8080/inform
```

- A Ubiquiti avisa que pode ser preciso repetir o `set-inform` depois que o AP aparecer no UniFi Network.
- Depois da adoção, a senha de SSH dos APs passa a ser uma sequência aleatória. Ela fica em **UniFi Devices → Device Updates and Settings → Device SSH Settings → Device SSH Authentication**. Troque-a por uma senha forte e guarde-a no cofre de senhas, nunca no repositório.

## 7.3 Redes no UniFi

Como o roteador é um MikroTik (um *gateway* de terceiros para o UniFi), as VLANs **já existem no RB5009** ([capítulo 5](05-vlan.md)). No UniFi, só se cria a referência a elas.

Em **Settings → Networks**, crie uma rede virtual para cada VLAN, com **Router: Third-party Gateway** e o **mesmo VLAN ID** do MikroTik:

| Nome | Router | VLAN ID |
|---|---|---|
| Corporativa | Third-party Gateway | 10 |
| Visitantes | Third-party Gateway | 20 |

- O DHCP e o roteamento continuam no MikroTik.
- As opções **Network Isolation** e **Device Isolation (ACL)** do UniFi dependem de um gateway ou switch de camada 3 UniFi. Neste manual, quem separa as VLANs é o **firewall do MikroTik** ([capítulo 6](06-firewall.md)).

## 7.4 SSIDs

Em **Settings → WiFi**, crie os SSIDs para os três APs:

| SSID | Rede (VLAN) | Segurança | Opções |
|---|---|---|---|
| `Empresa` | Corporativa (10) | WPA2/WPA3 Personal, senha forte | – |
| `Visitantes` | Visitantes (20) | WPA2 Personal, senha trocada periodicamente | **Client Device Isolation** ativado |

- Se a empresa tiver servidor RADIUS, prefira **WPA2/WPA3 Enterprise** no SSID `Empresa`: cada pessoa entra com o próprio usuário, e a senha não circula.
- Evite mais de 3 SSIDs por AP. Cada SSID extra consome tempo de transmissão e reduz o desempenho.

### Isolamento de visitantes com três APs

Segundo a Ubiquiti, o **Client Device Isolation** do SSID bloqueia a comunicação entre aparelhos **dentro de um mesmo AP**. Com três APs, um visitante no AP 1 e outro no AP 2 se encontram na VLAN 20 da bridge do RB5009, e o isolamento do AP não age nesse caminho.

| Opção | Como | O que muda |
|---|---|---|
| **A. Só o isolamento do AP** (padrão deste manual) | Client Device Isolation no SSID `Visitantes` | Visitantes isolados no mesmo AP. Entre APs diferentes, **continuam se alcançando** na VLAN 20. O acesso às outras VLANs segue bloqueado pelo firewall |
| **B. Isolamento também no RB5009** | *Split horizon* nas portas dos APs (comando abaixo) | Nenhum tráfego passa de uma porta de AP para outra, **em nenhuma VLAN**: também deixa de passar o da VLAN 10 (`Empresa`) entre aparelhos em APs diferentes e o da VLAN 99 entre os APs. Segundo a MikroTik, o *split horizon* é feito em software e **desliga o hardware offload** dessas portas, então o tráfego delas passa pela CPU |

Comando da opção B (só depois de testar em bancada):

```routeros
/interface bridge port
set [find where interface="ether3" or interface="ether4" or interface="ether5"] horizon=1
```

> ⚠️ Antes de usar a opção B em produção, confira em bancada que a adoção, a atualização dos APs e a troca de AP pelos aparelhos (*roaming*) continuam funcionando, e que a perda de desempenho é aceitável. Para desfazer: `set [find where horizon=1] horizon=none`.

## 7.5 Rádio com três APs

Com três APs, o cuidado principal é que **APs vizinhos não usem o mesmo canal**:

| Faixa | Largura de canal | Canais | Potência |
|---|---|---|---|
| 5 GHz | 40 MHz (80 MHz se não houver vizinhos no mesmo canal) | Um canal diferente para cada AP, sem sobreposição, escolhido após varredura | Média |
| 2,4 GHz | 20 MHz | 1, 6 e 11, um para cada AP | Baixa |

- Faça uma varredura (**WiFiman** ou a própria análise do UniFi) antes de fixar os canais.
- O U7 Lite aceita canais de até 240 MHz em 5 GHz, mas canais largos aumentam a interferência entre os três APs e com os vizinhos. Comece estreito e só alargue se a varredura permitir.
- Potência alta em 2,4 GHz faz o celular se prender a um AP distante em vez de passar para o mais próximo. Prefira deixar o 5 GHz fazer o trabalho pesado.
- O U7 Lite suporta 802.11k, 802.11v e 802.11r (*fast roaming*). Ative o 802.11r só depois de testar com os aparelhos da empresa: alguns aparelhos antigos não se conectam com ele ligado.
- O planejamento detalhado de cobertura, potência e regras da Anatel fica para o capítulo de Wi-Fi profissional.

## Checklist do capítulo

- [ ] CloudKey+ com IP `192.168.99.20` e UniFi Network 9.0.114 ou mais novo (versão anotada)
- [ ] Os 3 APs adotados, com IPs `192.168.99.11`, `.12` e `.13`
- [ ] Senha de SSH dos APs trocada e guardada fora do repositório
- [ ] Redes Corporativa (10) e Visitantes (20) criadas como **Third-party Gateway**
- [ ] Conectado ao SSID `Empresa`, o aparelho recebe IP `192.168.10.x`
- [ ] Conectado ao SSID `Visitantes`, o aparelho recebe IP `192.168.20.x` e navega
- [ ] Dois aparelhos no SSID `Visitantes`, **no mesmo AP**, **não** se pingam
- [ ] Opção de isolamento entre APs (A ou B) escolhida e anotada
- [ ] Canais diferentes em APs vizinhos, nas duas faixas
- [ ] Sinal medido nos pontos mais distantes do ambiente (anote para o relatório)

---

[⬅️ Firewall](06-firewall.md) · [Sumário](README.md) · [Failover ➡️](08-failover.md)
