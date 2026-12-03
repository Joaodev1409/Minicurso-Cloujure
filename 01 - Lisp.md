# 01 - Lisp

Voltar: [[Minicurso-Cloujure]] · Próxima: [[02 - Introdução ao Clojure]]

## Anotações da aula

- 

## Resumo de apoio

> Os exemplos aparecem como numa sessão de REPL. A linha com o prompt (`CL-USER>` no Common Lisp, `>` no Scheme/Racket) é o que se digita; a linha seguinte é a resposta. Os exemplos são em Common Lisp, salvo indicação. O Common Lisp mostra símbolos em MAIÚSCULAS na saída.

---

### 1. Origem e história

- **1958**: John McCarthy cria o Lisp no MIT. Em 1960 publica o artigo *Recursive Functions of Symbolic Expressions and Their Computation by Machine*, que descreve a linguagem como um modelo matemático de computação, próximo do cálculo lambda de Alonzo Church.
- McCarthy pensava em escrever programas numa notação chamada M-expressões, como `car[x]`, deixando as S-expressões só para os dados. O aluno dele Steve Russell percebeu que a função `eval` do artigo podia ser implementada diretamente e a programou no IBM 704. Assim nasceu o primeiro interpretador Lisp, e as S-expressões viraram a sintaxe dos programas também.
- O nome vem de **LISt Processing**. A estrutura central é a lista encadeada.
- `car` e `cdr`, os nomes das operações básicas sobre listas, vêm de registradores do IBM 704: *Contents of the Address part of Register* e *Contents of the Decrement part of Register*.
- Por décadas foi a linguagem principal da pesquisa em **Inteligência Artificial**. Nos anos 70 e 80 chegaram a existir computadores feitos só para rodar Lisp (*Lisp Machines*).
- Só o Fortran (1957) é mais antigo entre as linguagens de alto nível ainda usadas.

**Ideias que o Lisp introduziu ou popularizou** e que hoje estão em quase toda linguagem:

| Ideia | Onde aparece hoje |
|---|---|
| Garbage collection (coleta automática de memória) | Java, Python, JavaScript, Go, C# |
| `if` como expressão que devolve valor | operador ternário, `if` do Kotlin/Rust |
| Funções como valores (passar e devolver funções) | lambdas em Java, Python, JS |
| Recursão como forma natural de repetir | todas as linguagens funcionais |
| Tipagem dinâmica | Python, JavaScript, Ruby |
| REPL (prompt interativo) | `python`, `node`, `jshell` |
| Código manipulável como dado (macros) | Rust, Elixir, Julia |

---

### 2. S-expressões: a sintaxe inteira em duas regras

Uma S-expressão é:

1. um **átomo**: número (`42`), string (`"oi"`), símbolo (`x`, `+`, `nome`); ou
2. uma **lista** de S-expressões entre parênteses: `(a b c)`.

Para avaliar uma lista, o primeiro elemento é tratado como operador e o resto como argumentos:

```lisp
CL-USER> (+ 1 2)
3
CL-USER> (+ 1 2 3 4 5)        ; o + aceita quantos argumentos quiser
15
CL-USER> (* 2 (+ 3 4))        ; primeiro avalia (+ 3 4) => 7, depois (* 2 7)
14
CL-USER> (- 10)               ; com um argumento só, o - inverte o sinal
-10
CL-USER> (/ 1 3)              ; divisão de inteiros dá uma fração exata
1/3
CL-USER> (/ 1.0 3)
0.33333334
```

Comparação com a notação comum:

| Matemática / Java | Lisp |
|---|---|
| `1 + 2 * 3` | `(+ 1 (* 2 3))` |
| `(1 + 2) * 3` | `(* (+ 1 2) 3)` |
| `max(a, b, c)` | `(max a b c)` |
| `x > 0 && x < 10` | `(and (> x 0) (< x 10))` |

Não há regras de precedência para decorar: os parênteses já dizem a ordem.

