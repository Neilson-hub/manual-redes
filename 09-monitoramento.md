# 9. Monitoramento e backup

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

A comunidade só responde para a VLAN de gestão, e o firewall do [capítulo 6](06-firewall.md) já bloqueia o SNMP vindo de outras redes.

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

## Checklist do capítulo

- [ ] Netwatch registra no log quando um link cai (teste junto com o failover)
- [ ] SNMP respondendo só para a VLAN 99
- [ ] Agendamento de backup criado e primeiro arquivo gerado
- [ ] Cópia do backup guardada fora do roteador

---

[⬅️ Failover](08-failover.md) · [Sumário](README.md) · [Validação ➡️](10-validacao.md)
