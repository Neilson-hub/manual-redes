# Fase 0 — Auditoria inicial do manual-redes

| Campo | Valor |
|---|---|
| Projeto | Manual de Redes (origem: TCC *Redes de computadores com alto desempenho e baixo custo: quebrando barreiras*) |
| Repositório | https://github.com/Neilson-hub/manual-redes |
| Data da auditoria | 2026-12-02 |
| Commit auditado | `75b6ff6` (`origin/main`) |
| Branch do relatório | `auditoria/fase-0` (local, sem push) |
| Executado por | Claude Code |
| Situação | **Aguardando avaliação do responsável e das auditorias independentes** |

> **Declaração de conflito de interesse.** A maior parte do conteúdo atual do manual (commits `e62f613`, `59920d3` e `75b6ff6`, de 2026-12-02) foi escrita pelo mesmo agente que executa esta auditoria, a pedido do autor. Por isso esta auditoria **não substitui** a revisão independente prevista no projeto, e os achados abaixo incluem falhas desse próprio conteúdo.

---

## 1. Escopo e método

### 1.1 O que foi analisado

- Leitura integral dos 15 arquivos do `main`: `README.md`, capítulos `01` a `12`, `LICENSE` e `mk-01.png`.
- Histórico Git completo (42 commits) e branches locais e remotas.
- Todos os comandos RouterOS, a coerência entre topologia, endereçamento, interfaces, VLANs e firewall, e a ordem de execução dos procedimentos.
- Links internos (arquivos e âncoras) e externos.
- Diagramas Mermaid, referências, metodologia de testes e capítulo de custos.

### 1.2 Verificações automáticas executadas

