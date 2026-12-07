# Roadmap oficial — Kingdoms of the Wild – Survival

## Revisão geral de qualidade — iniciada em 05/12/2026
O projeto está passando por uma auditoria sequencial desde a Etapa 1. As aprovações anteriores continuam registradas como histórico do desenvolvimento, mas cada etapa será reavaliada contra o comportamento real do jogo. Não avançar de etapa enquanto houver requisito essencial sem implementação ou teste.

Critérios desta revisão:
- Conferir código e interface, não apenas descrições no changelog.
- Distinguir recurso visual, recurso parcialmente funcional e mecânica realmente jogável.
- Corrigir falhas sem remover sistemas já aprovados.
- Validar publicação e, quando possível, executar verificações automatizadas.
- Solicitar teste do usuário no Android antes de voltar a marcar uma etapa como aprovada; testes em PC ficam para uma rodada futura.


## Correção transversal — salvamento local do progresso
- [x] Implementar armazenamento versionado no navegador (`localStorage`) para inventário, posição/orientação do jogador, recursos coletados, resistência de árvores/rochas, construções, rotações, plantações, animais e fundação/habitantes da aldeia.
- [x] Restaurar o estado salvo ao reabrir o jogo, sem depender de conta ou servidor.
- [x] Adicionar salvamento automático a cada 10 segundos e ao sair/recarregar a página.
- [x] Adicionar SALVAR AGORA e NOVO JOGO com confirmação no menu.
- [x] Confirmar publicação no GitHub Pages e funcionamento do salvamento no Android — usuário confirmou: “Tudo certo”.
- [x] Testar no Android: salvar e restaurar o progresso; usuário confirmou: “Tudo certo”.
- [ ] Testar NOVO JOGO e confirmar a limpeza do progresso salvo.

**Status: salvamento local testado e aprovado pelo usuário no Android. O teste de NOVO JOGO permanece pendente. A Etapa 11 continua em andamento e não aprovada.**

## Etapa 1 — Fundação do projeto
- [x] Reiniciar o repositório e remover os arquivos da implementação anterior.
- [x] Definir jogo 3D real para navegador, com Three.js/WebGL.
- [x] Definir selva densa como cenário inicial obrigatório.
- [x] Definir arquitetura para PC e Android.
- [x] Validar build e deploy do GitHub Pages com sucesso (03/12/2026).
- [x] Confirmar estrutura web baseada em HTML/CSS/JavaScript, Three.js/WebGL e publicação pelo GitHub Pages.
- [x] Confirmar que o Three.js é carregado de CDN externo (jsDelivr), portanto o primeiro carregamento depende de internet.
- [x] Criar verificação automatizada antes da publicação: extrair o módulo principal, validar sintaxe com `node --check` e conferir elementos essenciais do HTML.
- [x] Implementar tela de aviso para ausência de WebGL 2, falha de carregamento de scripts e rejeições não tratadas, com botão para tentar novamente (publicação/teste visual ainda pendentes).
- [x] Implementar fallback de CDN para o Three.js: tenta jsDelivr e, se falhar, tenta unpkg na mesma versão; se ambos falharem, exibe aviso claro. Dependência local não foi adicionada para evitar duplicar uma biblioteca grande no repositório.
- [x] Revalidar o fluxo de publicação após adicionar verificações automatizadas — GitHub Actions concluiu com sucesso no commit `c289a155827d83eb7cbcdb64f23bafda34a31d01`.

**Status: Etapa 1 concluída e aprovada pelo usuário (teste no celular Android).**

