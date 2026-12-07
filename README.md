# HaruPool 🎱

Sinuca casual, cômica e um pouco "épica" para iPhone e iPad: mesa 3D com visual de anime, narradora empolgada, rivais com história e uma CPU que simula as próprias tacadas antes de jogar.

![HaruPool](media/hero.png)
<!-- TODO: trocar por media/hero.gif quando gravar -->

> O código-fonte é privado. Esta página mostra o jogo e conta como ele foi construído.

![iOS 17+](https://img.shields.io/badge/iOS%20%2F%20iPadOS-17%2B-black?logo=apple)
![Swift](https://img.shields.io/badge/Swift-SwiftUI%20·%20SceneKit%20·%20SpriteKit-F05138?logo=swift&logoColor=white)
![Status](https://img.shields.io/badge/status-beta%20fechado-6c5ce7)

## Jogar

O HaruPool está em **beta fechado**, distribuído pelo TestFlight apenas para testadores convidados. Não está à venda nem na App Store.

<!-- TODO: se houver link público do TestFlight, trocar o parágrafo acima por um botão "Entrar no beta". -->

## O jogo

Bola 8 de bar, com as regras que todo mundo conhece: mesa aberta até a primeira bola encaçapada, falta dá **bola na mão** ao adversário e a 8 não precisa de caçapa cantada. A tela é deitada e o jogador alterna entre duas câmeras: **vista de cima** e **câmera do taco**, com uma linha de mira que mostra a bola fantasma e para onde a branca e a bola atingida vão depois da batida.

O tom é de anime de esporte:

- **Narradora.** Cada bola que cai ganha um grito ("SUGOI!", "YATTA!", "DOUBLE!", "ON FIRE!", "UNSTOPPABLE!"). Quanto mais difícil a jogada, mais animada ela fica, e ela nunca repete o mesmo grito duas vezes seguidas.
- **Provocações raras.** Errar todas as bolas ("HELLO?"), dar uma tacada fraquinha ("SO GENTLE") ou passar seis tacadas sem ninguém encaçapar ("ANY DAY NOW") pode render uma piada, com no máximo duas por partida.
- **Câmera lenta.** Durante a tacada o jogo simula alguns instantes à frente. Se uma jogada bonita ou decisiva vai acontecer (a 8 da vitória, a última bola do grupo), o tempo desacelera e a câmera acompanha a bola até a caçapa.
- **Caçapas de verdade.** A bola tomba na beirada, bate na parede do copo, quica no fundo de couro e some na sombra.
- **Tutorial na própria mesa.** Uma mão fantasma mostra o gesto da tacada nas primeiras jogadas e volta quando o jogador parece perdido.

### Modos

| Modo | O que é |
|---|---|
| **Partida Rápida** | Contra a CPU ou dois jogadores no mesmo aparelho. O jogador escolhe a cor da mesa (verde, azul ou bordô) e a partida acontece no **Campo**, um gramado numa colina à beira-mar. |
| **Campanha** | Três rivais, cada um com mesa, luz, falas e cenas de história próprias. <!-- TODO: no código atual o botão da Campanha está desligado no menu enquanto o foco é o online. Confirmar como apresentar. --> |
| **Online** | Partida ao vivo entre dois aparelhos pelo Game Center, entrando por um código de sala de 4 números. <!-- TODO: está em desenvolvimento e ainda não commitado. Confirmar se entra na vitrine. --> |

### Os rivais da campanha

| Lugar | Rival | Cartel | Estilo |
|---|---|---|---|
| Bar do Zé, São Paulo | Seu Zé do Taco | 1.284 vitórias, 3 derrotas | Boteco, pastel e mesa verde. Fala muito. |
| Neon Cue, Tóquio | Hana "Dragão Silencioso" Kuroda | 512 vitórias, nenhuma derrota | Mesa azul, quase não fala. "Previsível." |
| Il Sotterraneo, Nápoles | Don Vittorio Bellanova | 999 vitórias, 1 derrota (em 1987) | Porão com cheiro de charuto, mesa bordô, chefe final. |

Cada vitória abre o caminho para o próximo: o Zé manda o jogador para Tóquio, a Kuroda manda para Nápoles. As cenas de história usam uma caixa de diálogo com texto em máquina de escrever, e cada rival mira com um erro diferente (7°, 3,5° e 1,2°).

| | | |
|---|---|---|
| ![Menu](media/menu.png) | ![Partida](media/arena.png) | ![História](media/dialogo.png) |

## Como foi feito

### Stack

- **Swift + SwiftUI** para todas as telas e a navegação.
- **SceneKit** para a mesa 3D, o cenário e a câmera.
- **SpriteKit** só como relógio da partida: a cena de regras roda invisível atrás da mesa 3D.
- **Física própria**, em Swift puro, sem o motor do SceneKit.
- **AVFoundation** para música, falas, efeitos e ambiente; **GameKit** para o online; haptics em toda interação.
- **Swift Testing** para os testes.
- iOS e iPadOS 17 ou mais novo, Xcode 26.
- Scripts em **Python** (em `Tools/`) para preparar o áudio fora do app: recortar e normalizar gravações de sinuca, nivelar as falas da narradora em -15,5 LUFS, montar os loops de ambiente e empacotar as músicas.

### Arquitetura

O app é uma única pilha de telas, controlada por um `RootView` com um `enum` de telas: splash, menu, seleção de arena, história, partida, sala da partida rápida e sala online. Cada tela recebe callbacks e não conhece as outras.

```
                       RootView (uma tela por vez)
   ┌──────────┬───────────┬────────────┬───────────┬──────────────┐
 Splash     Menu      Arenas      DialogueView   MatchView     Sala online
             │            │        (história)      │
             │       arenas.json                   │
             │   (rivais, falas, mesa, luz)        │
             │                                     ▼
     vídeo do menu                       ┌─────────────────────┐
     (filmado com a                      │  Table3DView        │  SceneKit: mesa, bolas,
      própria mesa)                      │  (desenha)          │  taco, cenário, câmera
                                         └─────────▲───────────┘
                                                   │ posições a cada quadro
                                         ┌─────────┴───────────┐
                                         │  PoolScene          │  ritmo, tacadas, câmera
                                         │  (invisível)        │  lenta, quedas, eventos
                                         └─────────▲───────────┘
                                                   │
                     ┌──────────────┬──────────────┼──────────────┬──────────────┐
                PoolPhysics     PoolRules      PocketFall     BotPlayer /     Narrator /
                 (física)      (bola 8)        (queda)        MasterBot        Taunts
                                                               (CPU)
                               lógica pura, sem SceneKit nem SpriteKit, testada à parte
```

As pastas seguem essas camadas:

| Pasta | Papel |
|---|---|
| `App/` | Entrada do app, navegação (`RootView`) e splash. |
| `Menu/` | Menu principal, sala da partida rápida e o fundo animado do menu. |
| `Arenas/` | `arenas.json` com rivais, falas, cor da mesa e luz de cada lugar, e a tela de seleção. |
| `Story/` | Cena de diálogo e o texto em máquina de escrever. |
| `Pool/` | O jogo: física, regras, CPU, mesa 3D, cenários, câmera lenta, narradora e HUD. |
| `Cinematic/` | O vídeo do menu, roteirizado e filmado pelo próprio jogo. |
| `Online/` | Partida ao vivo pelo Game Center. |
| `Shared/` | Áudio, haptics, cores e o pequeno design system das telas. |

A parte de história (splash, áudio, máquina de escrever e cenas de diálogo) nasceu de uma engine de visual novel do próprio autor, a engine Haru, e foi adaptada para o jogo.

O visual das telas segue um design system pequeno e próprio, inspirado no Frutiger Aero: fundo com padrão, painéis brancos, um único componente de botão e só SF Symbols como ícones.

### Física e jogabilidade

O coração do jogo é uma física de sinuca escrita à mão, em 2D, com a mesa 3D só desenhando por cima.

- **Subpassos.** A cada passo, a física se divide em subpassos pequenos o bastante para que nenhuma bola ande mais que um quarto do próprio raio. Assim a batida acontece no ponto certo e a bola sai exatamente na direção que a linha de mira mostrou.
- **Colisão no instante exato.** Quando duas bolas se sobrepõem, a física volta as duas até o instante em que se encostaram, aplica a batida ali (a direção sai do ponto de contato real) e as avança de novo. Tabelas e feltro têm coeficientes próprios de rebote e atrito.
- **Passo fixo e determinismo.** A partida anda em passos fixos de 1/120 s, acumulando o tempo da tela. A mesma tacada dá o mesmo resultado a 60 Hz, a 120 Hz ou em câmera lenta. Isso foi medido antes da mudança (em algumas aberturas simuladas, 60 e 120 Hz deixavam bolas em lugares diferentes) e é a base do online.
- **Queda na caçapa.** Também é lógica pura com passo fixo: a bola entra com a velocidade que vinha, bate na parede do copo, quica no fundo e para. A tacada só termina depois que todas as quedas terminam.
- **Regras isoladas.** As regras da bola 8 são uma estrutura de valor sem nenhuma dependência de interface: recebem "qual bola a branca tocou primeiro e quais caíram" e decidem falta, grupo, vez e vencedor.

**A CPU** tem três níveis na partida rápida:

- **Amador** e **Profissional** miram pela técnica da "bola fantasma": para cada bola e caçapa, calculam onde a branca precisa encostar, descartam cortes finos demais e caminhos bloqueados, escolhem a melhor e então erram o ângulo de propósito (7° e 1,2°). Os rivais da campanha usam o mesmo bot, cada um com o seu erro.
- **Mestre** não erra de propósito. Antes de jogar, simula muitas tacadas com a mesma física da partida, em vários ângulos e forças, e dá nota ao resultado pensando também no que sobra depois (a próxima tacada dela ou a defesa). Sem boa tacada direta, varre a volta toda atrás de tabela, combinação ou jogada de segurança. As melhores candidatas ainda são testadas com a mira balançada em uma fração de grau, para escolher uma tacada que aguente um pequeno erro. Não há nada sorteado: a mesma mesa dá sempre a mesma tacada.

**O online** aproveita o determinismo: em vez de mandar a posição das bolas a cada quadro, quem taca manda só a tacada (ângulo, força e posição da branca). Os dois aparelhos simulam a mesma jogada e, no fim, quem tacou manda a mesa resultante, que vale para os dois. Não há servidor próprio: o Game Center junta os dois aparelhos pelo código da sala.

### O vídeo do menu

O fundo do menu é um vídeo no estilo "attract mode" dos jogos antigos, e ele é feito pelo próprio jogo. Um roteiro define seis jogadas (abertura, corte, tabela, combinação, dupla e a 8) com a mesa montada à mão. Um solucionador procura, com a mesma física da partida, a mira e a força que fazem cada jogada dar certo. Depois a mesa 3D do jogo filma tudo quadro a quadro, fora de tempo real, em 1920×1080 a 60 fps, sem HUD nem guias. Quando a mesa muda (por exemplo, com as caçapas novas), o vídeo é filmado de novo.

### O cenário: do fundo preto ao Campo

Por muito tempo a mesa flutuava num palco preto. Antes de chegar ao cenário atual, foram testados e descartados: um panorama numa parede cilíndrica (a perspectiva das imagens nunca batia com a câmera), um skybox 360° com chão, um chão sumindo em névoa, um fundo de estúdio em degradê e uma sala-caixa no estilo PS2 com janelas, cortinas e prédios com *interior mapping*. Tudo está no histórico.

A solução foi o **Campo**, inspirado no Wii Sports Resort e montado em 3D dentro do jogo, com arte própria e texturas CC0:

- **Árvores:** quatro tentativas até a versão final, uma espécie só, em placas que giram para ficar de frente para a câmera. A lição registrada no diário do projeto: num cenário estilizado, coerência vale mais que variedade.
- **Luz:** o estilo pintado à la Street Fighter 4 (bloom, vinheta, sombras azul-violeta) vem da câmera e dos materiais, então deu para trocar a luz de bar por sol com sombra real e luz de céu sem perder o visual.
- **Horizonte:** a câmera fica na altura da mesa, baixa demais para ver um mar atrás de um morro. A água sobe devagar ao longe e a linha do mar fica exatamente na altura dos olhos. A cidade combina uma faixa pintada no horizonte com casas 3D de verdade na orla.

Um segundo cenário, de **Natal** (noite estrelada com aurora desenhada em código, neve e um bosque de pinheiros), está em obra.

### Decisões técnicas

- **Física própria e determinística.** A física da mesa é escrita à mão desde o início, e quando chegou a hora da queda nas caçapas a física do SceneKit foi descartada justamente por não ser determinística. Hoje a câmera lenta, a CPU Mestre, o vídeo do menu e o online dependem de a mesma tacada dar sempre o mesmo resultado.
- **Regras, física e CPU como lógica pura.** Nada disso conhece SceneKit, SpriteKit ou SwiftUI. Por isso dá para testar regras e física sem abrir a mesa, e a CPU Mestre pode simular centenas de tacadas fora da thread principal.
- **Online pelo Game Center, sem servidor.** Sem custo nem manutenção de servidor, ao preço de ficar só em aparelhos Apple e sem um juiz central. A sincronização manda a tacada e confere a mesa no fim, em vez de mandar posições a cada quadro, para o movimento continuar liso mesmo com a rede oscilando.
- **Cenário 3D em vez de panorama.** Um panorama não tem profundidade: na vista de cima sobrava um carpete liso, e na câmera do taco a mesa parecia colada num papel de parede. O 3D dá chão de verdade e paralaxe.
- **Áudio preparado fora do app.** Os efeitos vêm de gravações reais recortadas e normalizadas por script, as falas são niveladas pelo mesmo padrão de volume e as músicas viram AAC leve. Os testes garantem o equilíbrio da mixagem e que o áudio do app fique abaixo de 10 MB.

### Testes

São **237 testes** (Swift Testing, alguns com vários argumentos) em 42 arquivos, cobrindo principalmente a lógica pura:

- **Física e regras:** tacadas seguindo a linha de mira, resultado igual em qualquer taxa de quadros, queda nas caçapas, bola na mão, faltas.
- **CPU:** os níveis de erro, a CPU Mestre encaçapando e mantendo a vez, achando uma tacada legal com o caminho bloqueado e escolhendo sempre a mesma tacada para a mesma mesa.
- **Narradora e provocações:** quando cada fala aparece, sem repetição e dentro dos limites por partida.
- **Online:** a sessão entre dois aparelhos simulada em memória: ordem das tacadas, mira do amigo aparecendo na tela e a mesa de quem tacou valendo para os dois.
- **Áudio:** equilíbrio de volume entre música, falas e ambiente, e o limite de tamanho.
- **Cenário e câmera:** posição de nuvens, céu, mar e caminho, a mira e o vídeo do menu.

Alguns testes também servem de ferramenta: rodados com uma variável de ambiente, fotografam a mesa do jogo para gerar as miniaturas das salas e o próprio ícone do app.

## Números

| | |
|---|---|
| Commits | 114 |
| Período | 27 a 30 de novembro de 2026 (primeiro e último commit) |
| Pull requests integrados | 12 <!-- TODO: contagem de merges no git; confirmar se bate com os PRs. --> |
| Linhas de Swift | cerca de 10.400 no app e 3.700 nos testes |
| Testes | 237 |
| Rivais da campanha | 3 |
| Falas gravadas da narradora | 29 |
| Níveis de CPU | 3 |

## Créditos

Músicas "PastelHouse" (パステルハウス) e "曇った宝石", de かずち (Kazuchi), pelo OpenTracks. Efeitos de mesa a partir de gravações CC0 do Freesound. Texturas do cenário e das caçapas CC0 do Poly Haven e do OpenGameArt. Gaivotas: "Ring-billed Gull" (XC75111), de Jonathon Jongsma, sob CC BY-SA 3.0.

<!-- TODO: confirmar com o autor o texto final dos créditos (o jogo tem a lista completa na tela Sobre). -->
