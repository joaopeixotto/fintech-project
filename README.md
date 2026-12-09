# Fintech Project

Painel de controle das finanças pessoais: saldo, receitas e despesas do mês, categorias, lançamentos, metas e compromissos.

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
assets/             fonte e ícone do site
```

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