## Etapa 2 — Sobrevivente e movimentação 3D
- [ ] Revisão visual solicitada: reduzir o aspecto geométrico do sobrevivente com volumes arredondados de maior resolução, anatomia mais orgânica, rosto com olhos/barba/cabelo mais definidos, mochila e roupas com formas curvas; aguardando teste do usuário no Android.
- [ ] Ajuste solicitado na revisão: baixar a câmera isométrica e aproximá-la um pouco por trás do personagem (altura vertical 7,5; recuo horizontal 9,5); aguardando teste do usuário no Android.
- [x] Criar personagem provisório em malha 3D para validar escala e movimento.
- [x] Criar joystick virtual analógico circular de 360 graus, sem setas.
- [x] Implementar movimento em relação à orientação da câmera.
- [x] Implementar deslocamento real do personagem no mundo 3D; a câmera acompanha e a paisagem muda naturalmente na tela.
- [x] Criar câmera livre 360° com arraste para olhar horizontalmente e verticalmente.
- [x] Criar alternância entre primeira e terceira pessoa.
- [x] Adicionar corrida e salto básicos.
- [x] Substituir o boneco simples por sobrevivente 3D articulado provisório, com roupa, botas, cabelo, mochila, cinto e membros separados.
- [x] Adicionar animação procedural de caminhada e corrida com balanço alternado dos braços e pernas.
- [x] Adicionar pose de salto e balanço corporal, além de respiração/idle sutil.
- [x] Refinar silhueta do sobrevivente com detalhes de roupa, bolso, sobrancelhas e alças da mochila.
- [x] Reduzir o volume das copas e afastar árvores/arbustos da área inicial para melhorar a leitura da câmera.
- [x] Reorganizar o cabeçalho e os controles para evitar sobreposição em telas móveis.
- [x] Refinar proporções do tronco, cabeça, ombros e pernas do sobrevivente.
- [x] Separar cotovelos e joelhos em articulações secundárias para passada mais natural.
- [x] Melhorar balanço do tronco e movimento sutil da cabeça durante repouso e deslocamento.
- [x] Validar build e deploy do GitHub Pages no commit atual.
- [x] Testar controles e aparência no Chrome Android e desktop — teste real informado como aprovado pelo usuário.
- [x] Aprovar a implementação atual do sobrevivente e da movimentação — aprovação informada pelo usuário.
- [x] Corrigir altura das botas para alinhar os pés ao chão.
- [x] Reforçar captura e liberação dos botões de toque e limpar entradas ao perder foco da janela.
- [x] Encerrar joystick e arraste da câmera também quando o navegador emitir `lostpointercapture`.
- [x] Revisar o fluxo dos controles de toque: joystick, câmera, correr e pular usam Pointer Events e liberam o estado ao soltar/cancelar o toque.
- [x] Limpar movimento, corrida e arraste da câmera quando a página perde visibilidade, recebe `blur` ou inicia `pagehide`, evitando movimento preso ao alternar de aplicativo ou bloquear a tela.
- [x] Testar no celular Android a movimentação em todas as direções, corrida, salto e rotação da câmera após a última atualização — usuário confirmou: “Tudo certo”.
- [x] Testar no Android a alternância de aplicativo/bloqueio da tela e confirmar que o personagem não continua andando nem correndo ao retornar — usuário confirmou: “Tudo certo”.
- [ ] Refinamento futuro: substituir o modelo procedural por personagem final com malha/rig profissional e animações refinadas.

**Status: Etapa 2 concluída e aprovada pelo usuário nos testes Android. Testes em PC ficam para uma rodada futura.**

## Etapa 3 — Interface e controles
- [x] Substituir os botões textuais por barra superior de ícones para inventário, fabricação, construção, gerenciamento, missões, mapa e menu; remover o título visual do jogo.
- [x] Reorganizar o inventário com 12 espaços, prévia 3D do Ranger e cinco posições visuais de equipamento (cabeça, tronco, braços, pernas e pés).
- [x] Separar fabricação manual de itens e catálogo de estruturas/construções; reunir administração da aldeia e vilas no painel de gerenciamento.
- [x] Criar mapa esquemático com posição do jogador, pontos de exploração, territórios e vilas independentes.
- [x] Validar a nova barra, prévia 3D, painéis e mapa no Chrome Android — usuário confirmou: “Td certo”. Os slots de equipamento continuam visuais, sem equipar/retirar itens; a lógica será tratada em etapa própria.
- [x] Revisar HUD, mochila de 12 espaços, menu, pausa e acesso às telas de fabricação/construção/agricultura no código.
- [x] Corrigir a rolagem por toque nos painéis em telas Android, preservando o bloqueio de gestos na área do jogo e nos controles.
- [x] Testar no Android a abertura/fechamento da mochila e do menu, a rolagem dos painéis e a pausa/retomada sem movimento residual — usuário confirmou: “Td certo”.
- [x] Criar HUD adaptável com indicadores iniciais de vida, fome, sede e energia.
- [x] Substituir barras e números pelo preenchimento progressivo dos quatro ícones.
- [x] Implementar desgaste gradual de fome e sede, consumo de energia ao correr e recuperação ao descansar.
- [x] Fazer a vida diminuir quando fome ou sede chegam a zero.
- [x] Fazer os ícones piscarem em 5% ou menos e salvar/restaurar os valores.
- [x] Testar no Android o preenchimento, desgaste, recuperação, alerta crítico e persistência do salvamento — usuário confirmou: “Td certo”.
- [x] Revisar o HUD: usar símbolos no lugar dos rótulos, organizar os indicadores na vertical e reduzir o tamanho; usuário confirmou o resultado no Android.
- [x] Criar mochila/inventário inicial com 12 espaços visuais vazios.
- [x] Criar menu adaptável com instruções de controle e botão para retomar.
- [x] Adicionar atalhos de teclado para mochila (I) e menu (Escape).
- [x] Pausar a movimentação do personagem enquanto o menu estiver aberto.
- [x] Ajustar o cabeçalho, o status e o HUD para reservar espaço aos botões em telas estreitas.
- [x] Limpar joystick, corrida, teclado e arraste da câmera ao abrir mochila ou menu.
- [x] Validar legibilidade, abertura/fechamento e interação do HUD, inventário e menus no Chrome Android e desktop — teste real informado como aprovado pelo usuário.
- [ ] Integrar os indicadores a sistemas reais de sobrevivência e itens quando as etapas de mecânicas correspondentes forem desenvolvidas.

