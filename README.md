# Trabalho Prático 1 — Grafos

## Problema B — CSES Labyrinth

**Integrantes:**

* Antonio Leanderson
* Luiz Eduardo
* Lia Cortez

**Problema:** https://cses.fi/problemset/task/1193

---

## Problema

O objetivo é encontrar um caminho entre `A` e `B` em um labirinto, podendo andar apenas para cima, baixo, esquerda e direita.

### Elementos

* `.` — chão, onde é possível andar;
* `#` — parede;
* `A` — ponto inicial;
* `B` — ponto final.

---

## Exemplo de entrada

```text
5 8
########
#.A#...#
#.##.#B#
#......#
########
```

O `5` representa o número de linhas e o `8` representa o número de colunas.

### Linhas e colunas

```text
                     COLUNAS
             1   2   3   4   5   6   7   8

LINHA 1     #   #   #   #   #   #   #   #
LINHA 2     #   .   A   #   .   .   .   #
LINHA 3     #   .   #   #   .   #   B   #
LINHA 4     #   .   .   .   .   .   .   #
LINHA 5     #   #   #   #   #   #   #   #
```

Assim:

* `A` está em `(2,3)`;
* `B` está em `(3,7)`.

---

## Exemplo de saída

```text
YES
9
LDDRRRRRU
```

Isso significa que existe um caminho entre `A` e `B`, seu comprimento é de **9 movimentos** e a sequência encontrada foi:

* `L` — esquerda;
* `D` — baixo;
* `R` — direita;
* `U` — cima.

---

## Modelagem como grafo

Cada célula transitável (`.`, `A` ou `B`) é representada por um **vértice**.

Existe uma **aresta** entre duas células quando elas são vizinhas horizontal ou verticalmente e é possível caminhar diretamente entre elas.

As paredes `#` não fazem parte do grafo.

O grafo é **não direcionado** e **não ponderado**, pois podemos ir e voltar entre células vizinhas e cada movimento possui o mesmo custo.

### Vértices

```text
V1  = (2,2)      A   = (2,3)
V2  = (2,5)      V3  = (2,6)      V4  = (2,7)

V5  = (3,2)      V6  = (3,5)      B   = (3,7)

V7  = (4,2)      V8  = (4,3)      V9  = (4,4)
V10 = (4,5)      V11 = (4,6)      V12 = (4,7)
```

---

## Representação visual do grafo

```text
                     COLUNAS
             2      3      4      5      6      7

LINHA 2     V1 ──── A             V2 ─── V3 ─── V4
             │                     │              │
LINHA 3     V5                    V6              B
             │                     │              │
LINHA 4     V7 ─── V8 ─── V9 ─── V10 ── V11 ── V12
```

As linhas entre os vértices representam as **arestas**, ou seja, os movimentos possíveis no labirinto.

Por exemplo, `A — V1` significa que é possível sair de `A`, na posição `(2,3)`, e ir diretamente para `V1`, na posição `(2,2)`.

---

## Caminho entre A e B

Um menor caminho é:

```text
A → V1 → V5 → V7 → V8 → V9 → V10 → V11 → V12 → B
```

Esse caminho possui **9 arestas**, correspondendo a:

```text
LDDRRRRRU
```

---

## DFS e BFS

A **DFS** pode verificar se `B` é alcançável a partir de `A`, porém não garante encontrar o menor caminho.

A **BFS** percorre o grafo por níveis e, como todas as arestas possuem o mesmo custo, encontra um caminho de menor comprimento.

Por isso, a **BFS é a busca mais adequada para o CSES Labyrinth**.
