# 02 - Introdução ao Clojure

Voltar: [[Minicurso-Cloujure]] · Anterior: [[01 - Lisp]] · Próxima: [[03 - Programação Funcional com Python]]

## Anotações da aula

- 

## Resumo de apoio

> Os exemplos aparecem como numa sessão de REPL: `user=>` é o prompt, e a linha seguinte é a resposta. Quando algo é **impresso** (com `println`, por exemplo), o texto aparece primeiro, e depois vem o valor devolvido pela expressão (muitas vezes `nil`). Comentários começam com `;`.

---

### 1. O que é Clojure

- Criado por **Rich Hickey** em 2007. É um dialeto de Lisp (ver [[01 - Lisp]]) que roda na **JVM**, a máquina virtual do Java.
- Existem também o **ClojureScript**, que compila para JavaScript (navegador e Node), o **ClojureCLR**, para .NET, e o **Babashka**, um interpretador rápido para scripts.
- É uma linguagem **funcional**, **dinâmica** (os tipos são verificados em tempo de execução) e **compilada**: cada expressão vira bytecode da JVM, mesmo quando digitada no REPL.

As ideias centrais da linguagem:

| Ideia | O que significa na prática |
|---|---|
| Imutabilidade | listas, vetores, mapas e conjuntos nunca mudam; "alterar" devolve uma versão nova |
| Dados simples | o programa é modelado com mapas e vetores, não com classes |
| Funções puras | a maior parte do código recebe valores e devolve valores, sem efeitos colaterais |
| Estado controlado | quando algo precisa mudar (um contador, um cache), usa-se uma referência explícita, como o `atom` |
| Desenvolvimento no REPL | o programa é construído testando pedaço por pedaço, com ele rodando |
| Interoperabilidade | qualquer classe ou biblioteca Java pode ser usada diretamente |

Onde é usado: o **Nubank** é o maior caso no Brasil (e um dos maiores do mundo, com milhares de serviços em Clojure). Também é usado em Walmart, Apple, Netflix, CircleCI e no banco de dados **Datomic**, do próprio Rich Hickey.

---

### 2. Ferramentas e REPL

- **Clojure CLI** (`clj` / `clojure`): ferramenta oficial. Abre o REPL e roda programas. As dependências vão no arquivo `deps.edn`.
- **Leiningen** (`lein`): ferramenta mais antiga e ainda muito usada, configurada no `project.clj`.
- **Editores**: VS Code com a extensão **Calva**, IntelliJ com **Cursive**, Emacs com **CIDER**. Todos conectam o editor ao REPL: você avalia a expressão sob o cursor sem sair do arquivo.
- Para testar sem instalar nada: sites que rodam ClojureScript no navegador, como o *TryClojure*.

Abrindo o REPL:

```
$ clj
Clojure 1.12.0
user=> (+ 1 2)
3
user=> (println "Olá, Clojure!")
Olá, Clojure!
nil
```

Recursos do REPL que ajudam a estudar:

```clojure
user=> (+ 10 20)
30
user=> (* *1 2)           ; *1 guarda o último resultado, *2 o penúltimo
60
user=> (doc inc)          ; mostra a documentação de uma função
-------------------------
clojure.core/inc
([x])
  Returns a number one greater than num. Does not auto-promote
  longs, will throw on overflow. See also: inc'
nil
user=> (find-doc "upper")  ; procura funções pela documentação
user=> (source dec)        ; mostra o código-fonte da função
```

---

### 3. S-expressões

S-expressão (de *symbolic expression*, abreviada como "sexp") é a forma como todo código Lisp é escrito, e o Clojure herda isso. A definição é recursiva: uma S-expressão é

1. um **átomo**: um valor simples, como `42`, `"oi"`, `:nome`, `true`, `nil` ou um símbolo como `x` e `+`; ou
2. uma **lista de S-expressões** entre parênteses, como `(a b c)`, em que cada elemento também pode ser uma lista.

Só com essas duas regras dá para escrever qualquer programa.

#### Como uma S-expressão é avaliada

| O que é | Resultado da avaliação | Exemplo |
|---|---|---|
| número, string, keyword, `true`/`false`/`nil` | o próprio valor | `42` → `42` |
| símbolo | o valor ligado ao nome | `pi` → `3.14159` |
| lista `(f a b)` | chama `f` com os argumentos `a` e `b` | `(+ 1 2)` → `3` |

```clojure
user=> 42
42
user=> "texto"
"texto"
user=> :nome
:nome
user=> +                  ; o símbolo + vale uma função
#object[clojure.core$_PLUS_ 0x6e1d8f9e "clojure.core$_PLUS_@6e1d8f9e"]
user=> (+ 1 2)
3
user=> x                  ; símbolo sem valor definido
Syntax error compiling at (REPL:0:0).
Unable to resolve symbol: x in this context
```

(O código depois do `0x` muda a cada execução: é um endereço de memória.)

Na lista, a primeira posição é o **operador** e as outras são os **argumentos**. Os argumentos são avaliados primeiro, de dentro para fora, e depois a função é aplicada:

```clojure
user=> (* 2 (+ 3 4))
14
;; 1. avalia (+ 3 4)  => 7
;; 2. avalia (* 2 7)  => 14

user=> (+ (* 2 3) (- 10 4) (/ 8 2))
16
;; (* 2 3) => 6, (- 10 4) => 6, (/ 8 2) => 4, então (+ 6 6 4) => 16
```

#### A S-expressão é uma árvore

`(* 2 (+ 3 4))` vista como árvore. Cada lista é um nó, e o primeiro elemento dela é o operador:

```
      *
     / \
    2   +
       / \
      3   4
```

Os parênteses deixam essa árvore explícita no texto, então não há regra de precedência. `2 * 3 + 4` precisa de convenção para saber o que vem primeiro; `(+ (* 2 3) 4)` só tem uma leitura possível.

| Notação infixa (Java, Python) | S-expressão |
|---|---|
| `1 + 2 + 3` | `(+ 1 2 3)` |
| `max(a, b)` | `(max a b)` |
| `x > 0 && y > 0` | `(and (> x 0) (> y 0))` |
| `a < b < c` | `(< a b c)` |
| `if (x > 0) a else b` | `(if (> x 0) a b)` |
| `s.toUpperCase()` | `(.toUpperCase s)` |

