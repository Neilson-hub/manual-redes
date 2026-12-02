# 1. Introdução

Este manual mostra, passo a passo, como implantar a rede local de uma pequena empresa com um roteador **MikroTik RB4011**, um **switch gerenciável** e um **Access Point UniFi Wi-Fi 6**.

A rede atende até **48 computadores cabeados** e **20 dispositivos Wi-Fi**, com:

- rede da equipe separada da rede de visitantes (VLANs);
- firewall que bloqueia acessos indevidos vindos da internet e entre as redes;
- duas operadoras de internet com troca automática quando uma cai (failover);
- gerência dos equipamentos isolada em uma VLAN própria;
- monitoramento, backup e um roteiro de testes para entregar a rede validada.

## Por que este manual existe

Rede estável e segura costuma ser associada a equipamento caro. Este manual nasceu do meu TCC em Sistemas de Informação (UNEMAT, 2024), que parte da pergunta: **como montar uma rede de alto desempenho com baixo custo?**

A resposta proposta combina três coisas:

1. **Equipamentos de custo acessível** (MikroTik e UniFi) com recursos de nível corporativo: VLAN, firewall stateful, failover e gerência centralizada do Wi-Fi.
2. **Segmentação e segurança bem configuradas**, que valem mais que hardware caro mal configurado.
3. **Medição e manutenção**: o desempenho é comprovado com testes (velocidade, latência, jitter e perda de pacotes) e mantido com manutenção preventiva.

Os custos de referência estão no [capítulo 12](12-equipamentos-e-custos.md).

## Para quem é

Técnicos e profissionais de TI que já sabem acessar um MikroTik pelo Winbox ou pelo terminal e querem um roteiro completo e coerente, do rack ao teste final.

## Requisitos

| Item | Especificação usada no manual |
|---|---|
| Roteador | MikroTik RB4011 (qualquer modelo com RouterOS v7 serve, ajustando as portas) |
| Sistema | **RouterOS 7.x**, canal *stable* (vários comandos não existem no v6) |
| Switch | Gerenciável, com suporte a VLAN 802.1Q, 48 portas e uplink SFP+ |
| Wi-Fi | Access Point UniFi Wi-Fi 6 e um controlador UniFi Network (software, Cloud Key ou console) |
| Internet | Dois links de operadoras diferentes, com o modem em modo bridge ou com IP fixo |
| Energia | Nobreak para o rack |

## Como usar este manual

1. Leia o [capítulo 2](02-topologia.md) antes de tudo: ele define as portas, as VLANs e os IPs que todos os comandos usam.
2. Siga os capítulos **na ordem**. Cada um parte do que o anterior deixou pronto.
3. Configure pela **porta de manutenção** (`ether9`) e use o **Safe Mode** em blocos curtos antes de mexer em acesso, bridge, VLAN ou firewall. Se a conexão cair, o RouterOS desfaz o bloco. Leia [como usar o Safe Mode](04-configuracao-basica.md#antes-de-começar-como-usar-o-safe-mode) antes: usado do jeito errado, ele também desfaz o que você queria manter.
4. Termine com o [roteiro de validação](10-validacao.md) e guarde o resultado como relatório da implantação.

> ⚠️ Os IPs de internet do manual são exemplos de documentação. Troque senhas, nomes e endereços pelos da sua rede antes de aplicar qualquer comando.

---

[Sumário](README.md) · [Topologia ➡️](02-topologia.md)
