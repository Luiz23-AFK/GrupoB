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

### Elementos do labirinto

* `.` — chão, onde é possível andar;
* `#` — parede, onde não é possível andar;
* `A` — ponto inicial;
* `B` — ponto final.

### Exemplo utilizado

```text
########
#.A#...#
#.##.#B#
#......#
########
```

### Representação por linhas e colunas

```text
          Colunas
        1 2 3 4 5 6 7 8

Linha 1 # # # # # # # #
Linha 2 # . A # . . . #
Linha 3 # . # # . # B #
Linha 4 # . . . . . . #
Linha 5 # # # # # # # #
```

Assim, por exemplo:

* `A` está na posição `(2,3)`;
* `B` está na posição `(3,7)`;
* a posição `(2,4)` é uma parede;
* a posição `(4,5)` é chão.

---

## Modelagem como grafo

Cada célula transitável (`.`, `A` ou `B`) representa um **vértice**.

Existe uma **aresta** entre duas células quando elas são vizinhas horizontal ou verticalmente e ambas são transitáveis.

As paredes `#` não fazem parte do grafo.

O grafo é:

* **não direcionado**, pois é possível ir e voltar entre células vizinhas;
* **não ponderado**, pois cada movimento possui o mesmo custo.

---

## Vértices

```text
V1  = (2,2)     A   = (2,3)

V2  = (2,5)     V3  = (2,6)     V4  = (2,7)

V5  = (3,2)     V6  = (3,5)     B   = (3,7)

V7  = (4,2)     V8  = (4,3)     V9  = (4,4)
V10 = (4,5)     V11 = (4,6)     V12 = (4,7)
```

### Vértices posicionados no labirinto

```text
          Colunas
        2    3    4    5    6    7

Linha 2 V1   A    #    V2   V3   V4
Linha 3 V5   #    #    V6   #    B
Linha 4 V7   V8   V9   V10  V11  V12
```

---

## Arestas

```text
A-V1
V1-V5
V5-V7
V7-V8
V8-V9
V9-V10
V10-V11
V11-V12
V12-B
V10-V6
V6-V2
V2-V3
V3-V4
V4-B
```

---

## Representação visual do grafo

```text
A ─ V1
    │
    V5
    │
V7 ─ V8 ─ V9 ─ V10 ─ V11 ─ V12
               │             │
               V6            B
               │             │
               V2 ─ V3 ─ V4 ┘
```

Cada linha representa uma **aresta**, ou seja, um movimento possível entre duas posições do labirinto.

Por exemplo:

```text
A ─ V1
```

significa que é possível sair de `A`, localizado em `(2,3)`, e ir para `V1`, localizado em `(2,2)`.

---

## Caminho entre A e B

Um menor caminho é:

```text
A → V1 → V5 → V7 → V8 → V9 → V10 → V11 → V12 → B
```

No labirinto, esse caminho corresponde aos movimentos:

```text
LDDRRRRRU
```

Total: **9 movimentos**.

---

## DFS e BFS

A **DFS** pode verificar se `B` é alcançável a partir de `A`, mas não garante encontrar o menor caminho.

A **BFS** percorre o grafo por níveis e, como todas as arestas possuem o mesmo custo, consegue encontrar um caminho de menor comprimento.

Por isso, a **BFS é a busca mais adequada para o problema CSES Labyrinth**.
