# Arquitetura técnica — versão de navegador

## Direção oficial
O desenvolvimento será feito diretamente para navegador. O jogo será executado no Chrome em computadores e celulares Android. Godot não será utilizado.

## Tecnologias
- HTML para estrutura e interface.
- CSS responsivo para HUD e controles.
- JavaScript para lógica de jogo e entrada.
- Canvas 2D para renderização inicial, com possibilidade de evoluir para WebGL/3D.
- GitHub como repositório de código.
- GitHub Pages para hospedagem estática.

## Estrutura atual
```text
index.html
.github/
  workflows/
    pages.yml
docs/
  GAME_DESIGN.md
  TECHNICAL_ARCHITECTURE.md
  BROWSER_ARCHITECTURE.md
README.md
ROADMAP.md
CHANGELOG.md
```

## Sistemas
- Player: posição, velocidade, movimento e estado.
- Camera: modos de visualização em primeira e terceira pessoa.
- Input: teclado e controles táteis mapeados para ações comuns.
- Interaction: identificação de recursos próximos e coleta.
- Survival HUD: indicadores de saúde e energia.
- Inventory inicial: contagem de madeira e pedra.

## Regras de dependência
1. A interface não deve conter regras centrais de jogo quando os módulos crescerem.
2. Sistemas devem comunicar-se por funções e eventos documentados.
3. Dados de itens e receitas devem ser separados da lógica.
4. Salvamento futuro deve usar identificadores estáveis e versão de esquema.
5. Recursos pesados devem ser carregados sob demanda.
6. Teclado e toque devem alimentar as mesmas ações abstratas.

## Publicação
O workflow `.github/workflows/pages.yml` envia o conteúdo da raiz para GitHub Pages após atualizações na branch `main`. A URL esperada é `https://jadsonvaz2-tech.github.io/Kingdoms-of-the-Wild-Survival/`; somente uma implantação concluída confirma que ela está ativa.

## Qualidade
- Compatibilidade com Chrome desktop e Android.
- Interface legível em telas pequenas.
- Evitar dependências externas desnecessárias no protótipo.
- Manter arquivos individuais abaixo de 24 MB sempre que possível.
- Validar controles, colisões, desempenho e persistência em etapas.
