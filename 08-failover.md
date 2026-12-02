# 8. Failover entre dois links

O objetivo: se a internet do **Link1** cair, a rede passa a sair pelo **Link2** sozinha e volta para o Link1 quando ele se recuperar.

## Por que não basta a distância da rota

No [capítulo 4](04-configuracao-basica.md), as rotas `Link1` (distância 1) e `Link2` (distância 2) já existem. Mas o RouterOS só desativa a rota do Link1 se o **cabo** da `ether1` cair. Na maioria das quedas, o modem da operadora continua ligado e respondendo, só que sem internet. O roteador não percebe e a rede fica parada.

A solução é testar **um endereço na internet** através de cada link. Este manual usa o **roteamento recursivo** com `check-gateway`, um método documentado pela MikroTik que não precisa de scripts.

## 8.1 Como funciona

1. Cada link ganha um **endereço de monitoramento** que só pode ser alcançado por ele:
   - `9.9.9.9` (Quad9) sempre pelo Link1;
   - `208.67.222.222` (OpenDNS) sempre pelo Link2.
2. A rota padrão de cada link usa esse endereço como gateway e testa com ping (`check-gateway=ping`) a cada 10 segundos.
3. Se o endereço de monitoramento parar de responder, a rota padrão daquele link é desativada e a de distância maior assume.

> Os endereços de monitoramento não podem ser os mesmos do DNS do capítulo 4 (`1.1.1.1` e `8.8.8.8`). Se fossem, o DNS ficaria preso ao link que caiu.

## 8.2 Configuração

Remova as rotas simples do capítulo 4:

```routeros
/ip route remove [find comment~"^Link[12]$"]
```

Crie as rotas de monitoramento e as rotas padrão recursivas:

```routeros
/ip route
# Endereços de monitoramento, cada um preso a um link
add dst-address=9.9.9.9/32 gateway=203.0.113.1 scope=10 comment="Monitor Link1"
add dst-address=208.67.222.222/32 gateway=198.51.100.1 scope=10 comment="Monitor Link2"

# Rotas padrão que dependem do monitoramento
add dst-address=0.0.0.0/0 gateway=9.9.9.9 target-scope=11 check-gateway=ping distance=1 comment=Link1
add dst-address=0.0.0.0/0 gateway=208.67.222.222 target-scope=11 check-gateway=ping distance=2 comment=Link2
```

- `scope=10` e `target-scope=11` permitem que a rota padrão encontre o gateway através da rota de monitoramento.
- Com `check-gateway=ping`, a troca acontece depois de duas falhas seguidas, em cerca de 20 segundos.

## 8.3 Conferir

```routeros
/ip route print where dst-address=0.0.0.0/0
```

Em funcionamento normal, a rota `Link1` aparece **ativa** (flag `A`) e a `Link2` fica em espera.

## 8.4 Testar

1. Com um computador da VLAN 10 fazendo `ping -t 1.1.1.1`, **desligue o cabo de internet do modem 1** (não o da `ether1`, para simular uma queda da operadora).
2. Em cerca de 20 segundos o ping volta a responder, agora pelo Link2.
3. Confira que a rota `Link1` ficou inativa no `/ip route print`.
4. Religue o modem: a rede volta para o Link1 sozinha.

Anote os tempos no [roteiro de validação](10-validacao.md).

> Ao trocar de link, conexões abertas (downloads, chamadas de vídeo) caem e se refazem, porque o IP de saída muda. Isso é normal em failover com NAT.

## Para mais de dois links

Repita o padrão: um endereço de monitoramento exclusivo para cada link e uma rota padrão com distância 3, 4, etc.

## Alerta de queda

O failover troca o link em silêncio. Para saber que uma operadora caiu, configure o alerta do Netwatch no [capítulo 9](09-monitoramento.md).

---

[⬅️ Wi-Fi](07-wifi.md) · [Sumário](README.md) · [Monitoramento ➡️](09-monitoramento.md)
