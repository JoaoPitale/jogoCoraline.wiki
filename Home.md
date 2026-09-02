# Wiki — Jogo Coraline

## 1. Visão geral
Jogo de fuga em corredor (endless/linear runner): a jogadora controla Coraline, correndo e desviando de obstáculos enquanto a mão gigante da Outra Mãe se aproxima por trás. Ao se chocar com obstáculos, ela perde uma de suas 3 vidas. Perder todas as vidas leva à tela de créditos e retorno ao menu.

**Contextualização da história:** entre a fase e as demais telas, exibimos 3 blocos de texto curto resumindo: (1) a descoberta da porta secreta, (2) a sedução do Outro Mundo, (3) a decisão de fugir. Fazemos isso par situar quem não viu o filme do contexto e permitir que se aproveite da experiência completa do jogo.

## 2. Esboços de cena
*(inserir aqui prints)*
- **MenuInicial**: logo, botão "Jogar", botão "Sair", plano de fundo com silhueta da porta
- **FaseCorredor**: HUD com contador de vidas (ícones de botão, referência ao filme), corredor em perspectiva, mão ao fundo
- **Creditos**: fundo escuro, texto rolante, botão "Menu"

## 3. Descrição das cenas
| Cena | Objetivo | Transição |
|---|---|---|
| MenuInicial | Ponto de entrada | Jogar → FaseCorredor |
| FaseCorredor | Sobreviver/avançar desviando de obstáculos | Vidas = 0 → Creditos |
| Creditos | Encerramento e créditos da equipe | Botão → MenuInicial |

## 4. Mecânica de vidas
- `GameManager` (singleton) guarda `vidasAtuais` (int, iniciado em 3)
- Colisão com obstáculo → `TomarDano()`: reduz 1 vida, ativa 1s de invencibilidade (i-frame), toca feedback visual/sonoro
- `vidasAtuais <= 0` → `GameManager.CarregarCreditos()`
- Reinício: botão em Creditos chama `SceneManager.LoadScene("MenuInicial")` e reseta `vidasAtuais`

## 5. Conceitos técnicos aplicados

### 5.1 Input
`Input.GetAxis("Horizontal")` para movimento lateral, `Input.GetKeyDown(KeyCode.Space)` para pulo, `KeyCode.LeftShift` para dash de esquiva. (Alternativa: novo Input System, se a disciplina exigir.)

### 5.2 Colisões
- Triggers (`OnTriggerEnter`) em obstáculos: aplicam dano sem impedir fisicamente o movimento (permite "atravessar" com efeito de dano, mantendo o ritmo de corrida)
- Colliders sólidos no chão/paredes para limitar a pista

### 5.3 Física
- `Rigidbody` no player: gravidade natural no pulo, `AddForce` no dash
- Obstáculos dinâmicos: destroços que caem do teto usando física (`Rigidbody` + `useGravity`), reforçando a ideia de ambiente instável do Outro Mundo

### 5.4 Junções (Joint)
- `HingeJoint` num obstáculo tipo porta/alçapão que oscila sozinho — a jogadora precisa cronometrar a passagem
- Justificativa pedagógica: demonstra corpo rígido articulado, mesmo em um jogo de corrida

### 5.5 Raycast
- `Physics.Raycast` para baixo: confirma se o player está no chão antes de permitir novo pulo (evita "pulo duplo" indevido)
- Raycast horizontal da mão até o player: usado para ajustar dinamicamente a velocidade de perseguição (tensão crescente conforme a distância diminui)

### 5.6 Iluminação
- Point Lights piscando ao longo do corredor (atmosfera do Outro Mundo se desfazendo)
- Spotlight anexado à mão perseguidora, criando sombra projetada sobre o player — reforça a ameaça visualmente

### 5.7 Orientação a Objetos
- Classe abstrata `Obstaculo` com método virtual `AplicarEfeito(Player p)`
  - `ObstaculoQueda : Obstaculo`
  - `ObstaculoPendulo : Obstaculo`
- Interface `IDano` implementada por `Player`, chamada pelos obstáculos (baixo acoplamento)
- `GameManager` como singleton (`static GameManager Instance`), único responsável pelo estado de vidas e transição de cenas

## 6. Créditos e referências
- Baseado em elementos de *Coraline* (2009), Laika Studios — uso educacional, adaptação livre, sem reprodução de diálogos ou trechos do roteiro original
- Equipe: [nomes]