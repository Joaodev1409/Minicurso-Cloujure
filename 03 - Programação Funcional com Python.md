# 03 - Programação Funcional com Python

Voltar: [[Minicurso-Cloujure]] · Anterior: [[02 - Introdução ao Clojure]]

## Anotações da aula

- 

## Resumo de apoio

> Os exemplos aparecem como no REPL do Python. `>>>` é o prompt, `...` continua um comando de várias linhas, e a linha sem prompt é a resposta. Todos foram executados no Python 3.13. Quando aparece `0x...`, é um endereço de memória, que muda a cada execução.

---

### 1. O que é programação funcional

Programação funcional (PF) é um estilo de programar em que o programa é montado com **funções que recebem valores e devolvem valores novos**, sem alterar nada fora delas. Os pilares:

| Pilar | Ideia | Em Clojure | Em Python |
|---|---|---|---|
| Funções puras | mesma entrada → mesma saída, sem efeito colateral | o padrão | possível, mas depende de disciplina |
| Imutabilidade | dados não mudam depois de criados; "alterar" cria um valor novo | o padrão (`assoc`, `conj`) | `tuple`, `frozenset`, `str`, `@dataclass(frozen=True)` |
| Funções como valores | passar e devolver funções como qualquer dado | `fn`, `partial`, `comp` | `lambda`, `functools.partial` |
| Composição | resolver o problema encadeando funções pequenas | `->`, `->>`, `comp` | chamadas aninhadas, compreensões |
| Estilo declarativo | descrever **o que** se quer, não **como** repetir | `map`, `filter`, `reduce` | compreensões, `map`, `filter`, `sum` |

Python não é uma linguagem funcional: listas, dicionários e objetos são mutáveis por padrão. Mas dá para programar no estilo funcional nele, e isso ajuda a entender o que o Clojure faz de forma automática.

#### Função pura x impura

```python
>>> def soma(a, b):              # pura: só depende dos argumentos
...     return a + b
...
>>> soma(2, 3)
5
>>> soma(2, 3)                   # sempre o mesmo resultado
5
```

```python
>>> total = 0
>>> def acumula(x):              # impura: depende e altera algo de fora
...     global total
...     total += x
...     return total
...
>>> acumula(5)
5
>>> acumula(5)                   # mesma entrada, resultado diferente
10
```

Outro efeito colateral comum: a função altera o argumento que recebeu.

```python
>>> def adiciona_bonus(notas):   # impura: modifica a lista recebida
...     notas.append(10)
...     return notas
...
>>> minhas_notas = [7, 8]
>>> adiciona_bonus(minhas_notas)
[7, 8, 10]
>>> minhas_notas                 # a lista original mudou sem ninguém pedir
[7, 8, 10]
```

```python
>>> def com_bonus(notas):        # pura: devolve uma lista nova
...     return notas + [10]
...
>>> minhas_notas = [7, 8]
>>> com_bonus(minhas_notas)
[7, 8, 10]
>>> minhas_notas                 # a original continua igual
[7, 8]
```

Por que isso importa:

- Uma função pura pode ser testada isoladamente: basta passar a entrada e conferir a saída.
- Pode ser chamada em qualquer ordem e em várias threads sem risco.
- Quem lê o código não precisa rastrear quem mais mexe naquele dado.

#### Imperativo x declarativo

Somar os quadrados dos números pares de uma lista:

```python
>>> numeros = [1, 2, 3, 4, 5, 6]
>>> total = 0                    # imperativo: diz COMO, passo a passo
>>> for n in numeros:
...     if n % 2 == 0:
...         total += n * n
...
>>> total
56
>>> sum(n * n for n in numeros if n % 2 == 0)   # declarativo: diz O QUE
56
```

O mesmo em Clojure:

```clojure
user=> (->> [1 2 3 4 5 6] (filter even?) (map #(* % %)) (reduce +))
56
```

---

### 2. O problema: representar dados

Em PF, o programa trabalha com **dados simples**, como um aluno com nome e nota. Em Clojure, isso é um mapa:

```clojure
user=> (def ana {:nome "Ana" :nota 8.5})
#'user/ana
user=> ana
{:nome "Ana", :nota 8.5}
user=> (= ana {:nome "Ana" :nota 8.5})
true
```

Em Python, a primeira ideia é escrever uma classe comum. Ela exige bastante código repetitivo e, sem esse código extra, se comporta mal:

```python
>>> class AlunoComum:
...     def __init__(self, nome, nota):
...         self.nome = nome
...         self.nota = nota
...
>>> a = AlunoComum("Ana", 8.5)
>>> a                            # impressão inútil
<__main__.AlunoComum object at 0x...>
>>> a == AlunoComum("Ana", 8.5)  # compara a identidade, não o conteúdo
False
>>> a.nota = 0                   # qualquer um pode alterar
>>> a.nota
0
```

Para essa classe se comportar bem, seria preciso escrever na mão `__init__`, `__repr__` (impressão), `__eq__` (igualdade), `__hash__`... A **dataclass** gera tudo isso.

---

### 3. Dataclass: o básico

`@dataclass` é um **decorador** do módulo `dataclasses` (desde o Python 3.7). Você declara os campos com seus tipos, e ele gera os métodos automaticamente.

```python
>>> from dataclasses import dataclass
>>> @dataclass
... class Aluno:
...     nome: str
...     nota: float
...
>>> ana = Aluno("Ana", 8.5)
>>> ana                          # __repr__ gerado
Aluno(nome='Ana', nota=8.5)
>>> ana.nome
'Ana'
>>> ana == Aluno("Ana", 8.5)     # __eq__ gerado: compara campo a campo
True
>>> ana == Aluno("Ana", 9.0)
False
>>> Aluno(nome="Bruno", nota=7.0)   # argumentos por nome também funcionam
Aluno(nome='Bruno', nota=7.0)
>>> Aluno("Carla")               # faltou um campo
Traceback (most recent call last):
  ...
TypeError: Aluno.__init__() missing 1 required positional argument: 'nota'
```

O que o `@dataclass` gerou, mais ou menos:

```python
class Aluno:
    def __init__(self, nome: str, nota: float):
        self.nome = nome
        self.nota = nota

    def __repr__(self):
        return f"Aluno(nome={self.nome!r}, nota={self.nota!r})"

    def __eq__(self, outro):
        if outro.__class__ is not self.__class__:
            return NotImplemented
        return (self.nome, self.nota) == (outro.nome, outro.nota)
```

As anotações de tipo (`str`, `float`) servem para documentar e para ferramentas como o `mypy`. O Python **não** as verifica em tempo de execução:

```python
>>> Aluno(123, "não é número")   # aceita sem reclamar
Aluno(nome=123, nota='não é número')
```

---

### 4. Valores padrão

```python
>>> @dataclass
... class Produto:
...     nome: str
...     preco: float = 0.0
...     quantidade: int = 1
...
>>> Produto("café")
Produto(nome='café', preco=0.0, quantidade=1)
>>> Produto("café", 12.5)
Produto(nome='café', preco=12.5, quantidade=1)
>>> Produto("café", quantidade=3)
Produto(nome='café', preco=0.0, quantidade=3)
```

Campos com padrão precisam vir **depois** dos campos sem padrão, como nos parâmetros de função.

#### Cuidado: padrão mutável

Uma lista como padrão seria **compartilhada** entre todos os objetos. A dataclass proíbe isso:

```python
>>> @dataclass
... class Carrinho:
...     itens: list = []
...
Traceback (most recent call last):
  ...
ValueError: mutable default <class 'list'> for field itens is not allowed: use default_factory
```

O certo é usar `field(default_factory=...)`, que chama a função a cada objeto novo:

```python
>>> from dataclasses import field
>>> @dataclass
... class Carrinho:
...     itens: list = field(default_factory=list)
...
>>> c1 = Carrinho()
>>> c2 = Carrinho()
>>> c1.itens.append("pão")
>>> c1
Carrinho(itens=['pão'])
>>> c2                           # cada um tem a sua lista
Carrinho(itens=[])
```

