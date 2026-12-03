# 10. Roteiro de validação

Antes de entregar a rede, execute cada teste abaixo e anote o resultado. A tabela preenchida vira o **relatório de testes da implantação**: copie este arquivo, preencha as colunas **Resultado** e **Observação** e entregue junto com o diagrama e o backup.

**Local:** ____________________  **Data:** ___/___/______  **Técnico:** ____________________

## Ferramentas

| Ferramenta | Para quê |
|---|---|
| **OpenSpeedTest** | Medir velocidade, latência, **jitter** e perda de pacotes **dentro da rede**, sem depender da internet |
| **Wireshark** | Capturar o tráfego e comprovar que as VLANs estão realmente isoladas |
| Teste de velocidade da internet (ex.: o da operadora) | Comparar com a velocidade contratada |
| `ping`, `nslookup`, Winbox | Conectividade, DNS e acesso à gerência |

### Servidor OpenSpeedTest na rede

Medir só pela internet mistura o desempenho da rede com o da operadora. Com um servidor de teste dentro da rede, você mede **só a sua infraestrutura** (cabos, switch e Wi-Fi).

Em um computador cabeado da VLAN 10 com Docker (Linux, ou Windows com Docker Desktop), com IP fixo, por exemplo `192.168.10.50`:

```bash
docker run --restart=unless-stopped --name openspeedtest -d -p 3000:3000 -p 3001:3001 openspeedtest/latest
```

Depois, em qualquer aparelho da VLAN 10, abra `http://192.168.10.50:3000` no navegador.

