# 7. Wi-Fi com UniFi

O Wi-Fi fica com o **Access Point UniFi**, gerenciado pelo **UniFi Network** (software no PC/servidor, Cloud Key ou console UniFi). O MikroTik continua fazendo roteamento, DHCP e firewall: o AP só entrega cada SSID na VLAN certa.

## 7.1 Controlador UniFi

- Instale o controlador na VLAN 99 com o IP fixo `192.168.99.20` ([topologia](02-topologia.md)).
- Ligue o AP na `ether3` do RB4011 pelo injetor PoE. Ele recebe IP na VLAN 99, que é a VLAN sem tag dessa porta.
- Se o controlador não encontrar o AP sozinho, acesse o AP por SSH (usuário e senha padrão `ubnt`/`ubnt` enquanto não for adotado) e indique o controlador:

```bash
set-inform http://192.168.99.20:8080/inform
```

Depois da adoção, o AP passa a usar as credenciais definidas no controlador.

## 7.2 Redes no UniFi

Em **Settings → Networks**, crie as duas redes como **VLAN Only** (o DHCP continua no MikroTik):

| Nome | VLAN ID | Tipo |
|---|---|---|
| Corporativa | 10 | VLAN Only |
| Visitantes | 20 | VLAN Only |

## 7.3 SSIDs

Em **Settings → WiFi**:

| SSID | Rede (VLAN) | Segurança | Opções |
|---|---|---|---|
| `Empresa` | Corporativa (10) | WPA2/WPA3 Personal, senha forte | – |
| `Visitantes` | Visitantes (20) | WPA2 Personal, senha trocada periodicamente | **Client Device Isolation** ativado |

- O **isolamento de clientes** impede que um aparelho de visitante enxergue outro na mesma rede.
- Se a empresa tiver servidor RADIUS, prefira **WPA2/WPA3 Enterprise** no SSID `Empresa`: cada pessoa entra com o próprio usuário, e a senha não circula.
- Evite mais de 3 SSIDs por AP. Cada SSID extra consome tempo de transmissão e reduz o desempenho.

## 7.4 Rádio

Para 20 dispositivos em um ambiente de escritório:

| Faixa | Largura de canal | Canal | Potência |
|---|---|---|---|
| 5 GHz | 40 MHz (80 MHz se não houver vizinhos no mesmo canal) | Escolha manual, após varredura | Média |
| 2,4 GHz | 20 MHz | 1, 6 ou 11 | Baixa ou média |

- Faça uma varredura (**WiFiman** ou a própria análise do UniFi) antes de fixar os canais.
- Potência alta em 2,4 GHz faz o celular se prender ao AP de longe e piora a experiência. Prefira deixar o 5 GHz fazer o trabalho pesado.

## Checklist do capítulo

- [ ] AP adotado e com IP `192.168.99.10`
- [ ] Conectado ao SSID `Empresa`, o aparelho recebe IP `192.168.10.x`
- [ ] Conectado ao SSID `Visitantes`, o aparelho recebe IP `192.168.20.x` e navega
- [ ] Dois aparelhos no SSID `Visitantes` **não** se pingam
- [ ] Sinal medido nos pontos mais distantes do ambiente (anote para o relatório)

---

[⬅️ Firewall](06-firewall.md) · [Sumário](README.md) · [Failover ➡️](08-failover.md)