---

### 5. Imutabilidade: `frozen=True`

Este é o ponto mais importante para programação funcional. Com `frozen=True`, os campos não podem ser alterados depois da criação, como os mapas do Clojure.

```python
>>> @dataclass(frozen=True)
... class Ponto:
...     x: int
...     y: int
...
>>> p = Ponto(1, 2)
>>> p
Ponto(x=1, y=2)
>>> p.x = 10
Traceback (most recent call last):
  ...
dataclasses.FrozenInstanceError: cannot assign to field 'x'
>>> del p.y
Traceback (most recent call last):
  ...
dataclasses.FrozenInstanceError: cannot delete field 'y'
```

#### "Alterar" = criar um novo: `replace`

Se não dá para mudar, como atualizar um dado? Criando uma cópia com o campo diferente. É o mesmo que o `assoc` do Clojure:

```python
>>> from dataclasses import replace
>>> p2 = replace(p, x=10)
>>> p2
Ponto(x=10, y=2)
>>> p                            # o original não mudou
Ponto(x=1, y=2)
```

```clojure
user=> (def p {:x 1 :y 2})
#'user/p
user=> (assoc p :x 10)
{:x 10, :y 2}
user=> p
{:x 1, :y 2}
```

Funções que "movem" um ponto devolvem um ponto novo:

```python
>>> def mover(ponto, dx, dy):
...     return replace(ponto, x=ponto.x + dx, y=ponto.y + dy)
...
>>> mover(p, 3, 4)
Ponto(x=4, y=6)
>>> mover(mover(p, 1, 0), 0, 1)  # composição de chamadas
Ponto(x=2, y=3)
>>> p
Ponto(x=1, y=2)
```

#### Objetos congelados podem ser chave de dicionário e item de conjunto

Uma dataclass `frozen=True` ganha `__hash__`, então pode ir em `set` e ser chave de `dict`. A comum, não:

```python
>>> {Ponto(0, 0), Ponto(0, 0), Ponto(1, 1)}   # duplicata removida; conjunto não tem ordem
{Ponto(x=1, y=1), Ponto(x=0, y=0)}
>>> nomes = {Ponto(0, 0): "origem"}
>>> nomes[Ponto(0, 0)]
'origem'
>>> {Aluno("Ana", 8.5)}                       # Aluno não é frozen
Traceback (most recent call last):
  ...
TypeError: unhashable type: 'Aluno'
```

#### Atenção: o congelamento é raso

`frozen=True` impede trocar o campo, mas se o campo guarda uma lista, a lista em si ainda pode ser alterada:

```python
>>> @dataclass(frozen=True)
... class Turma:
...     nome: str
...     alunos: list
...
>>> t = Turma("P1", ["Ana"])
>>> t.alunos = []                # trocar o campo: proibido
Traceback (most recent call last):
  ...
dataclasses.FrozenInstanceError: cannot assign to field 'alunos'
>>> t.alunos.append("Bruno")     # mexer dentro da lista: permitido!
>>> t
Turma(nome='P1', alunos=['Ana', 'Bruno'])
```

Para imutabilidade de verdade, use tipos imutáveis dentro: `tuple` no lugar de `list` e `frozenset` no lugar de `set`.

```python
>>> @dataclass(frozen=True)
... class Turma:
...     nome: str
...     alunos: tuple = ()
...
>>> t = Turma("P1", ("Ana",))
>>> t.alunos.append("Bruno")
Traceback (most recent call last):
  ...
AttributeError: 'tuple' object has no attribute 'append'
>>> t2 = replace(t, alunos=t.alunos + ("Bruno",))   # versão nova da turma
>>> t2
Turma(nome='P1', alunos=('Ana', 'Bruno'))
>>> t
Turma(nome='P1', alunos=('Ana',))
```

No Clojure isso não é problema: toda coleção, em qualquer nível, já é imutável.

---

### 6. Outros recursos úteis

#### Converter para dicionário e tupla

```python
>>> from dataclasses import asdict, astuple, fields
>>> ana = Aluno("Ana", 8.5)
>>> asdict(ana)
{'nome': 'Ana', 'nota': 8.5}
>>> astuple(ana)
('Ana', 8.5)
>>> [f.name for f in fields(Aluno)]
['nome', 'nota']
>>> Aluno(**{"nome": "Bruno", "nota": 7.0})   # o caminho inverso
Aluno(nome='Bruno', nota=7.0)
```

`asdict` é útil para gerar JSON:

```python
>>> import json
>>> json.dumps(asdict(ana))
'{"nome": "Ana", "nota": 8.5}'
```

#### Ordenação: `order=True`

Gera `<`, `<=`, `>` e `>=`, comparando os campos na ordem em que foram declarados:

```python
>>> @dataclass(order=True, frozen=True)
... class Versao:
...     maior: int
...     menor: int
...     patch: int = 0
...
>>> Versao(1, 2) < Versao(1, 10)
True
>>> Versao(2, 0) > Versao(1, 99, 99)
True
>>> sorted([Versao(1, 10), Versao(1, 2), Versao(0, 9, 1)])
[Versao(maior=0, menor=9, patch=1), Versao(maior=1, menor=2, patch=0), Versao(maior=1, menor=10, patch=0)]
>>> max([Versao(1, 2), Versao(3, 0), Versao(2, 5)])
Versao(maior=3, menor=0, patch=0)
```

#### Validação: `__post_init__`

Roda logo depois do `__init__` gerado. Serve para validar ou calcular campos:

```python
>>> @dataclass(frozen=True)
... class Nota:
...     valor: float
...     def __post_init__(self):
...         if not 0 <= self.valor <= 10:
...             raise ValueError(f"nota fora do intervalo: {self.valor}")
...
>>> Nota(8.5)
Nota(valor=8.5)
>>> Nota(11)
Traceback (most recent call last):
  ...
ValueError: nota fora do intervalo: 11
```

Campo calculado a partir de outros, com `field(init=False)`. Numa classe congelada, é preciso usar `object.__setattr__` dentro do `__post_init__`:

```python
>>> @dataclass(frozen=True)
... class Retangulo:
...     largura: float
...     altura: float
...     area: float = field(init=False)
...     def __post_init__(self):
...         object.__setattr__(self, "area", self.largura * self.altura)
...
>>> Retangulo(3, 4)
Retangulo(largura=3, altura=4, area=12)
```

Uma alternativa mais funcional é calcular sob demanda com `@property`, sem guardar o valor:

```python
>>> @dataclass(frozen=True)
... class Circulo:
...     raio: float
...     @property
...     def area(self):
...         return round(3.14159 * self.raio ** 2, 2)
...
>>> c = Circulo(2)
>>> c.area
12.57
>>> c
Circulo(raio=2)
```

#### Outras opções do decorador

| Opção | O que faz |
|---|---|
| `frozen=True` | campos não podem ser alterados; gera `__hash__` |
| `order=True` | gera `<`, `<=`, `>`, `>=` |
| `kw_only=True` | todos os argumentos só por nome: `Aluno(nome="Ana", nota=8.5)` |
| `slots=True` | usa `__slots__`: menos memória e acesso mais rápido; impede criar atributos novos |
| `eq=False` | não gera `__eq__` (volta a comparar identidade) |

```python
>>> @dataclass(frozen=True, kw_only=True)
... class Config:
...     host: str
...     porta: int = 8080
...
>>> Config(host="localhost")
Config(host='localhost', porta=8080)
>>> Config("localhost")
Traceback (most recent call last):
  ...
TypeError: Config.__init__() takes 1 positional argument but 2 were given
```

---

### 7. Mapas em Clojure: o equivalente da dataclass

#### Definição