| Verificação | Ferramenta | Resultado |
|---|---|---|
| Links internos para arquivos | script `grep` + teste de existência | 0 quebrados |
| Âncoras internas (`#46-...`, `#96-...`, `#sumário`) | API de renderização Markdown do GitHub | 0 quebradas |
| Blocos de código fechados | contagem de cercas ```` ``` ```` por arquivo | todos pares |
| Diagramas Mermaid | renderização no GitHub (verificada em 2026-12-02) | 2 de 2 renderizam |
| Links externos (20) | `curl` com código HTTP | 17 OK (200), 2 endereços de exemplo da rede local (não aplicável), 1 bloqueado para robôs (`help.ui.com`, 403) |
| Coerência de endereçamento | extração de todos os IPs `192.168.x.x` | todos dentro das redes do capítulo 2; 2 endereços fixos fora da tabela (ver AUD-028) |
| Arquivos publicados × revisados | API de conteúdo do GitHub | idênticos |

### 1.3 Fontes oficiais consultadas (em 2026-12-02)

| Fonte | Trecho usado como evidência |
|---|---|
| MikroTik — *Configuration Management* (Safe Mode) | "All configuration changes [...] are automatically undone if the safe mode session terminates abnormally"; "Exiting session by [Ctrl]+[D] also undoes all safe mode changes, while /quit does not"; "history keeps up to 100 most recent actions, then the session is automatically put out of the safe mode" |
| MikroTik — *IP Routing* | `check-gateway-ping-interval: 10s`, `check-gateway-ping-timeout: 1s`, `check-gateway-ping-count: 2` |
| MikroTik — *Failover (WAN Backup)* | recomenda monitorar **mais de um host por link** para "improve detection reliability" |
| MikroTik — *Bridging and Switching* | `ingress-filtering` padrão `yes`; `frame-types` padrão `admit-all` |
| MikroTik — *L3 Hardware Offloading* | "Not all switch chips support FastTrack HW Offloading" |
| MikroTik — *SNMP* | "In the production environment, SNMP v3 should be used"; comunidade padrão `public` "should be considered insecure" |
| MikroTik — página do produto RB4011iGS+RM | 10 portas gigabit + 1 SFP+; switch chip RTL8367SB; PoE-out **passivo** na `ether10`; ARM 32 bits, 4 núcleos, 1 GB RAM; RouterOS licença nível 5 |

### 1.4 Limitações desta auditoria

- **Nenhum comando foi executado em equipamento.** A auditoria é documental e sintática.
- Não houve acesso a normas ABNT pagas nem aos livros da bibliografia.
- `help.ui.com` bloqueia acesso automatizado; os itens de UniFi dependem de conferência manual.
- Não foram usados dados do ambiente real do autor (regra 20).

---

## 2. Resumo dos achados

| Severidade | Quantidade | Abertos | Corrigidos no `main` |
|---|---|---|---|
| Crítico | 0 | 0 | 0 |
| Alto | 5 | 3 | 2 |
| Médio | 11 | 11 | 0 |
| Baixo | 11 | 11 | 0 |
| Sugestão | 4 | 4 | 0 |
| **Total** | **31** | **29** | **2** |

Nenhum achado foi classificado como **Crítico** porque nenhum deles, sozinho, expõe a rede à internet quando o manual é seguido na ordem. Os achados **Altos** podem levar a perda de configuração, exposição em cenários comuns (IPv6) ou a confiar em comandos nunca testados.

### Índice

| ID | Severidade | Situação | Título |
|---|---|---|---|
| AUD-001 | Alto | Corrigido no `main` | Regra de forward da VLAN 99 liberava a internet, contrariando a matriz |
| AUD-002 | Alto | Corrigido no `main` | Roteador exposto à internet durante a configuração inicial |
| AUD-003 | Alto | Aberto | Comandos sem validação em equipamento e sem versão exata |
| AUD-004 | Alto | Aberto | IPv6 sem tratamento |
| AUD-005 | Alto | Aberto | Procedimento de Safe Mode pode desfazer a configuração |
| AUD-006 | Médio | Aberto | Porta do AP entrega a VLAN de gestão sem tag |
| AUD-007 | Médio | Aberto | Regra de input da gestão libera todos os serviços |
| AUD-008 | Médio | Aberto | Ausência de anti-spoofing |
| AUD-009 | Médio | Aberto | Failover com um único destino de monitoramento e sem cenários DHCP/PPPoE |
| AUD-010 | Médio | Aberto | Comportamento das conexões no failback descrito de forma imprecisa |
| AUD-011 | Médio | Aberto | SNMPv2c como recomendação principal |
| AUD-012 | Médio | Aberto | Bridge sem endurecimento explícito e sem explicação de offload no RB4011 |
| AUD-013 | Médio | Aberto | Ausência de procedimento de restauração e rollback |
| AUD-014 | Médio | Aberto | Lacunas no roteiro de validação |
| AUD-015 | Médio | Aberto | Afirmação de desempenho equivalente sem evidência |
| AUD-016 | Médio | Aberto | Capítulo UniFi sem versão e com dados não verificados |
| AUD-017 | Baixo | Aberto | `hw-offload=yes` no FastTrack sugere recurso não suportado |
| AUD-018 | Baixo | Aberto | Comando RouterOS no capítulo 3, antes de haver acesso configurado |
| AUD-019 | Baixo | Aberto | Senha de exemplo literal |
| AUD-020 | Baixo | Aberto | Atualização descrita como sempre reiniciando |
| AUD-021 | Baixo | Aberto | "Disco cheio de log" não se aplica ao padrão do RouterOS |
| AUD-022 | Baixo | Aberto | Porta de manutenção permanece ativa após a implantação |
| AUD-023 | Baixo | Aberto | Teste de queda do Link1 ambíguo |
| AUD-024 | Baixo | Aberto | Referências bibliográficas não verificadas |
| AUD-025 | Baixo | Aberto | Imagem `mk-01.png` sem uso no repositório |
| AUD-026 | Baixo | Aberto | Links da Ubiquiti sem verificação automática |
| AUD-027 | Baixo | Aberto | Endereços fixos usados fora da tabela de topologia |
| AUD-028 | Sugestão | Aberto | Arquivos de projeto ausentes (CHANGELOG, CONTRIBUTING, SECURITY, CITATION) |
| AUD-029 | Sugestão | Aberto | Blocos `routeros` sem realce de sintaxe no GitHub |
| AUD-030 | Sugestão | Aberto | Licença MIT aplicada a documentação |
| AUD-031 | Sugestão | Aberto | Badges no README |

---

## 3. Achados detalhados

### AUD-001 — Regra de forward da VLAN 99 liberava a internet, contrariando a matriz

| Campo | Conteúdo |
|---|---|
| Severidade | Alto |
| Situação | **Corrigido no `main`** (commit `75b6ff6`) |
| Arquivo | `06-firewall.md`, seção 6.2, linha 40 |
| Evidência (antes) | `add chain=forward action=accept in-interface=vlan99-gestao comment="FWD: gestao alcanca todas as redes"` — sem `out-interface`, aceitava também o destino `WAN`, enquanto a matriz (linha 50) marcava Gestão → Internet como ❌ |
| Evidência (depois) | `... in-interface=vlan99-gestao out-interface-list=LAN ...` |
| Impacto | Divergência entre documentação e regra; tráfego da VLAN de gestão saía para a internet sem controle |
| Fonte técnica | MikroTik — *Firewall* (avaliação sequencial das regras) |
| Validação | Sintática: concluída. Funcional: **pendente** — da VLAN 99, `ping 1.1.1.1` deve falhar e `ping 192.168.10.1` deve responder, em bancada |

### AUD-002 — Roteador exposto à internet durante a configuração inicial

| Campo | Conteúdo |
|---|---|
| Severidade | Alto |
| Situação | **Corrigido no `main`** (commit `75b6ff6`) |
| Arquivo | `04-configuracao-basica.md`, seções 4.5 a 4.8 |
| Evidência (antes) | DNS com `allow-remote-requests=yes` e links de internet configurados no capítulo 4, firewall só no capítulo 6; atualização online instruída antes de existir internet |
| Evidência (depois) | Aviso para manter cabos desligados (linha 7), regras `PROV:` na seção 4.6 antes dos links (4.7), atualização movida para 4.8 e remoção das regras provisórias em `06-firewall.md` 6.3 |
| Impacto | Roteador acessível e resolvedor DNS aberto pela internet entre os capítulos 4 e 6 |
| Fonte técnica | MikroTik — *Securing your router* |
| Validação | Sintática: concluída. Funcional: **pendente** — com as regras `PROV:` ativas, varredura de portas pelo lado WAN deve mostrar nenhuma porta aberta |

### AUD-003 — Comandos sem validação em equipamento e sem versão exata

| Campo | Conteúdo |
|---|---|
| Severidade | Alto |
| Arquivo | Todos os capítulos com comandos (`03` a `10`); `README.md` linha 47; `01-introducao.md` linha 34 |
| Evidência | Versão declarada apenas como "RouterOS 7.x"; nenhum capítulo indica se o procedimento foi testado; os comandos dos capítulos 3 a 10 foram reescritos em 2026-12-02 sem execução em hardware |
| Descrição | O leitor não consegue distinguir o que é recomendação, o que foi revisado contra a documentação e o que foi validado em equipamento (regra 10 do projeto) |
| Impacto | Erros de sintaxe ou de comportamento só aparecem na implantação real; perda de credibilidade do manual como referência |
| Solução proposta | (1) Adicionar a cada capítulo um quadro "Status de validação" com: versão do RouterOS/UniFi, nível (recomendado, revisado documentalmente, simulado, validado em equipamento), data e equipamento. (2) Executar todos os procedimentos em bancada no RB4011 antes da migração (Fase 2). |
| Fonte técnica | Regras 9 e 10 do projeto |
| Validação | Cada capítulo com o quadro preenchido; registros de bancada (export e logs sanitizados) anexados em `laboratorio/evidencias/` |

### AUD-004 — IPv6 sem tratamento

| Campo | Conteúdo |
|---|---|
| Severidade | Alto |
| Arquivo | Todo o manual (nenhuma ocorrência de "IPv6"); `06-firewall.md` trata só `/ip firewall` |
| Evidência | Nenhuma regra em `/ipv6 firewall filter`, nenhuma instrução para desativar ou configurar IPv6 |
| Descrição | O RouterOS 7 traz o IPv6 integrado ao sistema. As regras IPv4 não protegem o tráfego IPv6. Se a operadora entregar IPv6 ou se IPv6 for configurado depois, o roteador e a rede ficam sem filtragem nesse protocolo. Mesmo sem IPv6 global, os serviços do roteador escutam em endereço *link-local* nas interfaces WAN. |
| Impacto | Exposição de serviços administrativos e da rede interna via IPv6, contrariando a matriz de comunicação |
| Solução proposta | Fase 1.1: incluir firewall IPv6 mínimo (input e forward equivalentes ao IPv4, ICMPv6 essencial liberado) **ou** instrução explícita para desativar o IPv6 até o capítulo de IPv6 (Fase 3). Registrar a decisão. |
| Fonte técnica | MikroTik — *IPv6* e *Firewall*; RFC 4890 (filtragem de ICMPv6) |
| Validação | `/ipv6 firewall filter print`; varredura IPv6 a partir do lado WAN em bancada |

### AUD-005 — Procedimento de Safe Mode pode desfazer a configuração

| Campo | Conteúdo |
|---|---|
| Severidade | Alto |
| Arquivo | `04-configuracao-basica.md` linhas 5, 11–19 e 30–34; `05-vlan.md` linha 7; `06-firewall.md` linha 10; `01-introducao.md` linha 44 |
| Evidência | O capítulo 4 manda ativar o Safe Mode no início e, ainda dentro dele, (a) trocar o acesso via MAC pelo acesso via IP (4.1) e (b) "sair e entrar com o usuário `suporte`" (4.2) |
| Descrição | Pela documentação, encerrar a sessão de forma anormal ou com `Ctrl+D` desfaz **todas** as mudanças feitas em Safe Mode. Trocar de sessão nesses pontos apaga o IP de manutenção e o usuário recém-criado. Além disso, o histórico do Safe Mode guarda no máximo 100 ações; ao passar disso, o roteador sai do Safe Mode **sem avisar no procedimento**, e a proteção some no meio dos capítulos 5 e 6. |
| Impacto | Perda silenciosa de configuração; falsa sensação de proteção nas etapas mais arriscadas (bridge, VLAN e firewall) |
| Solução proposta | Reescrever o uso de Safe Mode em blocos curtos: ativar antes de cada bloco arriscado, **confirmar com `Ctrl+X` antes de qualquer troca de sessão**, e conferir o estado antes de seguir. Explicar o limite de 100 ações. |
| Fonte técnica | MikroTik — *Configuration Management*, seção *Safe Mode* |
| Validação | Em bancada: seguir o capítulo 4 do início ao fim e conferir que o IP `192.168.88.1` e o usuário `suporte` permanecem após cada troca de sessão |

### AUD-006 — Porta do AP entrega a VLAN de gestão sem tag

| Campo | Conteúdo |
|---|---|
| Severidade | Médio |
| Arquivo | `05-vlan.md` linhas 19 e 28; `02-topologia.md` linha 26 |
| Evidência | `ether3` com `pvid=99` e VLAN 99 `untagged=ether3`; DHCP ativo na VLAN 99 (`05-vlan.md` linha 64); input aceita tudo vindo de `MGMT` (`06-firewall.md` linha 19) |
| Descrição | O cabo do AP costuma passar por áreas comuns (forro, corredor). Quem desconectar o AP e ligar um notebook nesse cabo recebe IP da VLAN de gestão e acesso total aos serviços do roteador. |
| Impacto | Escalada de acesso a partir de acesso físico ao cabo do AP |
| Solução proposta | Avaliar e documentar as alternativas: VLAN de gestão **com tag** no AP (recurso de *management VLAN* do UniFi, a confirmar na versão), DHCP da VLAN 99 apenas com reservas, restrição de input da gestão por *address-list* (AUD-007) e proteção física do cabo. |
| Fonte técnica | MikroTik — *Bridge VLAN Table*; Ubiquiti — documentação de VLAN de gerenciamento (a confirmar) |
| Validação | Em bancada: notebook no lugar do AP não deve obter acesso ao Winbox |

### AUD-007 — Regra de input da gestão libera todos os serviços

| Campo | Conteúdo |
|---|---|
| Severidade | Médio |
| Arquivo | `06-firewall.md` linha 19 |
| Evidência | `add chain=input action=accept in-interface-list=MGMT` sem restrição de porta ou origem |
| Descrição | Qualquer aparelho na VLAN 99 (switch, AP, controlador ou um equipamento comprometido) alcança todos os serviços do roteador. Contraria o princípio do menor privilégio pedido na Fase 1.1. |
| Impacto | Superfície de ataque maior que a necessária |
| Solução proposta | Liberar só os serviços usados (Winbox 8291/TCP, SSH 22/TCP, DNS, NTP, SNMP 161/UDP) e só para uma *address-list* de estações administrativas. |
| Fonte técnica | MikroTik — *Firewall*, *Securing your router* |
| Validação | `print stats` mostrando acertos apenas nas regras específicas; tentativa de acesso de host fora da lista deve falhar |

### AUD-008 — Ausência de anti-spoofing

| Campo | Conteúdo |
|---|---|
| Severidade | Médio |
| Arquivo | `06-firewall.md` (todo); `04-configuracao-basica.md` (sem `/ip settings`) |
| Evidência | Nenhuma verificação de endereço de origem por interface; `rp-filter` não configurado |
| Descrição | Um aparelho em uma VLAN pode enviar pacotes com IP de origem de outra rede. A Fase 1.1 pede anti-spoofing explicitamente. |
| Impacto | Contorno de regras baseadas em endereço; dificuldade de rastreio |
| Solução proposta | Avaliar `/ip settings set rp-filter=strict` (com atenção ao failover com dois links) ou regras em `raw`/`forward` que aceitem cada rede só na sua interface. Documentar a escolha e seus efeitos. |
| Fonte técnica | MikroTik — *IP Settings* (rp-filter); RFC 3704 |
| Validação | Em bancada: pacote com origem forjada (ex.: `hping3` ou `scapy`) deve ser descartado |

### AUD-009 — Failover com um único destino de monitoramento e sem cenários DHCP/PPPoE

| Campo | Conteúdo |
|---|---|
| Severidade | Médio |
| Arquivo | `08-failover.md` linhas 13–15 e 34–39; `04-configuracao-basica.md` linha 126 |
| Evidência | Um host por link (`9.9.9.9` e `208.67.222.222`); a dica de WAN por DHCP no capítulo 4 não é compatível com rotas recursivas de gateway fixo, e o capítulo 8 não trata esse caso |
| Descrição | Se o destino monitorado ficar fora do ar, o link é dado como caído mesmo funcionando. A própria MikroTik recomenda dois hosts por link. Links por DHCP ou PPPoE, comuns no Brasil, ficam sem procedimento. |
| Impacto | Trocas de link falsas; manual inaplicável a parte dos cenários reais |
| Solução proposta | Fase 1.3: dois destinos por link no método básico; método avançado (VRF, três falhas e três sucessos, anti-oscilação), partindo do script por VRF do histórico (`4a396d7:08-failover.md`); cenários estático, DHCP e PPPoE. |
| Fonte técnica | MikroTik — *Failover (WAN Backup)*, *IP Routing* |
| Validação | Testes separados: falha física, falha do provedor, destino de monitoramento indisponível e recuperação, com tempos medidos |

### AUD-010 — Comportamento das conexões no failback descrito de forma imprecisa

| Campo | Conteúdo |
|---|---|
| Severidade | Médio |
| Arquivo | `08-failover.md` linha 62 |
| Evidência | "conexões abertas [...] caem e se refazem, porque o IP de saída muda" |
| Descrição | Com `masquerade`, as conexões abertas pelo Link2 continuam no *connection tracking* depois que o Link1 volta. Os pacotes passam a sair pelo Link1 com o endereço do Link2 e tendem a ficar parados até o tempo limite, em vez de "se refazer" logo. O efeito depende da aplicação. |
| Impacto | Expectativa incorreta durante o teste; chamadas e sessões longas travadas após o failback |
| Solução proposta | Descrever o comportamento real e avaliar mitigação documentada (limpeza seletiva de conexões no retorno do link, ou marcação de conexões por link). |
| Fonte técnica | MikroTik — *NAT* (masquerade) e *Connection tracking* |
| Validação | Em bancada: sessão longa (ex.: `iperf3 -t 600`) durante failover e failback, registrando o tempo até a retomada |

### AUD-011 — SNMPv2c como recomendação principal

| Campo | Conteúdo |
|---|---|
| Severidade | Médio |
| Arquivo | `09-monitoramento.md` linhas 40–46 |
| Evidência | Configuração por comunidade (`/snmp community set [find default=yes] name=monitor-rede ...`) |
| Descrição | A documentação da MikroTik indica SNMPv3 para produção. A comunidade v2c trafega em texto claro. |
| Impacto | Exposição da comunidade na rede de gestão |
| Solução proposta | Fase 1.4: SNMPv3 com autenticação SHA e privacidade AES como padrão; v2c como alternativa de compatibilidade, com limitações explicadas. |
| Fonte técnica | MikroTik — *SNMP* |
| Validação | `snmpwalk -v3` com credenciais funcionando; `snmpwalk -v2c` com a comunidade antiga falhando |

### AUD-012 — Bridge sem endurecimento explícito e sem explicação de offload no RB4011

| Campo | Conteúdo |
|---|---|
| Severidade | Médio |
| Arquivo | `05-vlan.md` linhas 12–19 |
| Evidência | A interface `bridge-lan` não define `frame-types` (padrão `admit-all`) nem declara `ingress-filtering` (padrão `yes`, porém implícito); não há explicação de quais portas passam pelo switch chip RTL8367SB e quais vão direto à CPU (`sfp-sfpplus1`) |
| Descrição | A configuração funciona, mas depende de valores padrão e não explica o desempenho esperado. A Fase 1.5 pede essa explicação e veda generalizar offload entre modelos. |
| Impacto | Mudanças de padrão entre versões podem alterar o comportamento; leitor sem base para dimensionar |
| Solução proposta | Declarar `frame-types` e `ingress-filtering` explicitamente na bridge e nas portas; seção sobre o caminho dos pacotes no RB4011 com base na página oficial do produto e em *Bridging and Switching*. |
| Fonte técnica | MikroTik — *Bridging and Switching*; página do RB4011iGS+RM |
| Validação | `/interface bridge port print detail` e `/interface ethernet switch print` em bancada |

### AUD-013 — Ausência de procedimento de restauração e rollback

| Campo | Conteúdo |
|---|---|
| Severidade | Médio |
| Arquivo | `04-configuracao-basica.md` 4.9; `09-monitoramento.md` 9.5 |
| Evidência | Só há `/export` (sem dados sensíveis); não há backup binário, procedimento de restauração, nem rollback por capítulo |
| Descrição | A Fase 1.2 pede rollback e recuperação de acesso. Um `/export` sem senhas não restaura sozinho um roteador. |
| Impacto | Recuperação lenta em caso de falha ou erro de configuração |
| Solução proposta | Documentar backup binário criptografado + export, cópia fora do equipamento, restauração passo a passo, rollback de cada capítulo e recuperação de acesso (Netinstall como último recurso). |
| Fonte técnica | MikroTik — *Configuration Management*, *Backup*, *Netinstall* |
| Validação | Teste de restauração em bancada, registrado no roteiro de validação |

### AUD-014 — Lacunas no roteiro de validação

| Campo | Conteúdo |
|---|---|
| Severidade | Médio |
| Arquivo | `10-validacao.md` |
| Evidência | Não há teste de vazão roteada entre VLANs, IPv6, reinicialização, restauração de backup, FastTrack ligado/desligado, nem percentil 95, retransmissões e uso de CPU; repetição fixa em "3 vezes" (linha 62) sem duração nem critério estatístico |
| Descrição | O roteiro atual comprova funcionamento, mas não sustenta conclusões de desempenho para o TCC. |
| Impacto | Resultados insuficientes para a validação científica (Fase 2) |
| Solução proposta | Fase 2: metodologia com iPerf3 (TCP e UDP), duração e repetições definidas, coleta de CPU e temperatura, cenários de switching, routing, firewall e Wi-Fi separados, e critérios de aceitação. |
| Fonte técnica | RFC 2544 (metodologia de benchmark, usada pela MikroTik nos testes do RB4011); documentação do iPerf3 |
| Validação | Revisão da metodologia pelos auditores antes da coleta |

### AUD-015 — Afirmação de desempenho equivalente sem evidência

| Campo | Conteúdo |
|---|---|
| Severidade | Médio |
| Arquivo | `README.md` linha 17; `01-introducao.md` linha 20 |
| Evidência | "Equipamentos de custo acessível com desempenho equivalente ao de soluções bem mais caras" |
| Descrição | Ainda não há medição nem comparação de custos preenchida (`12-equipamentos-e-custos.md` está em branco). O prompt proíbe declarar equivalência sem evidência. |
| Impacto | Afirmação não sustentada no cartão de visita do projeto |
| Solução proposta | Reescrever como hipótese do TCC ("o manual busca demonstrar...") até a Fase 2 produzir evidências. |
| Fonte técnica | Regra 7 e seção 2.5 do projeto |
| Validação | Texto revisado; afirmação final somente com dados da Fase 2 |

### AUD-016 — Capítulo UniFi sem versão e com dados não verificados

| Campo | Conteúdo |
|---|---|
| Severidade | Médio |
| Arquivo | `07-wifi.md` linhas 9–13, 19 e 28 |
| Evidência | Credenciais padrão `ubnt`/`ubnt`, menus "Settings → Networks" e "Settings → WiFi" e o nome "Client Device Isolation" citados sem versão do UniFi Network nem do firmware do AP |
| Descrição | A interface do UniFi Network muda com frequência e as credenciais padrão variam entre famílias e versões de firmware. Não foi possível conferir em `help.ui.com` de forma automatizada. |
| Impacto | Leitor não encontra os menus ou não consegue acessar o AP |
| Solução proposta | Conferir na documentação da Ubiquiti e no controlador usado pelo autor; registrar a versão; trocar nomes de menu por descrição + versão. |
| Fonte técnica | Ubiquiti — help.ui.com (conferência manual) |
| Validação | Adoção de um AP em bancada seguindo o capítulo |

### AUD-017 — `hw-offload=yes` no FastTrack sugere recurso não suportado

| Campo | Conteúdo |
|---|---|
| Severidade | Baixo |
| Arquivo | `06-firewall.md` linha 35 |
| Evidência | `action=fasttrack-connection ... hw-offload=yes` |
| Descrição | O offload de FastTrack em hardware depende de switch chips com L3 HW Offloading. O RB4011 (RTL8367SB) não consta como compatível na documentação consultada; o parâmetro não causa erro, mas sugere um ganho que não ocorre. **A confirmar** na lista de compatibilidade. |
| Impacto | Expectativa de desempenho incorreta |
| Solução proposta | Remover o parâmetro ou explicar que só tem efeito em modelos compatíveis. |
| Fonte técnica | MikroTik — *L3 Hardware Offloading* |
| Validação | Em bancada, conexões não aparecem como `H` (hardware) em `/ip firewall connection print` |

### AUD-018 — Comando RouterOS no capítulo 3, antes de haver acesso configurado

| Campo | Conteúdo |
|---|---|
| Severidade | Baixo |
| Arquivo | `03-seguranca-fisica.md` linhas 46–51 |
| Evidência | O capítulo diz cobrir o que vem "antes de ligar o roteador", mas manda desativar portas por comando |
| Solução proposta | Mover o comando para o capítulo 4 ou indicar que é executado depois da seção 4.1 |
| Validação | Leitura sequencial sem dependência adiante |

### AUD-019 — Senha de exemplo literal

| Campo | Conteúdo |
|---|---|
| Severidade | Baixo |
| Arquivo | `04-configuracao-basica.md` linha 27 |
| Evidência | `password="TroqueEstaSenha!"` |
| Solução proposta | Usar marcador evidente (`<SENHA_FORTE>`) e orientação sobre geração e guarda da senha |
| Validação | Busca por senhas literais no repositório (verificação automática da seção 7) |

### AUD-020 — Atualização descrita como sempre reiniciando

| Campo | Conteúdo |
|---|---|
| Severidade | Baixo |
| Arquivo | `04-configuracao-basica.md` linha 154 |
| Evidência | "O roteador reinicia sozinho." |
| Solução proposta | Explicar que só reinicia quando há versão nova; se já estiver atualizado, seguir para o RouterBOOT |
| Validação | Bancada |

### AUD-021 — "Disco cheio de log" não se aplica ao padrão do RouterOS

| Campo | Conteúdo |
|---|---|
| Severidade | Baixo |
| Arquivo | `09-monitoramento.md` linha 76 |
| Evidência | Lista "disco cheio de log" como causa de parada; o próprio capítulo (linha 27) diz que os logs ficam em memória e se apagam ao reiniciar |
| Solução proposta | Trocar o exemplo por um aplicável (ex.: armazenamento cheio por arquivos de backup antigos) |
| Validação | Leitura |

### AUD-022 — Porta de manutenção permanece ativa após a implantação

| Campo | Conteúdo |
|---|---|
| Severidade | Baixo |
| Arquivo | `02-topologia.md` linha 28; `04-configuracao-basica.md` 4.1 |
| Evidência | `ether9` com IP e membro de `MGMT` sem orientação de desativação |
| Solução proposta | Orientar desativar a `ether9` ao fim da implantação (reativando quando necessário) ou depender explicitamente do rack trancado |
| Validação | Checklist de entrega |

### AUD-023 — Teste de queda do Link1 ambíguo

| Campo | Conteúdo |
|---|---|
| Severidade | Baixo |
| Arquivo | `10-validacao.md` linha 56; `08-failover.md` linha 55 |
| Evidência | "Desconectar o modem 1 da operadora" não diz qual cabo, e em fibra óptica desconectar a fibra não é recomendável |
| Solução proposta | Separar os testes exigidos pela Fase 1.3: falha física (`ether1`), falha do provedor (desconectar o cabo WAN do modem ou bloquear o destino), destino de monitoramento indisponível e recuperação |
| Validação | Roteiro com quatro testes distintos |

### AUD-024 — Referências bibliográficas não verificadas

| Campo | Conteúdo |
|---|---|
| Severidade | Baixo |
| Arquivo | `11-referencias.md` linhas 29–30 |
| Evidência | TORRES, *Redes de computadores*, Saraiva, 2018 — copiado do TCC sem conferência; TANENBAUM e WETHERALL, 5. ed., Pearson, 2011 — editora possivelmente "Pearson Prentice Hall" |
| Solução proposta | Conferir na ficha catalográfica dos livros usados pelo autor e formatar conforme a NBR 6023 vigente |
| Fonte técnica | Livros (responsável) |
| Validação | Ficha catalográfica conferida |

### AUD-025 — Imagem `mk-01.png` sem uso no repositório

| Campo | Conteúdo |
|---|---|
| Severidade | Baixo |
| Arquivo | `mk-01.png` (1,6 MB) |
| Evidência | Nenhum arquivo referencia a imagem desde `e62f613`; foi adicionada no commit `dc79daf` ("Create ChatGPT Image...") |
| Solução proposta | Remover, com aprovação do autor (continua no histórico Git) |
| Validação | `grep mk-01` sem resultados após remoção |

### AUD-026 — Links da Ubiquiti sem verificação automática

| Campo | Conteúdo |
|---|---|
| Severidade | Baixo |
| Arquivo | `11-referencias.md` |
| Evidência | `https://help.ui.com/` responde 403 a acesso automatizado |
| Solução proposta | Conferência manual periódica; registrar exceção no verificador de links da Fase 4 |
| Validação | Abertura manual no navegador |