---

### 3. Listas e células cons

Toda lista Lisp é feita de **células cons**, pares com duas partes:

- o `car` (o primeiro elemento);
- o `cdr` (o resto da lista).

A lista `(1 2 3)` na memória:

```
[ 1 | • ]──►[ 2 | • ]──►[ 3 | NIL ]
```

`NIL` marca o fim da lista e também é a lista vazia `()`.

```lisp
CL-USER> (car '(1 2 3))           ; primeiro elemento
1
CL-USER> (cdr '(1 2 3))           ; o resto
(2 3)
CL-USER> (car (cdr '(1 2 3)))     ; o segundo elemento
2
CL-USER> (cadr '(1 2 3))          ; atalho para (car (cdr ...))
2
CL-USER> (cons 0 '(1 2 3))        ; cria uma célula nova na frente
(0 1 2 3)
CL-USER> (cons 1 (cons 2 (cons 3 nil)))   ; montando (1 2 3) na mão
(1 2 3)
CL-USER> (cons 1 2)               ; par que não termina em NIL: "par pontuado"
(1 . 2)
CL-USER> '()
NIL
CL-USER> (null '())
T
```

Outras operações sobre listas:

```lisp
CL-USER> (list 1 2 3)
(1 2 3)
CL-USER> (length '(a b c d))
4
CL-USER> (append '(1 2) '(3 4))
(1 2 3 4)
CL-USER> (reverse '(1 2 3))
(3 2 1)
CL-USER> (nth 2 '(a b c d))       ; índice começa em 0
C
CL-USER> (member 'c '(a b c d))   ; devolve a lista a partir do elemento
(C D)
```

`T` é o "verdadeiro" do Common Lisp, e `NIL` é ao mesmo tempo falso e lista vazia.

---

### 4. Quote: lista como dado

Sem o apóstrofo, o Lisp tenta executar a lista. Com `'` (que é o mesmo que `(quote ...)`), ela é devolvida como dado:

```lisp
CL-USER> (+ 1 2)
3
CL-USER> '(+ 1 2)
(+ 1 2)
CL-USER> (quote (+ 1 2))
(+ 1 2)
CL-USER> (car '(+ 1 2))           ; o primeiro elemento é o símbolo +
+
CL-USER> (1 2 3)                  ; sem quote: 1 não é função
; error: illegal function call
```

---

### 5. Os sete operadores primitivos

No artigo de 1960, McCarthy mostrou que só com sete operadores dá para escrever um interpretador Lisp completo, em Lisp:

| Operador | O que faz | Exemplo | Resultado |
|---|---|---|---|
| `quote` | devolve o argumento sem avaliar | `(quote a)` | `A` |
| `atom` | é átomo? | `(atom 'a)` / `(atom '(a b))` | `T` / `NIL` |
| `eq` | são o mesmo átomo? | `(eq 'a 'a)` | `T` |
| `car` | primeiro elemento | `(car '(a b c))` | `A` |
| `cdr` | resto da lista | `(cdr '(a b c))` | `(B C)` |
| `cons` | junta um elemento na frente | `(cons 'a '(b c))` | `(A B C)` |
| `cond` | condicional | ver abaixo | |

```lisp
CL-USER> (cond ((> 1 2) "maior")
               ((< 1 2) "menor")
               (t       "igual"))
"menor"
```

O `cond` testa cada par `(condição resultado)` em ordem e devolve o primeiro cuja condição é verdadeira. O `t` no final funciona como um "senão".

---

### 6. Funções

```lisp
CL-USER> (defun quadrado (x)
           (* x x))
QUADRADO
CL-USER> (quadrado 7)
49
CL-USER> (defun saudacao (nome)
           (format nil "Olá, ~a!" nome))   ; ~a insere o valor no texto
SAUDACAO
CL-USER> (saudacao "João")
"Olá, João!"
CL-USER> (format t "Linha impressa~%")      ; t = imprime; ~% = quebra de linha
Linha impressa
NIL
```