Um **mapa** (*map*) é uma coleção **imutável** de pares **chave → valor**, em que cada chave aparece uma vez só. É a estrutura que o Clojure usa para representar entidades: onde em Python se cria uma dataclass `Aluno`, em Clojure se usa um mapa com as chaves `:nome`, `:curso` e `:nota`.

- **Literal**: chaves `{}` com os pares em sequência: `{:nome "Ana" :nota 8.5}`.
- **Chaves**: podem ser de qualquer tipo (string, número, vetor...), mas o costume é usar **keywords** (`:nome`), porque também funcionam como funções de leitura.
- **Imutável**: `assoc`, `dissoc` e `update` não mudam o mapa; devolvem um mapa novo, como o `replace` da dataclass congelada.
- **Sem classe**: não é preciso declarar antes quais campos existem. Qualquer mapa pode ganhar ou perder chaves.
- **Igualdade por valor**: dois mapas com os mesmos pares são iguais, não importa a ordem.

> Não confundir com a **função** `map` (seção 9 da [[02 - Introdução ao Clojure]]), que aplica uma função a cada elemento de uma sequência. O nome é igual, mas uma é estrutura de dados e a outra é operação.

#### Criando mapas

```clojure
user=> {:nome "Ana" :curso "CC" :nota 8.5}             ; literal
{:nome "Ana", :curso "CC", :nota 8.5}
user=> (hash-map :nome "Ana" :nota 8.5)                ; com função (a ordem pode variar)
{:nome "Ana", :nota 8.5}
user=> (zipmap [:nome :curso :nota] ["Ana" "CC" 8.5])  ; juntando chaves e valores
{:nome "Ana", :curso "CC", :nota 8.5}
user=> (into {} [[:a 1] [:b 2]])                       ; a partir de pares
{:a 1, :b 2}
user=> {}                                              ; mapa vazio
{}
user=> {"um" 1, 2 "dois", [0 0] :origem}               ; chaves de qualquer tipo
{"um" 1, 2 "dois", [0 0] :origem}
user=> {:a 1 :a 2}                                     ; chave repetida no literal é erro
Syntax error reading source at (REPL:1:12).
Duplicate key: :a
```

#### Lendo valores

```clojure
user=> (def ana {:nome "Ana" :curso "CC" :nota 8.5})
#'user/ana
user=> (get ana :nome)                 ; forma geral
"Ana"
user=> (:nome ana)                     ; keyword como função: a forma mais usada
"Ana"
user=> (ana :nome)                     ; o mapa como função
"Ana"
user=> (:telefone ana)                 ; chave ausente devolve nil
nil
user=> (:telefone ana "não informado") ; ou um valor padrão
"não informado"
user=> (contains? ana :nota)           ; a chave existe?
true
user=> (find ana :nota)                ; devolve o par [chave valor]
[:nota 8.5]
user=> (keys ana)
(:nome :curso :nota)
user=> (vals ana)
("Ana" "CC" 8.5)
user=> (count ana)
3
```

Comparando com a dataclass: `ana.nome` em Python corresponde a `(:nome ana)` em Clojure. E `getattr(ana, "telefone", "não informado")` corresponde a `(:telefone ana "não informado")`.

#### "Alterando": sempre um mapa novo

```clojure
user=> (assoc ana :nota 9.0)                   ; troca um valor
{:nome "Ana", :curso "CC", :nota 9.0}
user=> (assoc ana :cidade "Campina Grande")    ; adiciona uma chave nova
{:nome "Ana", :curso "CC", :nota 8.5, :cidade "Campina Grande"}
user=> (assoc ana :nota 9.0 :curso "ADS")      ; vários pares de uma vez
{:nome "Ana", :curso "ADS", :nota 9.0}
user=> (dissoc ana :curso)                     ; remove uma chave
{:nome "Ana", :nota 8.5}
user=> (update ana :nota + 1)                  ; aplica uma função ao valor: (+ 8.5 1)
{:nome "Ana", :curso "CC", :nota 9.5}
user=> (update ana :nome clojure.string/upper-case)
{:nome "ANA", :curso "CC", :nota 8.5}
user=> (merge ana {:nota 10.0 :turma "T1"})    ; junta mapas; o último vence
{:nome "Ana", :curso "CC", :nota 10.0, :turma "T1"}
user=> (select-keys ana [:nome :nota])         ; só algumas chaves
{:nome "Ana", :nota 8.5}
user=> ana                                     ; o original nunca mudou
{:nome "Ana", :curso "CC", :nota 8.5}
```

| Python (dataclass `frozen=True`) | Clojure (mapa) |
|---|---|
| `replace(ana, nota=9.0)` | `(assoc ana :nota 9.0)` |
| `replace(ana, nota=ana.nota + 1)` | `(update ana :nota + 1)` |
| não dá para adicionar campo novo | `(assoc ana :cidade "CG")` |
| não dá para remover campo | `(dissoc ana :curso)` |
| `asdict(ana)` | o mapa já é o dado |

#### Mapas aninhados

```clojure
user=> (def turma {:nome "P1"
                   :professor {:nome "Dalton" :sala 101}
                   :alunos [{:nome "Ana" :nota 8.5} {:nome "Bruno" :nota 5.0}]})
#'user/turma
user=> (get-in turma [:professor :nome])        ; caminho de chaves
"Dalton"
user=> (get-in turma [:alunos 1 :nome])         ; índice de vetor também vale no caminho
"Bruno"
user=> (assoc-in turma [:professor :sala] 202)
{:nome "P1", :professor {:nome "Dalton", :sala 202}, :alunos [{:nome "Ana", :nota 8.5} {:nome "Bruno", :nota 5.0}]}
user=> (update-in turma [:alunos 1 :nota] + 2)
{:nome "P1", :professor {:nome "Dalton", :sala 101}, :alunos [{:nome "Ana", :nota 8.5} {:nome "Bruno", :nota 7.0}]}
user=> (-> turma :professor :nome)              ; com threading, lendo nível a nível
"Dalton"
```

Na dataclass congelada, fazer o equivalente de `assoc-in` exige um `replace` dentro de outro: `replace(turma, professor=replace(turma.professor, sala=202))`.

#### Percorrendo um mapa

Um mapa vira uma sequência de pares `[chave valor]`:

```clojure
user=> (seq {:a 1 :b 2})
([:a 1] [:b 2])
user=> (doseq [[chave valor] {:nome "Ana" :nota 8.5}]   ; desestruturando cada par
         (println chave "=>" valor))
:nome => Ana
:nota => 8.5
nil
user=> (map key {:a 1 :b 2})
(:a :b)
user=> (into {} (for [[k v] {:a 1 :b 2}] [k (* v 10)]))  ; monta um mapa novo
{:a 10, :b 20}
user=> (update-vals {:a 1 :b 2} inc)                     ; aplica a todos os valores
{:a 2, :b 3}
user=> (update-keys {:a 1 :b 2} name)                    ; aplica a todas as chaves
{"a" 1, "b" 2}
user=> (reduce-kv (fn [acc k v] (+ acc v)) 0 {:a 1 :b 2 :c 3})
6
user=> (filter (fn [[k v]] (> v 1)) {:a 1 :b 2 :c 3})
([:b 2] [:c 3])
user=> (into {} (filter (fn [[k v]] (> v 1)) {:a 1 :b 2 :c 3}))
{:b 2, :c 3}
```

#### Desestruturando mapas

```clojure
user=> (let [{:keys [nome nota]} ana]           ; tira as chaves para nomes locais
         (str nome " tirou " nota))
"Ana tirou 8.5"
user=> (defn resumo [{:keys [nome curso] :or {curso "sem curso"}}]
         (str nome " (" curso ")"))
#'user/resumo
user=> (resumo ana)
"Ana (CC)"
user=> (resumo {:nome "Bruno"})
"Bruno (sem curso)"
user=> (let [{n :nome, nt :nota} ana]           ; renomeando
         [n nt])
["Ana" 8.5]
```

#### Tipos de mapa

