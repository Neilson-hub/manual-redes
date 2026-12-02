# 3. Instalação e segurança física

A melhor configuração do mundo não resiste a alguém que desliga o cabo ou aperta o botão de reset. Este capítulo cobre o que precisa estar pronto **antes** de ligar o roteador.

## Por que começar pelo físico

A segurança física protege a infraestrutura contra acesso não autorizado, danos e perdas. Sem ela, quem chega ao equipamento pode desligar a rede, copiar ou alterar a configuração, ou ligar um aparelho estranho. Incêndio, água e surtos elétricos também derrubam a rede, por melhor que seja a configuração.

## Rack e local

- Rack fechado, com chave, em sala com acesso restrito.
- Local ventilado e longe de umidade, infiltração e calor direto.
- Organização de cima para baixo: patch panel, organizador, switch, organizador, roteador, nobreak (o mais pesado fica embaixo).
- Uma régua de tomadas exclusiva do rack, ligada ao nobreak.

## Controle de acesso e monitoramento

- **Chave do rack e da sala** com um responsável definido. Anote quem tem cópia.
- **Registro de visitantes**: técnicos de operadora e prestadores entram acompanhados, e o acesso é anotado (data, nome, empresa, motivo).
- **Câmera (CFTV)** cobrindo a porta da sala e a frente do rack, com gravação guardada por pelo menos 30 dias.
- Em salas compartilhadas, prefira rack de parede com porta e laterais trancadas.

## Proteção contra incêndio e água

- **Detector de fumaça** na sala do rack.
- **Extintor de CO₂** (classe BC) próximo à sala: água e pó químico danificam os equipamentos.
- Rack longe de janelas, tubulações de água e do chão de áreas que alagam. Em locais de risco, eleve o rack.

## Energia

- **Nobreak** que segure o roteador, o switch, o AP (pelo injetor PoE) e os modems por pelo menos 15 minutos.
- **Aterramento** do rack e do quadro elétrico.
- **DPS** (dispositivo de proteção contra surtos) na entrada elétrica e, se houver cabo externo, também na linha de dados.

## Cabeamento

- Cabo **Cat6** nos pontos de rede e no uplink do AP.
- Todas as pontas passam pelo **patch panel**: nada de cabo saindo da parede direto para o switch.
- **Identificação** dos dois lados de cada cabo, seguindo a numeração do patch panel (ex.: `PP1-12 ⇄ SW-12 ⇄ Sala 3`).
- Mapa de pontos guardado junto com a documentação da rede.

## Portas sem uso

Porta ligada e sem uso é um convite para alguém plugar um equipamento estranho.

**No roteador:** as portas livres do [capítulo 2](02-topologia.md) (`ether4` a `ether8` e `ether10`) são desativadas por comando na [seção 4.4](04-configuracao-basica.md#44-serviços-de-acesso-e-portas-sem-uso), assim que houver acesso ao roteador.

**No switch:** desative as portas que não têm computador ligado ou coloque-as em uma VLAN sem rota (ex.: VLAN 999, "quarentena").

## Botão de reset

Quem tem acesso físico ao RB4011 pode zerar a configuração pelo botão de reset. Por isso o rack precisa estar trancado. Para ambientes mais expostos, o RouterOS tem a opção *protected RouterBOOT*, que limita o reset. Leia a [documentação oficial](https://help.mikrotik.com/docs/spaces/ROS/pages/40992878/RouterBOARD) antes de ativar: um erro nessa opção pode exigir o envio do equipamento à assistência.

## Checklist do capítulo

- [ ] Rack fechado e com chave
- [ ] Responsável pela chave definido e registro de visitantes criado
- [ ] Câmera cobrindo a sala do rack
- [ ] Detector de fumaça e extintor de CO₂ instalados
- [ ] Nobreak testado (desligar a energia e ver os equipamentos seguirem ligados)
- [ ] Aterramento e DPS instalados
- [ ] Cabos certificados ou testados e identificados
- [ ] Portas sem uso desativadas no roteador e no switch

---

[⬅️ Topologia](02-topologia.md) · [Sumário](README.md) · [Configuração básica ➡️](04-configuracao-basica.md)
