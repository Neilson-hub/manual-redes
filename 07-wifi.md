# 7. Wi-Fi com UniFi

> 📋 **Status de validação:** especificações do U7 Lite e da CloudKey+ conferidas nas páginas oficiais da Ubiquiti (03/12/2026). **Os nomes de menus do UniFi Network e o procedimento de adoção ainda serão conferidos na versão usada** (entrega 1-F). Não validado em equipamento.

O Wi-Fi fica com **três Access Points UniFi U7 Lite**, gerenciados pelo **UniFi Network** rodando na **CloudKey+**. O MikroTik continua fazendo roteamento, DHCP e firewall: os APs só entregam cada SSID na VLAN certa.

## Equipamentos

| Equipamento | Dados oficiais relevantes |
|---|---|
| UniFi U7 Lite (×3) | Wi-Fi 7, rádios de 2,4 GHz e 5 GHz (2×2 cada), porta de 2,5 GbE, alimentação PoE (até 13 W, 42,5 a 57 V), cobertura de cerca de 115 m² cada, homologação Anatel 02143-25-08356. Exige **UniFi Network 9.0.114 ou mais novo** |
| CloudKey+ (UCK-G2-PLUS) | Roda o UniFi Network (e outros aplicativos UniFi), porta de 1 GbE, alimentação PoE ou USB-C, homologação Anatel 07458-19-08356 |

> O U7 Lite **não tem rádio de 6 GHz**. Os recursos do Wi-Fi 7 que dependem dessa faixa não se aplicam a ele.

## 7.1 CloudKey+

- Ligue a CloudKey+ na `ether6` do RB5009, alimentada pela fonte PoE própria ou pelo carregador USB-C. Ela recebe o IP reservado `192.168.99.20` ([capítulo 5](05-vlan.md#54-dhcp-de-cada-vlan)).
- Faça a configuração inicial e **atualize o UniFi Network para a versão 9.0.114 ou mais nova** antes de ligar os APs. Com versões anteriores, o U7 Lite não é adotado.
- Anote a versão instalada na documentação da rede.
- A CloudKey+ precisa de internet para atualizações. Libere só ela com a regra opcional do [capítulo 6](06-firewall.md#63-tráfego-entre-redes-forward-ipv4).

## 7.2 Adoção dos APs

- Ligue cada U7 Lite pela sua fonte PoE: AP 1 na `ether3`, AP 2 na `ether4`, AP 3 na `ether5`. Essas portas são de 1 Gbit/s; a porta de 2,5 GbE do AP funciona nelas, limitada a 1 Gbit/s.
- Cada AP recebe IP na VLAN 99, que é a VLAN sem tag dessas portas, e passa a usar o endereço reservado (`192.168.99.11` a `.13`).
- Como a CloudKey+ e os APs ficam na mesma VLAN, o UniFi Network normalmente encontra os APs sozinho para adoção.
- Se um AP não aparecer, acesse-o por SSH (usuário e senha padrão `ubnt`/`ubnt` enquanto não for adotado, a confirmar na versão de firmware) e indique o controlador:

```bash
set-inform http://192.168.99.20:8080/inform
```

Depois da adoção, os APs passam a usar as credenciais definidas no controlador.

## 7.3 Redes no UniFi

Em **Settings → Networks**, crie as duas redes como **VLAN Only** (o DHCP continua no MikroTik):

| Nome | VLAN ID | Tipo |
|---|---|---|
| Corporativa | 10 | VLAN Only |
| Visitantes | 20 | VLAN Only |

## 7.4 SSIDs

Em **Settings → WiFi**, crie os SSIDs para os três APs:

| SSID | Rede (VLAN) | Segurança | Opções |
|---|---|---|---|
| `Empresa` | Corporativa (10) | WPA2/WPA3 Personal, senha forte | – |
| `Visitantes` | Visitantes (20) | WPA2 Personal, senha trocada periodicamente | **Client Device Isolation** ativado |

- O **isolamento de clientes** impede que um aparelho de visitante enxergue outro na mesma rede.
- Se a empresa tiver servidor RADIUS, prefira **WPA2/WPA3 Enterprise** no SSID `Empresa`: cada pessoa entra com o próprio usuário, e a senha não circula.
- Evite mais de 3 SSIDs por AP. Cada SSID extra consome tempo de transmissão e reduz o desempenho.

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
- [ ] Conectado ao SSID `Empresa`, o aparelho recebe IP `192.168.10.x`
- [ ] Conectado ao SSID `Visitantes`, o aparelho recebe IP `192.168.20.x` e navega
- [ ] Dois aparelhos no SSID `Visitantes` **não** se pingam
- [ ] Canais diferentes em APs vizinhos, nas duas faixas
- [ ] Sinal medido nos pontos mais distantes do ambiente (anote para o relatório)

---

[⬅️ Firewall](06-firewall.md) · [Sumário](README.md) · [Failover ➡️](08-failover.md)