```clojure
user=> (type {:a 1})                       ; até 8 chaves: mantém a ordem de inserção
clojure.lang.PersistentArrayMap
user=> (type (zipmap (range 10) (range 10)))   ; mais de 8: tabela hash, sem ordem
clojure.lang.PersistentHashMap
user=> (sorted-map :c 3 :a 1 :b 2)         ; ordenado pelas chaves
{:a 1, :b 2, :c 3}
```

#### Records: mapas com "tipo"

Quando se quer algo mais parecido com uma dataclass, com um nome de tipo e campos fixos, o Clojure tem o `defrecord`. Um record **é um mapa**: todas as funções de mapa funcionam nele.

```clojure
user=> (defrecord Aluno [nome curso nota])        ; como @dataclass class Aluno
user.Aluno
user=> (def a (->Aluno "Ana" "CC" 8.5))           ; construtor posicional
#'user/a
user=> a
#user.Aluno{:nome "Ana", :curso "CC", :nota 8.5}
user=> (map->Aluno {:nome "Bruno" :curso "ADS" :nota 5.0})   ; construtor a partir de mapa
#user.Aluno{:nome "Bruno", :curso "ADS", :nota 5.0}
user=> (:nome a)                                  ; lê como mapa
"Ana"
user=> (.nome a)                                  ; ou como campo Java
"Ana"
user=> (assoc a :nota 9.0)                        ; continua sendo Aluno
#user.Aluno{:nome "Ana", :curso "CC", :nota 9.0}
user=> (assoc a :cidade "CG")                     ; aceita chaves extras
#user.Aluno{:nome "Ana", :curso "CC", :nota 8.5, :cidade "CG"}
user=> (dissoc a :nota)                           ; tirar um campo do record vira mapa comum
{:nome "Ana", :curso "CC"}
user=> (= a (->Aluno "Ana" "CC" 8.5))             ; igualdade por valor
true
user=> (= a {:nome "Ana" :curso "CC" :nota 8.5})  ; mas record e mapa comum são diferentes
false
user=> (instance? Aluno a)
true
```

Na prática, a comunidade Clojure usa **mapas comuns** na maior parte do tempo. O `defrecord` fica para quando se precisa de desempenho no acesso aos campos ou de protocolos (polimorfismo por tipo).

#### Resumo: dataclass x mapa x record

| | Dataclass (Python) | Mapa (Clojure) | Record (Clojure) |
|---|---|---|---|
| declarar antes | sim | não | sim |
| imutável | só com `frozen=True` | sempre | sempre |
| criar | `Aluno("Ana", "CC", 8.5)` | `{:nome "Ana" ...}` | `(->Aluno "Ana" "CC" 8.5)` |
| ler | `a.nome` | `(:nome a)` | `(:nome a)` ou `(.nome a)` |
| atualizar | `replace(a, nota=9)` | `(assoc a :nota 9)` | `(assoc a :nota 9)` |
| campo extra | não | sim | sim |
| igualdade | por valor | por valor | por valor e tipo |

---

### 8. Exemplo completo: processando alunos

O mesmo problema da seção 11 da [[02 - Introdução ao Clojure]], agora em Python, com dataclasses congeladas e funções puras.

```python
>>> @dataclass(frozen=True)
... class Aluno:
...     nome: str
...     curso: str
...     nota: float
...
>>> alunos = (
...     Aluno("Ana",   "CC",  8.5),
...     Aluno("Bruno", "ADS", 5.0),
...     Aluno("Carla", "CC",  9.0),
...     Aluno("Davi",  "ADS", 7.5),
... )
```

Nomes dos aprovados (nota ≥ 7):

```python
>>> [a.nome for a in alunos if a.nota >= 7]
['Ana', 'Carla', 'Davi']
>>> list(map(lambda a: a.nome, filter(lambda a: a.nota >= 7, alunos)))
['Ana', 'Carla', 'Davi']
```

As duas formas são equivalentes. Em Python, a compreensão de lista costuma ser preferida por ser mais legível.

Soma, média e maior nota:

```python
>>> sum(a.nota for a in alunos)
30.0
>>> sum(a.nota for a in alunos) / len(alunos)
7.5
>>> max(alunos, key=lambda a: a.nota).nome
'Carla'
>>> sorted(alunos, key=lambda a: a.nota, reverse=True)[0]
Aluno(nome='Carla', curso='CC', nota=9.0)
```

`reduce`, como no Clojure (em Python ele fica no módulo `functools`):

```python
>>> from functools import reduce
>>> reduce(lambda acc, a: acc + a.nota, alunos, 0)
30.0
```

Agrupar por curso, sem alterar nada, só montando valores novos:

```python
>>> cursos = sorted({a.curso for a in alunos})
>>> cursos
['ADS', 'CC']
>>> {c: [a.nome for a in alunos if a.curso == c] for c in cursos}
{'ADS': ['Bruno', 'Davi'], 'CC': ['Ana', 'Carla']}
```

Dar um ponto extra a todos: como `Aluno` é congelado, cada aluno "atualizado" é um objeto novo, e a tupla original continua intacta:

```python
>>> def com_bonus(aluno, extra=1.0):
...     return replace(aluno, nota=min(10.0, aluno.nota + extra))
...
>>> novos = tuple(com_bonus(a) for a in alunos)
>>> [a.nota for a in novos]
[9.5, 6.0, 10.0, 8.5]
>>> [a.nota for a in alunos]
[8.5, 5.0, 9.0, 7.5]
```

Situação de cada aluno, numa função pura:

```python
>>> def situacao(aluno):
...     if aluno.nota >= 7:
...         return "aprovado"
...     elif aluno.nota >= 4:
...         return "final"
...     return "reprovado"
...
>>> {a.nome: situacao(a) for a in alunos}
{'Ana': 'aprovado', 'Bruno': 'final', 'Carla': 'aprovado', 'Davi': 'aprovado'}
```

Lado a lado com o Clojure:

| Tarefa | Python | Clojure |
|---|---|---|
| criar o dado | `Aluno("Ana", "CC", 8.5)` | `{:nome "Ana" :curso "CC" :nota 8.5}` |
| ler campo | `ana.nota` | `(:nota ana)` |
| "alterar" | `replace(ana, nota=9)` | `(assoc ana :nota 9)` |
| aprovados | `[a.nome for a in alunos if a.nota >= 7]` | `(->> alunos (filter #(>= (:nota %) 7)) (map :nome))` |
| soma | `sum(a.nota for a in alunos)` | `(reduce + (map :nota alunos))` |
| maior | `max(alunos, key=lambda a: a.nota)` | `(apply max-key :nota alunos)` |
| imutável? | só com `frozen=True` e tipos imutáveis dentro | sempre |

---

### 9. Funções de alta ordem

#### Definição

Uma **função de alta ordem** (*higher-order function*) é uma função que faz pelo menos uma destas coisas:

1. **recebe** outra função como argumento; ou
2. **devolve** uma função como resultado.

Isso só é possível porque, em Python (e em Clojure), funções são **valores de primeira classe**: podem ser guardadas em variáveis, colocadas em listas e dicionários, passadas e devolvidas como qualquer número ou string.

#### Funções são valores

```python
>>> def dobro(x):
...     return x * 2
...
>>> dobro                        # sem parênteses: a função em si, não chamada
<function dobro at 0x...>
>>> dobro(5)                     # com parênteses: chama
10
>>> f = dobro                    # guardando numa variável
>>> f(7)
14
>>> type(dobro)
<class 'function'>
>>> len                          # funções embutidas também são valores
<built-in function len>
>>> operacoes = {"dobro": dobro, "tamanho": len, "maiuscula": str.upper}
>>> operacoes["dobro"](21)
42
>>> operacoes["maiuscula"]("oi")
'OI'
>>> [fn(3) for fn in [dobro, str, float]]   # lista de funções
[6, '3', 3.0]
```