Operador, chamada de função e `if` têm a mesma forma: não existem casos especiais de sintaxe.

#### Quote: lista como dado

Às vezes você quer a lista em si, sem chamar nada. O `'` (abreviação de `quote`) impede a avaliação:

```clojure
user=> (+ 1 2)
3
user=> '(+ 1 2)                 ; a lista é devolvida como dado
(+ 1 2)
user=> (quote (+ 1 2))          ; mesma coisa, escrita por extenso
(+ 1 2)
user=> (first '(+ 1 2))         ; o primeiro elemento é o símbolo +
+
user=> (count '(+ 1 2))
3
user=> (1 2 3)                  ; sem quote: 1 não é função
Execution error (ClassCastException) at user/eval1 (REPL:1).
class java.lang.Long cannot be cast to class clojure.lang.IFn (java.lang.Long is in module java.base of loader 'bootstrap'; clojure.lang.IFn is in unnamed module of loader 'app')
```

#### Código é dado

Como código e dados têm a mesma estrutura, um programa pode montar código e executá-lo:

```clojure
user=> (def expr (list '+ 1 2 3))   ; monta a lista (+ 1 2 3)
#'user/expr
user=> expr
(+ 1 2 3)
user=> (eval expr)                  ; executa a lista como código
6
user=> (eval (cons '* (rest expr))) ; troca o + por *
6
user=> (eval (list '* 4 5))
20
user=> (read-string "(+ 1 2)")      ; o texto vira lista (o "Read" do REPL)
(+ 1 2)
user=> (eval (read-string "(+ 1 2)"))
3
```

É isso que permite as **macros** (seção 13). `when`, `cond`, `->` e `->>` são macros: recebem código e devolvem outro código.

#### Formas especiais

Algumas listas não seguem a regra "avalia todos os argumentos e chama a função". São as **formas especiais**: `def`, `if`, `do`, `let`, `fn`, `quote`, `loop`, `recur`, `try`. O `if`, por exemplo, só avalia o ramo escolhido:

```clojure
user=> (if true "sim" (/ 1 0))   ; o (/ 1 0) nunca roda
"sim"
user=> (/ 1 0)
Execution error (ArithmeticException) at user/eval5 (REPL:1).
Divide by zero
```

A sintaxe continua sendo uma S-expressão, mas cada forma tem a própria regra de avaliação.

#### O que o Clojure acrescenta

O Lisp clássico tinha basicamente átomos e listas. O Clojure tem outras estruturas literais, que também aparecem dentro do código:

```clojure
(defn soma [a b]      ; os parâmetros vêm num vetor [], não numa lista
  (+ a b))

(let [x 1, y 2]       ; os pares nome/valor do let também vão num vetor
  {:x x :y y})        ; e o resultado é um mapa {}
```

Só a lista `()` significa "chame isto". Vetores, mapas e conjuntos são avaliados elemento por elemento e devolvidos como estrutura:

```clojure
user=> [(+ 1 1) (* 2 2)]
[2 4]
user=> {:soma (+ 1 1) :produto (* 2 2)}
{:soma 2, :produto 4}
```

(Vírgulas são opcionais em Clojure, tratadas como espaço. O REPL as coloca entre os pares de um mapa só para facilitar a leitura.)

---

### 4. Tipos de dados

```clojure
user=> (type 42)
java.lang.Long
user=> (type 3.14)
java.lang.Double
user=> (type 1/3)
clojure.lang.Ratio
user=> (type "texto")
java.lang.String
user=> (type \a)
java.lang.Character
user=> (type :nome)
clojure.lang.Keyword
user=> (type 'nome)
clojure.lang.Symbol
user=> (type true)
java.lang.Boolean
user=> (type nil)
nil
```

Muitos tipos são do próprio Java (`Long`, `String`, `Double`), por isso a integração com a JVM é direta.

#### Números

```clojure
user=> (+ 1 2 3)
6
user=> (/ 10 4)              ; divisão de inteiros dá fração exata
5/2
user=> (/ 10 5)
2
user=> (/ 10.0 4)            ; com um decimal, o resultado é decimal
2.5
user=> (double 5/2)
2.5
user=> (quot 17 5)           ; quociente inteiro
3
user=> (rem 17 5)            ; resto
2
user=> (mod -7 3)            ; módulo (sempre com o sinal do divisor)
2
user=> (rem -7 3)
-1
user=> (inc 5)
6
user=> (dec 5)
4
user=> (max 3 9 2)
9
user=> (+ 0.1 0.2)           ; ponto flutuante, como em qualquer linguagem
0.30000000000000004
user=> (Math/sqrt 16)        ; funções matemáticas do Java
4.0
user=> (Math/pow 2 10)
1024.0
```

Inteiros grandes: as operações normais **não** promovem para inteiro grande e dão erro se estourarem. As versões com apóstrofo (`+'`, `*'`, `inc'`) promovem automaticamente para `BigInt`, marcado com `N` no fim:

```clojure
user=> (* 9999999999 9999999999)
Execution error (ArithmeticException) at java.lang.Math/multiplyExact (Math.java:1035).
long overflow
user=> (*' 9999999999 9999999999)
99999999980000000001N
user=> 12345678901234567890N    ; literal BigInt
12345678901234567890N
```

#### Strings e caracteres

```clojure
user=> (str "Olá, " "mundo" "!")     ; concatena
"Olá, mundo!"
user=> (str "nota: " 9.5 " " :ok)    ; converte qualquer coisa em texto
"nota: 9.5 :ok"
user=> (str "a" nil "b")             ; nil vira texto vazio
"ab"
user=> (count "Clojure")
7
user=> (subs "Clojure" 0 3)          ; substring do índice 0 até 3 (exclusivo)
"Clo"
user=> (subs "Clojure" 3)
"jure"
user=> (first "Clojure")             ; string também é uma sequência de caracteres
\C
user=> (reverse "abc")               ; devolve sequência de caracteres
(\c \b \a)
user=> (apply str (reverse "abc"))   ; junta de volta numa string
"cba"
user=> (format "%s tem %d anos" "Ana" 20)
"Ana tem 20 anos"
```

A biblioteca `clojure.string` tem as funções de texto mais comuns:

