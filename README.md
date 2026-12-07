# Kingdoms of the Wild – Survival

Jogo de sobrevivência medieval em **3D para navegador**, desenvolvido com HTML, CSS, JavaScript e Three.js/WebGL. A experiência é executada no Chrome para PC e Android, sem exigir instalação de uma engine pelo jogador. O projeto não utiliza Godot.

## Plataforma e execução
- Aplicação web servida pelo GitHub Pages.
- Renderização 3D com Three.js, carregado pelo CDN jsDelivr via import map.
- Interface adaptada para mouse/teclado e telas de toque.
- O carregamento do jogo depende de conexão com a internet para obter o módulo Three.js externo.

## Controles atualmente implementados
- Android: joystick virtual analógico circular de 360 graus.
- Câmera livre: arraste a tela para olhar ao redor.
- Alternância entre primeira e terceira pessoa.
- Botões de correr, pular e interagir.
- PC: WASD/setas para mover, Shift para correr, Espaço para pular, V para alternar perspectiva, E para interagir, I para mochila, C para fabricação e Escape para menu.

## Sistemas presentes no protótipo
- Barra superior de ícones para inventário, fabricação, construção, gerenciamento, missões, mapa e menu (nova interface em validação).
- Inventário com 12 espaços e prévia 3D do Ranger, além de cinco posições visuais de equipamento; equipar/remover itens ainda não está implementado.
- Mapa esquemático com posição do jogador, pontos de exploração, territórios e vilas independentes.
- Sobrevivente procedural articulado, com volumes arredondados refinados, detalhes faciais e animações básicas (revisão visual em teste).
- Selva 3D com árvores, arbustos, samambaias, capim e rochas.
- Trilha, clareira, lago, monólito, bússola e coordenadas aproximadas.
- Mochila de 12 espaços e coleta de nós de recursos próximos.
- Fabricação inicial de ferramentas e lança.
- Construção inicial de piso, parede, fogueira e canteiro.
- Agricultura e criação de animais domésticos.
- Missões e territórios reivindicáveis.
- Sete vilas independentes com população, liderança, especialidades, construções, estoques e economia simulada.
- Sistema de reinos e diplomacia mantido como recurso secundário, fora da prioridade imediata.

## Estado real do projeto
O roadmap contém 30 etapas. As etapas 1 a 7 foram anteriormente marcadas como aprovadas, mas o projeto entrou agora em uma **revisão técnica completa desde a Etapa 1**. As marcações antigas de aprovação não dispensam nova verificação do funcionamento real. A Etapa 5, por exemplo, ainda não possui corte direto de árvores nem mineração direta das rochas; esses recursos estão pendentes de implementação e teste.

Nenhuma etapa será considerada validada nesta revisão apenas por haver código relacionado a ela. Cada sistema será inspecionado, testado quando possível e submetido à confirmação do usuário.

## Limitações técnicas já identificadas
- Não há, neste momento, uma suíte automatizada de testes de jogabilidade.
- O módulo Three.js é carregado de um CDN externo; sem acesso a esse serviço o jogo pode não iniciar.
- A versão atual usa modelos e animações procedurais provisórios.
- A compatibilidade de cada alteração precisa ser conferida em navegador desktop e Android.

Consulte [ROADMAP.md](ROADMAP.md) para o escopo e o andamento das 30 etapas e [CHANGELOG.md](CHANGELOG.md) para o histórico de alterações.


## Estado da Etapa 19 — Fauna e ecossistemas
A implementação adiciona veados, javalis, lobos e raposas com comportamento autônomo, avistamento pelo jogador e persistência local. Etapa aprovada pelo usuário após teste no Android.

## Estado da Etapa 20 — Missões
Implementadas três missões de aldeia com aceitação pelos habitantes, objetivos de entrega de recursos, recompensas em moedas, Diário de Missões e salvamento do progresso. Publicada no GitHub Pages, testada no Android e aprovada pelo usuário.


## Etapa 21 — Territórios (aprovada)
O mundo passa a ter três áreas reivindicáveis ligadas à Gruta do Eco, às Ruínas Esquecidas e à Torre da Sentinela. Após fundar a aldeia, aproxime-se do estandarte de cada região e use INTERAGIR para reivindicá-la, pagando 5 madeiras e 3 pedras. O painel TERRITÓRIOS e o HUD mostram o controle; as reivindicações são persistidas no salvamento local. Implementação publicada no GitHub Pages, testada no Android e aprovada pelo usuário com a confirmação: “Funcionou”.


## Estado da Etapa 22 — Reinos
A versão publicada inclui Valedouro, Reino das Cinzas e Reino da Sentinela, com territórios associados, painel de diplomacia, relações, tributos e alianças persistentes. A implementação aguarda teste no Chrome Android e aprovação do usuário.


## Etapa 22 — Gestão da aldeia e sete vilas independentes
O mundo agora inclui sete comunidades independentes além da aldeia do jogador: Pedra Alta, Porto do Carvalho, Vale Verde, Bosque Longo, Campo Dourado, Serra Fria e Lagoa Clara. Cada uma possui liderança, população, capacidade habitacional, especialidade produtiva, construções próprias e estoques separados. As economias simulam produção e consumo em ciclos de jogo ativo, e os dados são persistidos no save local. A implementação está publicada para teste e ainda aguarda confirmação do usuário no Chrome Android.


### HUD e perspectiva
Os indicadores de vida, fome, sede e energia aparecem em uma coluna vertical compacta. A perspectiva da câmera pode ser escolhida por dois ícones separados (primeira pessoa e terceira pessoa), com indicação visual da opção ativa. O rótulo de cenário foi removido da interface principal.


### Refinamento dos ícones
Os ícones do HUD foram centralizados e reduzidos, assim como os ícones da barra superior e da seleção de perspectiva, mantendo áreas de toque confortáveis e o preenchimento dinâmico das necessidades.


### Revisão da Etapa 3 — interface e controles aprovada
A interface foi testada no Chrome Android e aprovada pelo usuário: barra superior, inventário com prévia 3D, painéis, mapa e HUD vertical com ícones compactos. Os cinco espaços de equipamento ainda são visuais; a função de equipar e retirar itens permanece como trabalho futuro.
