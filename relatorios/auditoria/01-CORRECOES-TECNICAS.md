# Fase 1 — Correções técnicas

| Campo | Valor |
|---|---|
| Versão proposta da fase | v0.7.0 |
| Entrega deste registro | **1-A — Configuração inicial segura** |
| Branch | `fase-1/1a-configuracao-inicial` (local, sem push), criada a partir de `auditoria/fase-0` |
| Base | `75b6ff6` (`origin/main`) + relatório da Fase 0 (`3e4240b`) |
| Data | 2026-12-02 |
| Situação | **Aguardando avaliação do responsável e das auditorias independentes** |

> Este arquivo é atualizado a cada entrega da Fase 1 (1-A a 1-F). As entregas seguintes só começam com aprovação.

---

## Entrega 1-A — Configuração inicial segura

### 1. Achados tratados

| ID | Severidade | Situação após a entrega |
|---|---|---|
| AUD-002 | Alto | Revalidado documentalmente: a proteção provisória continua antes da conexão com a internet; nenhuma regressão |
| AUD-005 | Alto | Corrigido em branch não publicada |
| AUD-013 | Médio | Corrigido em branch não publicada (parcial: backup agendado fica para a entrega 1-D) |
| AUD-018 | Baixo | Corrigido em branch não publicada |
| AUD-019 | Baixo | Corrigido em branch não publicada |
| AUD-020 | Baixo | Corrigido em branch não publicada |
| AUD-022 | Baixo | Corrigido em branch não publicada |
| AUD-003 | Alto | Iniciado: quadro "Status de validação" criado no capítulo 4; demais capítulos nas próximas entregas |

### 2. Arquivos

| Arquivo | Ação |
|---|---|
| `04-configuracao-basica.md` | Modificado (reescrita das seções de acesso, Safe Mode, atualização, backup; nova seção 4.10) |
| `01-introducao.md` | Modificado (orientação de Safe Mode) |
| `03-seguranca-fisica.md` | Modificado (comando de portas movido para o capítulo 4) |
| `05-vlan.md` | Modificado (Safe Mode em blocos; ponto de retorno no checklist) |
| `06-firewall.md` | Modificado (Safe Mode em blocos; ponto de retorno no checklist) |
| `10-validacao.md` | Modificado (backup na entrega; item 29, desativar a porta de manutenção) |
| `relatorios/auditoria/01-CORRECOES-TECNICAS.md` | Criado |
| Removidos | Nenhum |

O `README.md` não foi alterado.

### 3. Alterações, antes e depois

#### AUD-005 — Safe Mode

| Antes | Depois |
|---|---|
| Safe Mode ligado no início do capítulo 4 e mantido durante a troca do acesso MAC → IP (4.1) e a troca de usuário (4.2). Essas trocas encerram a sessão e desfazem as mudanças. | Nova seção "Antes de começar: como usar o Safe Mode": ligar, aplicar, testar com **nova** conexão, confirmar com `Ctrl+X`, só então fechar, trocar de usuário, reconectar ou reiniciar. |
| Nenhuma menção ao limite de 100 ações. | Aviso do limite e uso em blocos curtos. |
| Cada seção do capítulo 4 sem indicação. | Cada seção marcada "Sem Safe Mode" ou "Bloco com Safe Mode"; blocos: 4.3–4.4 e 4.6. |
| Capítulos 5 e 6: "Safe Mode ligado" para o capítulo inteiro; capítulo 6 dizia que o Safe Mode "desfaz" sem mencionar a demora. | Safe Mode por seção, teste com nova conexão antes de confirmar, aviso de que a reversão pode levar minutos. |

**Justificativa:** a documentação oficial diz que as mudanças feitas em Safe Mode "are automatically undone if the safe mode session terminates abnormally", que `Ctrl+D` também desfaz e `/quit` não, e que passando de 100 ações a sessão sai do Safe Mode "and no changes are automatically undone". Ela recomenda mudar a configuração "in small steps".

#### AUD-018 — Comando no capítulo 3

O comando `/interface ethernet set [find name~"^ether(4|5|6|7|8|10)$"] disabled=yes` saiu do capítulo 3, que trata do que é feito antes de ligar o roteador, e entrou na seção 4.4, dentro do bloco com Safe Mode. O capítulo 3 agora aponta para a seção 4.4.

#### AUD-019 — Senha de exemplo

`password="TroqueEstaSenha!"` passou a ser `password="<SENHA_FORTE>"`, com instrução para trocar e guardar no cofre.

#### Criação do usuário (parte do AUD-005)

| Antes | Depois |
|---|---|
| "Saia, entre com o usuário `suporte` e desative o `admin`" | Abrir uma **segunda** janela com o `suporte` sem fechar a do `admin`; desativar o `admin` a partir dessa segunda janela |

Assim, se a senha do `suporte` estiver errada, a primeira sessão continua aberta e o acesso não se perde.

#### AUD-020 — Atualização

| Antes | Depois |
|---|---|
| `install` executado sempre; "O roteador reinicia sozinho" | Ler o `status` de `check-for-updates`; só com `New version is available` executar `install`, que reinicia |
| `routerboard upgrade` sempre | Atualizar o RouterBOOT só se `current-firmware` e `upgrade-firmware` forem diferentes |
| — | Anotar a versão do RouterOS (base para o AUD-003) |

