# Minicurso Clojure

Anotações de tudo que for apresentado no minicurso de Clojure, uma nota por assunto, na ordem em que aparecem.

## Aulas

1. [[01 - Lisp]]: passagem rápida pela família Lisp, de onde o Clojure vem.
2. [[02 - Introdução ao Clojure]]: o que é, ferramentas, sintaxe, coleções, funções e um exemplo de projeto do prof. Dalton (UFCG).
3. [[03 - Programação Funcional com Python]]: pilares da programação funcional, dataclasses, mapas em Clojure e funções de alta ordem.

## Dúvidas para levar

- Custo de processamento: Clojure na JVM gasta menos CPU e memória que Java ou outras linguagens? Quando vale otimizar (type hints, transients)?
- É por desempenho que bancos como o Nubank usam Clojure, ou por imutabilidade, segurança e produtividade? Qual o papel do Datomic nisso?
- O tempo de inicialização da JVM pesa em quê (scripts, serverless)? GraalVM ou Babashka resolvem?

## Registro

- 2026-12-02: pasta e índice criados; primeira nota sobre Lisp.
- 2026-12-02: nota de introdução ao Clojure; busquei material do prof. Dalton Serey (UFCG) e só achei o repositório time-lib no GitHub dele, usado como exemplo.
- 2026-12-02: seção sobre S-expressões na nota 02 (átomos e listas, avaliação, árvore, quote, código como dado, formas especiais).
- 2026-12-02: notas 01 e 02 reescritas com mais detalhe e exemplos de REPL com saída (Lisp: cons, recursão, macros; Clojure: tipos, coleções, funções, recursão, lazy, threading, atoms, interop, exemplo completo).
- 2026-12-02: exemplos da nota 02 conferidos no Clojure 1.12 (327 expressões); corrigidas mensagens de erro (long overflow, REPL:0:0) e ordem de impressão de conjuntos. A nota 01 (Common Lisp) não foi executada.
- 2026-12-02: nota 03 sobre programação funcional em Python começando por dataclass; 128 exemplos conferidos no Python 3.13.
- 2026-12-02: seção 7 da nota 03 sobre mapas em Clojure (definição, criar, ler, assoc/update, aninhados, percorrer, desestruturar, defrecord) comparando com dataclass; exemplos conferidos no Clojure 1.12.
- 2026-12-02: seção 9 da nota 03 sobre funções de alta ordem em Python (funções como valores, lambda, map/filter/reduce, key, closures, partial, composição, decoradores, cache); 231 exemplos Python conferidos.
- 2026-12-02: seção 10 da nota 03 sobre map, filter e reduce em Clojure (definições, passo a passo, variações, reduced, reductions, implementações próprias, transducers); exemplos conferidos no Clojure 1.12.
- 2026-12-03: pasta virou repositório git ligado a github.com/Joaodev1409/Minicurso-Cloujure (o remoto estava vazio). Pendente: primeiro commit e push.
