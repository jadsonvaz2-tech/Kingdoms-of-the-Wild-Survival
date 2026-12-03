## Etapa 3 — refinamento responsivo e pausa
- Em telas estreitas, o título foi alinhado à esquerda e recebeu largura máxima para não disputar espaço com os botões de mochila e menu.
- O status e o HUD foram reposicionados abaixo do cabeçalho; telas muito estreitas usam tipografia e botões compactos.
- Ao abrir mochila ou menu, joystick, corrida, teclas e arraste da câmera são limpos para impedir movimento residual.
- Validação visual e de toque em aparelhos Android/PC permanece pendente; ajustes de CSS ainda precisam ser conferidos em dispositivos reais.

## Etapa 3 — primeira implementação de HUD e menus
- Adicionado HUD responsivo com valores iniciais de vida, fome, sede e energia; os indicadores são apenas visuais nesta etapa e ainda não simulam consumo.
- Adicionada mochila com 12 espaços vazios, sem inventar itens antes da implementação de coleta.
- Adicionado menu adaptável com instruções de controles, retomada e pausa da movimentação.
- Atalhos: I abre a mochila e Escape abre/fecha o menu.
- Testes reais no Chrome Android e desktop continuam pendentes; Etapa 2 permanece sem aprovação final de dispositivo/modelo.

## Etapa 2 — robustez de ponteiros
- Adicionado tratamento de `lostpointercapture` no joystick e no arraste da câmera, limpando o estado quando o navegador ou o sistema cancela a captura de toque.
- Mantidos os testes reais em Chrome Android e desktop como pendência; esta correção não substitui validação em dispositivos.

## Etapa 2 — revisão técnica de movimentação e controles
- Ajustada a altura dos pivôs das pernas para apoiar as botas na superfície do terreno.
- Captura de ponteiro adicionada ao botão de corrida, com liberação segura em pointerup, cancelamento e perda de captura.
- Botão de salto reforçado com captura do ponteiro para toque mais consistente.
- Ao perder foco da janela, teclas, corrida e joystick são limpos para evitar movimento preso.
- A pose aérea recebeu flexão assimétrica dos membros para diferenciar o salto da passada.
- Não foram realizados testes físicos no Chrome Android/desktop nesta sessão; a aprovação de dispositivo continua pendente.

## Etapa 2 — validação e publicação
- Confirmado com sucesso o build e o deploy do GitHub Pages no commit `bd9c376859a815551799c90b58f75ba5d48bbed8`.
- O deploy automatizado duplicado foi limitado a execução manual para evitar concorrência com o fluxo oficial de GitHub Pages.
- Sintaxe JavaScript do módulo validada; testes visuais e de controles em Chrome Android/desktop continuam pendentes.

# Changelog

## Etapa 2 — sobrevivente articulado e animações
- Remodelado o sobrevivente com corpo, cabeça, cabelo, orelhas, olhos, roupa, cinto, alça, mochila, braços e pernas separados.
- Criadas juntas nos ombros e quadris para movimentação independente dos membros.
- Adicionadas animações procedurais de caminhada e corrida, com braços e pernas em oposição.
- Adicionada pose de salto, balanço do tronco e respiração sutil em repouso.
- Preservados joystick circular, câmera livre 360°, alternância de perspectiva e controles anteriores.
- Modelo ainda é procedural/provisório; modelo final e testes em aparelhos continuam pendentes.

## Etapa 2 — proporções e articulações do sobrevivente
- Ajustadas proporções do tronco, cabeça, ombros e pernas para silhueta mais equilibrada.
- Separados cotovelos e joelhos em pivôs próprios para flexão durante caminhada, corrida e salto.
- Refinados balanço lateral do tronco e movimentos sutis da cabeça em repouso.
- Mantidos os controles, joystick circular, câmera livre 360° e alternância de perspectiva.

## Etapa 2 — refinamento visual e interface mobile
- Reorganizado o cabeçalho em duas linhas centralizadas para impedir sobreposição em telas estreitas.
- Reposicionado o botão de perspectiva e ajustados joystick, botões de ação e margens para telas pequenas.
- Remodeladas as copas em agrupamentos menores e irregulares, com galhos mais visíveis.
- Afastadas árvores e arbustos da área inicial para reduzir obstrução imediata da visão.
- Acrescentados detalhes de bolso, costuras, sobrancelhas e alças ao sobrevivente.
- Preservados joystick circular, câmera 360°, controles e animações.

## Etapa 2 — personagem e câmera 3D
- Adicionado personagem humanoide provisório em malha 3D.
- Implementado joystick virtual circular analógico de 360° para toque.
- Implementado movimento 3D relativo à direção da câmera e teclado WASD/setas.
- Câmera acompanha o jogador com visão livre 360° por arraste, incluindo inclinação vertical.
- Adicionada alternância de primeira e terceira pessoa.
- Adicionados comandos básicos de corrida e salto.
- Mantida a selva 3D densa como cenário inicial.
- Pendente: modelo final/animações, testes reais em dispositivos e validação da publicação.

## Reinício do projeto — Etapa 1
- Removida da branch main toda a implementação e documentação anteriores, conforme pedido explícito.
- Redefinido o projeto como jogo 3D real para Chrome, usando Three.js/WebGL.
- Fixado o início do jogo no interior de uma selva densa.
- Definido joystick virtual analógico circular para celular, em substituição às setas.
- Documentada a movimentação em mundo 3D, com câmera acompanhando o personagem e cenário espacial real.
- Recriada a documentação e o roadmap oficial de 30 etapas.