#### AUD-013 — Backup, rollback e recuperação

| Antes | Depois |
|---|---|
| Só `/export` | `/export` **e** `/system backup save ... password=` em cada capítulo, com tabela comparando os dois formatos |
| Nenhum procedimento de retorno | Seção 4.10: `/system history print` e `/undo`; `/system backup load`; recuperação de acesso em 4 níveis (IP na `ether9`, MAC na `ether9`, botão de reset, Netinstall) |
| — | Aviso: sem `password` o backup não é criptografado; *protected RouterBOOT* desativa o botão de reset; senha perdida exige zerar a configuração |

Os checklists dos capítulos 5 e 6 e o item 24 do capítulo 10 passaram a pedir export **e** backup.

**Fora desta entrega:** o agendamento semanal do capítulo 9 continua só com `/export`. Um backup binário agendado exigiria guardar a senha do backup no script do agendador. Fica para a entrega 1-D (monitoramento), com decisão sobre onde guardar essa senha.

#### AUD-022 — Porta de manutenção

Novo item 29 no capítulo 10: desativar a `ether9` ao fim da implantação, **conectado pela VLAN 99**, e como reativar. Nota correspondente na seção 4.1.

### 4. Referências oficiais usadas (consultadas em 2026-12-02)

| Fonte | Usada para |
|---|---|
| MikroTik — *Configuration Management* (Safe Mode, Undo/Redo, Export/Import) | Safe Mode, `/undo`, `/system history`, export sem senhas de usuários, `show-sensitive` desligado por padrão |
| MikroTik — *Backup* | `password`, criptografia AES-SHA256 padrão, backup sem senha não criptografado, restaurar no mesmo dispositivo e versão |
| MikroTik — *Upgrading and installation* | Status `New version is available`; atualizar o RouterBOOT depois do RouterOS |
| MikroTik — *RouterBOARD* | *protected RouterBOOT* desativa o botão de reset e o Netinstall |
| MikroTik — *RouterOS configuration reset* e *Reset the password* | Procedimento do botão de reset; senha só se recupera zerando a configuração |
| MikroTik — *Netinstall* | Link do último recurso |
| MikroTik — *Securing your router* | Serviços MAC e Neighbor Discovery restritos |

### 5. Testes realizados

| Teste | Resultado |
|---|---|
| Blocos de código fechados em todos os `.md` | OK |
| Âncoras novas renderizadas pela API de Markdown do GitHub (`#antes-de-começar-como-usar-o-safe-mode`, `#44-serviços-de-acesso-e-portas-sem-uso`, `#49-backup-e-ponto-de-retorno`, `#portas-sem-uso`, `#botão-de-reset`, `#entrega`) | OK, todas existem |
| Âncora antiga `#46-proteção-provisória-antes-da-internet` (usada no capítulo 6) | OK, título mantido |
| Busca pela senha literal antiga | 0 ocorrências nos capítulos |
| Ordem do capítulo 4 (leitura sequencial) | Nenhum passo depende de algo feito depois; nenhuma troca de sessão dentro de bloco com Safe Mode |
| Execução em equipamento | **Não realizada** |

### 6. Limitações e riscos residuais

- **Nenhum comando foi executado em um RB4011.** Itens a confirmar em bancada:
  - mensagem `[Safe Mode taken]` e comportamento do botão Safe Mode no Winbox;
  - se fechar a janela do Winbox desfaz o bloco (o manual orienta tratar como se desfizesse);
  - status exibido por `check-for-updates` quando o sistema já está atualizado (o texto exato não consta na documentação consultada; o manual não o cita literalmente);
  - restauração com `/system backup load` e reset pelo botão no RB4011.
- O agendamento de backup do capítulo 9 continua só com export (entrega 1-D).
- A `ether9` continua no MGMT com Winbox por MAC liberado durante a implantação. É intencional (recuperação de acesso) e deixa de valer quando a porta é desativada no item 29.
- AUD-006 e AUD-007 (acesso amplo da gestão) seguem abertos para a entrega 1-B.

### 7. Procedimento de reprodução em bancada

1. RB4011 sem configuração (`/system reset-configuration no-defaults=yes`), cabos WAN desligados.
2. Seguir o capítulo 4 do início ao fim, exatamente como escrito.
3. Ao fim de cada bloco com Safe Mode: conferir que `/system history print` não mostra mais ações com a flag `F`.
4. Após a seção 4.2: confirmar que `192.168.88.1` e o usuário `suporte` permanecem.
5. Testar a reversão: ligar o Safe Mode, remover o IP da `ether9`, esperar a reversão e anotar o tempo.
6. Testar `/system backup load` com o backup da seção 4.9.
7. Registrar a versão do RouterOS e do RouterBOOT e atualizar o quadro "Status de validação" do capítulo 4.

### 8. Pendências para o responsável

1. Avaliar esta entrega e encaminhar às auditorias independentes.
2. Autorizar (ou não) o início da entrega 1-B (firewall IPv4 e IPv6).
3. Decidir sobre o IPv6 (AUD-004), necessário para a entrega 1-B.

---

## Entrega 1-B — Firewall IPv4 e IPv6