```clojure
user=> (require '[clojure.string :as str])
nil
user=> (str/upper-case "clojure")
"CLOJURE"
user=> (str/split "maçã,banana,uva" #",")    ; #"..." é uma expressão regular
["maçã" "banana" "uva"]
user=> (str/join ", " ["a" "b" "c"])
"a, b, c"
user=> (str/trim "   espaços   ")
"espaços"
user=> (str/replace "o rato roeu" "r" "R")
"o Rato Roeu"
user=> (str/includes? "Clojure" "jure")
true
user=> (str/blank? "   ")
true
```

#### Keywords e símbolos

- **Keyword** (`:nome`) é um identificador que vale ele mesmo. É usada principalmente como chave de mapa.
- **Símbolo** (`nome`) é um nome que aponta para um valor, como uma variável.

```clojure
user=> :cor
:cor
user=> (keyword "cor")
:cor
user=> (name :cor)           ; o texto da keyword
"cor"
user=> (= :cor :cor)
true
user=> 'qualquer-nome        ; símbolo com quote: não é avaliado
qualquer-nome
```

#### Verdadeiro e falso

Em Clojure, **só `nil` e `false` são falsos**. Todo o resto é verdadeiro, inclusive `0`, `""` e `[]`. Isso é diferente de Python e JavaScript.

```clojure
user=> (if 0 "verdadeiro" "falso")
"verdadeiro"
user=> (if "" "verdadeiro" "falso")
"verdadeiro"
user=> (if [] "verdadeiro" "falso")
"verdadeiro"
user=> (if nil "verdadeiro" "falso")
"falso"
user=> (if false "verdadeiro" "falso")
"falso"
user=> (nil? nil)
true
user=> (empty? [])           ; para testar coleção vazia, use empty?
true
```

#### Igualdade

```clojure
user=> (= 1 1)
true
user=> (= "abc" "abc")       ; compara o conteúdo, não a referência
true
user=> (= [1 2 3] [1 2 3])
true
user=> (= [1 2 3] '(1 2 3))  ; vetor e lista com os mesmos elementos são iguais
true
user=> (= {:a 1 :b 2} {:b 2 :a 1})  ; a ordem das chaves não importa
true
user=> (= 1 1.0)             ; inteiro e decimal são tipos diferentes para =
false
user=> (== 1 1.0)            ; == compara só o valor numérico
true
user=> (not= 1 2)
true
```

---

### 5. Coleções

As quatro coleções principais, todas **imutáveis**:

| Coleção | Literal | Usada para |
|---|---|---|
| Lista | `'(1 2 3)` | código; sequências acessadas pela frente |
| Vetor | `[1 2 3]` | sequências com acesso por índice (a mais usada) |
| Mapa | `{:a 1 :b 2}` | pares chave → valor |
| Conjunto | `#{1 2 3}` | elementos sem repetição |

#### Listas

```clojure
user=> '(1 2 3)
(1 2 3)
user=> (list 1 2 3)
(1 2 3)
user=> (first '(10 20 30))
10
user=> (rest '(10 20 30))
(20 30)
user=> (cons 0 '(1 2 3))
(0 1 2 3)
user=> (conj '(1 2 3) 0)     ; conj na lista adiciona NA FRENTE
(0 1 2 3)
```

#### Vetores

```clojure
user=> [10 20 30]
[10 20 30]
user=> (vector 10 20 30)
[10 20 30]
user=> (conj [10 20 30] 40)  ; conj no vetor adiciona NO FINAL
[10 20 30 40]
user=> (nth [10 20 30] 1)    ; índice começa em 0
20
user=> ([10 20 30] 1)        ; o vetor também funciona como função do índice
20
user=> (get [10 20 30] 5)    ; get devolve nil se o índice não existe
nil
user=> (get [10 20 30] 5 :nada)  ; ou um valor padrão
:nada
user=> (nth [10 20 30] 5)    ; nth dá erro
Execution error (IndexOutOfBoundsException) at user/eval23 (REPL:1).
null
user=> (assoc [10 20 30] 1 99)   ; "troca" o índice 1
[10 99 30]
user=> (count [10 20 30])
3
user=> (last [10 20 30])
30
user=> (subvec [1 2 3 4 5] 1 3)
[2 3]
user=> (into [1 2] [3 4 5])  ; junta coleções
[1 2 3 4 5]
```

O `conj` adiciona onde é mais eficiente para cada coleção: na frente da lista (que é encadeada) e no fim do vetor.

#### Mapas

```clojure
user=> (def pessoa {:nome "Ana" :idade 20 :curso "Computação"})
#'user/pessoa
user=> (get pessoa :nome)
"Ana"
user=> (:nome pessoa)          ; keyword como função: forma mais comum
"Ana"
user=> (pessoa :idade)         ; o mapa como função também funciona
20
user=> (:telefone pessoa)      ; chave que não existe
nil
user=> (:telefone pessoa "sem telefone")
"sem telefone"
user=> (assoc pessoa :cidade "Campina Grande")      ; adiciona ou troca
{:nome "Ana", :idade 20, :curso "Computação", :cidade "Campina Grande"}
user=> (dissoc pessoa :curso)                       ; remove
{:nome "Ana", :idade 20}
user=> (update pessoa :idade inc)                   ; aplica função ao valor
{:nome "Ana", :idade 21, :curso "Computação"}
user=> (update pessoa :idade + 5)
{:nome "Ana", :idade 25, :curso "Computação"}
user=> pessoa                                       ; o original não mudou
{:nome "Ana", :idade 20, :curso "Computação"}
user=> (keys pessoa)
(:nome :idade :curso)
user=> (vals pessoa)
("Ana" 20 "Computação")
user=> (contains? pessoa :nome)
true
user=> (merge {:a 1 :b 2} {:b 20 :c 30})            ; a chave repetida fica com o último valor
{:a 1, :b 20, :c 30}
user=> (select-keys pessoa [:nome :curso])
{:nome "Ana", :curso "Computação"}
```

Mapas aninhados:

