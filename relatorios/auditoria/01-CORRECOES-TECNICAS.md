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
