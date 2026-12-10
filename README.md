# Luca

Painel de controle das finanças pessoais: saldo, receitas e despesas do mês, categorias, lançamentos, metas e compromissos.

## Marca

**Luca** é uma referência ao *Last Universal Common Ancestor* (LUCA), o Último Ancestral Comum Universal: a origem de toda a vida na Terra, aqui usada como ponto de partida das finanças pessoais. O mascote é um axolote em traço grosso e arredondado, vetorizado em SVG (`assets/logo-axolote.svg`, usado no menu lateral, e `assets/favicon.svg`, o ícone da aba).

## Temas e modo claro/escuro

A tela **Aparência** (menu lateral, ou botão no topo no celular) troca o tema e o modo na hora, sem JavaScript:

- **Modo:** Automático (segue o sistema), Claro ou Escuro.
- **Tema:** Luca (padrão), Pulso (cinza gelo, azul ardósia e vermelho cereja), Arena (índigo noturno, pêssego claro e ciano elétrico) e Telha (ébano fosco, estuque claro e violeta neon).

Todos seguem a regra 60-30-10: 60% cor principal, 30% secundária e 10% de impacto.

Como funciona: a tela é a mesma página, mostrada com `:target` (`#aparencia`), então a escolha continua valendo ao voltar para a visão geral. Ela usa botões de rádio. O CSS lê qual está marcado com `:has()` e troca as variáveis de cor do tema; o modo muda o `color-scheme`, e cada cor é escrita como `light-dark(claro, escuro)`. Tudo está em `src/input.css`. Para criar um tema novo, copie um bloco `html:has(#tema-...:checked)`, ajuste as cores e adicione o cartão correspondente em `index.html`.

Limitação: sem JavaScript não há onde guardar a escolha, então ao recarregar a página volta para Luca no modo escuro.

## Como abrir

Abra o arquivo `index.html` no navegador (Chrome, Edge, Firefox ou Safari atualizados). Não precisa instalar nada.

## Tecnologias

- HTML5, sem JavaScript
- Tailwind CSS v4, compilado em `css/styles.css` (funciona sem internet)
- Fonte Figtree (licença em `assets/fonts/LICENSE`) e ícones Lucide (licença ISC)

## Estrutura

```
index.html          tela
css/styles.css      CSS final (gerado)
src/input.css       CSS fonte (Tailwind)
assets/             fonte, logo (logo-axolote.svg) e favicon
```

## Gráfico interativo

Ao passar o mouse (ou focar com o teclado, ou tocar) em um dia do gráfico "Acumulado no mês", aparecem uma linha guia, uma bolinha em cada curva e um quadro com a data e os valores de receitas e despesas em reais. O marcador desliza suavemente de um dia para o outro e o quadro troca de lado sem pulo. É feito só com CSS (`:has()` e transições em `src/input.css`), sem JavaScript, e acompanha o tema e o modo escolhidos.

## Triângulo invisível

Conceito associado a Bruce Tognazzini nos menus hierárquicos da Apple. Ao mover o ponteiro na diagonal, de um item do menu até uma opção do submenu, ele passa sobre os itens vizinhos. Uma área triangular transparente (da ponta, no item, até a borda do submenu) mantém o submenu aberto durante o trajeto.

Aqui ele está nos menus **Adicionar** e **Contas** (telas a partir de 1024 px), feito só com CSS (`.submenu::before` + `clip-path`). É uma versão estática: a ponta fica fixa no item, sem acompanhar o cursor. Para visualizar a área, adicione a classe `mostrar-triangulo` ao `<body>`.

## Responsividade

Abaixo de 1024 px o menu lateral vira uma barra inferior, e no celular a tabela vira lista.

## Limitações

É um protótipo de interface: os valores são de exemplo e os formulários não gravam dados.

## Alterar o estilo

```
npm install
npm run build
```