**Status: Etapa 3 concluída e aprovada pelo usuário após teste no Chrome Android (“Td certo”). Os espaços de equipamento permanecem apenas visuais; equipar/retirar itens fica reservado para implementação futura.**

## Etapa 4 — Selva, mundo aberto e exploração
- [x] Auditar a distribuição de árvores, arbustos, capim e samambaias e a posição da trilha, clareira, lago e monólito.
- [x] Ajustar a geração de vegetação para preservar corredores visuais e áreas livres ao redor da trilha, clareira, lago e monólito.
- [x] Testar no Android a trilha livre, clareira, lago e monólito visíveis, além do desempenho e da movimentação entre essas áreas após o ajuste — usuário confirmou: “Td certo”.
- [x] Revisar e preservar os sistemas aprovados das Etapas 1, 2 e 3 antes da expansão.
- [x] Adicionar trilha visual de exploração ligando a área inicial a uma clareira.
- [x] Criar lago e monólito como referências geográficas; reposicionar o monólito junto à clareira e ampliar sua altura, contraste e base para facilitar a localização.
- [x] Adicionar bússola, coordenadas aproximadas e identificação contextual da região.
- [x] Elevar ligeiramente a câmera em terceira pessoa para enquadrar melhor o personagem.
- [x] Testar exploração, visibilidade do monólito, novo enquadramento da câmera e desempenho no Chrome Android e desktop — aprovado pelo usuário.
- [x] Refinar a localização e o destaque visual do monólito e elevar a câmera em terceira pessoa após o feedback do usuário.

**Status: Etapa 4 concluída e aprovada novamente pelo usuário após o teste Android da distribuição de vegetação.**

### Refinamento visual naturalista — em andamento
- [x] Inspecionar novamente o código, o Game Design e a arquitetura antes de alterar a cena.
- [x] Aplicar textura procedural leve ao solo da floresta, com variação de cor e pequenos detritos orgânicos.
- [x] Aplicar textura procedural de terra à trilha, preservando o traçado e a largura de 2,15 m.
- [x] Adicionar detalhe visual de água e movimento lento de textura no lago, sem simulação física pesada.
- [ ] Testar leitura visual, estabilidade e desempenho no Chrome Android.
- [ ] Evoluir árvores, folhagens e vegetação para silhuetas e materiais mais naturais, preservando quantidades e posições aprovadas.
- [ ] Avaliar relevo suave sem alterar colisões, navegação, pedras ou locais da aldeia.

**Status atual: refinamento visual publicado para teste; Etapa 4 permanece aberta até aprovação do usuário no Android.**
## Etapa 5 — Coleta e recursos