```clojure
user=> (def aluno {:nome "Bruno" :endereco {:cidade "Campina Grande" :uf "PB"}})
#'user/aluno
user=> (get-in aluno [:endereco :cidade])
"Campina Grande"
user=> (assoc-in aluno [:endereco :cidade] "João Pessoa")
{:nome "Bruno", :endereco {:cidade "João Pessoa", :uf "PB"}}
user=> (update-in aluno [:nome] str " Silva")
{:nome "Bruno Silva", :endereco {:cidade "Campina Grande", :uf "PB"}}
```

(Mapas pequenos, de até 8 chaves, mantêm a ordem de inserção na impressão. Os maiores não garantem ordem.)

#### Conjuntos

```clojure
user=> (def cores #{:azul :verde})
#'user/cores
user=> (conj cores :vermelho)   ; a ordem de impressão não é garantida
#{:verde :vermelho :azul}
user=> (conj cores :azul)       ; já existe: nada muda
#{:verde :azul}
user=> (disj cores :azul)
#{:verde}
user=> (contains? cores :azul)
true
user=> (cores :azul)            ; o conjunto como função devolve o elemento ou nil
:azul
user=> (cores :roxo)
nil
user=> (count (set [1 2 2 3 3 3]))   ; set remove duplicados
3
user=> (sorted-set 3 1 2)       ; conjunto ordenado
#{1 2 3}
user=> (require '[clojure.set :as set])
nil
user=> (set/intersection #{1 2 3} #{2 3 4})   ; elementos em comum
#{3 2}
user=> (set/union #{1 2} #{2 3})              ; todos, sem repetir
#{1 3 2}
user=> (set/difference #{1 2 3} #{2})         ; os do primeiro que não estão no segundo
#{1 3}
```

#### Imutabilidade na prática

```clojure
user=> (def v [1 2 3])
#'user/v
user=> (def v2 (conj v 4))
#'user/v2
user=> v
[1 2 3]
user=> v2
[1 2 3 4]
```

`v` nunca muda. `conj` cria `v2`, que **compartilha** a estrutura interna com `v` (as coleções são árvores; só a parte nova é criada). Por isso a cópia é barata e é seguro compartilhar coleções entre threads.

#### Sequências: uma interface para todas as coleções

Quase todas as funções de coleção trabalham com **sequências** (`seq`). Qualquer coleção vira sequência, e as mesmas funções servem para todas:

```clojure
user=> (first [1 2 3])
1
user=> (first '(1 2 3))
1
user=> (first #{:a})
:a
user=> (first {:a 1 :b 2})      ; um mapa vira sequência de pares [chave valor]
[:a 1]
user=> (seq {:a 1 :b 2})
([:a 1] [:b 2])
user=> (rest [1 2 3])           ; rest devolve sequência, não vetor
(2 3)
user=> (seq [])                 ; coleção vazia vira nil
nil
user=> (map inc #{1})           ; map funciona em qualquer coleção
(2)
```

---

### 6. Definições e funções

#### def e let

```clojure
user=> (def pi 3.14159)          ; nome global no namespace
#'user/pi
user=> (* 2 pi)
6.28318
user=> (let [raio 2               ; nomes locais, só valem dentro do let
             area (* pi raio raio)]
         (str "Área: " area))
"Área: 12.56636"
user=> raio                       ; fora do let, raio não existe
Syntax error compiling at (REPL:0:0).
Unable to resolve symbol: raio in this context
```

`#'user/pi` é o que o `def` devolve: uma **var** chamada `pi` no namespace `user`.

#### defn

```clojure
user=> (defn quadrado
         "Devolve x elevado ao quadrado."   ; docstring (opcional)
         [x]                                 ; vetor de parâmetros
         (* x x))                            ; corpo: o último valor é o retorno
#'user/quadrado
user=> (quadrado 7)
49
user=> (doc quadrado)
-------------------------
user/quadrado
([x])
  Devolve x elevado ao quadrado.
nil
```

Não existe `return`: a função devolve o valor da última expressão do corpo.

```clojure
user=> (defn imc [peso altura]
         (let [valor (/ peso (* altura altura))]
           (cond
             (< valor 18.5) "abaixo do peso"
             (< valor 25)   "normal"
             :else          "acima do peso")))
#'user/imc
user=> (imc 70 1.75)
"normal"
user=> (imc 50 1.80)
"abaixo do peso"
```

#### Várias aridades (número de argumentos)

```clojure
user=> (defn saudacao
         ([] (saudacao "mundo"))                  ; sem argumentos
         ([nome] (str "Olá, " nome "!"))          ; com um
         ([nome sobrenome] (saudacao (str nome " " sobrenome))))  ; com dois
#'user/saudacao
user=> (saudacao)
"Olá, mundo!"
user=> (saudacao "João")
"Olá, João!"
user=> (saudacao "João" "Victor")
"Olá, João Victor!"
user=> (saudacao "a" "b" "c")
Execution error (ArityException) at user/eval30 (REPL:1).
Wrong number of args (3) passed to: user/saudacao
```

#### Argumentos variáveis

O `&` junta os argumentos restantes numa sequência:

```clojure
user=> (defn media [& numeros]
         (/ (apply + numeros) (count numeros)))
#'user/media
user=> (media 7 8 9)
8
user=> (media 7 8)
15/2
user=> (defn apresentar [nome & hobbies]
         (str nome " gosta de " (clojure.string/join " e " hobbies)))
#'user/apresentar
user=> (apresentar "Ana" "xadrez" "música")
"Ana gosta de xadrez e música"
```

#### Funções anônimas

```clojure
user=> (fn [x] (* x 3))          ; cria a função, sem nome
#object[user$eval40$fn__41 0x1a2b3c4d "user$eval40$fn__41@1a2b3c4d"]
user=> ((fn [x] (* x 3)) 5)      ; cria e chama na hora
15
user=> (#(* % 3) 5)              ; forma curta: % é o argumento
15
user=> (#(+ %1 %2) 3 4)          ; %1, %2... para vários argumentos
7
user=> (def triplo (fn [x] (* x 3)))   ; defn é atalho para def + fn
#'user/triplo
user=> (triplo 10)
30
```

#### Desestruturação

Tirar partes de vetores e mapas direto nos parâmetros ou no `let`:

