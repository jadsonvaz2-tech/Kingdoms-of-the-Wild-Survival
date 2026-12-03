# Arquitetura técnica inicial

## Objetivo
Definir limites entre sistemas para permitir evolução sem acoplamento excessivo. A implementação será feita em Godot 4, com PC e Android como alvos e Web como possibilidade de demonstração/publicação.

## Organização planejada
```text
project/
  project.godot
  scenes/
    player/
    world/
    ui/
  scripts/
    player/
    interaction/
    world/
  systems/
    survival/
    inventory/
    resources/
    building/
    save/
  assets/
    characters/
    environment/
    vegetation/
    buildings/
    animals/
  ui/
docs/
tests/
web-preview/
```

## Módulos e responsabilidades
- Player: movimento, câmera, entrada e estado do personagem.
- Interaction: interface comum para coletar, usar e conversar.
- Survival: fome, sede, saúde, energia e temperatura.
- Inventory: itens, pilhas, capacidade e transferência.
- Resources: nós coletáveis e regeneração quando aplicável.
- Building: validação de posicionamento, custos e construção.
- World: regiões, clima, tempo e pontos de interesse.
- Save: persistência versionada dos dados essenciais.
- UI: HUD, inventário, menus e controles adaptáveis.

## Regras de dependência
1. A interface não deve conter regras centrais de jogo.
2. Sistemas devem comunicar-se por métodos e sinais documentados.
3. Dados de itens e receitas devem ser separados da lógica.
4. O salvamento deve usar identificadores estáveis e versão de esquema.
5. Recursos pesados devem ser carregados sob demanda.
6. Entradas de teclado e toque devem alimentar ações abstratas comuns.

## Entrada multiplataforma
Definir ações abstratas como move_forward, move_back, move_left, move_right, jump, sprint, crouch, interact, toggle_camera. Teclado, mouse e controles táteis serão mapeados para as mesmas ações.

## Navegador
A versão Chrome será tratada como uma exportação Web ou demonstração web separada, não como execução direta do projeto desktop. O link só será divulgado após publicar e validar uma página jogável.

## Critérios de qualidade
- Nenhuma dependência circular entre sistemas.
- Estados e dados importantes serializáveis.
- Interface legível em telas pequenas.
- Recursos individuais abaixo de 24 MB sempre que possível.
- Testes por módulo antes da integração.
