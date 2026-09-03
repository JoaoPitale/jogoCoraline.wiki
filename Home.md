# Wiki — Run, Coraline!

## 1. Visão geral
Jogo de fuga em corredor (endless/linear runner): a jogadora controla Coraline, correndo e desviando de obstáculos enquanto a mão gigante da Outra Mãe se aproxima por trás. Ao se chocar com obstáculos, ela perde uma de suas 3 vidas. Perder todas as vidas leva à tela de créditos e retorno ao menu.

**Contextualização da história:** entre a fase e as demais telas, exibimos 3 blocos de texto curto resumindo: (1) a descoberta da porta secreta, (2) a sedução do Outro Mundo, (3) a decisão de fugir. Fazemos isso par situar quem não viu o filme do contexto e permitir que se aproveite da experiência completa do jogo.

## 2. Descrição das cenas
- **Menu Inicial**: Logo do jogo sobre fundo azul com silhuetas do túnel. Botões no centro que levam à fase (Iniciar), às configurações ((Configurações) e aos créditos (Créditos).
- **Fase**: HUD com contador de vidas (ícones de coração desenhado), corredor aparentemente infinito que muda de cor dependendo da fase e do progresso, indicador de progresso à esquerda.
- **Creditos**: fundo escuro, caixa de texto com os nomes dos participantes e suas funções, botão "Menu" que retorna ao menu inicial.

## 3. Protótipo visual das cenas

### Menu Inicial
![MenuInicial](https://github.com/JoaoPitale/jogoCoraline/blob/main/1_20260902_215440_0000.png)

### Gameplay 1
![Fase1](https://github.com/JoaoPitale/jogoCoraline/blob/main/3_20260902_215440_0001.png)

### Gameplay 2
![Fase2](https://github.com/JoaoPitale/jogoCoraline/blob/main/4_20260902_215440_0002.png)

### Tela de pausa
![Pausa](https://github.com/JoaoPitale/jogoCoraline/blob/main/5_20260902_215440_0003.png)

### Créditos
![Créditos](https://github.com/JoaoPitale/jogoCoraline/blob/main/8_20260902_215440_0004.png)

## 4. Mecânica de vidas
- A jogadora começa a fase com 3 vidas.
- Ao colidir com um obstáculo, ela perde uma vida e ganha um breve momento de invencibilidade, para não perder várias vidas de uma vez na mesma colisão.
- Quando as vidas chegam a zero, a fase é encerrada e a tela de créditos é exibida.
- Ao final dos créditos, o jogo retorna ao menu inicial, permitindo reiniciar a fase.

## 5. Conceitos aplicados

### 5.1 Input
Movimentação lateral pelo teclado, pulo e uma tecla de pausa.

### 5.2 Colisões
Obstáculos causam dano ao serem tocados, mas não bloqueiam fisicamente a passagem — a jogadora sofre o efeito e continua correndo. As paredes e o chão do corredor delimitam o espaço onde ela pode se mover.

### 5.3 Física
Gravidade natural no pulo e na esquiva, além de obstáculos que caem de forma dinâmica pelo corredor, reforçando a sensação de um ambiente instável do Outro Mundo.

### 5.4 Junções/Joints
Um obstáculo em formato de porta ou alçapão balança sozinho, como um pêndulo, exigindo que a jogadora escolha o momento certo para passar por ele.

### 5.5 Raycast
Usado de duas formas: para confirmar se a jogadora está tocando o chão antes de permitir um novo pulo, e para medir a distância entre a mão perseguidora e a jogadora, deixando a perseguição mais tensa conforme ela se aproxima.

### 5.6 Iluminação
Luzes de diferentes intensidade e cores ao longo do corredor criam uma atmosfera de instabilidade e perigo. Uma luz central fica a frente evidenciando em contrastes os obstáculos 

### 5.7 Orientação a Objetos
Os diferentes obstáculos compartilham um comportamento em comum, mas cada tipo reage de forma própria ao ser tocado pela jogadora. Um sistema central único é responsável por controlar o estado geral do jogo, como a contagem de vidas e a transição entre as telas.

## 6. Créditos e referências
- Baseado em elementos de *Coraline* (2009), Laika Studios — uso educacional, adaptação livre, sem reprodução de diálogos ou trechos do roteiro original
- Equipe: Laura Vargas e João Lucca.