| Campo | Valor |
|---|---|
| Branch | `fase-1/1b-firewall` (local, sem push), criada a partir de `fase-1/1a-configuracao-inicial` |
| Decisão do responsável | IPv6: **firewall IPv6 completo** (02/12/2026) |
| Base técnica | MikroTik — *Building Advanced Firewall* (regras de referência IPv4 e IPv6), *Firewall*, *L3 Hardware Offloading*; RFC 4890; RFC 6890 |

### 1. Achados tratados

| ID | Severidade | Situação após a entrega |
|---|---|---|
| AUD-001 | Alto | Revalidado: a regra da VLAN 99 só libera destino `LAN`, agora também restrita à lista `ADMIN`; matriz conferida regra a regra |
| AUD-004 | Alto | Corrigido em branch não publicada: firewall IPv6 (input e forward) e regras provisórias IPv6 no capítulo 4 |
| AUD-006 | Médio | Mitigado: um aparelho no cabo do AP recebe IP da VLAN 99, mas não abre Winbox/SSH por IP (fora da lista `ADMIN`). **Resíduo:** Winbox por MAC continua possível na VLAN 99 (exige senha); VLAN de gestão com tag no AP fica para a entrega 1-F |
| AUD-007 | Médio | Corrigido: input da gestão limitado a Winbox (8291) e SSH (22) das estações `ADMIN`; SNMP só do servidor `192.168.99.20` |
| AUD-008 | Médio | Corrigido: anti-spoofing por VLAN no forward (IPv4); IPv6 pendente até existir endereçamento IPv6 nas VLANs |
| AUD-017 | Baixo | Corrigido: `hw-offload=yes` removido, com explicação |
| AUD-027 | Baixo | Corrigido: endereços fixos e de exemplo listados no capítulo 2 |

### 2. Arquivos

| Arquivo | Ação |
|---|---|
| `06-firewall.md` | Reescrito: firewall × NAT × roteamento, tabelas e cadeias, estados do connection tracking, lista `ADMIN`, input/forward IPv4, anti-spoofing, firewall IPv6, o que ficou de fora (raw, mangle, rp-filter), matriz de comunicação completa |
| `04-configuracao-basica.md` | Regras provisórias `PROV:` também para IPv6 (seção 4.6) |
| `02-topologia.md` | Estação `192.168.99.30`; papel do servidor `192.168.99.20`; tabela de outros endereços fixos |
| `09-monitoramento.md` | Texto do SNMP alinhado à nova regra |
| `10-validacao.md` | Teste 10 (gerência só `ADMIN`); novos testes 12a (IPv6) e 12b (anti-spoofing) |
| Removidos | Nenhum |

### 3. Alterações, antes e depois

| Tema | Antes | Depois |
|---|---|---|
| Gerência (input) | `accept in-interface-list=MGMT` (todos os serviços, toda a VLAN 99) | Só TCP 8291 e 22, só da lista `ADMIN` (`192.168.88.0/24` e `192.168.99.30`) |
| SNMP | Liberado pela regra ampla de MGMT | Só UDP 161 vindo de `192.168.99.20` |
| Gestão → redes internas | Toda a VLAN 99 | Só estações `ADMIN` |
| Anti-spoofing | Ausente | 3 regras de forward, uma por VLAN |
| FastTrack | `hw-offload=yes` | Sem `hw-offload` (RB4011 fora da lista de suporte a L3HW) |
| IPv6 | Nenhuma regra | Input: estabelecidas, inválidos, ICMPv6, traceroute UDP, DHCPv6-PD de `fe80::/10`, drop. Forward: estabelecidas, inválidos, `no_forward_ipv6`, ICMPv6 hop-limit 1, ICMPv6, VLANs 10/20 → WAN, drop |
| Proteção provisória | Só IPv4 | IPv4 e IPv6 |
| Matriz | Só entre redes IPv4 | Entre redes (IPv4), para o roteador (IPv4) e IPv6 |

**Diferenças em relação ao exemplo oficial, com justificativa:**

- IPsec (IKE, AH, ESP) e HIP não são aceitos: o manual não usa VPN (menor privilégio).
- Tabela raw (bogons, TCP malformado) não usada: a lista oficial de não roteáveis inclui `100.64.0.0/10` e redes privadas, e derrubaria links de CGNAT ou com modem em modo roteador. Fica como melhoria opcional a testar.
- A regra oficial "drop all from WAN not DSTNATed" não foi copiada: o manual não tem redirecionamento de portas, e a regra final de bloqueio já descarta tudo o que vem da WAN.
- A gerência por IPv6 fica fechada até o capítulo de IPv6 (Fase 3).

### 4. Testes realizados

| Teste | Resultado |
|---|---|
| Blocos de código fechados | OK |
| Âncoras novas e alteradas (`#61-estações-administrativas`, `#62-proteção-do-roteador-input-ipv4`, `#liberando-um-serviço-depois`, `#41-porta-de-manutenção`, `#47-links-de-internet`, `#46-proteção-provisória-antes-da-internet`) | OK pela API de Markdown do GitHub |
| Matriz × regras (revisão linha a linha) | Cada célula ✅ tem regra de aceite correspondente; cada ❌ cai na regra final de bloqueio |
| Endereços fixos fora das faixas de DHCP | OK (`.30`, `.50` e `.20` fora de `.100`–`.250`) |
| Execução em equipamento | **Não realizada** |