É o mesmo que aconteceu no REPL do Clojure quando você digitou `fat` sem parênteses: aparece o objeto da função, porque ela é um valor.

#### Recebendo funções

```python
>>> def aplicar(f, x):
...     return f(x)
...
>>> aplicar(dobro, 4)
8
>>> aplicar(len, "Clojure")
7
>>> def aplicar_duas_vezes(f, x):
...     return f(f(x))
...
>>> aplicar_duas_vezes(dobro, 3)          # dobro(dobro(3))
12
>>> aplicar_duas_vezes(str.strip, "  oi  ")
'oi'
```

Um exemplo mais útil: uma função genérica que conta quantos itens passam num teste qualquer.

```python
>>> def contar_se(teste, itens):
...     return sum(1 for x in itens if teste(x))
...
>>> def eh_par(n):
...     return n % 2 == 0
...
>>> contar_se(eh_par, [1, 2, 3, 4, 5, 6])
3
>>> contar_se(str.isupper, ["A", "b", "C"])
2
```

A função `contar_se` não sabe qual teste vai ser usado. Ela separa o **como percorrer** (sempre igual) do **o que testar** (passado de fora).

#### Lambda: funções anônimas

`lambda` cria uma função pequena, sem nome, numa linha só. É o `fn` do Clojure.

```python
>>> lambda x: x * 2
<function <lambda> at 0x...>
>>> (lambda x: x * 2)(5)                  # cria e chama na hora
10
>>> (lambda a, b: a + b)(3, 4)
7
>>> contar_se(lambda n: n > 3, [1, 2, 3, 4, 5, 6])
3
```

| Python | Clojure |
|---|---|
| `lambda x: x * 2` | `(fn [x] (* x 2))` ou `#(* % 2)` |
| `lambda a, b: a + b` | `(fn [a b] (+ a b))` ou `#(+ %1 %2)` |

Limitação: o corpo da lambda é **uma única expressão**. Não cabe `if` de várias linhas, `for` ou atribuição. Para isso, use `def`. A expressão condicional, porém, funciona:

```python
>>> classificar = lambda nota: "aprovado" if nota >= 7 else "reprovado"
>>> classificar(8)
'aprovado'
>>> classificar(5)
'reprovado'
```

(O guia de estilo PEP 8 recomenda `def` em vez de guardar uma lambda numa variável, como acima. Aqui é só para mostrar.)

#### `map` e `filter`

```python
>>> numeros = [1, 2, 3, 4, 5, 6]
>>> map(dobro, numeros)                   # devolve um iterador preguiçoso
<map object at 0x...>
>>> list(map(dobro, numeros))             # list() força o cálculo
[2, 4, 6, 8, 10, 12]
>>> list(map(lambda x: x ** 2, numeros))
[1, 4, 9, 16, 25, 36]
>>> list(map(str.upper, ["ana", "bruno"]))
['ANA', 'BRUNO']
>>> list(map(lambda a, b: a + b, [1, 2, 3], [10, 20, 30]))   # duas listas, par a par
[11, 22, 33]
>>> list(filter(eh_par, numeros))
[2, 4, 6]
>>> list(filter(lambda x: x > 3, numeros))
[4, 5, 6]
>>> list(filter(None, [0, 1, "", "a", None, [], [2]]))   # None: mantém os "verdadeiros"
[1, 'a', [2]]
```

Como no Clojure, `map` e `filter` são **preguiçosos**: só calculam quando alguém pede. A diferença é que o iterador do Python só pode ser percorrido **uma vez**:

```python
>>> m = map(dobro, [1, 2, 3])
>>> list(m)
[2, 4, 6]
>>> list(m)                               # já foi consumido
[]
```

Em Clojure, uma sequência preguiçosa guarda os valores calculados e pode ser lida quantas vezes for preciso.

Equivalência com compreensões de lista, que em Python costumam ser preferidas:

| `map` / `filter` | Compreensão |
|---|---|
| `list(map(f, xs))` | `[f(x) for x in xs]` |
| `list(filter(p, xs))` | `[x for x in xs if p(x)]` |
| `list(map(f, filter(p, xs)))` | `[f(x) for x in xs if p(x)]` |

#### `reduce`

`reduce` combina todos os elementos num único valor, aplicando uma função de dois argumentos (acumulador e elemento atual). Fica no módulo `functools`:

```python
>>> from functools import reduce
>>> reduce(lambda acc, x: acc + x, [1, 2, 3, 4, 5])
15
>>> reduce(lambda acc, x: acc * x, [1, 2, 3, 4, 5])   # fatorial de 5
120
>>> reduce(lambda acc, x: acc + x, [], 0)             # valor inicial para lista vazia
0
>>> reduce(lambda a, b: a if a > b else b, [3, 9, 2, 7])   # máximo
9
```

Passo a passo de `reduce(lambda acc, x: acc + x, [1, 2, 3, 4, 5])`:

| Passo | acc | x | acc + x |
|---|---|---|---|
| 1 | 1 | 2 | 3 |
| 2 | 3 | 3 | 6 |
| 3 | 6 | 4 | 10 |
| 4 | 10 | 5 | 15 |

Montando um dicionário com `reduce` (sem alterar nada: cada passo cria um dicionário novo):

```python
>>> reduce(lambda acc, palavra: {**acc, palavra: len(palavra)},
...        ["sol", "lua", "estrela"], {})
{'sol': 3, 'lua': 3, 'estrela': 7}
```

Para somas, máximos e outros casos comuns, Python já tem funções prontas: `sum`, `max`, `min`, `any`, `all`.

#### `sorted`, `min` e `max` com `key`

O parâmetro `key` recebe uma **função** que diz por qual valor comparar. Sem perceber, você usa funções de alta ordem o tempo todo:

```python
>>> palavras = ["banana", "uva", "maçã", "kiwi"]
>>> sorted(palavras)                      # ordem alfabética
['banana', 'kiwi', 'maçã', 'uva']
>>> sorted(palavras, key=len)             # pelo tamanho
['uva', 'maçã', 'kiwi', 'banana']
>>> sorted(palavras, key=lambda p: p[-1]) # pela última letra
['banana', 'uva', 'kiwi', 'maçã']
>>> max(palavras, key=len)
'banana'
>>> sorted(palavras, key=lambda p: (len(p), p))   # tamanho; empate: alfabética
['uva', 'kiwi', 'maçã', 'banana']
```

Com as dataclasses `Aluno` da seção 8:

```python
>>> [a.nome for a in sorted(alunos, key=lambda a: a.nota)]
['Bruno', 'Davi', 'Ana', 'Carla']
>>> min(alunos, key=lambda a: a.nota)
Aluno(nome='Bruno', curso='ADS', nota=5.0)
```

O módulo `operator` tem funções prontas que evitam muitas lambdas:

```python
>>> from operator import attrgetter, itemgetter, add, mul
>>> [a.nome for a in sorted(alunos, key=attrgetter("nota"), reverse=True)]
['Carla', 'Ana', 'Davi', 'Bruno']
>>> attrgetter("nome")(alunos[0])         # attrgetter devolve uma função
'Ana'
>>> sorted([("b", 2), ("a", 3), ("c", 1)], key=itemgetter(1))
[('c', 1), ('b', 2), ('a', 3)]
>>> reduce(add, [1, 2, 3, 4])
10
>>> reduce(mul, [1, 2, 3, 4])
24
```

#### `any` e `all`

```python
>>> any(a.nota < 6 for a in alunos)       # algum abaixo de 6?
True
>>> all(a.nota >= 5 for a in alunos)      # todos com 5 ou mais?
True
>>> all(a.curso == "CC" for a in alunos)
False
```

Em Clojure: `(some #(< (:nota %) 6) alunos)` e `(every? #(>= (:nota %) 5) alunos)`.

#### Devolvendo funções: closures

Uma função pode criar e devolver outra. A função criada **lembra** as variáveis do lugar onde nasceu, mesmo depois que a função de fora terminou. Isso se chama **closure**.