```clojure
user=> (let [[a b c] [10 20 30]]
         (+ a b c))
60
user=> (let [[primeiro & resto] [1 2 3 4]]
         {:primeiro primeiro :resto resto})
{:primeiro 1, :resto (2 3 4)}
user=> (let [{:keys [nome idade]} {:nome "Ana" :idade 20}]
         (str nome " tem " idade " anos"))
"Ana tem 20 anos"
user=> (defn descrever [{:keys [nome curso] :or {curso "não informado"}}]
         (str nome " - " curso))
#'user/descrever
user=> (descrever {:nome "Ana" :curso "Computação"})
"Ana - Computação"
user=> (descrever {:nome "Bruno"})          ; :or define valor padrão
"Bruno - não informado"
user=> (defn distancia [[x1 y1] [x2 y2]]    ; desestruturando dois pontos
         (Math/sqrt (+ (Math/pow (- x2 x1) 2) (Math/pow (- y2 y1) 2))))
#'user/distancia
user=> (distancia [0 0] [3 4])
5.0
```

#### Closures

Uma função criada dentro de outra "lembra" das variáveis de onde nasceu:

```clojure
user=> (defn somador [n]
         (fn [x] (+ x n)))        ; a função devolvida guarda o n
#'user/somador
user=> (def mais10 (somador 10))
#'user/mais10
user=> (def mais100 (somador 100))
#'user/mais100
user=> (mais10 5)
15
user=> (mais100 5)
105
```

---

### 7. Controle de fluxo

Tudo é expressão: `if`, `when` e `cond` **devolvem valor**, como o operador ternário de outras linguagens.

```clojure
user=> (if (> 5 3) "maior" "menor")
"maior"
user=> (if (> 1 3) "maior")       ; sem o "senão", devolve nil
nil
user=> (def resultado (if (even? 4) :par :impar))   ; o valor do if vai para a var
#'user/resultado
user=> resultado
:par
```

`do` agrupa várias expressões e devolve a última. `when` é um `if` sem "senão" com um `do` embutido:

```clojure
user=> (if true
         (do (println "primeiro")
             (println "segundo")
             :fim))
primeiro
segundo
:fim
user=> (when (> 10 5)
         (println "10 é maior")
         :ok)
10 é maior
:ok
user=> (when false (println "nunca"))
nil
```

`cond` para vários casos e `case` para comparar com valores fixos:

```clojure
user=> (defn classificar [nota]
         (cond
           (>= nota 9) "excelente"
           (>= nota 7) "aprovado"
           (>= nota 4) "final"
           :else       "reprovado"))     ; :else é só uma keyword verdadeira
#'user/classificar
user=> (map classificar [9.5 7 5 2])
("excelente" "aprovado" "final" "reprovado")

user=> (defn dia-da-semana [n]
         (case n
           1 "domingo"
           7 "sábado"
           "dia útil"))                  ; o último valor sozinho é o padrão
#'user/dia-da-semana
user=> (dia-da-semana 1)
"domingo"
user=> (dia-da-semana 3)
"dia útil"
```

`if-let` e `when-let` testam e dão nome ao valor ao mesmo tempo:

```clojure
user=> (def usuarios {1 "Ana" 2 "Bruno"})
#'user/usuarios
user=> (defn buscar [id]
         (if-let [nome (get usuarios id)]
           (str "Encontrado: " nome)
           "Não encontrado"))
#'user/buscar
user=> (buscar 1)
"Encontrado: Ana"
user=> (buscar 9)
"Não encontrado"
```

Lógica:

```clojure
user=> (and true 1 "x")    ; devolve o último valor se todos forem verdadeiros
"x"
user=> (and 1 nil 3)       ; ou o primeiro falso
nil
user=> (or nil false 5)    ; devolve o primeiro verdadeiro
5
user=> (or nil :padrao)    ; padrão comum para valor default
:padrao
user=> (not nil)
true
```

---

### 8. Recursão e repetição

Clojure não tem `for` nem `while` no estilo de Java. Repetição se faz com recursão ou, mais comum, com funções de sequência (seção 9).

#### Recursão simples

```clojure
user=> (defn fatorial [n]
         (if (<= n 1)
           1
           (* n (fatorial (dec n)))))
#'user/fatorial
user=> (fatorial 5)
120
user=> (fatorial 20)
2432902008176640000
user=> (fatorial 21)                ; passa do limite do Long
Execution error (ArithmeticException) at java.lang.Math/multiplyExact (Math.java:1035).
long overflow
```

Trocando `*` por `*'`, o resultado vira `BigInt` quando precisa:

```clojure
user=> (defn fatorial [n]
         (if (<= n 1)
           1
           (*' n (fatorial (dec n)))))
#'user/fatorial
user=> (fatorial 25)
15511210043330985984000000N
```

#### loop / recur

A JVM não otimiza chamadas recursivas no final da função, então uma recursão muito profunda estoura a pilha (`StackOverflowError`). A solução é `loop`/`recur`: o `recur` volta ao início do `loop` com novos valores, sem empilhar chamadas.

```clojure
user=> (defn fatorial-loop [n]
         (loop [i n, acc 1]              ; i e acc começam com n e 1
           (if (<= i 1)
             acc
             (recur (dec i) (*' acc i))))) ; volta ao loop com i-1 e acc*i
#'user/fatorial-loop
user=> (fatorial-loop 5)
120
```

Passo a passo de `(fatorial-loop 5)`:

| Volta | i | acc |
|---|---|---|
| 1 | 5 | 1 |
| 2 | 4 | 5 |
| 3 | 3 | 20 |
| 4 | 2 | 60 |
| 5 | 1 | 120 → devolve |

```clojure
user=> (defn somar-ate [n]
         (loop [i 1, soma 0]
           (if (> i n)
             soma
             (recur (inc i) (+ soma i)))))
#'user/somar-ate
user=> (somar-ate 100)
5050
user=> (somar-ate 1000000)      ; um milhão de voltas, sem estourar a pilha
500000500000
```

O `recur` também pode ser usado direto dentro de uma função, sem `loop`:

```clojure
user=> (defn contagem [n]
         (when (pos? n)
           (println n)
           (recur (dec n))))
#'user/contagem
user=> (contagem 3)
3
2
1
nil
```

#### doseq e dotimes: repetir por efeito

Para imprimir ou executar algo para cada item (efeito colateral, sem montar resultado):