**Revisão técnica: implementação e teste Android aprovados pelo usuário.** A etapa inclui coleta de nós de recursos, corte de árvores com machado, mineração de rochas com picareta e integração com a mochila.
- [x] Criar pontos de coleta de madeira, pedra e fibra vegetal no mundo, próximos à área inicial.
- [x] Implementar coleta por botão INTERAGIR no Android e tecla E no PC, com verificação de proximidade.
- [x] Integrar recursos coletados à mochila de 12 espaços, com pilhas de até 20 unidades.
- [x] Atualizar a interface da mochila para mostrar os itens e quantidades coletadas.
- [x] Testar a versão corrigida no Chrome Android após resolver a tela 3D em branco — usuário confirmou aprovação.
- [x] Confirmar funcionamento geral da implementação da Etapa 5 após a correção de sintaxe e atualização do deploy.
- [x] Refinar a interação dos pontos de coleta para priorizar o recurso acessível mais próximo.
- [x] Espalhar recursos adicionais pela mata: 42 pontos extras de fibra vegetal, 10 de madeira e 10 de pedra, com distância mínima entre pontos e preservação da trilha, clareira, lago e monólito.
- [x] Registrar árvores do cenário como recursos interativos, exigir machado de pedra, aplicar resistência por golpes, reação visual e queda da árvore com obtenção de madeira.
- [x] Registrar rochas maiores do cenário como recursos mineráveis, exigir picareta de pedra, aplicar resistência por golpes, reação visual/quebra e obtenção de pedra.
- [x] Corrigir a verificação de espaço da mochila antes de conceder recursos, evitando coleta parcial ou perda de itens quando não houver capacidade.
- [x] Validar no Android a fabricação/posse das ferramentas, corte de árvores, mineração de rochas, recompensas e mochila — usuário confirmou: “Td certo”.
- [x] Validar alcance, feedback visual, estabilidade e controles no Android — usuário confirmou: “Td certo”. Testes em PC ficam para uma rodada futura.

**Status: Etapa 5 concluída e aprovada pelo usuário após teste no Android.**

## Etapa 6 — Fabricação
- [x] Criar receitas iniciais para machado de pedra, picareta de pedra e lança simples.
- [x] Verificar automaticamente os materiais necessários antes de permitir a fabricação.
- [x] Consumir madeira, pedra e fibra da mochila ao fabricar cada item.
- [x] Guardar ferramentas e armas fabricadas nos 12 espaços do inventário, respeitando o limite de pilha.
- [x] Criar interface de fabricação acessível pela mochila e pelo atalho C no PC.
- [x] Confirmar publicação da Etapa 6 no GitHub Pages — Actions concluído com sucesso no commit `ec7fae3855f24a704220dac6aa5f0f8d77fa9369`.
- [x] Revalidar no Android as três receitas, consumo de materiais, armazenamento e interface após a revisão da Etapa 5 — usuário confirmou: “Td certo”. Testes em PC ficam para uma rodada futura.
- [x] Registrar aprovação do usuário para a Etapa 6.

**Status: Etapa 6 concluída e aprovada pelo usuário após teste no Android.**

## Etapa 7 — Construção

**Aprovação confirmada pelo usuário — 05/12/2026.** A prévia começa à frente do personagem e é movimentada pelo joystick, relativa à orientação da câmera; o personagem fica parado durante o posicionamento. As posições usam grade de 2 metros. A parede encaixa (snap) automaticamente nas bordas da fundação, ajustando sua orientação. O modo de construção tem botão CANCELAR e oculta informações que atrapalham a visualização. Toque no terreno para confirmar; ESC também cancela no PC.
- [x] Criar menu de construção com piso de madeira, parede de madeira e fogueira de pedras.
- [x] Exibir custos de materiais e bloquear seleção quando a mochila não tiver recursos suficientes.
- [x] Implementar posicionamento no terreno por toque no Android ou clique no PC, com prévia visual e grade simples.
- [x] Consumir os materiais ao confirmar a colocação da estrutura.
- [x] Testar seleção, posicionamento, consumo de materiais e controles no Android — aprovação confirmada pelo usuário em 05/12/2026.
- [x] Adicionar botão CANCELAR para remover a prévia sem consumir materiais e simplificar a interface durante a construção.
- [x] Fazer a parede encaixar automaticamente nas bordas da fundação, com rotação alinhada.
- [ ] Refinar alinhamento, rotação e variedade das construções em revisão futura.
- [x] Registrar aprovação do usuário para a Etapa 7.

**Status: Etapa 7 concluída e aprovada pelo usuário.**
## Etapa 8 — Agricultura

