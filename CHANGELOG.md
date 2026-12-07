## Etapa 4 — refinamento visual naturalista (primeira entrega para teste)
- Inspecionados novamente `index.html`, `ROADMAP.md`, `CHANGELOG.md`, Game Design e arquitetura antes das alterações.
- Adicionadas texturas procedurais leves ao chão da floresta e à trilha, com ruído de cor e pequenos detalhes orgânicos gerados localmente; não dependem de downloads externos.
- Mantidos o traçado, a largura de 2,15 m e as coordenadas da trilha, clareira, lago e monólito.
- Adicionada textura de água com ondulação visual lenta por deslocamento de UV, sem simulação física ou reflexos em tempo real.
- Não foram alteradas árvores, arbustos, samambaias, pedras, pontos de interesse, controles, posição da vila ou salvamento.
- Pendente: validar aparência e desempenho no Chrome Android; a Etapa 4 não está aprovada até o teste do usuário.

## Revisão da interface — barra superior e inventário de equipamento
- Removido o título visual do jogo da tela e substituídos os botões textuais por uma barra superior de ícones: inventário, fabricação, construção, gerenciamento, missões, mapa e menu.
- O inventário mantém os 12 espaços e apresenta uma prévia 3D do Ranger com cinco espaços visuais de equipamento: cabeça, tronco, braços, pernas e pés.
- Fabricação e construção permanecem em painéis separados: receitas manuais em fabricação e estruturas em construção.
- Gerenciamento reúne atalhos para administração da aldeia, armazém, vilas independentes, territórios e reinos.
- Adicionado mapa esquemático com posição do jogador, locais de exploração, territórios e sete vilas independentes.
- Implementação registrada para validação automatizada, publicação e teste visual no Chrome Android. Os slots de equipamento são posições visuais nesta primeira entrega; a lógica de equipar e remover itens será uma implementação própria.

## Revisão da Etapa 3 — HUD de necessidades dinâmico
- Removidas barras e números: o preenchimento dos próprios ícones de vida, fome, sede e energia representa os níveis atuais.
- Fome e sede diminuem gradualmente durante o jogo; energia diminui ao correr e recupera quando o personagem não está correndo.
- Quando fome ou sede chegam a zero, a vida começa a diminuir.
- Qualquer ícone em 5% ou menos pisca como alerta visual.
- Os quatro valores são incluídos no salvamento local e restaurados ao carregar a partida.
- Implementação publicada no repositório; aguardando validação de funcionamento e equilíbrio no Chrome Android.