```clojure
user=> (doseq [fruta ["maçã" "banana" "uva"]]
         (println "Fruta:" fruta))
Fruta: maçã
Fruta: banana
Fruta: uva
nil
user=> (dotimes [i 3]
         (println "volta" i))
volta 0
volta 1
volta 2
nil
```

#### for: compreensão de listas

O `for` do Clojure **não** é um laço: ele monta uma sequência nova, como as *list comprehensions* do Python.

```clojure
user=> (for [x [1 2 3]] (* x x))
(1 4 9)
user=> (for [x [1 2 3], y [:a :b]] [x y])          ; todas as combinações
([1 :a] [1 :b] [2 :a] [2 :b] [3 :a] [3 :b])
user=> (for [x (range 10) :when (even? x)] x)      ; com filtro
(0 2 4 6 8)
```

---

### 9. Funções de alta ordem

Funções que recebem ou devolvem funções. São a forma principal de trabalhar com coleções em Clojure.

#### map, filter, reduce

```clojure
user=> (map inc [1 2 3])                     ; aplica a cada elemento
(2 3 4)
user=> (map str [1 2 3])
("1" "2" "3")
user=> (map + [1 2 3] [10 20 30])            ; com duas coleções, vai par a par
(11 22 33)
user=> (filter even? [1 2 3 4 5 6])          ; mantém os que passam no teste
(2 4 6)
user=> (remove even? [1 2 3 4 5 6])          ; o contrário de filter
(1 3 5)
user=> (reduce + [1 2 3 4 5])                ; combina tudo num valor
15
user=> (reduce + 100 [1 2 3])                ; com valor inicial
106
user=> (reduce max [3 9 2 7])
9
```

Como o `reduce` funciona, passo a passo:

```clojure
(reduce + [1 2 3 4 5])
;; (+ 1 2)   => 3
;; (+ 3 3)   => 6
;; (+ 6 4)   => 10
;; (+ 10 5)  => 15
```

`reduce` com uma função própria, montando um mapa:

```clojure
user=> (reduce (fn [acc palavra]
                 (assoc acc palavra (count palavra)))
               {}
               ["sol" "lua" "estrela"])
{"sol" 3, "lua" 3, "estrela" 7}
```

#### Outras funções úteis

```clojure
user=> (range 5)
(0 1 2 3 4)
user=> (range 1 11 2)                ; de 1 até 11 (exclusivo), de 2 em 2
(1 3 5 7 9)
user=> (take 3 [10 20 30 40 50])
(10 20 30)
user=> (drop 3 [10 20 30 40 50])
(40 50)
user=> (take-while #(< % 4) [1 2 3 4 5 1])
(1 2 3)
user=> (sort [3 1 4 1 5 9 2])
(1 1 2 3 4 5 9)
user=> (sort > [3 1 4 1 5])          ; ordem decrescente
(5 4 3 1 1)
user=> (sort-by count ["banana" "uva" "maçã"])
("uva" "maçã" "banana")
user=> (distinct [1 2 2 3 3 3])
(1 2 3)
user=> (frequencies ["a" "b" "a" "c" "a"])
{"a" 3, "b" 1, "c" 1}
user=> (group-by even? [1 2 3 4 5 6])
{false [1 3 5], true [2 4 6]}
user=> (partition 2 [1 2 3 4 5 6])
((1 2) (3 4) (5 6))
user=> (interleave [:a :b :c] [1 2 3])
(:a 1 :b 2 :c 3)
user=> (zipmap [:nome :idade] ["Ana" 20])
{:nome "Ana", :idade 20}
user=> (some even? [1 3 5 6])        ; algum passa no teste?
true
user=> (every? pos? [1 2 3])         ; todos passam?
true
user=> (apply max [3 9 2])           ; usa a coleção como lista de argumentos
9
user=> (mapcat reverse [[1 2] [3 4]]) ; map e depois concatena
(2 1 4 3)
user=> (flatten [1 [2 [3 4]] 5])
(1 2 3 4 5)
```

#### Criando funções a partir de funções

```clojure
user=> (def dobro (partial * 2))     ; fixa o primeiro argumento
#'user/dobro
user=> (dobro 21)
42
user=> (def inc-e-texto (comp str inc))   ; compõe: primeiro inc, depois str
#'user/inc-e-texto
user=> (inc-e-texto 9)
"10"
user=> ((juxt first last count) [10 20 30])   ; aplica várias funções ao mesmo valor
[10 30 3]
user=> (map (complement even?) [1 2 3])  ; inverte um teste
(true false true)
user=> ((constantly 7) :qualquer :coisa)
7
```

---

### 10. Sequências preguiçosas (lazy)

`map`, `filter`, `range` e várias outras devolvem **sequências preguiçosas**: os elementos só são calculados quando alguém pede. Isso permite trabalhar com sequências **infinitas**:

```clojure
user=> (take 5 (range))                  ; (range) sem argumento é infinito
(0 1 2 3 4)
user=> (take 5 (iterate inc 10))         ; 10, (inc 10), (inc (inc 10))...
(10 11 12 13 14)
user=> (take 8 (iterate #(* 2 %) 1))     ; potências de 2
(1 2 4 8 16 32 64 128)
user=> (take 4 (repeat "oi"))
("oi" "oi" "oi" "oi")
user=> (take 7 (cycle [:a :b :c]))
(:a :b :c :a :b :c :a)
user=> (take 5 (filter odd? (map #(* % %) (range))))   ; quadrados ímpares
(1 9 25 49 81)
```

Fibonacci infinito:

```clojure
user=> (def fibs
         (map first (iterate (fn [[a b]] [b (+ a b)]) [0 1])))
#'user/fibs
user=> (take 12 fibs)
(0 1 1 2 3 5 8 13 21 34 55 89)
user=> (nth fibs 50)
12586269025
```

O que acontece: `iterate` gera `[0 1]`, `[1 1]`, `[1 2]`, `[2 3]`, `[3 5]`..., e `map first` pega o primeiro número de cada par.

A preguiça na prática:

```clojure
user=> (def s (map (fn [x] (println "calculando" x) (* x 10)) [1 2 3]))
#'user/s                                  ; nada foi calculado ainda
user=> (first s)
calculando 1
calculando 2
calculando 3
10
```