### 5. Limitações e riscos residuais

- **Nada foi testado em um RB4011.** Em bancada, conferir em especial:
  - acesso Winbox pela `ether9` e pela `192.168.99.30` depois do bloco de input;
  - bloqueio a partir de outro aparelho da VLAN 99;
  - teste 12b (anti-spoofing);
  - presença de endereços *link-local* IPv6 nas interfaces WAN e bloqueio de serviços por IPv6.
- O ICMP IPv4 ao roteador responde de qualquer origem, como no exemplo oficial (o kernel limita a taxa).
- O ICMPv6 é encaminhado entre todas as redes, conforme o exemplo oficial e a RFC 4890.
- Winbox por MAC continua possível em toda a lista `MGMT` (ver AUD-006).
- O anti-spoofing IPv6 e a gerência por IPv6 dependem do capítulo de IPv6 (Fase 3).

### 6. Pendências para o responsável

1. Avaliar esta entrega e encaminhar às auditorias independentes.
2. Confirmar o IP da estação administrativa (`192.168.99.30` é sugestão) e se o monitoramento fica no mesmo servidor do controlador (`192.168.99.20`).
3. Autorizar (ou não) a entrega 1-C (failover).

---

## Entrega 1-C — Failover

| Campo | Valor |
|---|---|
| Branch | `fase-1/1c-failover` (local, sem push), criada a partir de `fase-1/1b-firewall` |
| Data | 2026-12-03 |
| Base técnica | MikroTik — *Failover (WAN Backup)*, *IP Routing*, *NAT* (masquerade), *DHCP* (script do cliente); script por VRF da versão original (`4a396d7:08-failover.md`) |

### 1. Achados tratados

| ID | Severidade | Situação após a entrega |
|---|---|---|
| AUD-009 | Médio | Corrigido em branch não publicada: dois destinos por link; método avançado; cenários estático, DHCP e PPPoE |
| AUD-010 | Médio | Corrigido: comportamento das conexões descrito conforme a documentação de NAT (seção 8.4) |
| AUD-023 | Baixo | Corrigido: testes separados de falha física, falha da operadora, destino fora do ar e recuperação |

### 2. Arquivos

| Arquivo | Ação |
|---|---|
| `08-failover.md` | Reescrito: comparação dos métodos; destinos de monitoramento; sondas presas ao link; método básico com dois destinos; método avançado (script e agendamento); origem e correções do script original; conexões abertas; cenários; testes |
| `06-firewall.md` | Descrição da cadeia output inclui as regras de sondas do failover |
| `10-validacao.md` | Testes 13, 13a, 13b, 14 e 15 refeitos |
| Removidos | Nenhum |

### 3. Alterações, antes e depois

| Tema | Antes | Depois |
|---|---|---|
| Destinos por link | 1 (`9.9.9.9` e `208.67.222.222`) | 2 por link, de empresas diferentes (Quad9 e OpenDNS cruzados) |
| Sondas escapando pelo outro link | Não tratado | Listas `MONITOR-LINK1/2` e duas regras de output que descartam a sonda fora da sua interface |
| Método avançado | Inexistente (script VRF removido na revisão de 2026-12-02) | Script com `limiteFalhas` 3, `limiteSucessos` 3, `esperaMinima` 60 s; nunca desativa o último link; logs `FAILOVER:` |
| Conexões na troca | "caem e se refazem" | Descrição por tipo de falha; ver seção 8.4 |
| DHCP | Uma linha de dica incompatível com o método recursivo | Cliente DHCP com `add-default-route=no` e script que atualiza o gateway das rotas (modelo da documentação oficial) |
| PPPoE | Não tratado | Interface PPPoE como gateway e inclusão na lista `WAN` |
| Testes | 1 teste de queda ambíguo | 4 tipos de falha separados, com tempo de failover e failback |

### 4. Correções no script original (exigência do item 1.3)

Registradas na seção 8.3 do capítulo, tabela "Origem do script": escape de variáveis, teste por VRF sem interfaces, decisão sem contadores, risco de desativar todos os links, ausência de anti-oscilação, variáveis globais e permissões amplas, destino coincidindo com o DNS, interface `ether3` incoerente com a topologia.

**Decisão de projeto:** a VRF foi substituída por rotas `/32` com regras de output. A documentação consultada não traz um exemplo de ping por VRF sem interfaces, e a resolução do gateway nessa VRF é improvável. Se o responsável preferir manter VRF ou tabelas dedicadas, isso exige teste em bancada antes de documentar.

### 5. Testes realizados

| Teste | Resultado |
|---|---|
| Blocos de código fechados | OK |
| Âncoras usadas (`#sondas-presas-ao-link`, `#92-logs`, `#failover`, `#links-de-internet`, `#47-links-de-internet`) | OK pela API de Markdown do GitHub |
| Coerência com o capítulo 9 (Netwatch em `9.9.9.9` e `208.67.222.222`) | OK: continuam sendo os destinos A de cada link |
| Execução do script e medição de tempos | **Não realizada** |

### 6. Limitações e riscos residuais