## Revisão da Etapa 3 — HUD compacto
- Substituídos os rótulos escritos de vida, fome, sede e energia por símbolos visuais (coração, comida, gota d'água e raio).
- Reduzida a largura, o espaçamento e a altura das barras para ocupar menos espaço na tela, preservando os valores numéricos e as barras.
- Alteração publicada para teste visual no Chrome Android; aguardando confirmação do usuário.

## 06/12/2026 — Refinamento visual do sobrevivente
- Suavizadas as formas do tronco, ombros, cabeça, braços e pernas com geometrias arredondadas de maior resolução.
- Substituídos vários acessórios retangulares por volumes curvos; mochila, bolsos, cinto e botas receberam silhuetas mais orgânicas.
- Reforçados os detalhes do rosto com olhos, sobrancelhas e barba curta.
- Alteração publicada para teste no Chrome Android; aguardando avaliação do usuário.

## 06/12/2026 — Revisão da Etapa 2
- Ajustada a câmera isométrica: reduzido o recuo horizontal de 11,5 para 9,5 e a altura de 11,5 para 7,5, deixando o enquadramento mais baixo e próximo por trás do personagem.
- Alteração aguardando validação do usuário no Chrome Android.

## Etapa 22 — Gestão da aldeia e sete vilas independentes (implementação publicada para teste)
- Reformulada a direção do projeto para priorizar construção e gerenciamento de cidade medieval; o sistema de reinos e diplomacia fica em segundo plano, sem ser apagado.
- Criadas sete vilas independentes com nomes, líderes, posições, especialidades, populações e capacidades próprias.
- Construídos núcleos 3D com salão central, seis casas/edifícios de apoio, horta, cercas e estandartes.
- Adicionados dois moradores visíveis por comunidade, com movimentação autônoma; a população total é simulada separadamente.
- Cada vila mantém estoques e tesouraria próprios. A cada 60 segundos de jogo ativo, produção e consumo são atualizados; o crescimento depende de alimentos e moradias disponíveis.
- Criado o painel VILAS INDEPENDENTES com liderança, população, localização, especialidade, condição, estoques e produção.
- O HUD de exploração identifica a vila quando o jogador se aproxima.
- Os dados das sete comunidades são salvos no campo opcional `settlements`, sem alterar a versão 1 do save e mantendo compatibilidade com partidas anteriores.
- Aguardando validação automatizada, publicação e teste no Chrome Android; etapa não aprovada até confirmação do usuário.

## Etapa 20 — primeira implementação de missões
- Criadas três tarefas de aldeia: Lia solicita 3 frutas silvestres para a horta (6 moedas); Bento solicita 5 madeiras para reforçar construções (8 moedas); Rosa solicita 4 fibras vegetais para materiais de trabalho (7 moedas).
- Cada missão pode ser aceita uma única vez, acompanhada no Diário de Missões e concluída pela entrega dos recursos exigidos.
- A conclusão consome os itens, credita a recompensa na carteira individual e aumenta o relacionamento com o habitante que solicitou a tarefa.
- Adicionado acesso ao Diário de Missões pelo menu e exibição da missão individual no painel de relacionamento de cada habitante.
- Estados das missões são incluídos no salvamento local; partidas antigas recebem os três estados como disponíveis.
- GitHub Actions validou a sintaxe e publicou a versão no GitHub Pages com sucesso (workflow 47686065631). Aguardando teste real no Android. Etapa 20 permanece em andamento.

## Etapa 19 — Fauna e ecossistemas aprovada
- O usuário testou a versão publicada no Android e confirmou: “Td certo”.
- Registrada a aprovação da fauna selvagem: veados, javalis, lobos e raposas, seus comportamentos, avistamentos e contador de espécies.
- Etapa 19 oficialmente concluída e aprovada. Próxima etapa do roadmap: Etapa 20 — Missões.

## Etapa 19 — Fauna e ecossistemas (implementação para teste)
- Adicionadas quatro espécies selvagens em modelos 3D procedurais: veados, javalis, lobos e raposas.
- Animais circulam em áreas próprias, descansam, veados/javalis/raposas fogem da aproximação do jogador e lobos observam à distância sem iniciar combate (reservado para etapa futura).
- A aproximação permite registrar avistamentos; o HUD mostra o progresso de descoberta das quatro espécies.
- Posições dos animais e espécies avistadas são preservadas no salvamento local.
- Pendente: validação automatizada, publicação e teste no Android; etapa ainda não aprovada.

## Correção da Etapa 18 — afastamento das ruínas da aldeia
- Identificada sobreposição entre as ruínas em coordenadas fixas e o local escolhido pelo jogador para fundar a aldeia.
- Implementado reposicionamento automático das ruínas após a fundação, selecionando uma área distante do Centro da aldeia e dos demais marcos; as construções do jogador não são movidas.
- GitHub Actions validou a sintaxe do módulo JavaScript e os elementos essenciais do HTML; deploy do GitHub Pages concluído com sucesso em 06/12/2026.
- Usuário testou no Android o desempenho, o afastamento das ruínas da aldeia e a leitura visual dos três novos locais; confirmou: “Td certo”.
- Etapa 18 concluída e aprovada pelo usuário.

## Etapa 18 — Exploração avançada (implementação para teste)
- Adicionados três pontos de interesse 3D: Gruta do Eco, Ruínas Esquecidas e Torre da Sentinela.
- O HUD identifica a região ao se aproximar e exibe aviso de novo local descoberto durante a sessão.
- Validação automatizada, deploy e teste visual no Android aprovados pelo usuário.
- Etapa 18 concluída e aprovada.

# Changelog

## Etapa 16 — economia básica (aprovada)
- Criada tesouraria comunitária com saldo próprio de moedas da aldeia.
- Adicionada conversão de recursos do armazém em moeda, com valores fixos iniciais: madeira vale 2 moedas; fibra vegetal e fruta silvestre valem 1 moeda cada.
- Incluídas opções para converter 1 ou 5 unidades por operação; os materiais são descontados do estoque comunitário e as moedas são creditadas na tesouraria.
- O painel de administração agora exibe o saldo de moedas e os valores de conversão.
- O saldo é incluído no salvamento local e restaurado ao carregar a partida.
- Usuário testou no Android as conversões, a atualização do saldo e a persistência após recarregar o jogo; confirmou: “Funcionou”.
- Etapa 16 concluída e aprovada pelo usuário.

## Etapa 15 — administração da aldeia (aprovada)
- Usuário testou no Android e confirmou: “Funcionou”.
- Etapa 15 aprovada: painel de administração do armazém, depósitos e retiradas de recursos entre mochila e estoque comunitário.

## Etapa 15 — administração da aldeia (implementação para teste)
- Adicionado painel de administração do armazém comunitário dentro do desenvolvimento da aldeia.
- O painel mostra habitantes, trabalhadores e estoque de madeira, fibra vegetal e frutas silvestres.
- Adicionadas transferências de 1 ou 5 unidades entre mochila e armazém, nos dois sentidos.
- As transferências respeitam estoque máximo de 99 por recurso, disponibilidade e capacidade da mochila; o progresso é salvo imediatamente.
- Pendente: validação no Android e aprovação do usuário. Etapa 15 permanece em teste.

## Etapa 14 — relações sociais concluída e aprovada
- Usuário testou no Android a tela de relacionamento, as ações sociais e a correção da movimentação dos habitantes; confirmou: “Tudo certo”.
- A rotina dos habitantes alternando entre trabalho, descanso e caminhada, inclusive após interações sociais, fica aprovada.
- Etapa 14 marcada como concluída no roadmap.
- Próxima etapa: Etapa 15 — Administração da aldeia; iniciar somente quando o usuário disser “Continua”.

- Correção de rotina: ciclos de trabalho, descanso e caminhada agora alternam com destinos explícitos; ao terminar uma interação social, o habitante retoma o estado anterior sem perder o destino. Aguardando novo teste Android.
## Etapa 14 — Relações sociais (implementação para teste)
- Adicionada tela individual de relacionamento para Lia, Bento e Rosa.
- Ações sociais: conversar (+3), perguntar sobre a aldeia (+2), elogiar (+3) e presentear com fruta silvestre (+8; consome 1 unidade).
- Relacionamento limitado a 100 pontos, com faixas de vínculo exibidas no painel.
- Intervalo de 12 segundos entre ações sociais para evitar repetição contínua.
- Pontuação incluída no salvamento local; profissões e rotinas existentes preservadas.
- Aguardando validação automatizada/deploy, teste Android e aprovação do usuário.

## Etapa 13 — IA e rotinas concluída e aprovada
- Usuário testou no Android e confirmou: “Funcionou”.
- Rotinas de trabalho, caminhadas, descanso e reação à aproximação do jogador aprovadas.
- Persistência das rotinas e compatibilidade com profissões/produção da aldeia aprovadas.
- Etapa 13 marcada como concluída no roadmap.
- Próxima etapa: Etapa 14 — Relações sociais; iniciar somente quando o usuário disser “Continua”.

## Etapa 13 — IA e rotinas (implementação para teste)
- Os habitantes agora alternam entre trabalho, caminhadas curtas e descanso, em ciclos autônomos.
- Aldeões com profissão deslocam-se para pontos de trabalho próximos à aldeia; a produção continua no ritmo aprovado na Etapa 12.
- Habitantes sem profissão exploram a área próxima à aldeia e fazem pausas.
- Ao perceber o jogador por perto, cada habitante interrompe brevemente a rotina e se vira em sua direção.
- Estado da rotina e temporizador são preservados no salvamento local.
- Commit inicial com erro de integração: `1442b745039c71359337b0756cb6d3d28d514dd9`.
- Corrigida a substituição do bloco de IA sem alterar os sistemas anteriores; commit de correção: `c948a06a60b7aafec591272230e07bd3a118f33a`.
- GitHub Actions: execução 47631534472 iniciada para validar sintaxe e publicar; resultado ainda pendente.
- Pendente: testar no Android e receber aprovação do usuário. Etapa 13 permanece em andamento.

## Etapa 12 — Profissões concluída e aprovada
- Usuário testou a implementação no Android e confirmou: “Funcionou”.
- Atribuição e remoção de profissões, produção passiva, estoque da aldeia e persistência foram aprovados pelo usuário.
- Etapa 12 marcada como concluída no roadmap.
- Próxima etapa: Etapa 13 — IA e rotinas; iniciar somente quando o usuário disser “Continua”.

## Etapa 12 — Profissões (implementação para teste)
- Adicionada atribuição e remoção de profissão ao interagir com Lia, Bento ou Rosa.
- Profissões iniciais: Agricultor (frutas silvestres), Lenhador (madeira) e Coletor (fibra).
- Cada trabalhador gera 1 unidade do recurso correspondente a cada 30 segundos de jogo ativo; o estoque da aldeia limita cada recurso a 99 unidades.
- O painel de profissões mostra a função atual; o painel de desenvolvimento mostra profissões e estoque.
- Profissões, progresso de trabalho e estoque são incluídos no salvamento local.
- Commit do jogo: `2bff87f6155d3c2f70e266040401666082e4364f`.
- Aguardando testes e aprovação do usuário no Android; etapa não aprovada.

## Etapa 11 — Habitantes concluída e aprovada
- O usuário confirmou explicitamente: “Etapa 11 concluída”.
- Etapa 11 marcada como concluída e aprovada no roadmap.
- Três habitantes 3D (Lia, Bento e Rosa), circulação autônoma, interação por INTERAGIR/E e contagem no painel da aldeia permanecem registrados como entregues.
- Próxima etapa disponível: Etapa 12 — Profissões; iniciar somente quando o usuário disser “Continua”.

## Correção transversal — salvamento local do progresso (teste Android aprovado)
- Usuário testou a restauração do progresso no Android e confirmou: “Tudo certo”.
- Salvamento automático, restauração e salvamento manual aprovados no teste informado.
- Pendente: testar NOVO JOGO e confirmar a exclusão do progresso após confirmação.
- A aprovação desta correção não aprova nem encerra a Etapa 11 — Habitantes.

## Correção transversal — salvamento local do progresso
- Adicionado sistema de save versionado em `localStorage`, sem conta ou servidor.
- O save registra inventário, posição e orientação do jogador, nós de recursos coletados, resistência/estado de árvores e rochas, construções e rotações, plantações e progresso de crescimento, estado/posição/produção dos animais e fundação da aldeia com habitantes.
- O jogo tenta restaurar automaticamente o save ao iniciar.
- Salvamento automático a cada 10 segundos e no evento `pagehide`.
- Menu recebeu SALVAR AGORA e NOVO JOGO com confirmação antes de apagar o save.
- Commits: `4280e9cf427582049a0ba06326bdc4826f1beafc` (primeira implementação) e `5a6dad05588055a43c6ad3b1c61b0dd1bfc895ce` (ajustes de ações do menu e rotação das construções).
- Pendente: confirmar workflow/deploy e validar persistência real no Android. Etapa 11 continua aguardando teste e aprovação.

## Etapa 11 — primeira implementação de habitantes
- Ao construir o Centro da aldeia, chegam três habitantes com modelos 3D e nomes próprios: Lia, Bento e Rosa.
- Os habitantes circulam autonomamente em uma pequena área ao redor do Centro, alternando caminhadas e pausas.
- O jogador pode se aproximar e usar INTERAGIR no Android ou E no PC para conversar; cada habitante apresenta falas próprias.
- O painel DESENVOLVIMENTO DA ALDEIA passa a mostrar a população atual.
- Commit do código: `d6e4cc27425d84be3b852d7a49ca703371e3dbd0`.
- Pendente: validação automatizada, confirmação do deploy e teste Android. Etapa 11 permanece em andamento e não aprovada.

## Etapa 10 — desenvolvimento da aldeia aprovado (05/12/2026)
- Usuário testou a implementação no Android e confirmou: “Td certo”.
- Registrada a aprovação do Centro da aldeia, consumo de materiais, painel de progresso, contagem de estruturas e evolução dos níveis.
- Etapa 10 concluída e aprovada. Próxima etapa: Etapa 11 — Habitantes; iniciar somente quando o usuário disser “Continua”.

## Etapa 10 — primeira implementação do desenvolvimento da aldeia
- Adicionada receita do Centro da aldeia (10 madeiras, 6 pedras e 4 fibras) ao menu de construção.
- Criado modelo 3D do centro com plataforma, pilares, telhado e estandarte.
- Estruturas colocadas durante a sessão são contabilizadas para o desenvolvimento da aldeia.
- Adicionado painel DESENVOLVIMENTO DA ALDEIA ao menu, mostrando nível, estruturas de apoio e próximo objetivo.
- Progressão inicial: Acampamento; Aldeia fundada (centro); Pequeno povoado (centro + 3 estruturas de apoio); Aldeia estabelecida (centro + 7 estruturas de apoio).
- O painel permite abrir a construção diretamente para continuar expandindo o assentamento.
- Commit do código: `cdab2db9e10ee032cfefe0b3cad53827ed5a9e62`.
- Pendente: validação automatizada, confirmação do deploy e teste Android. Etapa 10 permanece em andamento e não aprovada.

## Etapa 9 — animais domésticos aprovados
- Usuário testou a versão publicada no Android e confirmou: “Td certo”.
- Registrada a aprovação da implementação de galinhas e cabra, domesticação com frutas silvestres, acompanhamento do jogador, produção de ovos/leite e coleta integrada à mochila.
- Etapa 9 — Animais domésticos — concluída e aprovada.
- Próxima etapa do roadmap: Etapa 10 — Desenvolvimento da aldeia; iniciar somente quando o usuário disser “Continua”.

## Etapa 9 — primeira implementação de animais domésticos
- Adicionadas duas galinhas e uma cabra 3D perto da área inicial.
- Animais ainda não domesticados circulam pela área de origem; depois de domesticados, acompanham o jogador quando ele se afasta.
- A domesticação consome 1 fruta silvestre por animal, por meio do botão INTERAGIR no Android ou tecla E no PC.
- Galinhas domesticadas produzem ovos e cabras domesticadas produzem leite após temporizadores de jogo ativo; os produtos são recolhidos por interação e entram na mochila.
- Adicionada indicação contextual de alimentação, domesticação, produção e coleta. A mochila cheia impede recolher o produto sem removê-lo do animal.
- Commit do código: `c4074bb5cab04c8d3ef1c671ec0a855b0239e7de`.
- Pendente: validação automatizada, confirmação do deploy e teste no Android. Etapa 9 permanece em andamento e não aprovada.

## Etapa 8 — agricultura aprovada (05/12/2026)
- Usuário confirmou “Td certo” após testar no Android.
- A interação direta com o canteiro funciona pelo botão INTERAGIR/tecla E, sem abrir a mochila: plantar, receber indicação durante o crescimento e colher quando maduro.
- Etapa 8 — Agricultura — registrada como concluída e aprovada.
- A próxima etapa só começa quando o usuário disser “Continua”.

## Etapa 8 — interação direta com canteiros (05/12/2026)
- O botão INTERAGIR no Android e a tecla E no PC agora detectam o canteiro próximo.
- Canteiro vazio: planta uma semente; cultivo em crescimento: informa que ainda precisa amadurecer; cultivo maduro: colhe as frutas e a semente.
- O jogador não precisa abrir a mochila para plantar ou colher. A mochila continua necessária apenas para preparar sementes e consultar itens.
- Aguardando publicação e teste no Android; Etapa 8 permanece em validação.

## Etapa 8 — revisão técnica da agricultura (05/12/2026)
- Corrigido o relógio do cultivo: os 45 segundos de crescimento contam apenas durante o jogo ativo e ficam pausados quando menus/telas pausam a partida.
- Corrigida a verificação de espaço na mochila para validar a recompensa completa da colheita (3 frutas silvestres e 1 semente) antes de remover o cultivo.
- Mantido o fluxo de canteiro construível (4 madeiras + 2 fibras), troca de 2 fibras por 2 sementes, plantio de 1 semente e colheita de 3 frutas + 1 semente.
- Etapa 8 segue pendente de teste no Android e aprovação explícita do usuário.

## Etapa 7 — aprovação final da construção (05/12/2026)
- Usuário confirmou: “Td certo” após os ajustes da construção.
- A parede agora encaixa automaticamente nas bordas da fundação, com orientação ajustada.
- Adicionado botão CANCELAR para remover a prévia sem gastar materiais.
- Interface de construção simplificada para liberar a visão do terreno; joystick movimenta a prévia sem mover o personagem.
- Etapa 7 — Construção — registrada como concluída e aprovada. Próxima etapa somente quando o usuário solicitar “Continua”.

## Etapa 7 — prévia pelo joystick e snap de construção (05/12/2026)
- Alterado o posicionamento: a prévia nasce à frente do sobrevivente e é movimentada pelo joystick, em relação à orientação da câmera.
- Durante a construção, o joystick movimenta somente a prévia; o personagem permanece parado.
- Aplicado snap de 2 metros nos eixos X/Z para alinhar pisos, paredes, fogueiras e canteiros à mesma grade.
- A estrutura definitiva usa a posição ajustada da prévia; toque no terreno confirma e ESC cancela no PC.
- Aguardando validação automatizada/deploy e teste Android. Etapa 7 permanece em validação.

## Etapa 7 — correção da prévia de construção (05/12/2026)
- Na auditoria do código, identificada divergência: a prévia translúcida acompanhava uma posição à frente do personagem, mas a estrutura final era colocada no ponto do toque/clique.
- Corrigido o acompanhamento da prévia para usar o mesmo ponto do terreno calculado para a colocação, inclusive ao mover o dedo ou ponteiro.
- Durante o modo de construção, o toque/clique deixa de girar a câmera; o toque confirma a posição indicada.
- A aprovação histórica da Etapa 7 foi preservada. A revisão atual aguarda publicação e teste no Android para nova validação.

## Etapa 6 — aprovação após teste Android
- O usuário confirmou “Td certo” após testar a fabricação no Android, incluindo as receitas, o consumo de materiais e o armazenamento na mochila.
- A correção que simula o espaço liberado pelo consumo dos ingredientes fica validada no teste real.
- Etapa 6 concluída e aprovada. Próxima etapa do roadmap: Etapa 7 — Construção.

## Etapa 6 — correção da capacidade da mochila na fabricação
- Ajustada a verificação de espaço para simular primeiro o consumo dos ingredientes da receita.
- A fabricação agora pode ser liberada quando os próprios materiais consumidos deixam um espaço disponível na mochila.
- A interface e a validação final da fabricação usam a mesma simulação, evitando botão indevidamente bloqueado.
- Pendente: revalidar no Android as três receitas, o consumo dos materiais, o armazenamento e a interface. Etapa 6 permanece em validação.

## Etapa 5 — aprovação após teste Android
- O usuário confirmou “Td certo” após testar a versão publicada no Android.
- Registrada a aprovação da coleta de recursos, incluindo fibras adicionais, madeira, pedra, corte de árvores, mineração de rochas e integração com a mochila.
- Etapa 5 concluída e aprovada. Próxima etapa do roadmap: Etapa 6 — Fabricação.

## Etapa 5 — distribuição ampliada de recursos
- Adicionados 42 pontos extras de fibra vegetal espalhados pela mata, além dos pontos iniciais.
- Adicionados também 10 pontos extras de madeira e 10 de pedra para diversificar a coleta durante a exploração.
- Aplicado espaçamento mínimo entre os novos pontos e mantidas livres as áreas da trilha, clareira, lago e monólito.
- Pendente: validação visual, distribuição, alcance de coleta e desempenho no Android. Etapa 5 continua aguardando aprovação do usuário.

## Etapa 5 — corte de árvores e mineração de rochas
- Registradas as árvores geradas na mata como alvos de coleta direta; cada árvore exige machado de pedra e recebe golpes antes de cair, concedendo madeira.
- Registradas as rochas maiores como alvos de mineração; cada rocha exige picareta de pedra e recebe golpes antes de quebrar, concedendo pedra.
- Integrada a seleção do recurso interativo mais próximo ao botão INTERAGIR no Android e à tecla E no PC.
- Adicionados feedbacks de proximidade, ferramenta necessária, resistência restante e conclusão da coleta.
- Corrigida a validação de capacidade do inventário antes de adicionar recursos, para impedir perda parcial de materiais com a mochila cheia.
- Aguardando execução do GitHub Actions e teste real no Android. Etapa 5 permanece pendente de aprovação do usuário.

## Etapa 4 — aprovação após teste Android
- O usuário confirmou “Td certo” após testar a trilha, clareira, lago, monólito, navegação e desempenho no Android.
- A distribuição de vegetação que preserva o corredor da trilha e as áreas dos marcos fica validada no teste real.
- Etapa 4 marcada como concluída e aprovada novamente.

## Etapa 4 — preservação de áreas de exploração
- Auditada a geração procedural de árvores, arbustos, capim e samambaias em relação à trilha, clareira, lago e monólito.
- Alterada a distribuição para rejeitar posições de vegetação que invadam o corredor da trilha e as áreas de leitura dos marcos geográficos.
- Ajustada a verificação do ponto exato de colocação do capim para usar as mesmas coordenadas no teste e na criação.
- Pendente: publicação e teste no Android para confirmar leitura visual, navegação e desempenho. Etapa 4 permanece em revisão.

## Etapa 3 — aprovação após testes Android
- O usuário confirmou “Td certo” após testar mochila, painéis, rolagem, menu e pausa/retomada no Android.
- A correção de rolagem dos painéis móveis fica validada no teste real.
- Etapa 3 marcada como concluída e aprovada.

## Etapa 3 — revisão de interface para Android
- Revisados no código HUD estático de vida/fome/sede/energia, inventário de 12 espaços, menu, pausa e navegação para fabricação, construção e agricultura.
- Identificado que o bloqueio global de gestos de toque poderia impedir a rolagem de painéis altos em telas móveis.
- Removido o bloqueio global de gestos do documento e aplicado rolagem vertical controlada aos painéis, mantendo os controles do jogo com suas próprias áreas de toque.
- Pendente: publicar e testar no Android abertura/fechamento, rolagem, pausa e retomada. A Etapa 3 permanece em revisão.

## Etapa 2 — aprovação após testes Android
- O usuário confirmou “Tudo certo” após testar no Android a movimentação, corrida, salto, rotação da câmera e retorno após alternar de aplicativo/bloquear a tela.
- A correção que limpa joystick, corrida, câmera e entradas ao perder visibilidade/foco fica validada no teste real.
- Etapa 2 marcada como concluída e aprovada para o escopo atual. Testes em PC ficam para uma rodada futura.

## Etapa 2 — revisão de controles para Android
- Revisados no código o personagem 3D articulado, joystick analógico, movimento relativo à câmera, câmera livre, alternância de perspectiva, corrida, salto e animações.
- Reforçada a limpeza de entradas quando o documento perde visibilidade, recebe `blur` ou inicia `pagehide`, para evitar joystick/corrida/câmera presos ao alternar de aplicativo ou bloquear a tela.
- Aguardando novo teste do usuário no Android para validar movimento, corrida, salto, câmera e retorno após alternar/bloquear o aparelho. Etapa 2 permanece em revisão.

## Etapa 1 — aprovada no Android
- Usuário confirmou que a versão publicada abriu normalmente no celular, com tela e controles funcionando.
- GitHub Actions concluiu com sucesso a validação automatizada do módulo JavaScript e a publicação no GitHub Pages.
- Etapa 1 marcada como concluída e aprovada para o escopo atual. Testes de cenários de falha e compatibilidade com PC ficam para uma rodada futura, conforme combinado.

## Etapa 1 — fallback de carregamento do Three.js
- Substituída a importação única via import map por carregamento dinâmico com tentativa primária no jsDelivr e alternativa no unpkg, mantendo a mesma versão 0.170.0.
- Se os dois servidores falharem, o jogo mostra uma mensagem específica e permite tentar novamente.
- Pendente: aguardar validação automatizada/deploy e testar o fluxo real em Android e PC.

## Etapa 1 — reforço de inicialização e validação automatizada
- Adicionada tela de erro com instruções e botão de nova tentativa para falhas de WebGL 2, carregamento de scripts e rejeições não tratadas.
- Pipeline do GitHub Actions agora roda em push para `main` e valida a sintaxe do módulo principal com `node --check`, além de conferir elementos essenciais do HTML antes do deploy.
- Publicação com a nova validação concluída com sucesso no commit `c289a155827d83eb7cbcdb64f23bafda34a31d01`.
- Ainda pendente: avaliar alternativa local ou CDN secundário para indisponibilidade do jsDelivr e realizar teste real em Android e PC. Etapa 1 continua em revisão.

## Auditoria geral iniciada — Etapa 1

- Iniciada a revisão sequencial das 30 etapas a pedido do usuário; as aprovações anteriores passam a ser tratadas como histórico, sujeitas à nova verificação funcional.
- Inspecionados o código principal, o roadmap, o README e o fluxo de publicação.
- Confirmada a base HTML/CSS/JavaScript com Three.js/WebGL e publicação pelo GitHub Pages.
- Identificada dependência do CDN jsDelivr para carregar o Three.js, ausência de suíte automatizada de testes e necessidade de fallback visível para falha de carregamento/WebGL.
- Atualizado o README para refletir o estado real do protótipo e as limitações conhecidas.
- Atualizado o ROADMAP com critérios de auditoria e reabertura técnica da Etapa 5: os troncos e agrupamentos de pedras coletáveis são nós separados; cortar árvores com machado e minerar rochas com picareta ainda não estão implementados.
- A Etapa 1 permanece em revisão até a implementação e validação dos itens de robustez listados no roadmap. Nenhuma nova etapa foi iniciada.

## Etapa 8 — primeira implementação de agricultura
- Adicionado canteiro de cultivo ao menu CONSTRUIR, com custo de 4 madeiras e 2 fibras; o canteiro usa o mesmo sistema de prévia e posicionamento da construção.
- Adicionada tela AGRICULTURA acessível pela mochila.
- Implementada troca de 2 fibras vegetais por 2 sementes, plantio no canteiro vazio mais próximo e crescimento visual em 45 segundos de tempo de jogo.
- A colheita de um cultivo maduro adiciona 3 frutas silvestres e 1 semente à mochila de 12 espaços.
- Pendente: testar canteiro, plantio, crescimento e colheita no Chrome Android e desktop. Etapa 8 permanece em andamento.

## Etapa 7 — aprovação do usuário
- O usuário confirmou a aprovação da Etapa 7 — Construção.
- A implementação de piso de madeira, parede de madeira, fogueira de pedras, prévia e posicionamento no terreno fica registrada como aprovada.
- O GitHub Actions confirmou o deploy da implementação no commit `cedf2c43c94fdb439adf4254d132e9e74eb5b62e` com conclusão `success` (execução 47555842996).
- Etapa 7 concluída. Iniciada a Etapa 8 — Agricultura, preservando as funcionalidades anteriores.

## Etapa 7 — início da construção
- O usuário aprovou a Etapa 6 — Fabricação; aprovação registrada e etapa concluída.
- Iniciado o sistema de construção com três estruturas: piso de madeira (4 madeiras), parede de madeira (3 madeiras e 1 fibra) e fogueira de pedras (4 pedras).
- Criado menu CONSTRUIR com custos e bloqueio de receitas sem materiais suficientes.
- Implementada prévia translúcida da estrutura e posicionamento por toque no Android ou clique no PC; os materiais são consumidos ao confirmar a colocação.
- Pendente: teste real no Chrome Android e desktop; Etapa 7 permanece em andamento.

## Etapa 6 — deploy confirmado
- GitHub Actions confirmou a publicação do commit `ec7fae3855f24a704220dac6aa5f0f8d77fa9369` com conclusão `success` (execução 47555372760).
- A versão da fabricação está publicada no GitHub Pages.
- A etapa continua aguardando teste real do usuário para validar as três receitas, o consumo de materiais, o armazenamento e os controles no Android/desktop.

## Etapa 6 — primeira implementação de fabricação
- Adicionadas três receitas iniciais: machado de pedra, picareta de pedra e lança simples.
- A tela de fabricação informa os ingredientes exigidos e a quantidade disponível na mochila.
- A fabricação só é habilitada quando há materiais suficientes e espaço para guardar o item.
- Ao fabricar, os ingredientes são consumidos e o item produzido é adicionado ao inventário.
- A fabricação pode ser aberta pelo botão dentro da mochila ou pela tecla C no PC; o painel também permite voltar à mochila.
- Pendente: validar as receitas, o consumo e a interface em testes reais no Chrome Android e desktop.

## Etapa 5 — aprovação do usuário
- Após a correção da tela 3D em branco e a atualização da versão publicada, o usuário confirmou: “Aprovada”.
- A implementação inicial de coleta de madeira, pedra e fibra vegetal e a mochila funcional de 12 espaços ficam registradas como aprovadas.
- Etapa 5 concluída. Próxima etapa do roadmap: Etapa 6 — Fabricação.

## Correção urgente — tela 3D em branco na Etapa 5
- Identificado erro de sintaxe JavaScript causado por sequências `\\n` literais inseridas no HTML e no loop de atualização.
- Substituídas as sequências escapadas por quebras de linha reais, removendo também o texto `\\n` que aparecia na tela.
- A correção foi enviada para `main`; aguardando confirmação do novo deploy e reteste no Chrome Android.

## Etapa 5 — primeira implementação de coleta e recursos
- Criados pontos visuais de coleta de madeira, pedra e fibra vegetal próximos à área inicial e em pontos próximos da mata.
- Implementada coleta por proximidade: o jogador se aproxima e usa INTERAGIR no Android ou a tecla E no PC.
- Cada coleta adiciona unidades do recurso à mochila; os nós coletados desaparecem do cenário.
- A mochila agora exibe os recursos e suas quantidades, com 12 espaços e pilhas de até 20 unidades por espaço.
- Atualizadas as instruções do menu para incluir o comando de coleta.
- Pendente: teste real no Chrome Android e desktop, inclusive comportamento da mochila cheia.

## Etapa 4 — aprovação do usuário
- O usuário testou as correções de exploração e confirmou: “Aprovado”.
- A trilha, clareira, lago, monólito destacado, bússola, coordenadas e enquadramento elevado da câmera em terceira pessoa ficam registrados como aprovados.
- Etapa 4 concluída; próxima etapa do roadmap: Etapa 5 — Coleta e recursos.

## Etapa 4 — ajustes após feedback de exploração
- Reposicionado o monólito para a borda da clareira, próximo ao percurso principal, em vez de deixá-lo isolado do outro lado do cenário.
- Aumentados altura, espessura e contraste da pedra; adicionados base e aro de destaque para facilitar sua identificação à distância.
- Atualizada a indicação de proximidade e o nome contextual da região para “Monólito Antigo”.
- Elevada ligeiramente a câmera em terceira pessoa e ajustado o ponto de mira para manter melhor enquadramento do sobrevivente.
- Pendente: confirmar com o usuário a localização do monólito e o novo ângulo no Chrome Android/desktop.

## Etapa 4 — início da exploração do mundo
- Revisados o código atual e o roadmap antes da expansão; os sistemas das Etapas 1, 2 e 3 foram preservados.
- Adicionada trilha visual pelo terreno até uma clareira para orientar a exploração.
- Criados lago e monólito de pedra como referências geográficas visíveis, sem introduzir coleta ou interação antecipada.
- Adicionado HUD de exploração com bússola, coordenadas aproximadas e nome contextual da região.
- Incluída indicação visual ao se aproximar do marco de pedra.
- Pendente: teste real de navegação, legibilidade e desempenho no Chrome Android e desktop.

## Etapa 3 — testes reais aprovados pelo usuário
- O usuário informou que testou e aprovou a interface da Etapa 3.
- HUD, mochila com 12 espaços visuais e menu responsivo ficam registrados como aprovados nos testes realizados pelo usuário em Android e PC.
- A integração dos indicadores com sistemas reais de sobrevivência e a inclusão de itens reais na mochila continuam reservadas às etapas de mecânicas correspondentes.

## Etapa 2 — testes reais aprovados pelo usuário
- O usuário informou que testou e aprovou a Etapa 2 no Android e no PC.
- A implementação atual do sobrevivente, joystick, câmera, corrida e salto fica registrada como aprovada.
- A substituição futura do personagem procedural por um modelo final com malha/rig profissional permanece como refinamento visual pendente, sem invalidar a aprovação da implementação atual.

## Etapa 3 — refinamento responsivo e pausa
- Em telas estreitas, o título foi alinhado à esquerda e recebeu largura máxima para não disputar espaço com os botões de mochila e menu.
- O status e o HUD foram reposicionados abaixo do cabeçalho; telas muito estreitas usam tipografia e botões compactos.
- Ao abrir mochila ou menu, joystick, corrida, teclas e arraste da câmera são limpos para impedir movimento residual.

## Etapa 3 — primeira implementação de HUD e menus
- Adicionado HUD responsivo com valores iniciais de vida, fome, sede e energia; os indicadores são apenas visuais nesta etapa e ainda não simulam consumo.
- Adicionada mochila com 12 espaços vazios, sem inventar itens antes da implementação de coleta.
- Adicionado menu adaptável com instruções de controles, retomada e pausa da movimentação.
- Atalhos: I abre a mochila e Escape abre/fecha o menu.

## Etapa 2 — robustez de ponteiros
- Adicionado tratamento de `lostpointercapture` no joystick e no arraste da câmera, limpando o estado quando o navegador ou o sistema cancela a captura de toque.

## Etapa 2 — revisão técnica de movimentação e controles
- Ajustada a altura dos pivôs das pernas para apoiar as botas na superfície do terreno.
- Captura de ponteiro adicionada ao botão de corrida, com liberação segura em pointerup, cancelamento e perda de captura.
- Botão de salto reforçado com captura do ponteiro para toque mais consistente.
- Ao perder foco da janela, teclas, corrida e joystick são limpos para evitar movimento preso.
- A pose aérea recebeu flexão assimétrica dos membros para diferenciar o salto da passada.

## Etapa 2 — validação e publicação
- Confirmado com sucesso o build e o deploy do GitHub Pages no commit `bd9c376859a815551799c90b58f75ba5d48bbed8`.
- O deploy automatizado duplicado foi limitado a execução manual para evitar concorrência com o fluxo oficial de GitHub Pages.
- Sintaxe JavaScript do módulo validada.

# Changelog

## Etapa 2 — sobrevivente articulado e animações
- Remodelado o sobrevivente com corpo, cabeça, cabelo, orelhas, olhos, roupa, cinto, alça, mochila, braços e pernas separados.
- Criadas juntas nos ombros e quadris para movimentação independente dos membros.
- Adicionadas animações procedurais de caminhada e corrida, com braços e pernas em oposição.
- Adicionada pose de salto, balanço do tronco e respiração sutil em repouso.
- Preservados joystick circular, câmera livre 360°, alternância de perspectiva e controles anteriores.
- O modelo atual é procedural/provisório; o usuário aprovou a implementação atual. A troca por modelo profissional permanece como refinamento futuro.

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

## Reinício do projeto — Etapa 1
- Removida da branch main toda a implementação e documentação anteriores, conforme pedido explícito.
- Redefinido o projeto como jogo 3D real para Chrome, usando Three.js/WebGL.
- Fixado o início do jogo no interior de uma selva densa.
- Definido joystick virtual analógico circular para celular, em substituição às setas.
- Documentada a movimentação em mundo 3D, com câmera acompanhando o personagem e cenário espacial real.
- Recriada a documentação e o roadmap oficial de 30 etapas.

## Etapa 17 — primeira implementação de mercadores e comércio
- Adicionado mercador viajante junto ao centro da aldeia, criado quando a aldeia é fundada e restaurado quando uma partida salva é carregada.
- O mercador tem interação própria e não interfere nos diálogos, relacionamentos ou profissões de Lia, Bento e Rosa.
- Criada carteira individual do jogador, separada da tesouraria comunitária, com persistência no salvamento local.
- Implementada compra de frutas silvestres, sementes, machado de pedra, picareta de pedra e lança simples.
- Implementada venda unitária de madeira, pedra, fibra vegetal, frutas silvestres, ovos e leite.
- As transações verificam moedas, itens disponíveis e espaço na mochila; o painel atualiza o saldo e as opções após cada operação.
- Pendente: validação automatizada, confirmação do deploy e teste real de compra, venda e persistência no Android. Etapa 17 permanece em andamento.

## Etapa 17 — mercadores e comércio aprovada
- O usuário testou no Android a implementação do mercador e confirmou: “Funcionou”.
- Etapa 17 oficialmente concluída e aprovada pelo usuário.


## Etapa 20 — missões aprovada
- O usuário testou no Android o sistema de missões e confirmou: “Td certo”.
- Aceitação, objetivos de coleta e entrega, recompensas e salvamento foram aprovados.
- Etapa 20 oficialmente concluída e aprovada; as etapas anteriores permanecem preservadas.


## Etapa 21 — territórios aprovada
- Adicionados três territórios ligados aos marcos de exploração existentes: Vale do Eco, Campos das Ruínas e Bosque da Sentinela.
- Criados estandartes e limites circulares visíveis no cenário; a bandeira muda de aparência quando a área é reivindicada.
- Reivindicação disponível após fundar a aldeia, com custo de 5 madeiras e 3 pedras por território.
- Adicionado contador TERRITÓRIOS no HUD, painel de consulta no menu e interação por proximidade com o botão INTERAGIR/tecla E.
- As conquistas territoriais são salvas em campo opcional do save atual; partidas antigas continuam compatíveis.
- Commit de implementação: `8d0076b2ea3b11f5a233f946fc13f34c22404ca5`.
- Validação de sintaxe e publicação confirmadas pelo GitHub Actions; teste no Android concluído e aprovado pelo usuário com a confirmação: “Funcionou”.
- Etapa 21 oficialmente concluída e aprovada; salvamento dos territórios e preservação dos sistemas anteriores confirmados no teste.

## Ajuste de interface — HUD vertical e perspectiva por ícones
- Reorganizados os indicadores de vida, fome, sede e energia em uma coluna vertical compacta, mantendo o preenchimento e o alerta crítico.
- Removido o texto de identificação “SELVA PROFUNDA · SOBREVIVÊNCIA”.
- Substituído o botão textual de câmera por dois botões com ícones independentes para primeira e terceira pessoa, com destaque da perspectiva ativa.
- Teste visual no Chrome Android pendente.


## Refinamento dos ícones da interface
- Centralizados os quatro ícones do HUD dentro de seus quadrados, corrigindo o deslocamento visual.
- Reduzido o tamanho dos ícones do HUD, da barra superior e dos seletores de perspectiva em telas móveis, preservando as áreas de toque.
- Mantido o preenchimento progressivo dos indicadores e o destaque da perspectiva ativa.
- Teste no Chrome Android pendente.


## Revisão da Etapa 3 — interface e controles aprovada
- O usuário testou a versão atual no Chrome Android e confirmou: “Td certo”.
- A barra superior, inventário com prévia 3D, painéis, mapa, HUD vertical e ícones reduzidos/centralizados ficam aprovados no escopo visual e funcional testado.
- Os cinco espaços de equipamento do inventário continuam sendo apenas posições visuais; equipar e retirar itens ainda não está implementado e será tratado separadamente.
- Etapa 3 registrada como concluída na revisão de qualidade.