### AUD-027 — Endereços fixos usados fora da tabela de topologia

| Campo | Conteúdo |
|---|---|
| Severidade | Baixo |
| Arquivo | `10-validacao.md` (`192.168.10.50`, servidor OpenSpeedTest); `06-firewall.md` linha 86 (`192.168.99.50`, impressora de exemplo) |
| Evidência | Os dois endereços não aparecem em `02-topologia.md` |
| Solução proposta | Incluir uma tabela de reservas por VLAN no capítulo 2 ou marcar os endereços como exemplo |
| Validação | Verificação automática de endereçamento (seção 7) |

### AUD-028 — Arquivos de projeto ausentes

| Campo | Conteúdo |
|---|---|
| Severidade | Sugestão |
| Evidência | Não existem `CHANGELOG.md`, `CONTRIBUTING.md`, `SECURITY.md`, `CITATION.cff`, tags de versão nem releases |
| Solução proposta | Fase 4 |

### AUD-029 — Blocos `routeros` sem realce de sintaxe no GitHub

| Campo | Conteúdo |
|---|---|
| Severidade | Sugestão |
| Evidência | A renderização do GitHub não aplica realce aos blocos marcados como `routeros` (verificado pela API de Markdown) |
| Solução proposta | Manter a marcação (documenta a linguagem) e verificar o suporte no gerador do portal na Fase 4 |