- **Script não executado.** Pontos de sintaxe a confirmar em bancada:
  - `:foreach chave,valor`;
  - `:set ($array->$chave)`;
  - retorno numérico de `[/ping ... count=1]`;
  - `find where ... or ...` no script do DHCP;
  - subtração de `uptime`.
- Os tempos de failover e failback são estimados a partir dos parâmetros. Os **tempos reais** ainda precisam ser medidos (exigência do item 1.3).
- PPPoE: a rota *blackhole* indicada pela documentação de NAT, contra vazamento de endereços internos, ainda não foi especificada.
- O Netwatch do capítulo 9 continua com um destino por link. Revisão na entrega 1-D.
- Nenhuma limpeza de conexões na troca de link. Remover entradas do connection tracking no meio de uma sessão pode derrubar a própria sessão de gerência; fica para avaliação em bancada.

### 7. Procedimento de reprodução em bancada

1. RB4011 com o capítulo 4 aplicado e dois uplinks simulados: dois roteadores ou modems com internet, ou um roteador de laboratório com duas VLANs de saída.
2. Aplicar o método básico e executar os testes 13 a 15 do capítulo 10, três vezes cada, anotando os tempos.
3. Trocar para o método avançado: remover as rotas do básico, aplicar a seção 8.3 e repetir os testes.
4. Para o avançado, testar também a oscilação: derrubar e religar o Link1 a cada 20 s por 3 minutos e conferir que a rede não troca de link a cada evento.
5. Repetir com o Link2 por DHCP (servidor DHCP no roteador de laboratório) e, se houver, com PPPoE.

### 8. Pendências para o responsável

1. Avaliar esta entrega e encaminhar às auditorias independentes.
2. Confirmar se aceita a substituição da VRF por rotas `/32` com regras de output.
3. Informar se algum link real é PPPoE ou DHCP, para priorizar esse cenário na bancada.
4. Autorizar (ou não) a entrega 1-D (monitoramento e SNMPv3).

---

## Entrega 1-D — Monitoramento e SNMPv3

| Campo | Valor |
|---|---|
| Branch | `fase-1/1d-monitoramento` (local, sem push), criada a partir de `fase-1/1c-failover` |
| Data | 2026-12-03 |
| Base técnica | MikroTik — *SNMP*, *Netwatch*, *Log*, *E-mail*, *Backup*; RFC 3826 (AES no SNMPv3) |

### 1. Achados tratados

| ID | Severidade | Situação após a entrega |
|---|---|---|
| AUD-011 | Médio | Corrigido em branch não publicada: SNMPv3 `authPriv` (SHA1 + AES) como padrão; v2c só como compatibilidade, com limitações |
| AUD-013 | Médio | Concluído: export semanal enviado por e-mail (cópia fora do roteador); backup binário mensal manual, com justificativa |
| AUD-021 | Baixo | Corrigido: "disco cheio de log" trocado por armazenamento cheio de arquivos antigos, com verificação de `free-hdd-space` |
| **AUD-032** (novo) | Médio | **Encontrado e corrigido nesta entrega:** a comunidade SNMP usava `addresses=`; a documentação do RouterOS 7 lista a propriedade como `address`. O comando antigo provavelmente falharia |

### 2. Arquivos

| Arquivo | Ação |
|---|---|
| `09-monitoramento.md` | Reescrito: servidor de monitoramento; logs com `src-address`; e-mail; Netwatch com 4 destinos; SNMPv3; v2c de compatibilidade; o que monitorar; ferramentas (Zabbix, LibreNMS, PRTG, The Dude); backup automático; manutenção |
| `10-validacao.md` | Novo teste 12c (SNMPv3); link para a seção 9.9 |
| `11-referencias.md` | Links oficiais de NAT, SNMP, Log e E-mail (todos 200) |
| Removidos | Nenhum |

### 3. Alterações, antes e depois

| Tema | Antes | Depois |
|---|---|---|
| SNMP | v2c, comunidade padrão renomeada, `addresses=192.168.99.0/24` | Padrão `public` com `read-access=no`; usuário `monitor-v3` com `security=private`, SHA1 e AES, `address=192.168.99.20/32`, só leitura |
| Netwatch | 1 destino por link | Os 4 destinos do failover, com interpretação (um destino ou os dois) |
| Syslog | Sem endereço de origem | `src-address=192.168.99.1`; aviso de que o syslog trafega sem criptografia |
| E-mail | Uma frase | Configuração SMTP, teste, senha de app, alerta por e-mail no Netwatch |
| Backup agendado | Export semanal só no roteador | Export semanal gerado e enviado por e-mail; backup binário mensal manual |
| Ferramentas | Só citadas | Dados de cadastro SNMPv3 e observações de licença |
| Métricas | Só na manutenção mensal | Tabela CPU, memória, temperatura, tráfego, erros e links, no RouterOS e por SNMP |

**Por que o backup binário não é agendado:** o backup só é seguro com senha. Agendado, a senha ficaria no texto do script, que aparece no `/export`, inclusive no export enviado por e-mail toda semana.

### 4. Testes realizados

