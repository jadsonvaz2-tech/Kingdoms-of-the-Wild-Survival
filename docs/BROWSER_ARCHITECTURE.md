# Arquitetura da versão de navegador

## Direção oficial
O jogo será desenvolvido como aplicação web executada diretamente no Chrome. Godot não faz parte do fluxo de produção desta versão. O repositório GitHub é a fonte dos arquivos e o GitHub Pages será o serviço de publicação.

## Estrutura
- `index.html`: aplicação jogável, interface, renderização Canvas 2D e controles.
- `.github/workflows/pages.yml`: publicação automática no GitHub Pages após alterações na branch main.

## Personagem — Etapa 2
- Movimento em oito direções por teclado e controles táteis.
- Caminhada, corrida com consumo/regeneração de energia, salto e agachamento.
- Alternância entre modo de câmera de terceira pessoa e modo de visão em primeira pessoa.
- Interação contextual para coleta de madeira e pedra.
- Indicadores de saúde, energia e recursos.

## Estado visual e limitações desta entrega
Esta primeira implementação é um protótipo 2D em Canvas com perspectiva simulada, não um modelo 3D real. A estrutura permite evoluir renderização, animações, modelos e mundo sem depender de instalação local. Os comandos são executados no navegador.

## Publicação
O workflow publica o conteúdo da raiz do repositório no GitHub Pages. A URL esperada é `https://jadsonvaz2-tech.github.io/Kingdoms-of-the-Wild-Survival/`; ela só deve ser considerada ativa após a execução bem-sucedida do workflow e a ativação do Pages nas configurações do repositório.
