# 11. Referências

## Documentação oficial MikroTik (RouterOS 7)

| Assunto | Capítulo | Link |
|---|---|---|
| Visão geral do RouterOS | Todos | [RouterOS](https://help.mikrotik.com/docs/spaces/ROS/overview) |
| Proteger o roteador | 4 | [Securing your router](https://help.mikrotik.com/docs/spaces/ROS/pages/328353/Securing+your+router) |
| Configurações da placa e botão de reset | 3 | [RouterBOARD](https://help.mikrotik.com/docs/spaces/ROS/pages/40992878/RouterBOARD) |
| Bridge e VLAN filtering | 5 | [Bridging and Switching](https://help.mikrotik.com/docs/spaces/ROS/pages/328068/Bridging+and+Switching) |
| Tabela de VLANs da bridge | 5 | [Bridge VLAN Table](https://help.mikrotik.com/docs/spaces/ROS/pages/28606465/Bridge+VLAN+Table) |
| Firewall | 6 | [Firewall](https://help.mikrotik.com/docs/spaces/ROS/pages/250708066/Firewall) |
| Rotas, distância e roteamento recursivo | 8 | [IP Routing](https://help.mikrotik.com/docs/spaces/ROS/pages/328084/IP+Routing) |
| Failover entre links | 8 | [Failover (WAN Backup)](https://help.mikrotik.com/docs/spaces/ROS/pages/26476608) |
| Roteamento e FastTrack no switch chip | 5 e 6 | [L3 Hardware Offloading](https://help.mikrotik.com/docs/spaces/ROS/pages/62390319/L3+Hardware+Offloading) |
| Especificações dos equipamentos comparados | 5 | Páginas oficiais: [RB3011UiAS-RM](https://mikrotik.com/product/RB3011UiAS-RM), [RB4011iGS+RM](https://mikrotik.com/product/rb4011igs_rm), [RB5009UG+S+IN](https://mikrotik.com/product/rb5009ug_s_in), [CRS326-24G-2S+RM](https://mikrotik.com/product/CRS326-24G-2SplusRM), [CRS317-1G-16S+RM](https://mikrotik.com/product/crs317_1g_16s_rm) |
| Netwatch | 9 | [Netwatch](https://help.mikrotik.com/docs/spaces/ROS/pages/8323208/Netwatch) |
| NAT e comportamento do masquerade na troca de link | 8 | [NAT](https://help.mikrotik.com/docs/spaces/ROS/pages/3211299/NAT) |
| SNMP e SNMPv3 | 9 | [SNMP](https://help.mikrotik.com/docs/spaces/ROS/pages/8978519/SNMP) |
| Logs e syslog | 9 | [Log](https://help.mikrotik.com/docs/spaces/ROS/pages/328094/Log) |
| Envio de e-mail | 9 | [E-mail](https://help.mikrotik.com/docs/spaces/ROS/pages/24805377/E-mail) |

## Outras fontes

- [Central de ajuda da Ubiquiti (UniFi)](https://help.ui.com/): adoção de APs, redes e SSIDs no UniFi Network. Páginas usadas no [capítulo 7](07-wifi.md), consultadas em 03/12/2026:
  - [Creating Virtual Networks (VLANs)](https://help.ui.com/hc/en-us/articles/9761080275607): rede com *Third-party Gateway*.
  - [Implementing Network and Client Isolation in UniFi](https://help.ui.com/hc/en-us/articles/18965560820247): alcance do *Client Device Isolation*.
  - [UniFi - Device Adoption](https://help.ui.com/hc/en-us/articles/360012622613) e [Remote Adoption (Layer 3)](https://help.ui.com/hc/en-us/articles/204909754): portas e `set-inform`.
  - [Connecting to UniFi with Debug Tools & SSH](https://help.ui.com/hc/en-us/articles/204909374): SSH e credenciais padrão.
  - [Notas da versão 11.1.61 do UniFi Network](https://community.ui.com/releases/UniFi-Network-Application-11-1-61/d5c47b21-996c-4386-bee9-18643d92b2e7).
- [NTP.br](https://ntp.br/): servidores de hora oficiais do Brasil usados no capítulo 4.
- [RFC 5737](https://www.rfc-editor.org/rfc/rfc5737): faixas de IP reservadas para documentação, usadas nos exemplos de links de internet.
- [OpenSpeedTest](https://openspeedtest.com/): servidor de teste de velocidade para a rede interna, usado no capítulo 10.
- [Wireshark](https://www.wireshark.org/): captura e análise de tráfego, usada no capítulo 10.

## Bibliografia

Obras usadas no TCC que deu origem a este manual:

- TANENBAUM, Andrew S.; WETHERALL, David. **Redes de computadores**. 5. ed. São Paulo: Pearson, 2011.
- TORRES, Gabriel. **Redes de computadores**. São Paulo: Saraiva, 2018.

---

[⬅️ Validação](10-validacao.md) · [Sumário](README.md) · [Equipamentos e custos ➡️](12-equipamentos-e-custos.md)