| Teste | Resultado |
|---|---|
| Blocos de código fechados | OK |
| Âncoras (`#81-destinos-de-monitoramento`, `#83-método-avançado-script-com-contadores`, `#92-logs`, `#95-snmpv3`, `#99-manutenção-preventiva`) | OK pela API de Markdown do GitHub |
| Links novos do capítulo 11 | 4 de 4 com HTTP 200 |
| Coerência com o firewall (SNMP só de `192.168.99.20`) | OK |
| Execução em equipamento | **Não realizada** |

### 5. Limitações e riscos residuais

- **Nada foi testado em um RB4011.** A confirmar em bancada:
  - `address=` na comunidade SNMP;
  - `server=` × `address=` no `/tool e-mail` (a documentação usa os dois);
  - permissões `read,write,test` do script de export;
  - anexo do export no e-mail.
- O SNMPv3 do RouterOS só oferece SHA1 e AES-128. A proteção complementar é a restrição por endereço e o firewall.
- O syslog é enviado sem criptografia, dentro da VLAN de gestão.
- O export enviado por e-mail expõe a estrutura da rede (sem senhas) à caixa de destino.
- Nomes de templates e menus das ferramentas (Zabbix, LibreNMS, PRTG, The Dude) não foram conferidos em uma instalação real.

### 6. Pendências para o responsável

1. Avaliar esta entrega e encaminhar às auditorias independentes.
2. Informar qual ferramenta de monitoramento será usada, para documentar o cadastro passo a passo depois do teste.
3. Informar se a empresa tem conta SMTP para o roteador.
4. Autorizar (ou não) a entrega 1-E (VLANs, bridge e offload no RB4011).

---

## Entrega 1-E — VLANs, bridge e hardware offload

| Campo | Valor |
|---|---|
| Branch | `fase-1/1e-vlan-offload` (local, sem push), criada a partir de `fase-1/1d-monitoramento` |
| Data | 2026-12-03 |
| Base técnica | MikroTik — *Bridging and Switching* (tabela de *Bridge Hardware Offloading*, propriedades de porta e de bridge), *L3 Hardware Offloading* (lista de dispositivos suportados); páginas oficiais dos produtos RB3011UiAS-RM, RB4011iGS+RM, RB5009UG+S+IN, CRS326-24G-2S+RM e CRS317-1G-16S+RM |

### 1. Achados tratados

| ID | Severidade | Situação após a entrega |
|---|---|---|
| AUD-012 | Médio | Corrigido em branch não publicada: bridge com `frame-types=admit-only-vlan-tagged`, `ingress-filtering=yes` e `protocol-mode=rstp` explícitos; explicação de switching em hardware × CPU no RB4011; comparação entre modelos |
| AUD-006 | Médio | Documentado no capítulo 5 (VLAN de gestão sem tag no AP); solução definitiva continua na entrega 1-F |

### 2. Arquivos

| Arquivo | Ação |
|---|---|
| `05-vlan.md` | Quadro de status; tabela de conceitos 802.1Q; bridge e portas endurecidas; aviso sobre a VLAN de gestão no AP; nova seção 5.7 (switch chip, CPU, hardware offload e comparação entre 5 modelos); item de checklist para a flag `H` |
| `11-referencias.md` | Links de *L3 Hardware Offloading* e das páginas dos 5 produtos |
| Removidos | Nenhum |

### 3. Alterações, antes e depois

| Tema | Antes | Depois |
|---|---|---|
| Bridge | `vlan-filtering=no` apenas | Também `protocol-mode=rstp` e `frame-types=admit-only-vlan-tagged` (porta da CPU só aceita tráfego com tag) |
| Portas | `frame-types` definido; `ingress-filtering` implícito | `ingress-filtering=yes` explícito nas duas portas |
| Conceitos | Nenhum | Tag, tagged, untagged, PVID, trunk, acesso, híbrida, VLAN nativa, VLAN de gerenciamento, frame types, ingress filtering, porta da CPU |
| Hardware offload | Não explicado | Diferença entre switch chip e CPU; RB4011 com VLAN filtering em hardware (RouterOS 7) e roteamento sempre pela CPU; comandos para conferir no equipamento |
| Comparação | Inexistente | 5 modelos, com CPU, switch chip, portas, VLAN filtering com offload e L3 offload |

### 4. Fatos verificados nas fontes oficiais

| Fato | Fonte |
|---|---|
| RTL8367, 88E6393X, MT7621 e outros: VLAN filtering com hardware offload "since RouterOS v7" | *Bridging and Switching* |
| QCA8337 (RB3011): VLAN filtering desativa o hardware offload | Tabela de *Bridge Hardware Offloading* |
| Só os dispositivos da lista têm L3 HW Offloading; RB3011, RB4011 e RB5009 não constam | *L3 Hardware Offloading* |
| 98DX3236 (CRS326-24G-2S+) sem FastTrack e NAT em hardware | *L3 Hardware Offloading*, série 98DX3xxx |
| `ingress-filtering` ligado por padrão desde o RouterOS 7; `frame-types` padrão `admit-all`; `protocol-mode` padrão `rstp` | *Bridging and Switching*, propriedades |
| `frame-types=admit-only-vlan-tagged` na bridge como passo opcional de endurecimento | *Bridging and Switching*, exemplos de VLAN |
| CPU, switch chip, portas e licença de cada modelo | Páginas oficiais dos produtos |

