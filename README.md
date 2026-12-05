# Chess

Protótipo de jogo de xadrez em **3D**, desenvolvido com **Unity e C#**, com foco em um tabuleiro interativo, peças tridimensionais, seleção e movimentação das peças e feedback visual das interações.

<!-- MÍDIA:
- inserir GIF ou vídeo curto em docs/media/chess-gameplay.gif mostrando seleção de peças, indicação de casas e movimentação no tabuleiro 3D.
- inserir captura do tabuleiro completo em docs/media/chess-board.png.
Depois de enviar os arquivos para docs/media/, remova somente os delimitadores HTML que envolvem a galeria abaixo para exibi-la.
-->
<!--
<p align="center">
  <img src="docs/media/chess-gameplay.gif" alt="Demonstração da movimentação das peças de Chess" width="340">
  <img src="docs/media/chess-board.png" alt="Tabuleiro 3D de Chess" width="340">
</p>
-->

## Visão geral

Chess é um projeto Unity que experimenta a representação de um tabuleiro tradicional como um ambiente 3D interativo. A cena contém conjuntos separados de peças brancas e pretas, um tabuleiro tridimensional, efeitos de interação e scripts responsáveis pelo gerenciamento do tabuleiro e das peças.

A cena principal possui referências ao tabuleiro e a **16 peças brancas e 16 peças pretas**, representando a configuração inicial completa das peças de uma partida. fileciteturn50file0

## Jogabilidade e interação

O projeto é organizado em torno de um controlador de tabuleiro interativo. A cena principal contém referências para interação com o mouse, captura de peças, efeitos de movimentação, tabuleiro, os dois conjuntos de peças e um contador de jogadas. fileciteturn49file0

A cena também contém modelos 3D específicos para as peças e o tabuleiro. O repositório inclui recursos FBX para **bispo, cavalo, peão, rei, rainha, torre e tabuleiro**, além de materiais para as peças e efeitos visuais. fileciteturn27file0

Essa organização separa a representação visual do conjunto de xadrez da lógica de jogabilidade, permitindo que a cena Unity e os scripts C# controlem o comportamento interativo das peças.

## Apresentação visual

O projeto utiliza recursos 3D próprios em vez de depender exclusivamente das formas primitivas do Unity. As peças e o tabuleiro estão armazenados como arquivos FBX, enquanto materiais específicos definem as variações das peças e os efeitos de interação. fileciteturn27file0

A cena está configurada com suporte a iluminação pré-calculada e aos sistemas padrão de iluminação do Unity, formando a base visual do tabuleiro como ambiente 3D. fileciteturn49file0

## Tecnologias

- **Unity 2020.3.17f1** — engine e gerenciamento de cenas
- **C#** — programação da jogabilidade e das interações
- **Unity Physics** — interação e comportamento dos objetos
- **Unity UI (uGUI)** — estrutura de interface disponível no projeto
- **TextMeshPro** — sistema de renderização de texto disponível
- **Timeline** — sistema de linha do tempo do Unity
- **Universal Render Pipeline (URP)** — pipeline de renderização configurado
- **Recursos 3D em FBX** — peças e tabuleiro
- **Materiais do Unity** — aparência visual e efeitos de interação

O projeto utiliza Unity **2020.3.17f1**. Sua configuração de pacotes inclui URP 10.6.0, TextMeshPro 3.0.6, Timeline 1.5.6, Unity Test Framework 1.1.27 e uGUI 1.0.0.

## Estrutura do projeto

```text
Chess/
├── Assets/
│   ├── FBX/             # 3D chess pieces and board
│   ├── Materials/       # Piece and environment materials
│   ├── Scenes/          # Unity scenes
│   └── ...              # Scripts, prefabs and other assets
├── BlenderModel/        # 3D modeling resources
├── Packages/            # Unity package configuration
├── ProjectSettings/     # Unity project configuration
└── README.md
```

## Conceitos de desenvolvimento

O projeto demonstra conceitos práticos de desenvolvimento com Unity, incluindo:

- Composição de cenas 3D
- Referências a objetos por meio de componentes do Unity
- Objetos interativos do jogo
- Organização das peças de xadrez
- Interação por meio do mouse
- Feedback de movimentação e captura
- Integração de recursos 3D
- Materiais e efeitos visuais
- Scripts em C# para a lógica de jogabilidade

## Como executar o projeto

- Instale o **Unity 2020.3.17f1**.
- Clone o repositório e abra a pasta principal do projeto no Unity Hub.
- Abra a cena configurada no Unity Editor e execute em Play Mode.

## Situação atual e limitações conhecidas

Protótipo pessoal de desenvolvimento de jogos. O repositório documenta uma implementação experimental de xadrez em 3D e não contempla todas as regras necessárias para um jogo completo. No código atual, o método de tratamento de xeque-mate (`SetMate`) ainda está vazio. Portanto, o projeto deve ser apresentado como um protótipo de mecânicas de xadrez, não como uma aplicação completa e compatível com todas as regras.