**Aprovação confirmada pelo usuário após teste no Android — 05/12/2026.** O personagem interage diretamente com o canteiro pelo botão INTERAGIR, sem abrir a mochila: planta em canteiro vazio, informa durante o crescimento e colhe quando maduro.
- [x] Iniciar a implementação sem alterar os sistemas aprovados das Etapas 1 a 7.
- [x] Criar canteiro de cultivo posicionável no terreno e integrado à construção (4 madeiras + 2 fibras).
- [x] Criar sementes por troca de fibras, plantio em canteiro, crescimento visual em 45 segundos de tempo de jogo e colheita.
- [x] Integrar sementes e frutas silvestres à mochila de 12 espaços.
- [x] Corrigir o relógio da agricultura para avançar somente durante o jogo ativo; abrir menus/pausar não consome o tempo de crescimento.
- [x] Validar espaço da mochila para a recompensa completa da colheita (3 frutas silvestres + 1 semente), evitando perda parcial de itens.
- [x] Permitir plantar, acompanhar o crescimento e colher diretamente pelo botão INTERAGIR/tecla E ao lado do canteiro, sem abrir a mochila.
- [x] Testar criação de canteiros, plantio, crescimento, interação direta pelo botão INTERAGIR/tecla E e colheita no Android — usuário confirmou: “Td certo”.

## Etapa 9 — Animais domésticos
- [x] Criar galinhas e cabras em modelos 3D no ambiente inicial.
- [x] Implementar movimentação autônoma simples: circulação ao redor da área inicial e acompanhamento do jogador após domesticação.
- [x] Permitir domesticar cada animal oferecendo 1 fruta silvestre pelo botão INTERAGIR/tecla E.
- [x] Implementar produção temporizada: galinhas produzem ovos e cabras produzem leite durante o jogo ativo.
- [x] Permitir recolher ovos e leite pela interação, integrando os produtos à mochila e respeitando a capacidade.
- [x] Priorizar a interação com animais próximos e exibir instruções contextuais na tela.
- [x] Validar no Android a aparência, aproximação, alimentação, domesticação, acompanhamento, produção e coleta — usuário confirmou: “Td certo”.

**Status: Etapa 9 concluída e aprovada pelo usuário após teste Android.**

## Etapa 10 — Desenvolvimento da aldeia
- [x] Adicionar receita de construção do Centro da aldeia, com custo de 10 madeiras, 6 pedras e 4 fibras.
- [x] Criar modelo 3D do Centro da aldeia com base, pilares, telhado e estandarte.
- [x] Registrar as estruturas construídas durante a sessão para calcular o desenvolvimento do assentamento.
- [x] Criar painel DESENVOLVIMENTO DA ALDEIA acessível pelo menu, com nível, estruturas construídas e próximo objetivo.
- [x] Definir progressão: Acampamento (sem centro), Aldeia fundada (centro), Pequeno povoado (centro + 3 estruturas de apoio) e Aldeia estabelecida (centro + 7 estruturas de apoio).
- [x] Integrar o painel à tela de construção para facilitar a expansão do assentamento.
- [x] Validar no Android a construção do Centro, consumo de materiais, painel de progresso, contagem das estruturas e mudança de nível — usuário confirmou: “Td certo”.

**Status: Etapa 10 concluída e aprovada pelo usuário após teste no Android (05/12/2026).**

## Etapa 11 — Habitantes
- [x] Criar três habitantes 3D distintos que chegam quando o Centro da aldeia é construído.
- [x] Posicionar os habitantes ao redor do Centro da aldeia.
- [x] Implementar circulação autônoma simples em uma área próxima à aldeia, com pausas e pequenas caminhadas.
- [x] Permitir interação pelo botão INTERAGIR/tecla E para conversar com cada habitante.
- [x] Exibir o nome do habitante próximo e a população atual no painel DESENVOLVIMENTO DA ALDEIA.
- [x] Validar no Android a chegada, aparência, circulação, interação e contagem dos habitantes — usuário confirmou a conclusão da Etapa 11.

**Status: Etapa 11 concluída e aprovada pelo usuário.**

## Etapa 12 — Profissões

**Status: Etapa 12 concluída e aprovada pelo usuário após teste no Android.**
- [x] Permitir atribuir ou remover profissão ao interagir com Lia, Bento ou Rosa.
- [x] Criar as funções iniciais Agricultor, Lenhador e Coletor.
- [x] Exibir a profissão atual de cada habitante no painel de profissões e no desenvolvimento da aldeia.
- [x] Implementar produção passiva de 1 recurso a cada 30 segundos de jogo ativo por trabalhador: fruta silvestre (Agricultor), madeira (Lenhador) e fibra (Coletor).
- [x] Armazenar a produção no estoque da aldeia, com limite de 99 unidades por recurso.
- [x] Incluir profissões, temporizadores e estoque da aldeia no salvamento local.
- [x] Validar no Android atribuição, remoção, produção, estoque, pausa e restauração após recarregar — usuário confirmou: “Funcionou”.
- [x] Aprovação do usuário.

