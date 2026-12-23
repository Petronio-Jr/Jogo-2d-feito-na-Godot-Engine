# A Última Guarda Real

### Dois guardiões. Um reino em ruínas. E um chefe esperando no fim do caminho.

<p align="center"><img src="logo.png" alt="Logo de A Última Guarda Real" width="360" /></p>

---

## Sobre o jogo

**A Última Guarda Real** é um jogo 2D de ação em visão top-down, feito na **Godot 4.5**. Você controla os últimos defensores do reino, um **guerreiro** e um **arqueiro**, e alterna entre os dois a qualquer momento para explorar o mapa, juntar recursos e sobreviver às hordas de inimigos.

Foi o meu primeiro projeto de jogo, criado para uma atividade extracurricular da faculdade.

---

## Imagens do jogo

<p align="center"><img src="imagens/menu.png" alt="Menu inicial de A Última Guarda Real, com o guerreiro e o arqueiro" width="98%" /></p>

<p align="center">
<img src="imagens/ilha.png" alt="Arqueiro ao lado do monge em uma ilha" width="49%" />
<img src="imagens/floresta.png" alt="Guerreiro cercado por inimigos com tochas na floresta" width="49%" />
<img src="imagens/chefe.png" alt="Guerreiro e arqueiro contra o chefe, A Besta Banida do Labirinto" width="49%" />
<img src="imagens/game-over.png" alt="Tela de Game Over com o botão Tentar novamente" width="49%" />
</p>

---

## A experiência

- **Dois heróis, um time.** Troque entre o guerreiro e o arqueiro com `Shift`. Cada um tem a própria câmera, vida e estilo de luta.
- **Espada e escudo.** O guerreiro tem dois ataques corpo a corpo e pode se defender. Defendendo, ele recebe bem menos dano.
- **Flechas na mira.** O arqueiro atira para onde o mouse aponta e acerta inimigos de longe.
- **Recursos do reino.** Derrube árvores para conseguir madeira, cace ovelhas para conseguir carne (que recupera vida) e recolha o ouro que os inimigos deixam.
- **A mina de ouro.** Use madeira para reconstruir e ativar a mina. Ativa, ela produz ouro sozinha, e mais madeira faz ela trabalhar por mais tempo.
- **O monge.** Por 300 de ouro, ele cura os dois heróis. Por 500, traz de volta quem caiu em combate.
- **Zonas de perigo.** Em certas áreas os inimigos não param de aparecer. Seu contador de abates fica no HUD.
- **O chefe.** No fim do caminho há um chefe com 1000 de vida. As flechas deixam ele atordoado, e só assim a espada consegue feri-lo. Vencer exige usar os dois heróis juntos.

---

## Controles

| Ação | Tecla |
|---|---|
| Andar | `W` `A` `S` `D` |
| Trocar de personagem | `Shift` |
| Ataque (guerreiro) | `K` |
| Contra-ataque (guerreiro) | `L` |
| Defender (guerreiro) | `Ç` (a tecla `;` no teclado americano) |
| Atirar flecha (arqueiro) | Botão esquerdo do mouse |
| Interagir (mina, monge) | `E` |

Também há um [`Tutorial.pdf`](Tutorial.pdf) na raiz do repositório.

---

## Como jogar

### Versão pronta

Na pasta [`Executáveis`](Executáveis) há versões já exportadas:

- **Windows:** `Executáveis/versao_windows/A Última Gurda Real.exe`
- **Linux:** `Executáveis/versao_linux/A Última Gurda Real.x86_64`

### Pelo código-fonte

1. Instale a [Godot 4.5](https://godotengine.org/download) ou mais nova.
2. Abra o arquivo `project.godot` pelo gerenciador de projetos da Godot.
3. Aperte `F5` para rodar.

O projeto usa o renderizador **Forward+**.

---

## Estrutura do projeto

| Pasta | Conteúdo |
|---|---|
| `A Ultima Guarda Real/Personagens` | Guerreiro (`character_base.gd`) e arqueiro, com flecha e braço de mira |
| `A Ultima Guarda Real/Inimigos` | Inimigo base, que persegue e ataca |
| `A Ultima Guarda Real/Interativo` | Mina de ouro, monge, ovelhas e ponte |
| `A Ultima Guarda Real/Coletaveis` | Ouro, madeira e carne |
| `A Ultima Guarda Real/Interface` | HUD com ouro, madeira e abates |
| `A Ultima Guarda Real/boss_cabuloso.gd` | O chefe final |
| `Executáveis` | Versões exportadas para Windows e Linux |

---

## Créditos

- Arte: pacote **Tiny Swords**, da Pixel Frog, além de **Pixel Art Animated Portal** e **mino** (pastas em `A Ultima Guarda Real`).
- Programação e design: [Petronio-Jr](https://github.com/Petronio-Jr).

---

*Feito com Godot. A guarda caiu, mas você ainda está de pé.*