```python
>>> def multiplicador(n):
...     def multiplica(x):
...         return x * n                  # n vem de fora
...     return multiplica                 # devolve a função, sem chamar
...
>>> triplo = multiplicador(3)
>>> vezes10 = multiplicador(10)
>>> triplo
<function multiplicador.<locals>.multiplica at 0x...>
>>> triplo(5)
15
>>> vezes10(5)
50
>>> multiplicador(2)(21)                  # cria e chama na mesma linha
42
>>> list(map(multiplicador(100), [1, 2, 3]))
[100, 200, 300]
```

Com lambda, mais curto:

```python
>>> def somador(n):
...     return lambda x: x + n
...
>>> mais5 = somador(5)
>>> mais5(10)
15
```

Uma fábrica de validadores, combinando receber e devolver funções:

```python
>>> def entre(minimo, maximo):
...     return lambda x: minimo <= x <= maximo
...
>>> nota_valida = entre(0, 10)
>>> nota_valida(8.5), nota_valida(11)
(True, False)
>>> list(filter(entre(7, 10), [5, 7, 9, 11]))
[7, 9]
```

Uma closure também pode guardar estado, usando `nonlocal`. Mas aí a função deixa de ser pura: cada chamada devolve um valor diferente.

```python
>>> def contador():
...     total = 0
...     def incrementa():
...         nonlocal total                # permite alterar a variável de fora
...         total += 1
...         return total
...     return incrementa
...
>>> c = contador()
>>> c(), c(), c()
(1, 2, 3)
```

É o equivalente ao `atom` do Clojure, mas sem as garantias para várias threads.

#### `partial`: fixando argumentos

`functools.partial` cria uma função nova com alguns argumentos já preenchidos. É o `partial` do Clojure:

```python
>>> from functools import partial
>>> def potencia(base, expoente):
...     return base ** expoente
...
>>> quadrado = partial(potencia, expoente=2)
>>> cubo = partial(potencia, expoente=3)
>>> quadrado(5), cubo(2)
(25, 8)
>>> binario = partial(int, base=2)        # converte texto binário em número
>>> binario("1010")
10
>>> list(map(partial(potencia, 2), range(6)))   # 2 elevado a 0..5
[1, 2, 4, 8, 16, 32]
```

#### Composição de funções

Python não tem um `comp` pronto como o Clojure, mas dá para escrever um, e ele próprio é uma função de alta ordem:

```python
>>> def compor(*funcoes):
...     """compor(f, g, h)(x) == f(g(h(x)))"""
...     return lambda x: reduce(lambda acc, f: f(acc), reversed(funcoes), x)
...
>>> limpar = compor(str.upper, str.strip)        # primeiro strip, depois upper
>>> limpar("   olá   ")
'OLÁ'
>>> inc_e_dobro = compor(dobro, lambda x: x + 1)
>>> inc_e_dobro(4)                               # dobro(4 + 1)
10
```

```clojure
user=> ((comp clojure.string/upper-case clojure.string/trim) "   olá   ")
"OLÁ"
user=> ((comp #(* 2 %) inc) 4)
10
```

#### Decoradores: funções de alta ordem com `@`

Um **decorador** é uma função que recebe uma função e devolve outra, geralmente uma versão "embrulhada" com algum comportamento extra. O `@` é só um atalho:

```python
@decorador
def f(): ...

# é o mesmo que:
def f(): ...
f = decorador(f)
```

Ou seja, o `@dataclass` das seções anteriores é uma função de alta ordem: recebe a classe e devolve a classe com os métodos gerados.

Um decorador que registra cada chamada:

```python
>>> from functools import wraps
>>> def registrar(f):
...     @wraps(f)                         # preserva o nome e a docstring de f
...     def embrulho(*args):
...         resultado = f(*args)
...         print(f"{f.__name__}{args} -> {resultado}")
...         return resultado
...     return embrulho
...
>>> @registrar
... def soma(a, b):
...     return a + b
...
>>> soma(2, 3)
soma(2, 3) -> 5
5
>>> soma.__name__
'soma'
```

O módulo `functools` traz decoradores prontos. O `cache` guarda o resultado de cada chamada (memoização), o que só é seguro em funções puras:

```python
>>> from functools import cache
>>> @cache
... def fib(n):
...     return n if n < 2 else fib(n - 1) + fib(n - 2)
...
>>> fib(100)                              # sem cache, isto levaria anos
354224848179261915075
>>> fib.cache_info().currsize             # quantos resultados foram guardados
101
```

Em Clojure, o equivalente é `(memoize f)`.

#### Resumo: Python x Clojure

| Conceito | Python | Clojure |
|---|---|---|
| função anônima | `lambda x: x * 2` | `(fn [x] (* x 2))` / `#(* % 2)` |
| aplicar a cada item | `map(f, xs)` ou `[f(x) for x in xs]` | `(map f xs)` |
| filtrar | `filter(p, xs)` ou `[x for x in xs if p(x)]` | `(filter p xs)` |
| combinar num valor | `functools.reduce(f, xs, inicial)` | `(reduce f inicial xs)` |
| ordenar por critério | `sorted(xs, key=f)` | `(sort-by f xs)` |
| algum / todos | `any(...)` / `all(...)` | `some` / `every?` |
| fixar argumentos | `functools.partial(f, a)` | `(partial f a)` |
| compor | escrever `compor` | `(comp f g)` |
| memoizar | `@functools.cache` | `(memoize f)` |
| preguiça | iterador, percorrido uma vez | sequência lazy, reutilizável |

---

### 10. `map`, `filter` e `reduce` em Clojure

São as três funções de alta ordem mais usadas em programação funcional. Juntas, substituem quase todos os laços `for` de uma linguagem imperativa:

| Função | Recebe | Devolve | Pergunta que responde |
|---|---|---|---|
| `map` | uma função `f` e uma coleção | uma sequência com `f` aplicada a **cada** elemento | "como fica cada item transformado?" |
| `filter` | um teste `p` e uma coleção | uma sequência só com os elementos que **passam** no teste | "quais itens eu quero?" |
| `reduce` | uma função `f` de 2 argumentos, um valor inicial (opcional) e uma coleção | **um único valor**, combinando todos os elementos | "o que dá juntando tudo?" |

```
map    (inc)       [1 2 3 4]  →  (2 3 4 5)    mesma quantidade, valores transformados
filter (even?)     [1 2 3 4]  →  (2 4)        menos itens, valores iguais
reduce (+)         [1 2 3 4]  →  10           um valor só
```

#### `map`

**Definição:** `(map f coll)` aplica a função `f` a cada elemento de `coll` e devolve uma **sequência preguiçosa** com os resultados, na mesma ordem.

```clojure
user=> (map inc [1 2 3 4])
(2 3 4 5)
user=> (map #(* % %) [1 2 3 4])              ; função anônima
(1 4 9 16)
user=> (map str [1 :a "b" nil])              ; qualquer função de 1 argumento
("1" ":a" "b" "")
user=> (map count ["sol" "lua" "estrela"])
(3 3 7)
user=> (map clojure.string/upper-case ["ana" "bruno"])
("ANA" "BRUNO")
user=> (map :nome [{:nome "Ana"} {:nome "Bruno"}])   ; keyword como função
("Ana" "Bruno")
user=> (map inc [])                          ; coleção vazia, resultado vazio
()
```

Passo a passo de `(map inc [1 2 3])`:

```
(map inc [1 2 3])
= ((inc 1) (inc 2) (inc 3))
= (2 3 4)
```

**Com várias coleções**, a função recebe um elemento de cada, par a par. Para quando a menor acaba:

```clojure
user=> (map + [1 2 3] [10 20 30])
(11 22 33)
user=> (map + [1 2 3] [10 20 30] [100 200 300])
(111 222 333)
user=> (map + [1 2 3] [10 20])               ; a menor tem 2 elementos
(11 22)
user=> (map vector [:a :b :c] [1 2 3])       ; junta em pares
([:a 1] [:b 2] [:c 3])
user=> (map (fn [nome nota] (str nome ": " nota)) ["Ana" "Bruno"] [8.5 5.0])
("Ana: 8.5" "Bruno: 5.0")
```

**Em mapas**, cada elemento é um par `[chave valor]`:

```clojure
user=> (map (fn [[k v]] [k (* v 10)]) {:a 1 :b 2})
([:a 10] [:b 20])
user=> (into {} (map (fn [[k v]] [k (* v 10)]) {:a 1 :b 2}))   ; de volta para mapa
{:a 10, :b 20}
user=> (map key {:a 1 :b 2})
(:a :b)
```

**Variações:**

```clojure
user=> (mapv inc [1 2 3])                    ; devolve vetor (não é preguiçoso)
[2 3 4]
user=> (map-indexed vector [:a :b :c])       ; recebe também o índice
([0 :a] [1 :b] [2 :c])
user=> (map-indexed (fn [i x] (str i "-" x)) ["a" "b"])
("0-a" "1-b")
user=> (keep #(when (even? %) (* % 10)) [1 2 3 4])   ; map que descarta os nil
(20 40)
user=> (mapcat (fn [x] [x x]) [1 2 3])       ; map e depois junta as listas
(1 1 2 2 3 3)
```

**O resultado é preguiçoso:** nada é calculado até alguém pedir. Por isso `map` funciona até com sequências infinitas:

```clojure
user=> (type (map inc [1 2 3]))
clojure.lang.LazySeq
user=> (type (mapv inc [1 2 3]))
clojure.lang.PersistentVector
user=> (def quadrados (map #(* % %) (range)))   ; infinito, mas nada calculado ainda
#'user/quadrados
user=> (take 5 quadrados)
(0 1 4 9 16)
user=> (nth quadrados 100)
10000
```

#### `filter`

**Definição:** `(filter p coll)` devolve uma sequência preguiçosa com os elementos de `coll` para os quais `(p elemento)` é verdadeiro (qualquer valor que não seja `nil` nem `false`). A função `p` é chamada de **predicado**, e por convenção o nome dela termina em `?`.

```clojure
user=> (filter even? [1 2 3 4 5 6])
(2 4 6)
user=> (filter odd? [1 2 3 4 5 6])
(1 3 5)
user=> (filter pos? [-2 -1 0 1 2])
(1 2)
user=> (filter #(> % 3) [1 2 3 4 5 6])
(4 5 6)
user=> (filter #(clojure.string/starts-with? % "a") ["ana" "bruno" "alice"])
("ana" "alice")
user=> (filter even? [1 3 5])                ; ninguém passou
()
```

Passo a passo de `(filter even? [1 2 3 4])`:

| Elemento | `(even? x)` | Fica? |
|---|---|---|
| 1 | false | não |
| 2 | true | sim |
| 3 | false | não |
| 4 | true | sim |

Resultado: `(2 4)`.

Como só `nil` e `false` são falsos, qualquer função pode servir de predicado:

```clojure
user=> (filter :ativo [{:id 1 :ativo true} {:id 2} {:id 3 :ativo true}])   ; keyword
({:id 1, :ativo true} {:id 3, :ativo true})
user=> (filter #{:a :c} [:a :b :c :d])       ; conjunto: "está no conjunto?"
(:a :c)
user=> (filter some? [1 nil 2 nil 3])        ; some? = "não é nil"
(1 2 3)
user=> (filter identity [1 nil false 2])     ; mantém só os verdadeiros
(1 2)
```

**Em mapas**, o predicado recebe o par:

```clojure
user=> (filter (fn [[k v]] (>= v 7)) {"Ana" 8.5 "Bruno" 5.0 "Carla" 9.0})
(["Ana" 8.5] ["Carla" 9.0])
user=> (into {} (filter (fn [[k v]] (>= v 7)) {"Ana" 8.5 "Bruno" 5.0 "Carla" 9.0}))
{"Ana" 8.5, "Carla" 9.0}
```

**Variações:**

```clojure
user=> (remove even? [1 2 3 4 5 6])          ; o contrário: tira os que passam
(1 3 5)
user=> (filterv even? [1 2 3 4])             ; devolve vetor
[2 4]
user=> (take-while #(< % 4) [1 2 3 4 1 2])   ; pega enquanto o teste passar
(1 2 3)
user=> (drop-while #(< % 4) [1 2 3 4 1 2])   ; descarta enquanto passar
(4 1 2)
user=> (take 5 (filter even? (range)))       ; preguiçoso: funciona no infinito
(0 2 4 6 8)
```

#### `reduce`

**Definição:** `(reduce f inicial coll)` percorre a coleção acumulando um resultado. Começa com `inicial` e, para cada elemento, calcula `(f acumulado elemento)`. O valor final do acumulador é o resultado. A função `f` recebe sempre **dois** argumentos: o acumulador e o elemento atual.

```clojure
user=> (reduce + 0 [1 2 3 4 5])
15
user=> (reduce * 1 [1 2 3 4 5])
120
user=> (reduce + [1 2 3 4 5])                ; sem valor inicial: começa com o 1º elemento
15
user=> (reduce max [3 9 2 7])
9
user=> (reduce str ["a" "b" "c"])
"abc"
```

Passo a passo de `(reduce + 0 [1 2 3 4])`:

| Passo | acumulado | elemento | `(+ acumulado elemento)` |
|---|---|---|---|
| 1 | 0 (inicial) | 1 | 1 |
| 2 | 1 | 2 | 3 |
| 3 | 3 | 3 | 6 |
| 4 | 6 | 4 | 10 → resultado |

Ou, como expressão:

```
(reduce + 0 [1 2 3 4])
= (+ (+ (+ (+ 0 1) 2) 3) 4)
= 10
```

`reductions` mostra todos os passos intermediários, o que ajuda a entender e depurar:

```clojure
user=> (reductions + [1 2 3 4 5])
(1 3 6 10 15)
user=> (reductions + 0 [1 2 3 4 5])
(0 1 3 6 10 15)
user=> (reductions max [3 1 4 1 5 9 2])      ; o máximo até cada ponto
(3 3 4 4 5 9 9)
```

**Com e sem valor inicial:**

```clojure
user=> (reduce + [])                         ; sem inicial e vazio: chama (+) sem argumentos
0
user=> (reduce + 10 [])                      ; com inicial e vazio: devolve o inicial
10
user=> (reduce max [])                       ; (max) sem argumentos não existe
Execution error (ArityException) at user/eval1 (REPL:1).
Wrong number of args (0) passed to: clojure.core/max
user=> (reduce + 100 [1 2 3])
106
```

Regra prática: quando o acumulador é de outro tipo que os elementos (um mapa, um vetor, uma string), **sempre** passe o valor inicial.

**Acumulando estruturas**, não só números:

```clojure
user=> (reduce (fn [acc x] (conj acc (* x 10))) [] [1 2 3])          ; montando um vetor
[10 20 30]
user=> (reduce (fn [acc palavra] (assoc acc palavra (count palavra)))
               {}
               ["sol" "lua" "estrela"])                              ; montando um mapa
{"sol" 3, "lua" 3, "estrela" 7}
user=> (reduce (fn [acc x] (update acc x (fnil inc 0))) {} ["a" "b" "a" "c" "a"])
{"a" 3, "b" 1, "c" 1}
user=> (reduce (fn [[menor maior] x] [(min menor x) (max maior x)])
               [Long/MAX_VALUE Long/MIN_VALUE]
               [3 9 2 7])                                            ; menor e maior de uma vez
[2 9]
```

O terceiro exemplo é o que a função pronta `frequencies` faz. `fnil inc 0` cria uma versão de `inc` que trata `nil` como `0`, para a primeira vez que a palavra aparece.

**Parando antes do fim com `reduced`:**