### AUD-030 — Licença MIT aplicada a documentação

| Campo | Conteúdo |
|---|---|
| Severidade | Sugestão |
| Evidência | `LICENSE` MIT cobre todo o repositório, que é majoritariamente texto |
| Solução proposta | Avaliar licença dupla (MIT para scripts, Creative Commons BY 4.0 para o texto). **Só com autorização expressa do autor** (regra do item 4.9). |

### AUD-031 — Badges no README

| Campo | Conteúdo |
|---|---|
| Severidade | Sugestão |
| Arquivo | `README.md` linhas 7–9 |
| Evidência | Três badges de imagem externa |
| Solução proposta | Reavaliar na Fase 4, que pede evitar excesso de badges |

---

## 4. Plano de implementação

### 4.1 Ordem e escopo das fases

| Fase | Versão | Achados tratados | Entregas principais | Esforço estimado | Depende do responsável |
|---|---|---|---|---|---|
| 1 — Correções técnicas | v0.7.0 | 001, 002 (revalidar), 004–013, 016–023, 025, 027 | Firewall IPv4/IPv6 com matriz, configuração inicial com Safe Mode correto, failover básico e avançado, SNMPv3, VLAN e offload no RB4011, rollback | Grande (4 a 6 entregas parciais) | Aprovação de cada parte; versão do UniFi usada; decisão sobre IPv6 (ativar com firewall ou desativar) |
| 2 — Validação científica | v0.8.0 | 003, 014, 015, 024 | Metodologia, scripts de coleta, execução em bancada, resultados e discussão, comparativo de custos | Grande | Janela de bancada com o RB4011 antes da migração; cotações; livros |
| 3 — Ampliação | v0.9.x | — | Um capítulo por entrega, na ordem definida no prompt | Médio por capítulo | Aprovação por capítulo |
| 4 — Publicação | v1.0.0 | 026, 028–031 | Reorganização com mapa de endereços antigos, portal, CI, Pages | Grande | Aprovação da licença, do nome e da publicação |

