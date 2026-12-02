# 12. Equipamentos e custos

O ponto central deste manual é entregar **desempenho de rede corporativa com custo de pequena empresa**. Este capítulo lista os materiais da [topologia](02-topologia.md) e traz uma planilha para orçar o projeto e comparar com alternativas mais caras.

> Os preços variam muito com o fornecedor, a região e o câmbio, por isso a planilha vem em branco. Faça pelo menos **três cotações** por item e anote a data: um orçamento sem data perde o valor rapidamente.

## 12.1 Lista de materiais

**Data da cotação:** ___/___/______

### Equipamentos ativos

| Item | Modelo de referência | Qtd. | Preço unitário (R$) | Total (R$) |
|---|---|---|---|---|
| Roteador | MikroTik RB4011iGS+RM (versão para rack) | 1 | | |
| Switch gerenciável | 48 portas gigabit + uplink SFP+, com VLAN 802.1Q | 1 | | |
| Módulo ou cabo SFP+ | Cabo DAC SFP+ 10G (1 m), compatível com os dois lados | 1 | | |
| Access Point | UniFi Wi-Fi 6 (ex.: U6+ ou U6 Pro) | 1 | | |
| Injetor PoE | 802.3af/at, compatível com o AP | 1 | | |
| Controlador UniFi | Software em um PC existente (sem custo) ou Cloud Key | 1 | | |
| Nobreak | Potência para roteador, switch, AP e modems, com autonomia ≥ 15 min | 1 | | |
| **Subtotal ativos** | | | | |

### Infraestrutura e cabeamento

| Item | Especificação | Qtd. | Preço unitário (R$) | Total (R$) |
|---|---|---|---|---|
| Rack | Fechado, 19", com porta e chave (12U ou mais) | 1 | | |
| Patch panel | Cat6, 48 portas | 1 | | |
| Organizador de cabos | 1U | 2 | | |
| Bandeja | 1U, para os modems das operadoras | 1 | | |
| Régua de tomadas | Para rack, 8 tomadas | 1 | | |
| Cabo de rede | Cat6, caixa de 305 m | ___ | | |
| Tomada/keystone | Cat6, para os pontos nas salas | 48 | | |
| Patch cord | Cat6, 1,5 m (rack) e 2,5 m (salas) | 96 | | |
| DPS | Para a entrada elétrica do rack | 1 | | |
| Detector de fumaça e extintor de CO₂ | [Capítulo 3](03-seguranca-fisica.md) | 1 | | |
| **Subtotal infraestrutura** | | | | |

### Serviços

| Item | Qtd. | Preço unitário (R$) | Total (R$) |
|---|---|---|---|
| Lançamento e crimpagem dos pontos | 48 pontos | | |
| Certificação ou teste dos pontos | 48 pontos | | |
| Configuração e validação ([capítulos 4 a 10](README.md#sumário)) | 1 projeto | | |
| **Subtotal serviços** | | | |

### Resumo

| Grupo | Total (R$) |
|---|---|
| Equipamentos ativos | |
| Infraestrutura e cabeamento | |
| Serviços | |
| **Total do projeto** | |
| **Custo por ponto de rede** (total ÷ 48) | |

## 12.2 Comparação com uma solução mais cara

Para mostrar o "baixo custo" com números, cote a mesma rede com equipamentos de linha corporativa tradicional (roteador/firewall, switch e AP de fabricantes premium) e compare **só os equipamentos ativos**, que é onde a diferença aparece.

| Função | Solução deste manual (R$) | Solução corporativa tradicional (R$) | Modelo cotado |
|---|---|---|---|
| Roteador e firewall | | | |
| Switch 48 portas | | | |
| Access Point Wi-Fi 6 | | | |
| Licenças anuais (se houver) | R$ 0 | | |
| **Total** | | | |
| **Economia** | | | |

> Licenças importam: várias soluções corporativas cobram assinatura anual para firewall, gerência do Wi-Fi ou suporte. MikroTik e UniFi não cobram licença para os recursos usados neste manual. Some as licenças de 3 a 5 anos para comparar o custo total.

## 12.3 Onde vale economizar e onde não vale

| Pode economizar | Não economize |
|---|---|
| Controlador UniFi em software, num PC que já existe | Cabo Cat6 de cobre de verdade (evite cabo CCA, de alumínio cobreado) |
| Switch sem PoE, se o AP usar injetor | Nobreak e DPS: uma queima custa mais que eles |
| Rack de parede em vez de rack de piso, se couber | Switch **gerenciável**: sem VLAN, não há segmentação |
| | Teste dos pontos: um cabo ruim derruba o desempenho e é difícil de achar depois |

---

[⬅️ Referências](11-referencias.md) · [Sumário](README.md)