## Etapa 13 — IA e rotinas

**Status: Etapa 13 concluída e aprovada após teste no Android.**
- [x] Criar estados de rotina para os habitantes: trabalhando, caminhando pela aldeia e descansando.
- [x] Fazer habitantes com profissão se deslocarem até pontos de trabalho próximos à aldeia e alternarem períodos de atividade e pausa.
- [x] Fazer habitantes sem profissão circularem pela área da aldeia e descansarem entre caminhadas.
- [x] Fazer os habitantes perceberem a aproximação do jogador, interromperem brevemente a rotina e se virarem para ele.
- [x] Preservar a produção de recursos da Etapa 12, sem alterar sua cadência ou limite do estoque.
- [x] Incluir estado e temporizador da rotina no salvamento local.
- [x] Testar no Android as rotinas, reações ao jogador, profissões, produção e restauração após recarregar — usuário confirmou: “Funcionou”.
- [x] Aprovação do usuário.


## Etapa 14 — Relações sociais (concluída e aprovada)
- [x] Abrir uma tela de relacionamento individual ao interagir com Lia, Bento ou Rosa.
- [x] Mostrar pontuação de relacionamento de 0 a 100 e faixa de vínculo (Desconhecido, Conhecido, Amizade e Grande amizade).
- [x] Adicionar ações distintas: conversar, perguntar sobre a aldeia, elogiar o trabalho e presentear com 1 fruta silvestre.
- [x] Aplicar ganhos de relacionamento por ação e intervalo de 12 segundos para evitar repetição contínua.
- [x] Persistir a pontuação de relacionamento no salvamento local.
- [x] Corrigir a rotina dos habitantes para alternar entre trabalho, descanso e caminhada, retomando o destino após interações sociais.
- [x] Testar no Android as relações sociais e a correção de movimentação — usuário confirmou: “Tudo certo”.
- [x] Receber aprovação explícita do usuário.

**Status: Etapa 14 concluída e aprovada pelo usuário após teste no Android. Próxima etapa: Etapa 15 — Administração da aldeia; iniciar somente quando o usuário disser “Continua”.**


## Etapa 14 — Relações sociais
## Etapa 15 — Administração da aldeia
- [x] Criar painel central de administração do armazém comunitário, acessível pelo painel de desenvolvimento da aldeia.
- [x] Exibir habitantes, trabalhadores e estoque de madeira, fibra vegetal e frutas silvestres.
- [x] Permitir depositar 1 ou 5 unidades de cada recurso da mochila no armazém.
- [x] Permitir retirar 1 ou 5 unidades do armazém para a mochila.
- [x] Respeitar o limite de 99 unidades por recurso, a quantidade disponível e a capacidade da mochila.
- [x] Salvar imediatamente as transferências no progresso local.
- [x] Testar no Android depósitos, retiradas e funcionamento do painel — usuário confirmou: “Funcionou”.

**Status: Etapa 15 concluída e aprovada pelo usuário no Android.**

## Etapa 15 — Administração da aldeia
## Etapa 16 — Economia
- [x] Criar tesouraria comunitária com saldo de moedas separado do estoque de materiais.
- [x] Permitir converter recursos já depositados no armazém em moedas: 1 madeira = 2 moedas; 1 fibra = 1 moeda; 1 fruta silvestre = 1 moeda.
- [x] Oferecer conversões de 1 ou 5 unidades, descontando os recursos do estoque e creditando o saldo corretamente.
- [x] Exibir o saldo da tesouraria e os valores de conversão no painel de administração da aldeia.
- [x] Persistir o saldo de moedas no salvamento local e restaurá-lo ao carregar a partida.
- [x] Testar no Android as conversões, atualização do saldo e persistência após recarregar o jogo — usuário confirmou: “Funcionou”.
- [x] Receber aprovação explícita do usuário.