### 5. Testes realizados

| Teste | Resultado |
|---|---|
| Blocos de código fechados | OK |
| Âncora `#63-tráfego-entre-redes-forward-ipv4` | OK |
| Links novos (L3HW e 5 páginas de produto) | HTTP 200 |
| Execução em equipamento | **Não realizada** |

### 6. Limitações e riscos residuais

- Não foi confirmado em documentação se a `sfp-sfpplus1` e a `ether3` do RB4011 estão ligadas ao switch chip ou direto à CPU. O capítulo manda conferir no equipamento.
- **Modelo "CRS316" não existe no catálogo atual da MikroTik.** A comparação usa o CRS317-1G-16S+RM até confirmação.
- O CRS326 tem variantes com switch chips diferentes. A comparação usa o CRS326-24G-2S+RM.
- Nenhuma medição de desempenho foi feita. A comparação é de arquitetura, não de velocidade.
- `frame-types=admit-only-vlan-tagged` na bridge precisa ser conferido em bancada junto com o acesso pela VLAN 99 (a VLAN 99 chega com tag à porta da CPU, então o acesso deve continuar).

### 7. Pendências para o responsável

1. Avaliar esta entrega e encaminhar às auditorias independentes.
2. Confirmar o modelo pretendido no lugar do "CRS316" e a versão exata do CRS326.
3. Informar o switch real da rede (marca e modelo), se não for MikroTik, para a seção 5.5.
4. Autorizar (ou não) a entrega 1-F (UniFi), que precisa da versão do UniFi Network usada.

---

## Entrega 1-G: troca do equipamento de referência para RB5009, U7 Lite e CloudKey+

**Branch:** `fase-1/1g-rb5009` (criada a partir de `fase-1/1e-vlan-offload`). **Data:** 03/12/2026.

### 1. Decisão que originou a entrega

Por decisão do responsável em 03/12/2026, o manual passa a usar como referência **1 × MikroTik RB5009UG+S+IN, 3 × UniFi U7 Lite e 1 × UniFi CloudKey+ (UCK-G2-PLUS)**. O responsável informou que:

- esse conjunto é de **outro cenário**, não da rede escolar;
- o monitoramento (syslog e SNMP) fica em **outro servidor na VLAN 99**, separado da CloudKey+;
- **cada AP tem a sua fonte PoE** (o RB5009 não tem saída PoE).

### 2. Alterações

| Arquivo | Alteração |
|---|---|
| `02-topologia.md` | Diagrama e nova tabela "Portas do RB5009": WAN em `ether1`/`ether2`, APs em `ether3` a `ether5` (híbridas), CloudKey+ em `ether6` (acesso VLAN 99), `ether7` livre, manutenção em `ether8`, switch na `sfp-sfpplus1`. Endereços fixos: APs `.11` a `.13`, CloudKey+ `.20`, servidor de monitoramento `.25`. Notas sobre alimentação e a porta de 2,5 Gbit/s |
| `README.md`, `01-introducao.md` | Equipamentos novos; selo Wi-Fi 7; nota de que versões anteriores usavam o RB4011 |
| `03-seguranca-fisica.md`, `04-configuracao-basica.md` | Porta de manutenção `ether8`; só a `ether7` desativada; identidade `RB5009-Matriz` |
| `05-vlan.md` | Portas da bridge e tabela de VLANs para 3 APs e CloudKey+; reservas de DHCP por MAC (antes por `host-name~"U6"`); seção 5.7 reescrita para o RB5009 |
| `06-firewall.md` | `ether8`; SNMP a partir de `.25`; regra opcional de internet para a CloudKey+; nota de L3HW citando o RB5009 |
| `07-wifi.md` | Reescrito: CloudKey+, adoção dos 3 APs, redes, SSIDs e planejamento de canais para três APs |
| `08-failover.md`, `09-monitoramento.md`, `10-validacao.md` | Servidor `.25`, nomes e assuntos de e-mail do RB5009, `ether8`, textos com vários APs |
| `12-equipamentos-e-custos.md` | Lista de equipamentos: RB5009, 3 × U7 Lite, 3 fontes PoE, CloudKey+, servidor de monitoramento; tabelas de comparação e economia ajustadas |

### 3. Fontes consultadas

| Afirmação | Fonte |
|---|---|
| RB5009: portas, switch chip Marvell com ligação de 10 Gbit/s à CPU, PoE só de entrada na porta 1 | Página oficial do RB5009UG+S+IN |
| U7 Lite: Wi-Fi 7 em 2,4 e 5 GHz, 2,5 GbE, PoE até 13 W (42,5 a 57 V), cerca de 115 m², 802.11r/k/v, UniFi Network 9.0.114 ou mais novo | Página oficial da Ubiquiti (techspecs) |
| CloudKey+: PoE ou USB-C, 1 GbE | Página oficial da Ubiquiti (techspecs) |

### 4. Testes realizados

| Teste | Resultado |
|---|---|
| Blocos de código fechados em todos os capítulos | OK |
| Âncoras internas entre capítulos | OK |
| Busca por restos de `RB4011`, `ether9`, `ether10`, `99.10`, "Wi-Fi 6" e "injetor" | Só restam as citações intencionais (comparação do capítulo 5 e nota histórica) |
| Execução em equipamento | **Não realizada** |

