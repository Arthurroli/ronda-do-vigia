# A Ronda do Vigia

Jogo de ação e aventura em 3D que roda direto no navegador. O sino sumiu da capela: pegue o lampião, converse com os moradores da vila, enfrente os vultos e traga a luz de volta.

**▶ Jogar: https://arthurroli.github.io/ronda-do-vigia/**

![Tela inicial: a vila de Natal à noite](captura.jpg)

## Controles

| Ação | Tecla |
|---|---|
| Andar | W A S D |
| Correr | Shift |
| Combo de 3 golpes | J ou clique esquerdo |
| Clarão (luz cheia) | K ou clique direito |
| Investida na corrida | Shift + J |
| Golpe carregado | Segure L |
| Rolar / esquivar | Espaço (após esquiva perfeita, J contra-ataca) |
| Fixar alvo | Q |
| Interagir e conversar | E |
| Missão guiada | T |
| Mapa e missões | M |
| Pausar | Esc |

Feito para computador, com teclado e mouse.

## O que tem

- Vila, cemitério e mina ligados num mapa só, com neve, água e luz de lampião.
- Combate com combo, esquiva perfeita, contra-ataque, golpe carregado e o Clarão do lampião.
- Inimigos de vários tipos e chefes com fases e ataques avisados na tela.
- Missões com moradores, loja de melhorias com fagulhas e progresso salvo no navegador.

## Como foi feito

Um único arquivo HTML com JavaScript e [Three.js](https://threejs.org), sem nenhum arquivo de imagem ou modelo: cenário, personagens, efeitos e interface são gerados por código.

Fiz o jogo com IA generativa: eu dirijo, jogo e aprovo; o **Codex** escreve o código a partir de briefs; o **Claude** escreve os briefs e faz o controle de qualidade com um bot que joga a partida inteira e mede FPS, erros, tempo de luta e mortes.

## Créditos

- [Three.js](https://github.com/mrdoob/three.js) (MIT), carregado do unpkg.
