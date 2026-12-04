# Panificadora Lopan
Projeto integrador da disciplina: HTML semântico + CSS + JavaScript (DOM, eventos e validação)

Projeto final da disciplina de Programação Web, reflete o site de uma Panificadora de interior com tons de marrom e creme e design inspirado em um protótipo postado na comunidade do Figma.

# Seções do Site 
O site terá três páginas: uma de apresentação, um **catálogo interativo** montado com JavaScript e uma página de **contato com formulário validado**. O progresso do desenvolvimento também será registrado em uma pasta chamada `progresso` com prints das etapas.


## Estrutura prevista para o projeto

```
nome-sobrenome/
├── index.html          → Apresentação do negócio
├── catalogo.html       → Catálogo interativo (JavaScript)
├── contato.html        → Formulário de contato com validação
├── css/
│   └── estilo.css      → Um único arquivo de CSS para todo o site
├── js/
│   ├── catalogo.js     → JavaScript do catálogo
│   └── contato.js      → JavaScript do formulário
├── img/                → Imagens do site
├── progresso/          → 3 prints do site em etapas diferentes
└── diario.txt          → Diário de desenvolvimento
```

## Requisitos de HTML
- [x] Template HTML5 completo: `<!DOCTYPE html>`, `lang="pt-BR"`, charset, viewport e um `<title>` diferente em cada página.
- [x] Estrutura semântica: `<header>` com o nome do negócio e um `<nav>` com links para as 3 páginas, `<main>`, `<section>/<article>` e `<footer>` com seu nome, turma e ano.
- [x] Hierarquia correta de títulos (um único `<h1>` por página, sem pular níveis).
- [x] Na `index.html`: história do negócio
- [x] Horário de funcionamento em uma tabela (`<caption>`, `<thead>`, `<tbody>`)  
- [x] Pelo menos 2 imagens com `alt`, uma delas dentro de `<figure>` com `<figcaption>`.
- [x] Os arquivos `.css` e `.js` são sempre externos (nada de `style=""`, nem de `onclick=""` no HTML).

## Requisitos de CSS
O foco deste trabalho é o JavaScript. No css só vou utilizar o básico, e não vou me atentar tanto a responsividade
- [x] Um único arquivo `css/estilo.css` ligado às 3 páginas com `<link>`.
- [ ] Uso de seletores de tipo (ex.: `body`, `h1`), de classe e de id.
- [ ] Cores, fontes e fundos definidos por você, com texto fácil de ler.
- [ ] Uso de `margin`, `padding` e `border` para deixar os cards e o formulário organizados.