### 5. Limitações e riscos residuais

- **Qual porta do RB5009 é a de 2,5 Gbit/s** não foi fixada no texto; o capítulo 2 manda conferir com `/interface ethernet print`.
- Os nomes de menus do UniFi Network e o usuário padrão `ubnt`/`ubnt` para SSH antes da adoção estão marcados "a confirmar" e serão conferidos na entrega 1-F.
- O suporte de rack do RB5009 é vendido à parte; o modelo do suporte não foi citado.
- Os MACs nas reservas de DHCP são exemplos (`AA:BB:CC:DD:EE:0x`).
- **O prompt da Fase 2 ainda descreve o cenário de referência com o RB4011** (migração RB3011 → RB4011). Ele precisa ser revisto pelo responsável antes da Fase 2.

### 6. Pendências para o responsável

1. Avaliar esta entrega.
2. Informar a versão do UniFi Network instalada na CloudKey+ (entrega 1-F).
3. Decidir se o prompt da Fase 2 passa a usar o RB5009 como equipamento de bancada.

---

## Entrega 1-F: UniFi conferido na documentação oficial

**Branch:** `fase-1/1f-unifi` (criada a partir de `fase-1/1g-rb5009`). **Data:** 03/12/2026.

### 1. Contexto

O responsável informou que a CloudKey+ é mantida sempre na versão mais recente do UniFi Network. Na data desta entrega, a versão oficial mais recente publicada pela Ubiquiti era a **11.1.61**. O capítulo 7 registra essa data e versão, e orienta anotar a versão instalada a cada atualização.

### 2. Correções

| Item | Antes | Depois | Fonte |
|---|---|---|---|
| Tipo de rede no UniFi | "VLAN Only" | **Router: Third-party Gateway**, com o mesmo VLAN ID do MikroTik | Creating Virtual Networks (VLANs) |
| Credenciais padrão do AP antes da adoção | `ubnt`/`ubnt` "a confirmar" | `ui`/`ui` (`ubnt`/`ubnt` em equipamentos mais antigos); SSH ativo por padrão nos APs | Connecting to UniFi with Debug Tools & SSH |
| Senha SSH depois da adoção | Não citada | Sequência aleatória, em UniFi Devices → Device Updates and Settings → Device SSH Settings | Mesma página |
| Adoção na mesma VLAN | "normalmente encontra sozinho" | Aparece como **Pending Adoption**; exige TCP 8080 e UDP 10001; `set-inform` como último recurso, podendo ser repetido | UniFi - Device Adoption; Remote Adoption (Layer 3) |
| **Isolamento de visitantes** | Client Device Isolation tratado como isolamento completo | Vale **só dentro do mesmo AP**. Com três APs, visitantes em APs diferentes se alcançam pela VLAN 20 do RB5009. Duas opções documentadas (A: só o AP; B: *split horizon* no RB5009) | Implementing Network and Client Isolation in UniFi; Bridging and Switching (MikroTik) |
| Network Isolation e Device Isolation (ACL) do UniFi | Não citados | Indisponíveis com gateway de terceiros; a separação entre VLANs fica no firewall do MikroTik | Implementing Network and Client Isolation in UniFi |

### 3. Arquivos alterados

| Arquivo | Alteração |
|---|---|
| `07-wifi.md` | Status, 7.1 (versão), 7.2 (adoção e SSH), 7.3 (Third-party Gateway), 7.4 (nova subseção de isolamento entre APs), checklist |
| `06-firewall.md` | Nota da matriz: isolamento do AP só vale no mesmo AP |
| `10-validacao.md` | Teste 7 restrito ao mesmo AP; novo teste 7a entre APs |
| `11-referencias.md` | Cinco páginas da Ubiquiti e as notas da versão 11.1.61 |

### 4. Testes realizados

| Teste | Resultado |
|---|---|
| Páginas oficiais lidas (help.ui.com e community.ui.com) | OK, pelo navegador; o acesso automatizado direto foi recusado pelo site (HTTP 403) |
| Blocos de código e âncoras internas | OK |
| Execução em equipamento | **Não realizada** |

### 5. Limitações e riscos residuais

- A interface do UniFi muda entre versões. Como a CloudKey+ é atualizada sempre, os caminhos de menu podem mudar depois desta data.
- Não foi confirmado em documentação que a versão 11.1.61 já está disponível para a CloudKey+ (as atualizações podem ser liberadas aos poucos).
- **Opção B (split horizon):** a MikroTik informa que ela desliga o hardware offload das portas. O efeito sobre adoção, atualização dos APs e *roaming* entre APs não foi verificado e precisa de teste em bancada.
- O comando `set-inform` usa a porta 8080 da CloudKey+, conforme a documentação; não foi executado.

### 6. Pendências para o responsável

1. Avaliar esta entrega.
2. Escolher a opção de isolamento de visitantes entre APs (A ou B). A opção B só deve ir para produção depois do teste em bancada.

### 7. Decisão do responsável

Em 03/12/2026, o responsável aprovou a entrega 1-F e escolheu a **opção A** (só o isolamento do AP). O capítulo 7 já a trata como padrão. A opção B fica documentada como alternativa, sem uso previsto.