**Status: Etapa 16 concluída e aprovada pelo usuário no Android.**
## Etapa 17 — Mercadores e comércio
- [x] Criar um mercador viajante na área do centro da aldeia, disponível após fundar a aldeia.
- [x] Integrar aproximação e botão INTERAGIR ao painel de comércio, sem confundir o mercador com os três habitantes e suas profissões.
- [x] Criar carteira individual do jogador, separada da tesouraria comunitária da Etapa 16.
- [x] Permitir comprar frutas silvestres, sementes, machado, picareta e lança com preços definidos.
- [x] Permitir vender madeira, pedra, fibra vegetal, frutas silvestres, ovos e leite por unidade.
- [x] Validar saldo, quantidade disponível e espaço na mochila antes de concluir transações.
- [x] Persistir o saldo individual de moedas no salvamento local; recriar o mercador ao restaurar uma aldeia fundada.
- [ ] Validar sintaxe, publicação e fluxo de compra/venda no Android.
- [x] Receber aprovação explícita do usuário.

- [x] Validar sintaxe, publicação e fluxo de compra/venda no Android — usuário confirmou: “Funcionou”.
- [x] Receber aprovação explícita do usuário.

**Status: Etapa 17 concluída e aprovada pelo usuário no Android.**
## Etapa 18 — Exploração avançada

**Status: Etapa 18 concluída e aprovada pelo usuário após teste no Android.**
- [x] Ampliar a exploração com três novos pontos de interesse 3D: Gruta do Eco, Ruínas Esquecidas e Torre da Sentinela.
- [x] Corrigir sobreposição das ruínas com a aldeia: reposicionar automaticamente o ponto de interesse para longe do Centro da aldeia, sem mover construções do jogador.
- [x] Integrar os locais ao HUD de exploração: identificação da região ao se aproximar e aviso de descoberta durante a sessão.
- [x] Validar sintaxe do módulo JavaScript e elementos essenciais do HTML pelo GitHub Actions.
- [x] Confirmar deploy do GitHub Pages no commit `fdedc8a83fba474cd03199983c8c9ca8b4d26d8c` (workflow concluído com sucesso).
- [x] Testar no Android o desempenho, o afastamento das ruínas da aldeia e a leitura visual dos três novos locais — usuário confirmou: “Td certo”.
- [x] Receber aprovação explícita do usuário.

## Etapa 19 — Fauna e ecossistemas

**Status: Etapa 19 concluída e aprovada pelo usuário após teste no Android.**
- [x] Adicionar quatro espécies selvagens 3D: veados, javalis, lobos e raposas, distribuídas em áreas afastadas da aldeia inicial.
- [x] Implementar comportamento autônomo: deslocamento por territórios, descanso, fuga de animais ariscos e observação territorial dos lobos.
- [x] Adicionar avistamento por proximidade e contador de espécies descobertas no HUD (0/4 a 4/4).
- [x] Persistir posição dos animais selvagens e espécies já avistadas no salvamento local.
- [x] Validar sintaxe, publicação, desempenho e comportamento da fauna no Android — GitHub Actions validou o módulo e publicou a versão; usuário confirmou: “Td certo”.
- [x] Receber aprovação explícita do usuário.
## Etapa 20 — Missões

**Status: Etapa 20 concluída e aprovada pelo usuário após teste no Android.**
- [x] Criar três missões iniciais dadas por Lia, Bento e Rosa, com objetivos de coleta/entrega de recursos.
- [x] Implementar aceitação, acompanhamento de progresso, entrega de itens e recompensas em moedas.
- [x] Integrar missões ao painel de relacionamento dos habitantes e ao Diário de Missões no menu.
- [x] Persistir estados disponíveis, ativos e concluídos no salvamento local, sem alterar a versão dos saves existentes.
- [x] Validar sintaxe do módulo JavaScript e publicação no GitHub Pages — GitHub Actions concluiu com sucesso no commit `974fe5e4332087fdb5e1cb63dfebf8097a8796d4` (workflow 47686065631).
- [x] Testar no Android aceitação/entrega, recompensas e persistência — usuário confirmou: “Td certo”.
- [x] Receber aprovação explícita do usuário — confirmação registrada: “Td certo”.

## Etapa 21 — Territórios

