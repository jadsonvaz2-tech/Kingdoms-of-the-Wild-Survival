# Arquitetura técnica

## Plataforma
Aplicação web servida pelo GitHub Pages, executada no Chrome. Não usar Godot nem exigir instalação de runtime pelo jogador.

## Renderização
Three.js sobre WebGL, com câmera perspectiva, iluminação, sombras, materiais, neblina e geometria 3D real.

## Organização planejada
- `index.html`: entrada da aplicação, cena 3D e controles atuais.
- `src/world/`: futura separação de terreno, biomas, vegetação e geração procedural.
- `src/player/`: futura separação de personagem, câmera, física e movimento.
- `src/input/`: futura separação do joystick analógico e teclado.
- `src/ui/`: HUD e menus.
- `assets/`: modelos, texturas, áudio e animações.

## Movimento e câmera
O personagem se desloca em coordenadas 3D. O joystick analógico retorna vetor contínuo de 360 graus. A direção do movimento é relativa ao yaw da câmera. A câmera acompanha o personagem, com yaw e pitch livres pelo arraste do ponteiro/toque, perspectiva em primeira ou terceira pessoa. O solo e a vegetação são objetos 3D fixos no mundo, não um fundo 2D rolando.

## Desempenho
Qualidade escalável para Android, instancing para vegetação repetida, níveis de detalhe, sombras seletivas, carregamento progressivo e controle de memória. Preferir arquivos de assets abaixo de 24 MB.

## Publicação
GitHub Actions publica a raiz do repositório no GitHub Pages. A URL só será anunciada como funcional depois de validada.

## Materiais ambientais leves
- O solo e a trilha podem usar CanvasTexture procedural de baixa resolução, gerada localmente para evitar downloads adicionais.
- A água pode usar textura animada por deslocamento de UV; evitar simulação física e reflexos em tempo real em aparelhos móveis.
- Manter texturas pequenas, anisotropia limitada e atualização visual simples para controlar custo de GPU.