### 4.2 Proposta de divisão da Fase 1

| Entrega | Conteúdo | Achados |
|---|---|---|
| 1-A | Configuração inicial segura: Safe Mode em blocos, ordem executável, senha de exemplo, atualização, porta de manutenção, rollback e recuperação de acesso | 002, 005, 013, 018, 019, 020, 022 |
| 1-B | Firewall IPv4 e IPv6: menor privilégio na gestão, anti-spoofing, porta do AP, matriz revisada, FastTrack | 001, 004, 006, 007, 008, 017, 027 |
| 1-C | Failover básico e avançado, cenários DHCP e PPPoE, comportamento das conexões | 009, 010, 023 |
| 1-D | Monitoramento com SNMPv3 | 011, 021 |
| 1-E | VLANs, bridge e offload no RB4011; comparação RB3011, RB4011, RB5009, CRS326 e CRS316 com dados oficiais | 012 |
| 1-F | Capítulo UniFi com versão verificada | 016 |

Cada entrega terá branch própria, relatório `01-CORRECOES-TECNICAS.md` atualizado e aprovação antes da próxima.

### 4.3 Verificações automáticas a criar (seção 7 do projeto)

Já executadas manualmente nesta fase e a transformar em scripts:

- links internos e âncoras;
- cercas de código;
- coerência de endereçamento e VLANs entre capítulos;
- busca por senhas e chaves literais;
- links externos, com lista de exceções (AUD-026).