O Clojure calcula em blocos de até 32 elementos (*chunks*), por isso os três aparecem de uma vez aqui.

---

### 11. Threading macros: `->` e `->>`

Código funcional costuma virar uma cebola de chamadas aninhadas, lida de dentro para fora:

```clojure
user=> (reduce + (map #(* % %) (filter odd? (range 10))))
165
```

As **threading macros** reescrevem isso como uma sequência de passos, lida de cima para baixo:

```clojure
user=> (->> (range 10)          ; (0 1 2 3 4 5 6 7 8 9)
            (filter odd?)       ; (1 3 5 7 9)
            (map #(* % %))      ; (1 9 25 49 81)
            (reduce +))         ; 165
165
```

- `->>` (*thread-last*): coloca o resultado anterior como **último** argumento do passo seguinte. Serve para funções de sequência (`map`, `filter`, `reduce`), que recebem a coleção no fim.
- `->` (*thread-first*): coloca o resultado como **primeiro** argumento. Serve para funções de mapa (`assoc`, `update`, `dissoc`), que recebem o mapa no começo.

```clojure
user=> (-> {:nome "Ana" :idade 20}
           (assoc :cidade "Campina Grande")
           (update :idade inc)
           (dissoc :nome))
{:idade 21, :cidade "Campina Grande"}

user=> (-> "  Olá Mundo  "
           clojure.string/trim
           clojure.string/upper-case
           (clojure.string/replace " " "_"))
"OLÁ_MUNDO"
```

Como são macros, dá para ver o código que elas geram:

```clojure
user=> (macroexpand '(-> x (f 1) g))
(g (f x 1))
user=> (macroexpand '(->> x (f 1) g))
(g (f 1 x))
```

#### Exemplo: processando dados de alunos

```clojure
user=> (def alunos
         [{:nome "Ana"   :curso "CC"  :nota 8.5}
          {:nome "Bruno" :curso "ADS" :nota 5.0}
          {:nome "Carla" :curso "CC"  :nota 9.0}
          {:nome "Davi"  :curso "ADS" :nota 7.5}])
#'user/alunos

user=> (->> alunos                        ; nomes dos aprovados
            (filter #(>= (:nota %) 7))
            (map :nome))
("Ana" "Carla" "Davi")

user=> (->> alunos (map :nota) (reduce +))   ; soma das notas
30.0

user=> (/ (reduce + (map :nota alunos)) (count alunos))   ; média
7.5

user=> (->> alunos                        ; o de maior nota
            (sort-by :nota >)
            first
            :nome)
"Carla"

user=> (->> alunos                        ; nomes agrupados por curso
            (group-by :curso)
            (map (fn [[curso lista]] [curso (map :nome lista)]))
            (into {}))
{"CC" ("Ana" "Carla"), "ADS" ("Bruno" "Davi")}

user=> (map #(assoc % :situacao (if (>= (:nota %) 7) :aprovado :reprovado))
            alunos)
({:nome "Ana", :curso "CC", :nota 8.5, :situacao :aprovado}
 {:nome "Bruno", :curso "ADS", :nota 5.0, :situacao :reprovado}
 {:nome "Carla", :curso "CC", :nota 9.0, :situacao :aprovado}
 {:nome "Davi", :curso "ADS", :nota 7.5, :situacao :aprovado})
```

---

### 12. Estado: atoms

Quando algo realmente precisa mudar com o tempo, o Clojure usa uma **referência** que aponta para um valor imutável. A referência troca de valor; os valores em si nunca mudam. A mais usada é o `atom`:

```clojure
user=> (def contador (atom 0))
#'user/contador
user=> @contador                  ; @ lê o valor atual (o mesmo que (deref contador))
0
user=> (swap! contador inc)       ; aplica uma função ao valor atual
1
user=> (swap! contador + 10)      ; (+ valor-atual 10)
11
user=> @contador
11
user=> (reset! contador 0)        ; troca o valor diretamente
0
```

Um carrinho de compras:

```clojure
user=> (def carrinho (atom []))
#'user/carrinho
user=> (swap! carrinho conj {:item "café" :preco 12.5})
[{:item "café", :preco 12.5}]
user=> (swap! carrinho conj {:item "pão" :preco 8.0})
[{:item "café", :preco 12.5} {:item "pão", :preco 8.0}]
user=> (->> @carrinho (map :preco) (reduce +))
20.5
```

O `swap!` é seguro com várias threads: se duas mudarem o atom ao mesmo tempo, uma delas repete a operação com o valor novo, sem perder nenhuma atualização. O Clojure também tem `ref` (transações com várias referências) e `agent` (mudanças assíncronas), menos usados.

O `!` no nome é uma convenção: avisa que a função tem efeito colateral.

---

### 13. Macros

Como em todo Lisp, macros recebem código ainda não avaliado e devolvem código novo. Exemplo: um `a-menos-que`, que executa o corpo só se o teste for falso.

```clojure
user=> (defmacro a-menos-que [teste & corpo]
         `(if ~teste nil (do ~@corpo)))
#'user/a-menos-que
user=> (a-menos-que (> 1 2)
         (println "1 não é maior que 2")
         :executou)
1 não é maior que 2
:executou
user=> (a-menos-que (< 1 2)
         (println "isto não aparece"))
