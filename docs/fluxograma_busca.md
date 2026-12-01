# Fluxograma do Algoritmo A* (`fase5_busca.py`)

Fluxo completo de execução da função `busca_a_estrela(inicio, objetivo)`, destacando a ordenação da fronteira pelo menor valor de `f(n)` e o teste de objetivo realizado ao retirar o nó (`pop(0)`).

```mermaid
flowchart TD
    Start([Início: busca_a_estrela]) --> Init[fronteira = h_inicio, 0, inicio, caminho<br/>explorados = set]
    Init --> CheckEmpty{fronteira não vazia?}

    CheckEmpty -- Não --> ReturnFail([Retorna None, inf])
    CheckEmpty -- Sim --> SortAndPop[Ordena fronteira por f<br/>Retira nó de menor f com pop 0]

    SortAndPop --> IsGoal{cidade_atual == objetivo?}
    IsGoal -- Sim --> ReturnSuccess([Retorna caminho, g_atual])

    IsGoal -- Não --> IsExplored{cidade_atual in explorados?}
    IsExplored -- Sim --> CheckEmpty

    IsExplored -- Não --> MarkExplored[Adiciona cidade_atual em explorados]
    MarkExplored --> IterateNeighbors[Para cada vizinho, custo_estrada]

    IterateNeighbors --> CheckNeighbor{vizinho not in explorados?}
    CheckNeighbor -- Não --> NextIter{Mais vizinhos?}
    CheckNeighbor -- Sim --> PushChild[Calcula novo_g e novo_f<br/>Adiciona filho na fronteira]

    PushChild --> NextIter
    NextIter -- Sim --> IterateNeighbors
    NextIter -- Não --> CheckEmpty