---

## 5. Decisões pendentes do responsável

1. **Aprovar ou ajustar** esta classificação de severidade.
2. **IPv6 (AUD-004):** na Fase 1, incluir firewall IPv6 completo ou orientar a desativação até o capítulo de IPv6?
3. **Licença (AUD-030):** manter só MIT ou avaliar licença dupla?
4. **Imagem `mk-01.png` (AUD-025):** autorizar a remoção?
5. **Bancada:** informar a janela em que o RB4011 estará disponível antes da migração, e a versão do UniFi Network a documentar.
6. **Bibliografia (AUD-024):** enviar a ficha catalográfica dos livros usados.
7. **Início da Fase 1:** autorizar a criação da branch da entrega 1-A.

---

## 6. Rastreabilidade

| Item | Valor |
|---|---|
| Commit auditado | `75b6ff6` |
| Commits do autor anteriores à revisão | `8715a5e` a `4a396d7` (2025-04-11 a 2025-04-22) |
| Último estado original (antes da revisão) | `4a396d7` |
| Branch deste relatório | `auditoria/fase-0`, criada a partir de `origin/main` |
| Arquivos criados | `relatorios/auditoria/00-AUDITORIA-INICIAL.md` |
| Arquivos modificados | nenhum |
| Arquivos removidos | nenhum |
| Push | **não realizado** |