O `defun` devolve o nome da função criada. O `format t` imprime o texto e devolve `NIL`.

#### Recursão

Em Lisp, repetir é recursão: a função resolve o caso mais simples e chama a si mesma para o resto da lista.

```lisp
CL-USER> (defun tamanho (lista)
           (if (null lista)
               0                              ; lista vazia: tamanho 0
               (+ 1 (tamanho (cdr lista)))))  ; 1 + tamanho do resto
TAMANHO
CL-USER> (tamanho '(a b c d))
4
```

Como a chamada se desenrola:

```
(tamanho '(a b c d))
= (+ 1 (tamanho '(b c d)))
= (+ 1 (+ 1 (tamanho '(c d))))
= (+ 1 (+ 1 (+ 1 (tamanho '(d)))))
= (+ 1 (+ 1 (+ 1 (+ 1 (tamanho '())))))
= (+ 1 (+ 1 (+ 1 (+ 1 0))))
= 4
```

Mais exemplos:

```lisp
CL-USER> (defun soma-lista (l)
           (if (null l)
               0
               (+ (car l) (soma-lista (cdr l)))))
SOMA-LISTA
CL-USER> (soma-lista '(10 20 30))
60

CL-USER> (defun fatorial (n)
           (if (<= n 1)
               1
               (* n (fatorial (- n 1)))))
FATORIAL
CL-USER> (fatorial 5)
120
CL-USER> (fatorial 20)
2432902008176640000
CL-USER> (fatorial 30)            ; inteiros crescem sem estourar
265252859812191058636308480000000
```

#### Funções anônimas e de alta ordem

```lisp
CL-USER> ((lambda (x) (* x x)) 5)            ; função sem nome, chamada na hora
25
CL-USER> (mapcar #'quadrado '(1 2 3 4))      ; aplica a cada elemento
(1 4 9 16)
CL-USER> (mapcar (lambda (x) (+ x 10)) '(1 2 3))
(11 12 13)
CL-USER> (remove-if-not #'evenp '(1 2 3 4 5 6))   ; filtra os pares
(2 4 6)
CL-USER> (reduce #'+ '(1 2 3 4 5))           ; combina tudo num valor
15
CL-USER> (apply #'max '(3 9 2))              ; chama max com a lista como argumentos
9
CL-USER> (funcall #'+ 1 2)                   ; chama uma função guardada
3
```

O `#'` pega a função associada a um nome. No Common Lisp, funções e variáveis vivem em espaços de nomes separados (ele é um "Lisp-2"). Scheme e Clojure têm um espaço só ("Lisp-1"), então lá não existe `#'`: basta escrever `(map quadrado lista)`.

---

### 7. Código é dado (homoiconicidade)

O programa Lisp é escrito com as mesmas listas que ele manipula. Logo, um programa pode criar, inspecionar e alterar código como se fosse uma lista qualquer:

```lisp
CL-USER> (defparameter *expr* '(* 2 (+ 3 4)))
*EXPR*
CL-USER> *expr*                   ; é só uma lista
(* 2 (+ 3 4))
CL-USER> (car *expr*)             ; o operador
*
CL-USER> (eval *expr*)            ; executa a lista como código
14
CL-USER> (setf (car *expr*) '+)   ; troca o * por +
+
CL-USER> *expr*
(+ 2 (+ 3 4))
CL-USER> (eval *expr*)
9
CL-USER> (eval (list '+ 1 2 3))   ; montando código com list
6
```

#### Macros

Uma macro recebe código (ainda como lista, sem avaliar) e devolve código novo, que então é executado. Com isso o programador cria construções que a linguagem não tinha.

Exemplo: um `a-menos-que`, que executa o corpo só se a condição for falsa.

```lisp
CL-USER> (defmacro a-menos-que (condicao &body corpo)
           `(if ,condicao nil (progn ,@corpo)))
