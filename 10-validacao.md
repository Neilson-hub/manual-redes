# 10. Roteiro de validação

Antes de entregar a rede, execute cada teste abaixo e anote o resultado. A tabela preenchida vira o **relatório de testes da implantação**: copie este arquivo, preencha as colunas **Resultado** e **Observação** e entregue junto com o diagrama e o backup.

**Local:** ____________________  **Data:** ___/___/______  **Técnico:** ____________________

## Conectividade

| # | Teste | Como fazer | Esperado | Resultado | Observação |
|---|---|---|---|---|---|
| 1 | IP na rede cabeada | Computador no switch, `ipconfig` | `192.168.10.x` | ☐ OK ☐ Falha | |
| 2 | IP no Wi-Fi da equipe | Celular no SSID `Empresa` | `192.168.10.x` | ☐ OK ☐ Falha | |
| 3 | IP no Wi-Fi de visitantes | Celular no SSID `Visitantes` | `192.168.20.x` | ☐ OK ☐ Falha | |
| 4 | Navegação | Abrir um site em cada rede | Abre normalmente | ☐ OK ☐ Falha | |
| 5 | DNS | `nslookup google.com` | Responde por `192.168.x.1` | ☐ OK ☐ Falha | |

## Segurança

| # | Teste | Como fazer | Esperado | Resultado | Observação |
|---|---|---|---|---|---|
| 6 | Visitante não alcança a equipe | Do Wi-Fi de visitantes, ping para um PC da VLAN 10 | Sem resposta | ☐ OK ☐ Falha | |
| 7 | Visitantes isolados entre si | Ping entre dois celulares no SSID `Visitantes` | Sem resposta | ☐ OK ☐ Falha | |
| 8 | Gerência protegida | Winbox em `192.168.10.1` a partir da VLAN 10 | Não conecta | ☐ OK ☐ Falha | |
| 9 | Gerência pela VLAN 99 | Winbox em `192.168.99.1` a partir da VLAN 99 | Conecta | ☐ OK ☐ Falha | |
| 10 | Nada aberto para a internet | Varredura de portas no IP público, feita de fora (ex.: rede móvel) | Nenhuma porta aberta | ☐ OK ☐ Falha | |
| 11 | Usuário `admin` desativado | `/user print` | `admin` com flag `X` | ☐ OK ☐ Falha | |

## Failover

| # | Teste | Como fazer | Esperado | Resultado | Observação |
|---|---|---|---|---|---|
| 12 | Queda do Link1 | Desconectar o modem 1 da operadora com `ping -t 1.1.1.1` rodando | Volta a responder em até ~30 s | ☐ OK ☐ Falha | Tempo: ___ s |
| 13 | Retorno do Link1 | Reconectar o modem 1 | Rota `Link1` ativa de novo | ☐ OK ☐ Falha | Tempo: ___ s |
| 14 | Alerta registrado | `/log print where message~"Link1"` | Mensagens de queda e retorno | ☐ OK ☐ Falha | |

## Desempenho

| # | Teste | Como fazer | Esperado | Resultado | Observação |
|---|---|---|---|---|---|
| 15 | Velocidade cabeada | Teste de velocidade em um PC no switch | Próximo do contratado no Link1 | ☐ OK ☐ Falha | ___ / ___ Mbit/s |
| 16 | Velocidade no Wi-Fi | Teste a 3 m do AP, em 5 GHz | Registrar | ☐ OK ☐ Falha | ___ / ___ Mbit/s |
| 17 | Sinal no ponto mais distante | WiFiman ou similar | Melhor que −67 dBm | ☐ OK ☐ Falha | ___ dBm |
| 18 | Latência e perda | `ping -n 100 1.1.1.1` | Perda 0%, latência estável | ☐ OK ☐ Falha | Média: ___ ms |

## Entrega

| # | Item | Feito |
|---|---|---|
| 19 | Export final salvo (`/export file=entrega`) e copiado para fora do roteador | ☐ |
| 20 | Senhas registradas no cofre de senhas do cliente | ☐ |
| 21 | Diagrama e tabela de endereçamento atualizados | ☐ |
| 22 | Cabos e portas identificados | ☐ |

---

[⬅️ Monitoramento](09-monitoramento.md) · [Sumário](README.md) · [Referências ➡️](11-referencias.md)
