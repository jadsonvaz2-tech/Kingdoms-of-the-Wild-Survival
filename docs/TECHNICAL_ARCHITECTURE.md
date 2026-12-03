# Arquitetura técnica

## Plataforma
Aplicação web servida pelo GitHub Pages, executada no Chrome. Não usar Godot nem exigir instalação de runtime pelo jogador.

## Renderização
Three.js sobre WebGL, com câmera perspectiva, iluminação, sombras otimizadas, materiais PBR quando viável, neblina e geometria 3D real. JavaScript ES modules.

## Organização planejada
- `index.html`: entrada da aplicação.
- `src/main.js`: inicialização da cena e loop de renderização.
- `src/world/`: terreno, biomas, vegetação e geração procedural.
- `src/player/`: personagem, câmera, física e movimento.
- `src/input/`: joystick analógico e teclado.
- `src/ui/`: HUD e menus.
- `assets/`: modelos, texturas, áudio e animações.

## Movimento e mundo
O personagem se desloca no espaço 3D, orientado pela câmera. O joystick entrega vetor analógico normalizado em 360 graus. A câmera acompanha o personagem. O solo e os elementos da selva são objetos 3D posicionados no mundo; o deslocamento aparente da paisagem vem do movimento real da câmera/personagem, com streaming ou reciclagem de setores quando necessário.

## Desempenho
Qualidade escalável para Android, instancing para vegetação repetida, níveis de detalhe, sombras seletivas, carregamento progressivo e controle de memória. Preferir arquivos de assets abaixo de 24 MB.

## Publicação
GitHub Actions publica a raiz do repositório no GitHub Pages. A URL só será anunciada como funcional depois de validada.
