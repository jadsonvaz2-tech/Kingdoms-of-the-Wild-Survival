# Kingdoms of the Wild – Survival

Jogo de sobrevivência medieval e construção de civilizações em mundo aberto, inspirado em jogos como Medieval Dynasty, com identidade própria.

## Visão do projeto
O jogador começa como sobrevivente em uma região selvagem. Reúne recursos, constrói abrigo, funda uma aldeia, atrai habitantes e desenvolve uma cidade até formar um reino.

## Plataforma e tecnologia
- Plataforma de jogo: navegador (Chrome no PC e Android).
- Tecnologia: HTML, CSS e JavaScript, com Canvas para renderização inicial.
- Publicação: GitHub Pages, com implantação automatizada pela branch `main`.
- Câmera: alternância entre primeira e terceira pessoa.
- Experiência: mundo aberto em evolução, começando por uma área de sobrevivência explorável.
- Não será utilizado Godot neste projeto.

## Como jogar
Abra a página publicada pelo GitHub Pages quando a implantação estiver concluída. No protótipo atual:
- WASD ou setas: mover.
- Shift: correr.
- Espaço: pular.
- C: agachar.
- E: coletar madeira ou pedra perto dos recursos.
- V: alternar câmera.
- No celular: use o direcional e os botões na tela.

## Sistemas previstos
Sobrevivência, coleta, fabricação, construção, agricultura, criação de animais, habitantes com rotinas, profissões, economia, comércio, exploração, combate, diplomacia e reinos.

## Regras de desenvolvimento
1. Preservar funcionalidades existentes.
2. Evitar sistemas e arquivos duplicados.
3. Verificar dependências antes de alterar arquivos.
4. Registrar mudanças e decisões.
5. Manter recursos individuais abaixo de 24 MB sempre que possível.
6. Priorizar desempenho em celulares e computadores.
7. Não marcar uma etapa como concluída sem conferir seus entregáveis.

## Estado atual
Etapa 2 em implementação: protótipo de navegador e controlador inicial do sobrevivente em `index.html`. A versão Chrome depende da conclusão da implantação do GitHub Pages. O protótipo usa perspectiva simulada em Canvas 2D; ainda não é um modelo 3D final.
