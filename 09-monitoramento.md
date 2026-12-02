# 9. Monitoramento, backup e manutenção

Uma rede entregue precisa avisar quando algo dá errado e ter como ser restaurada.

## 9.1 Alerta de queda de link (Netwatch)

O Netwatch testa um endereço e executa um comando quando ele cai ou volta. Aqui ele usa os mesmos endereços de monitoramento do [failover](08-failover.md):

```routeros
/tool netwatch
add host=9.9.9.9 type=icmp interval=30s comment="Link1" \
    down-script=":log warning \"Link1 sem internet\"" \
    up-script=":log info \"Link1 voltou\""
add host=208.67.222.222 type=icmp interval=30s comment="Link2" \
    down-script=":log warning \"Link2 sem internet\"" \
    up-script=":log info \"Link2 voltou\""
```

Para receber o aviso por e-mail, configure `/tool e-mail` com a conta SMTP da empresa e troque o `:log` por `/tool e-mail send to="suporte@empresa.com.br" subject="Link1 caiu"`.

## 9.2 Logs

```routeros
/log print where topics~"warning|error|critical"
```

Para guardar o histórico fora do roteador (ele apaga os logs ao reiniciar), envie para um servidor syslog na VLAN de gestão:

```routeros
/system logging action
add name=syslog target=remote remote=192.168.99.20
/system logging
add topics=warning action=syslog
add topics=error action=syslog
add topics=critical action=syslog
```

## 9.3 Gráficos e SNMP

Para acompanhar o uso dos links ao longo do tempo, use uma ferramenta de monitoramento (Zabbix, PRTG, LibreNMS ou The Dude) na VLAN 99 lendo o roteador por SNMP:

```routeros
/snmp community
set [find default=yes] name=monitor-rede addresses=192.168.99.0/24
/snmp set enabled=yes contact="Suporte de TI" location="Rack principal"
```

A comunidade só responde para a VLAN de gestão, e o firewall do [capítulo 6](06-firewall.md#62-proteção-do-roteador-input-ipv4) só libera o SNMP para o servidor de monitoramento `192.168.99.20`. Se a ferramenta de monitoramento ficar em outro IP, ajuste a regra.

## 9.4 Ferramentas de diagnóstico do próprio RouterOS

| Situação | Ferramenta |
|---|---|
| Quem está consumindo a banda agora | `/tool torch interface=ether1` |
| Tráfego em tempo real de uma porta | `/interface monitor-traffic ether1` |
| Perda de pacotes e latência até um destino | `/tool traceroute 1.1.1.1` e `/ping 1.1.1.1 count=50` |
| Quais aparelhos pegaram IP | `/ip dhcp-server lease print` |
| Uso de CPU por processo | `/tool profile` |

## 9.5 Backup automático

Um export semanal da configuração:

```routeros
/system scheduler
add name=backup-semanal interval=7d start-time=03:00:00 \
    on-event="/export file=backup-semanal"
```

Cada execução substitui o arquivo `backup-semanal.rsc`, que fica no roteador (menu **Files**). Copie periodicamente para fora dele: se o equipamento queimar, o backup vai junto.

> O `/export` do RouterOS 7 omite senhas por padrão. Guarde as senhas no cofre de senhas da empresa, não no arquivo.

## 9.6 Manutenção preventiva

Grande parte das paradas vem de falhas que dão sinal antes: disco cheio de log, nobreak com bateria fraca, cabo oxidado, firmware com falha conhecida. Um cronograma simples evita a maioria delas.

| Frequência | Item | Como verificar |
|---|---|---|
| **Semanal** | Alertas e logs | `/log print where topics~"warning\|error\|critical"` |
| | Os dois links funcionando | `/ip route print where dst-address=0.0.0.0/0` (rota `Link2` disponível em espera) |
| | Backup gerado | Arquivo `backup-semanal.rsc` com data recente em **Files** |
| **Mensal** | Uso de CPU, memória e temperatura do RB4011 | `/system resource print` e `/system health print` |
| | Atualizações do RouterOS e do UniFi | `/system package update check-for-updates` e o painel do UniFi Network |
| | Erros nas portas | `/interface ethernet print stats` (colunas de erro de recepção e de FCS devem ficar em zero) |
| | Cópia do backup para fora do roteador | Arquivo salvo no servidor ou na nuvem da empresa |
| | Medição de desempenho | Repetir os testes 16 a 18 do [roteiro de validação](10-validacao.md) e comparar com a entrega |
| **Semestral** | Nobreak | Teste de autonomia (desligar a energia) e data da bateria |
| | Rack e limpeza | Poeira, ventilação, cabos soltos e identificação |
| | Revisão do firewall e dos usuários | Remover regras e usuários que não são mais usados |
| | Varredura de portas no IP público | Repetir o teste 11 do roteiro de validação |
| | Canais do Wi-Fi | Nova varredura: os vizinhos mudam e o canal escolhido pode ter ficado congestionado |

Registre cada manutenção (data, o que foi feito, quem fez). Esse histórico mostra a evolução da rede e ajuda a justificar trocas de equipamento.

## Checklist do capítulo

- [ ] Netwatch registra no log quando um link cai (teste junto com o failover)
- [ ] SNMP respondendo só para a VLAN 99
- [ ] Agendamento de backup criado e primeiro arquivo gerado
- [ ] Cópia do backup guardada fora do roteador
- [ ] Cronograma de manutenção preventiva combinado com o responsável pela rede

---

[⬅️ Failover](08-failover.md) · [Sumário](README.md) · [Validação ➡️](10-validacao.md)