nil
user=> (macroexpand '(a-menos-que false (println "oi")))
(if false nil (do (println "oi")))
```

- `` ` `` (*syntax-quote*): monta um modelo de código.
- `~`: insere um valor no modelo.
- `~@`: insere os elementos de uma lista "abertos".

Uma função não serviria: os argumentos de uma função são avaliados antes da chamada, então o `println` rodaria sempre. A macro recebe o código e decide se ele entra no resultado. (O Clojure já tem essa macro pronta, chamada `when-not`.)

Regra prática da comunidade: só escreva macro quando uma função não resolver.

---

### 14. Interoperabilidade com Java

```clojure
user=> (Math/sqrt 25)                 ; método estático: Classe/metodo
5.0
user=> Math/PI                        ; campo estático
3.141592653589793
user=> (.toUpperCase "clojure")       ; método de instância: (.metodo objeto)
"CLOJURE"
user=> (.length "Clojure")
7
user=> (.contains "Clojure" "jure")
true
user=> (str (java.time.LocalDate/of 2026 12 2))
"2026-12-02"
user=> (def lista (java.util.ArrayList.))   ; new ArrayList(): o ponto no fim cria o objeto
#'user/lista
user=> (.add lista "a")
true
user=> (.size lista)
1
user=> (System/getProperty "java.version")
"24.0.1"
```

| Java | Clojure |
|---|---|
| `Math.sqrt(25)` | `(Math/sqrt 25)` |
| `"abc".toUpperCase()` | `(.toUpperCase "abc")` |
| `new ArrayList()` | `(java.util.ArrayList.)` ou `(new java.util.ArrayList)` |
| `obj.metodo(a, b)` | `(.metodo obj a b)` |

Tratamento de erros, igual ao Java:

```clojure
user=> (try
         (/ 10 0)
         (catch ArithmeticException e
           (str "Erro: " (.getMessage e)))
         (finally
           (println "sempre executa")))
sempre executa
"Erro: Divide by zero"
```

---

### 15. Namespaces e projeto

Um namespace agrupa definições, como um pacote ou módulo. No REPL o namespace inicial é `user` (daí o `user=>`).

Exemplo real do GitHub do prof. Dalton Serey (repositório `time-lib`). É o mesmo projeto "hello-time" do guia oficial *Deps and CLI* do clojure.org.

Estrutura:

```
time-lib/
├── deps.edn
└── src/
    └── hello_time.clj
```

`deps.edn`, que declara uma dependência baixada do Maven:

```clojure
{:deps
 {clojure.java-time/clojure.java-time {:mvn/version "1.1.0"}}}
```

`src/hello_time.clj`:

```clojure
(ns hello-time
  (:require [java-time.api :as t]))   ; importa a biblioteca com o apelido t

(defn now
  "Returns the current datetime"
  []
  (t/instant))

(defn time-str
  "Returns a string representation of a datetime in the local time zone."
  [instant]
  (t/format
    (t/with-zone (t/formatter "hh:mm a") (t/zone-id))
    instant))
```

Usando no REPL (aberto com `clj` dentro da pasta `time-lib`):

```clojure
user=> (require '[hello-time :as h])
nil
user=> (h/now)
#object[java.time.Instant 0x5d2e6054 "2026-12-02T17:40:12.345Z"]
user=> (h/time-str (h/now))
"02:40 PM"
```

(A hora depende de quando se roda.)

O que reparar no exemplo:

- `ns` declara o namespace. O arquivo se chama `hello_time.clj` (com `_`) e o namespace `hello-time` (com `-`): é a convenção, porque a JVM não aceita `-` em nome de arquivo de classe.
- `:require ... :as t` dá um apelido à biblioteca. As funções dela são chamadas como `t/nome`.
- As duas funções são pequenas, puras e documentadas com docstring. `time-str` recebe um valor e devolve outro, sem alterar nada.

Rodando uma função direto do terminal, sem abrir o REPL:

```
$ clj -X hello-time/run      ; se existisse uma função run que recebe um mapa
$ clj -M -m hello-time       ; se o namespace tivesse uma função -main
```

---

### 16. Exemplo completo: contar palavras

Juntando quase tudo: strings, sequências, mapas, `->>` e funções de alta ordem.

```clojure
(ns contador-palavras
  (:require [clojure.string :as str]))

(defn palavras
  "Separa o texto em palavras minúsculas."
  [texto]
  (-> texto
      str/lower-case
      (str/split #"[^a-záéíóúâêôãõç]+")))

(defn mais-frequentes
  "Devolve as n palavras mais frequentes, com a contagem."
  [n texto]
  (->> (palavras texto)
       frequencies
       (sort-by (juxt (comp - val) key))   ; maior contagem primeiro; empate: ordem alfabética
       (take n)))
```

```clojure
user=> (palavras "O rato roeu a roupa do rei de Roma.")
["o" "rato" "roeu" "a" "roupa" "do" "rei" "de" "roma"]

user=> (mais-frequentes 3 "O rato roeu a roupa do rei de Roma. O rato fugiu!")
(["o" 2] ["rato" 2] ["a" 1])

user=> (doseq [[palavra qtd] (mais-frequentes 3 "o rato roeu o rei, o rato fugiu")]
         (println palavra "->" qtd))
o -> 3
rato -> 2
fugiu -> 1
nil
```

Passo a passo de `mais-frequentes`:

1. `palavras` coloca o texto em minúsculas e o divide em tudo que não for letra, gerando um vetor de palavras.
2. `frequencies` monta um mapa `{"o" 2, "rato" 2, ...}`.
3. `sort-by` ordena os pares `[palavra contagem]`. A chave de ordenação é `[(- contagem) palavra]`: contagem negativa, para ficar decrescente, e a palavra para desempatar.
4. `take n` pega os primeiros.

---

### 17. Resumo rápido

| Quero... | Clojure |
|---|---|
| definir valor | `(def x 10)` |
| definir função | `(defn f [a b] (+ a b))` |
| função anônima | `(fn [x] (* x 2))` ou `#(* % 2)` |
| nome local | `(let [x 1] ...)` |
| condição | `(if teste sim nao)`, `(when teste ...)`, `(cond ...)` |
| repetir | `map`, `filter`, `reduce`, `loop`/`recur`, `doseq` |
| adicionar a coleção | `(conj coll x)` |
| ler de mapa | `(:chave mapa)` ou `(get mapa :chave padrao)` |
| "alterar" mapa | `assoc`, `dissoc`, `update`, `assoc-in` |
| encadear passos | `->` (mapas) e `->>` (sequências) |
| estado mutável | `(atom v)`, `swap!`, `reset!`, `@a` |
| chamar Java | `(Classe/estatico)`, `(.metodo obj)` |

### Fontes

- GitHub do prof. Dalton Serey: https://github.com/daltonserey (repositório `time-lib`)
- Página dele: https://daltonserey.github.io/ (professor da UFCG, SPLAB)
- Guia oficial de primeiros passos: https://clojure.org/guides/learn/clojure
- Guia oficial *Deps and CLI*: https://clojure.org/guides/deps_and_cli
- Referência de funções com exemplos: https://clojuredocs.org
- Disciplina de Programação Funcional da UFCG: https://sites.google.com/a/computacao.ufcg.edu.br/programacao-funcional