```clojure
user=> (reduce (fn [acc x]
                 (if (> acc 10)
                   (reduced acc)                     ; para aqui e devolve acc
                   (+ acc x)))
               (range))                              ; funciona até numa sequência infinita
15
```

**`reduce` em mapas** recebe pares. `reduce-kv` recebe chave e valor separados:

```clojure
user=> (reduce (fn [acc [k v]] (+ acc v)) 0 {:a 1 :b 2 :c 3})
6
user=> (reduce-kv (fn [acc k v] (+ acc v)) 0 {:a 1 :b 2 :c 3})
6
```

#### `reduce` é o mais geral dos três

Dá para escrever `map` e `filter` usando só `reduce`:

```clojure
user=> (defn map-com-reduce [f coll]
         (reduce (fn [acc x] (conj acc (f x))) [] coll))
#'user/map-com-reduce
user=> (map-com-reduce inc [1 2 3])
[2 3 4]
user=> (defn filter-com-reduce [p coll]
         (reduce (fn [acc x] (if (p x) (conj acc x) acc)) [] coll))
#'user/filter-com-reduce
user=> (filter-com-reduce even? [1 2 3 4 5 6])
[2 4 6]
```

E as três, implementadas na mão com recursão, no estilo Lisp clássico da [[01 - Lisp]]:

```clojure
user=> (defn meu-map [f coll]
         (if (empty? coll)
           '()
           (cons (f (first coll)) (meu-map f (rest coll)))))
#'user/meu-map
user=> (meu-map inc [1 2 3])
(2 3 4)
user=> (defn meu-filter [p coll]
         (cond
           (empty? coll)    '()
           (p (first coll)) (cons (first coll) (meu-filter p (rest coll)))
           :else            (meu-filter p (rest coll))))
#'user/meu-filter
user=> (meu-filter even? [1 2 3 4])
(2 4)
user=> (defn meu-reduce [f acc coll]
         (if (empty? coll)
           acc
           (recur f (f acc (first coll)) (rest coll))))
#'user/meu-reduce
user=> (meu-reduce + 0 [1 2 3 4])
10
```

(As versões verdadeiras do Clojure são preguiçosas e bem mais eficientes, mas a ideia é esta.)

#### Combinando os três

O padrão mais comum em código funcional é **filtrar → transformar → combinar**:

```clojure
user=> (reduce + (map #(* % %) (filter odd? (range 10))))   ; aninhado: lê de dentro para fora
165
user=> (->> (range 10)            ; (0 1 2 3 4 5 6 7 8 9)
            (filter odd?)         ; (1 3 5 7 9)
            (map #(* % %))        ; (1 9 25 49 81)
            (reduce +))           ; 165
165
```

O `->>` cabe bem aqui porque `map`, `filter` e `reduce` recebem a coleção no **último** argumento.

O mesmo exemplo de alunos da seção 8, agora em Clojure, com mapas no lugar de dataclasses:

```clojure
user=> (def alunos
         [{:nome "Ana"   :curso "CC"  :nota 8.5}
          {:nome "Bruno" :curso "ADS" :nota 5.0}
          {:nome "Carla" :curso "CC"  :nota 9.0}
          {:nome "Davi"  :curso "ADS" :nota 7.5}])
#'user/alunos
user=> (->> alunos (filter #(>= (:nota %) 7)) (map :nome))   ; aprovados
("Ana" "Carla" "Davi")
user=> (->> alunos (map :nota) (reduce +))                     ; soma das notas
30.0
user=> (/ (->> alunos (map :nota) (reduce +)) (count alunos))  ; média
7.5
user=> (:nome (reduce (fn [a b] (if (> (:nota a) (:nota b)) a b)) alunos))   ; maior nota
"Carla"
user=> (:nome (apply max-key :nota alunos))                    ; o mesmo, com função pronta
"Carla"
user=> (->> alunos                                             ; ponto extra (até 10)
            (map #(update % :nota (fn [n] (min 10.0 (+ n 1.0)))))
            (map :nota))
(9.5 6.0 10.0 8.5)
user=> (map :nota alunos)                                      ; os originais não mudaram
(8.5 5.0 9.0 7.5)
user=> (->> alunos                                             ; soma das notas por curso
            (reduce (fn [acc {:keys [curso nota]}]
                      (update acc curso (fnil + 0) nota))
                    {}))
{"CC" 17.5, "ADS" 12.5}
```

#### Bônus: transducers

Na cadeia `->>`, cada passo cria uma sequência intermediária. Os **transducers** juntam os passos numa transformação só, sem criar essas sequências. Quando `map` e `filter` são chamados **sem a coleção**, devolvem um transducer, e `comp` os encadeia:

```clojure
user=> (def impares-ao-quadrado (comp (filter odd?) (map #(* % %))))
#'user/impares-ao-quadrado
user=> (transduce impares-ao-quadrado + (range 10))   ; transforma e reduz numa passada só
165
user=> (into [] impares-ao-quadrado (range 10))       ; transforma e guarda num vetor
[1 9 25 49 81]
```

A ordem no `comp` de transducers é a mesma do `->>`: primeiro filtra, depois eleva ao quadrado. É um recurso mais avançado; o essencial é dominar as três funções com coleções.

#### Resumo: Python x Clojure

| | Python | Clojure |
|---|---|---|
| transformar | `list(map(f, xs))` / `[f(x) for x in xs]` | `(map f xs)` / `(mapv f xs)` |
| filtrar | `list(filter(p, xs))` / `[x for x in xs if p(x)]` | `(filter p xs)` / `(filterv p xs)` |
| tirar os que passam | `[x for x in xs if not p(x)]` | `(remove p xs)` |
| combinar | `reduce(f, xs, inicial)` (de `functools`) | `(reduce f inicial xs)` |
| passos intermediários | `itertools.accumulate(xs, f)` | `(reductions f xs)` |
| parar no meio | `break` num `for` | `(reduced valor)` |
| ordem dos argumentos | função primeiro, coleção depois; no `reduce`, o inicial vai **por último** | função primeiro, coleção **sempre por último** |
| resultado | iterador, consumido uma vez | sequência lazy, reutilizável |

---

### 11. Dataclass x alternativas

| Opção | Imutável | Observação |
|---|---|---|
| `dict` | não | flexível, sem campos fixos; é o mais parecido com o mapa do Clojure, mas mutável |
| `class` comum | não | precisa escrever `__init__`, `__repr__`, `__eq__` na mão |
| `@dataclass` | opcional (`frozen=True`) | campos declarados, métodos gerados, `replace` |
| `typing.NamedTuple` | sim | é uma tupla: acesso por nome e por índice, desempacotável |

```python
>>> from typing import NamedTuple
>>> class Cor(NamedTuple):
...     r: int
...     g: int
...     b: int
...
>>> vermelho = Cor(255, 0, 0)
>>> vermelho
Cor(r=255, g=0, b=0)
>>> vermelho.r, vermelho[0]       # por nome e por índice
(255, 255)
>>> r, g, b = vermelho            # desempacota como tupla
>>> g
0
>>> vermelho._replace(g=128)      # equivalente ao replace
Cor(r=255, g=128, b=0)
```

### Resumo

- PF = funções puras + dados imutáveis + funções como valores + composição.
- `@dataclass` gera `__init__`, `__repr__` e `__eq__` a partir dos campos declarados.
- `frozen=True` torna o objeto imutável (e "hashable"). `replace` cria a versão alterada, como o `assoc` do Clojure.
- O congelamento é raso: use `tuple` e `frozenset` dentro.
- Use `field(default_factory=list)` para padrões mutáveis e `__post_init__` para validar.

### Fontes

- Documentação oficial do módulo `dataclasses`: https://docs.python.org/3/library/dataclasses.html
- PEP 557 (proposta das dataclasses): https://peps.python.org/pep-0557/
- Guia de programação funcional em Python (documentação oficial): https://docs.python.org/3/howto/functional.html
