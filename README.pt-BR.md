# JS Studies

[English](README.md)

Repositório pessoal onde eu registro meu estudo de JavaScript, com foco em manipulação do DOM, animações e integração do frontend com APIs REST.

## Objetivo

Aprender JavaScript o suficiente pra manipular o DOM, tratar eventos, animar elementos e fazer requisições com fetch pra uma API de backend.

## Estrutura

```
JS-Studies/
├── lesson-01 … lesson-04/   # aulas principais
├── console-exercices/       # a1–a8: base da linguagem, saída no console
└── practice/
    ├── console/             # 01–06: prática de lógica com uma lista de "lanternas"
    └── DOM/                 # 01–04: DOM, eventos e fetch
```

## Aulas

| Aula | Assunto | Temas |
|------|---------|-------|
| [lesson-01](lesson-01) | Fundamentos de JavaScript | `const` e `let`, tipos de dados, `typeof`, objetos, funções, template literals, arrays, `push`, `for...of` |
| [lesson-02](lesson-02) | Manipulação do DOM | `querySelector`, `textContent`, `innerHTML`, `addEventListener` |
| [lesson-03](lesson-03) | Fetch API | `async`/`await`, consumo de uma API REST ([CVVJ](https://github.com/felipebsa/CVVJ)), JSON renderizado no DOM |
| [lesson-04](lesson-04) | Animação de lanternas flutuantes | `createElement`, `append`, `remove`, `setTimeout`, `Math.random`, `@keyframes` do CSS com propriedade customizada, evento `animationend` |

### lesson-04: Lanternas flutuantes

As lanternas sobem da parte de baixo da tela em velocidades aleatórias. A tela é dividida em faixas pra elas nunca se sobreporem, e cada lanterna é removida quando a animação termina, liberando a faixa pra uma nova.

## Exercícios de console

| Exercício | Temas |
|-----------|-------|
| [a1](console-exercices/a1) | Variáveis e template literals |
| [a2](console-exercices/a2) | Conversão de tipos com `Number`, `toFixed`, `isNaN` |
| [a3](console-exercices/a3) | `if` / `else if` / `else` |
| [a4](console-exercices/a4) | Laços `for` e o operador `%` |
| [a5](console-exercices/a5) | Funções com parâmetros e `return` |
| [a6](console-exercices/a6) | Arrays com `filter`, `map` e `join` |
| [a7](console-exercices/a7) | Objetos, listas de objetos, `for...of`, `find` |
| [a8](console-exercices/a8) | `sort`, `forEach`, `reduce`, `every` |

## Prática

### Console

Prática com uma lista de "lanternas" (título, votos, tema, privacidade) como dados.

| Prática | Temas |
|---------|-------|
| [01](practice/console/01) | Variáveis e condicionais |
| [02](practice/console/02) | Laços `for` e `for...of` |
| [03](practice/console/03) | Funções |
| [04](practice/console/04) | Objetos e arrays de objetos |
| [05](practice/console/05) | `forEach`, `map`, `filter`, `find` |
| [06](practice/console/06) | Funções auxiliares sobre a lista de lanternas |

### DOM

| Prática | Temas |
|---------|-------|
| [01](practice/DOM/01) | `querySelector`, `textContent`, `classList` |
| [02](practice/DOM/02) | `addEventListener`, leitura do `value` de um input |
| [03](practice/DOM/03) | Criar e remover elementos com `createElement`, `append`, `remove` |
| [04](practice/DOM/04) | `fetch` com `async`/`await` de uma API pública ([JSONPlaceholder](https://jsonplaceholder.typicode.com)) |

## Como rodar

Cada pasta é uma página independente. Abra o `index.html` dela no navegador ou use a extensão **Live Server** do VS Code.

- **lesson-01**, **console-exercices** e **practice/console** mostram tudo no console (F12 → Console).
- **lesson-03** precisa da API do [CVVJ](https://github.com/felipebsa/CVVJ) rodando em `http://localhost:8000`.
- **practice/DOM/04** precisa de internet pra acessar o JSONPlaceholder.

## Projetos relacionados

| Projeto | Descrição |
|---------|-----------|
| [CVVJ](https://github.com/felipebsa/CVVJ) | API REST usada na lesson-03 como alvo do fetch, feita com FastAPI + SQLAlchemy |

## Stack

- [JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
- [HTML5](https://developer.mozilla.org/en-US/docs/Web/HTML)
- [CSS3](https://developer.mozilla.org/en-US/docs/Web/CSS)