> Os visitantes (VLAN 20) não alcançam o servidor, porque o firewall bloqueia. Isso é esperado. Teste o Wi-Fi pelo SSID `Empresa`.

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
| 7 | Visitantes isolados entre si | Ping entre dois celulares no SSID `Visitantes`, **no mesmo AP** | Sem resposta | ☐ OK ☐ Falha | |
| 7a | Visitantes em APs diferentes | Ping entre dois celulares no SSID `Visitantes`, cada um em um AP | Opção A do [capítulo 7](07-wifi.md#isolamento-de-visitantes-com-três-aps): responde. Opção B: sem resposta | ☐ OK ☐ Falha | Anote a opção usada |
| 8 | VLANs isoladas no nível 2 | Wireshark em um PC da VLAN 10 por 5 minutos, filtro `arp or dhcp` | Só aparecem endereços `192.168.10.x` | ☐ OK ☐ Falha | |
| 9 | Gerência protegida | Winbox em `192.168.10.1` a partir da VLAN 10 | Não conecta | ☐ OK ☐ Falha | |
| 10 | Gerência só das estações `ADMIN` | Winbox em `192.168.99.1` a partir de `192.168.99.30` e, depois, de outro aparelho da VLAN 99 | Conecta só da `192.168.99.30` | ☐ OK ☐ Falha | |
| 11 | Nada aberto para a internet | Varredura de portas no IP público, feita de fora (ex.: rede móvel) | Nenhuma porta aberta | ☐ OK ☐ Falha | |
| 12 | Usuário `admin` desativado | `/user print` | `admin` com flag `X` | ☐ OK ☐ Falha | |
| 12a | IPv6 protegido | Se a operadora entregar IPv6: varredura de portas no IPv6 do roteador, feita de fora. Sem IPv6: `/ipv6 firewall filter print stats` | Nenhuma porta aberta; regras `IN6` e `FWD6` presentes | ☐ OK ☐ Falha | |
| 12b | Anti-spoofing | Em um PC da VLAN 10, configurar o IP `192.168.20.77` com máscara `255.255.0.0` (/16) e gateway `192.168.10.1` e tentar navegar | Sem internet; contador da regra `anti-spoofing VLAN 10` sobe | ☐ OK ☐ Falha | |
| 12c | SNMP só por SNMPv3 | Do servidor `192.168.99.25`: `snmpwalk -v3` da [seção 9.5](09-monitoramento.md#95-snmpv3) e, depois, `snmpwalk -v2c -c public 192.168.99.1` | v3 responde; v2c com `public` não responde | ☐ OK ☐ Falha | |

## Failover

| # | Teste | Como fazer | Esperado | Resultado | Observação |
|---|---|---|---|---|---|
| 13 | Falha física do Link1 | Com `ping -t 1.1.1.1` rodando, desligar o cabo da `ether1` | Volta a responder pelo Link2 | ☐ OK ☐ Falha | Tempo de failover: ___ s |
| 13a | Falha da operadora no Link1 | Religar a `ether1`, esperar o retorno e então desligar o cabo que liga o modem 1 à operadora | Volta a responder pelo Link2 | ☐ OK ☐ Falha | Tempo de failover: ___ s |
| 13b | Um destino de monitoramento fora do ar | Regra temporária no roteador: `/ip firewall filter add chain=output action=drop dst-address=9.9.9.9 comment=TESTE` | **Nenhuma** troca de link; depois remover a regra `TESTE` | ☐ OK ☐ Falha | |
| 14 | Retorno do Link1 | Desfazer a falha dos testes 13 e 13a | Rota `Link1` ativa de novo | ☐ OK ☐ Falha | Tempo de failback: ___ s |
| 15 | Alerta registrado | `/log print where message~"Link1\|FAILOVER"` | Mensagens de queda e retorno | ☐ OK ☐ Falha | |

## Desempenho da rede interna (OpenSpeedTest)

Faça cada medição **3 vezes** e anote a média.

| # | Ponto de teste | Download | Upload | Latência | Jitter | Perda | Referência |
|---|---|---|---|---|---|---|---|
| 16 | PC cabeado no mesmo switch | ___ Mbit/s | ___ Mbit/s | ___ ms | ___ ms | ___ % | Próximo de 940 Mbit/s em porta gigabit, latência < 1 ms |
| 17 | Wi-Fi 5 GHz a 3 m de um AP | ___ Mbit/s | ___ Mbit/s | ___ ms | ___ ms | ___ % | Registrar como base de comparação |
| 18 | Wi-Fi no ponto mais distante | ___ Mbit/s | ___ Mbit/s | ___ ms | ___ ms | ___ % | Jitter < 30 ms e perda < 1% |
| 19 | Wi-Fi com vários aparelhos usando ao mesmo tempo | ___ Mbit/s | ___ Mbit/s | ___ ms | ___ ms | ___ % | Comparar com o teste 17 |

## Desempenho da internet

| # | Teste | Como fazer | Esperado | Resultado | Observação |
|---|---|---|---|---|---|
| 20 | Velocidade do Link1 | Teste de velocidade da internet em um PC cabeado | Próximo do contratado | ☐ OK ☐ Falha | ___ / ___ Mbit/s |
| 21 | Velocidade do Link2 | Repetir com o Link1 desligado | Próximo do contratado | ☐ OK ☐ Falha | ___ / ___ Mbit/s |
| 22 | Latência e perda até a internet | `ping -n 100 1.1.1.1` | Perda 0%, latência estável | ☐ OK ☐ Falha | Média: ___ ms |
| 23 | Sinal no ponto mais distante | WiFiman ou similar | Melhor que −67 dBm | ☐ OK ☐ Falha | ___ dBm |

## Entrega

| # | Item | Feito |
|---|---|---|
| 24 | Export e backup finais salvos (`/export file=entrega` e `/system backup save name=entrega password="<SENHA_DO_BACKUP>"`) e copiados para fora do roteador | ☐ |
| 25 | Senhas registradas no cofre de senhas do cliente | ☐ |
| 26 | Diagrama e tabela de endereçamento atualizados | ☐ |
| 27 | Cabos e portas identificados | ☐ |
| 28 | Cronograma de manutenção preventiva entregue ([capítulo 9](09-monitoramento.md#99-manutenção-preventiva)) | ☐ |
| 29 | Porta de manutenção desativada, **conectado pela VLAN 99** (`/interface ethernet set ether8 disabled=yes`). Para reativar, entre pela VLAN 99 e use `disabled=no` | ☐ |

---

[⬅️ Monitoramento](09-monitoramento.md) · [Sumário](README.md) · [Referências ➡️](11-referencias.md)