A-MENOS-QUE
CL-USER> (a-menos-que (> 1 2)
           (format t "1 não é maior que 2~%"))
1 não é maior que 2
NIL
CL-USER> (macroexpand-1 '(a-menos-que (> 1 2) (format t "oi")))
(IF (> 1 2) NIL (PROGN (FORMAT T "oi")))
T
```

- A crase `` ` `` monta uma lista modelo.
- A vírgula `,` insere um valor dentro do modelo.
- O `,@` insere os elementos de uma lista "abertos".
- O `macroexpand-1` mostra o código que a macro gerou.

Por que uma função não serviria: numa função, todos os argumentos são avaliados antes da chamada, então o corpo rodaria sempre. A macro decide o que avaliar.

---

### 8. REPL

Read, Eval, Print, Loop:

1. **Read**: lê o texto e transforma em S-expressão (lista).
2. **Eval**: avalia a expressão.
3. **Print**: mostra o resultado.
4. **Loop**: volta a esperar a próxima expressão.

Programar em Lisp é conversar com o programa enquanto ele roda: você define uma função, testa no REPL, corrige e redefine, sem reiniciar nada.

---

### 9. A família Lisp

| Dialeto | Ano | Características |
|---|---|---|
| Lisp 1.5 | 1962 | primeira versão distribuída, McCarthy e equipe no MIT |
| Scheme | 1975 | Steele e Sussman; minimalista, Lisp-1, usado no livro SICP |
| Emacs Lisp | 1985 | linguagem de extensão do editor Emacs |
| Common Lisp | 1984, ANSI em 1994 | unificou os dialetos da época; grande, Lisp-2, com sistema de objetos (CLOS) |
| Racket | 1995 | derivado do Scheme, voltado ao ensino e a criar linguagens |
| **Clojure** | 2007 | Rich Hickey; roda na JVM; dados imutáveis e foco em concorrência |

#### A mesma função em três dialetos

Fatorial e "elevar ao quadrado cada elemento":

```lisp
;; Common Lisp
CL-USER> (defun fatorial (n) (if (<= n 1) 1 (* n (fatorial (- n 1)))))
FATORIAL
CL-USER> (mapcar (lambda (x) (* x x)) '(1 2 3))
(1 4 9)
```

```scheme
;; Scheme / Racket
> (define (fatorial n) (if (<= n 1) 1 (* n (fatorial (- n 1)))))
> (fatorial 5)
120
> (map (lambda (x) (* x x)) '(1 2 3))
'(1 4 9)
```

```clojure
;; Clojure
user=> (defn fatorial [n] (if (<= n 1) 1 (* n (fatorial (dec n)))))
#'user/fatorial
user=> (fatorial 5)
120
user=> (map (fn [x] (* x x)) '(1 2 3))
(1 4 9)
```

O que muda de um para outro:

- a palavra para definir funções: `defun`, `define` ou `defn`;
- a palavra para função anônima: `lambda` ou `fn`;
- no Clojure, os parâmetros vão entre colchetes `[n]`, não entre parênteses.

A estrutura, porém, é a mesma nos três: S-expressões, operador na frente e recursão.

---

### 10. Ponte para o Clojure

O Clojure mantém do Lisp:

- S-expressões e notação prefixa;
- código como dado, macros e REPL;
- funções como valores e recursão.

E muda:

- **Mais estruturas literais**: além de `()`, tem vetor `[]`, mapa `{}` e conjunto `#{}`.
- **Imutabilidade por padrão**: nenhuma coleção é alterada no lugar.
- **Lisp-1**: funções e variáveis no mesmo espaço de nomes, sem `#'`.
- **Só `nil` e `false` são falsos**, e a lista vazia `()` não é `nil`.
- **JVM**: acesso direto a todas as bibliotecas Java.

Continua em [[02 - Introdução ao Clojure]].