**Status: Etapa 21 concluída e aprovada pelo usuário após teste no Android.**
- [x] Preservar os sistemas existentes e a versão 1 do salvamento local.
- [x] Criar três áreas reivindicáveis ligadas aos pontos de exploração: Vale do Eco, Campos das Ruínas e Bosque da Sentinela.
- [x] Adicionar marcos com bandeiras e limites territoriais visíveis no mundo 3D.
- [x] Exigir Centro da aldeia e 5 madeiras + 3 pedras para reivindicar cada território.
- [x] Integrar interação pelo botão INTERAGIR/tecla E, contador no HUD e painel TERRITÓRIOS.
- [x] Salvar e restaurar as áreas reivindicadas sem invalidar partidas antigas.
- [x] Validar sintaxe JavaScript no GitHub Actions.
- [x] Confirmar deploy do GitHub Pages — workflow 173 concluído com sucesso no commit `8d0076b2ea3b11f5a233f946fc13f34c22404ca5`.
- [x] Testar no Android: explorar os marcos, reivindicar território, conferir custo/contador e persistência — usuário confirmou: “Funcionou”.
- [x] Receber aprovação explícita do usuário — confirmação registrada: “Funcionou”.


## Etapa 22 — Gestão da aldeia e sete vilas independentes

**Direção reformulada com o usuário:** o núcleo do jogo será sobrevivência, construção e administração de uma cidade medieval, inspirado na experiência de gerenciamento de Medieval Dynasty. Diplomacia, reinos e guerras deixam de ser prioridade imediata.

**Implementação publicada para teste; ainda não aprovada pelo usuário.**
- [x] Preservar a aldeia do jogador, construções, inventário, missões, territórios e saves antigos.
- [x] Criar sete comunidades independentes no mundo: Pedra Alta, Porto do Carvalho, Vale Verde, Bosque Longo, Campo Dourado, Serra Fria e Lagoa Clara.
- [x] Dar a cada vila liderança própria, população, capacidade habitacional, especialidade, armazéns e tesouraria separados.
- [x] Construir núcleos visuais com salão comunitário, casas, armazém, horta, cercas e estandarte próprio.
- [x] Adicionar moradores visíveis com circulação autônoma em cada comunidade.
- [x] Simular produção e consumo independentes em ciclos de 60 segundos de jogo ativo, com crescimento populacional condicionado a alimentos e moradias.
- [x] Exibir as sete comunidades, seus estoques, população, especialidade, liderança e localização no painel VILAS INDEPENDENTES.
- [x] Identificar o nome da vila no HUD de região quando o jogador se aproxima.
- [x] Persistir população, estoques, ciclos e condição de cada vila em campo opcional do save versão 1, mantendo compatibilidade com partidas antigas.
- [ ] Validar sintaxe, publicação, desempenho e funcionamento no Chrome Android.
- [ ] Testar a exploração das sete vilas, o painel e a evolução das economias após alguns ciclos.
- [ ] Confirmar persistência após salvar e recarregar.
- [ ] Receber aprovação explícita do usuário.

**Próxima direção após aprovação:** ampliar construção de casas e edifícios funcionais na aldeia do jogador; depois aprofundar famílias, profissões, cadeias de produção, necessidades, estoques e comércio entre comunidades.

## Etapa 23 — Construção avançada da cidade
## Etapa 24 — Famílias, moradias e crescimento populacional
## Etapa 25 — Profissões e cadeias de produção
## Etapa 26 — Necessidades, alimentação, água e bem-estar
## Etapa 27 — Economia e comércio entre vilas
## Etapa 28 — Infraestrutura, expansão e serviços urbanos
## Etapa 29 — Polimento visual, áudio e otimização
## Etapa 30 — Integração, testes e preparação para lançamento

Cada etapa deverá preservar os sistemas já validados, evitar arquivos duplicados e atualizar este roadmap e o changelog.

### Ajuste visual solicitado — HUD e perspectiva
- [x] Empilhar verticalmente os ícones de vida, fome, sede e energia, preservando o preenchimento dinâmico.
- [x] Remover o texto “SELVA PROFUNDA · SOBREVIVÊNCIA” da tela.
- [x] Substituir o seletor textual por dois ícones separados para primeira e terceira pessoa.
- [ ] Validar posicionamento, legibilidade e funcionamento dos dois ícones no Chrome Android.

**Status: implementação publicada em revisão; aguarda teste do usuário no Android.**


### Refinamento visual dos ícones
- [x] Centralizar os ícones de vida, fome, sede e energia dentro dos respectivos espaços.
- [x] Reduzir os ícones do HUD, da barra superior e da seleção de perspectiva, preservando áreas de toque.
- [ ] Validar visual e interação no Chrome Android.

**Status: ajuste implementado e aguardando teste do usuário no Android.**
