# Manual de Redes: MikroTik + UniFi para pequenas empresas

Roteiro completo e prático para implantar a rede de uma pequena empresa com **MikroTik RB4011**, **switch gerenciável** e **Access Point UniFi Wi-Fi 6**: do rack ao relatório de testes.

![RouterOS 7](https://img.shields.io/badge/RouterOS-7.x-2B2D42?logo=mikrotik&logoColor=white)
![UniFi](https://img.shields.io/badge/UniFi-Wi--Fi%206-0559C9?logo=ubiquiti&logoColor=white)
![Licença MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-green)

## O que esta rede entrega

- **Até 48 computadores cabeados e 20 dispositivos Wi-Fi**
- **Redes separadas por VLAN:** equipe, visitantes e gestão dos equipamentos
- **Firewall** que bloqueia acessos da internet e entre as redes
- **Duas operadoras de internet** com troca automática quando uma cai
- **Monitoramento, backup** e um **roteiro de validação** pronto para virar relatório

```mermaid
flowchart LR
    ISP1["Operadora 1"] --> RB["MikroTik RB4011"]
    ISP2["Operadora 2"] --> RB
    RB --> SW["Switch 48 portas<br/>VLAN 10"]
    RB --> AP["AP UniFi<br/>VLANs 10 e 20"]
```

## Sumário

| # | Capítulo | O que você faz |
|---|---|---|
| 1 | [Introdução](01-introducao.md) | Requisitos e como usar o manual |
| 2 | [Topologia e endereçamento](02-topologia.md) | Portas, VLANs e IPs usados em todos os capítulos |
| 3 | [Instalação e segurança física](03-seguranca-fisica.md) | Rack, energia, cabeamento e portas sem uso |
| 4 | [Configuração básica](04-configuracao-basica.md) | Usuário, serviços, horário, DNS, internet e NAT |
| 5 | [VLANs e DHCP](05-vlan.md) | Bridge com VLAN filtering, DHCP e switch |
| 6 | [Firewall](06-firewall.md) | Proteção do roteador e bloqueio entre redes |
| 7 | [Wi-Fi com UniFi](07-wifi.md) | Adoção do AP, SSIDs por VLAN e rádio |
| 8 | [Failover](08-failover.md) | Troca automática entre as operadoras |
| 9 | [Monitoramento e backup](09-monitoramento.md) | Alertas, logs, SNMP e backup agendado |
| 10 | [Roteiro de validação](10-validacao.md) | Testes para o relatório de entrega |
| 11 | [Referências](11-referencias.md) | Documentação oficial |

## Antes de começar

- Os comandos são para **RouterOS 7.x**. Vários não existem no RouterOS 6.
- Siga os capítulos **na ordem**: cada um usa o que o anterior deixou pronto.
- Configure pela porta de manutenção e com **Safe Mode** ligado (`Ctrl+X` no terminal).
- Os IPs de internet são **exemplos de documentação**. Troque endereços, nomes e senhas pelos da sua rede.

## Como contribuir

Encontrou um erro ou tem uma sugestão? Abra uma [issue](https://github.com/Neilson-hub/manual-redes/issues).

## Autor e licença

Escrito por [Neilson Ferreira](https://github.com/Neilson-hub), técnico e consultor de TI.
Distribuído sob a [licença MIT](LICENSE).
