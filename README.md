# 🧭 Algoritmo de Busca A* (`astar-romenia`)

Implementação modular, incremental e 100% em Python puro do algoritmo de busca informada **A\*** aplicada ao problema clássico de roteamento entre cidades da Romênia (*Arad* → *Bucharest*).

![Banner Rota A*](docs/banner.svg)

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Algoritmo](https://img.shields.io/badge/Algoritmo-A*_Search-10B981?style=for-the-badge)
![Dependências](https://img.shields.io/badge/Dependências-Zero_(StdLib)-F59E0B?style=for-the-badge)
![Referência](https://img.shields.io/badge/Referência-Russell_%26_Norvig-6366F1?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Concluído-22C55E?style=for-the-badge)

### 📄 Documentação dos Diagramas (`docs/`)

* [Arquitetura Modular](docs/arquitetura.md)
* [Fluxograma do Algoritmo A*](docs/fluxograma_busca.md)
* [Topologia do Grafo da Romênia](docs/grafo_romenia.md)

---

## 📖 Sobre o Projeto

Este repositório apresenta a construção passo a passo do algoritmo **A\*** (*A-Star*), utilizado em Inteligência Artificial e Teoria dos Grafos para encontrar o caminho mínimo em grafos ponderados.

Baseado nas **Figuras 3.2 e 3.22** do livro *Artificial Intelligence: A Modern Approach* (Stuart Russell & Peter Norvig), o código foi dividido em **5 arquivos progressivos** (`fase1` a `fase5`) alimentados por uma base de dados isolada (`mapa.py`).

### Formulação Matemática

Para cada nó $n$ avaliado na fronteira de busca, o algoritmo calcula a função de avaliação total $f(n)$:

$$f(n) = g(n) + h(n)$$

* **$g(n)$**: Custo real acumulado do caminho desde o estado inicial (`Arad`) até o nó atual $n$, somando os pesos das estradas percorridas.
* **$h(n)$**: Função heurística admissível e consistente que estima o custo restante de $n$ até o objetivo (`Bucharest`), representada pela **distância em linha reta** em quilômetros.
* **$f(n)$**: Custo total estimado da solução passando pelo nó $n$.

---

## 🛠️ Tecnologias e Ferramentas Utilizadas

O projeto utiliza exclusivamente estruturas nativas da biblioteca padrão do **Python**, sem dependências externas:

| Categoria | Tecnologia / Recurso | Finalidade no Repositório |
| :--- | :--- | :--- |
| **Linguagem** | Python 3.x (`UTF-8`) | Implementação de toda a lógica de busca, manipulação de grafos e saída no terminal. |
| **Estruturas de Dados** | `dict`, `list`, `tuple`, `set` | `dict` para grafo e heurística $O(1)$; `tuple` para nós; `set` para explorados $O(1)$. |
| **Ordenação** | `list.sort()` (Timsort) | Ordenação da fronteira pelo menor valor de `f` (`key=lambda no: no[0]`). |
| **Base Teórica** | Russell & Norvig (AIMA) | Modelagem das 20 cidades, 23 estradas bidirecionais e heurística até Bucareste. |
| **Versionamento** | Git & GitHub | Controle de versão com `.gitignore` configurado para projetos Python. |

---

## 🏗️ Arquitetura e Diagramas

### Estrutura de Diretórios

```text
astar-romenia/
├── docs/
│   └── banner.svg          # Ilustração vetorial da rota ótima Arad -> Bucharest
├── mapa.py                 # [Dados] Dicionários mapa_romenia e heuristica_bucareste
├── fase1_explorar.py      # [Fase 1] Inspeção de chaves, vizinhos e tuplas
├── fase2_caminhos.py      # [Fase 2] Cálculo de g(n), h(n) e f(n) em rotas manuais
├── fase3_fronteira.py     # [Fase 3] Estruturação do nó (f, g, cidade, caminho) e ordenação
├── fase4_expandir.py      # [Fase 4] Função expandir() e controle de ciclos com set()
├── fase5_busca.py         # [Fase 5] Implementação completa de busca_a_estrela(inicio, objetivo)
└── .gitignore             # Regras de arquivos ignorados pelo Git
```

### 1. Arquitetura Modular

```mermaid
flowchart LR
    subgraph DATA [Camada de Dados - mapa.py]
        MR[mapa_romenia<br/>20 cidades e 23 estradas]
        HB[heuristica_bucareste<br/>Distância em linha reta h]
    end

    subgraph PHASES [Evolução Incremental]
        F1[fase1_explorar.py<br/>Leitura e desempacotamento]
        F2[fase2_caminhos.py<br/>custo_da_estrada e mostrar_g_h_f]
        F3[fase3_fronteira.py<br/>Nó f, g, cidade, caminho]
        F4[fase4_expandir.py<br/>expandir e set explorados]
        F5[fase5_busca.py<br/>busca_a_estrela inicio, objetivo]
    end

    DATA --> F1
    DATA --> F2
    DATA --> F3
    DATA --> F4
    DATA --> F5
```

### 2. Fluxograma do Algoritmo (`fase5_busca.py`)

O teste de objetivo (`cidade_atual == objetivo`) ocorre **no momento da remoção da fronteira** (`pop(0)`), garantindo a otimalidade do caminho encontrado.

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
```

### 3. Topologia do Grafo (`mapa.py`)

```mermaid
graph LR
    Oradea ---|71 km| Zerind
    Oradea ---|151 km| Sibiu
    Zerind ---|75 km| Arad
    Arad ===|140 km| Sibiu
    Arad ---|118 km| Timisoara
    Timisoara ---|111 km| Lugoj
    Lugoj ---|70 km| Mehadia
    Mehadia ---|75 km| Drobeta
    Drobeta ---|120 km| Craiova
    Sibiu ---|99 km| Fagaras
    Sibiu ===|80 km| Rimnicu_Vilcea[Rimnicu Vilcea]
    Rimnicu_Vilcea ---|146 km| Craiova
    Rimnicu_Vilcea ===|97 km| Pitesti
    Craiova ---|138 km| Pitesti
    Fagaras ---|211 km| Bucharest
    Pitesti ===|101 km| Bucharest
    Bucharest ---|90 km| Giurgiu
    Bucharest ---|85 km| Urziceni
    Urziceni ---|98 km| Hirsova
    Hirsova ---|86 km| Eforie
    Urziceni ---|142 km| Vaslui
    Vaslui ---|92 km| Iasi
    Iasi ---|87 km| Neamt
```

---

## 🔍 Detalhamento das 5 Fases

* **`mapa.py`**: Guarda os dicionários `mapa_romenia` (grafo ponderado não-direcionado com 20 cidades) e `heuristica_bucareste` (distância em linha reta até Bucareste).
* **`fase1_explorar.py`**: Verifica a quantidade de cidades, acessa vizinhos e desempacota tuplas `(vizinho, custo)`.
* **`fase2_caminhos.py`**: Implementa `custo_da_estrada()`, `custo_do_caminho()` e `mostrar_g_h_f()`, comparando a rota via *Fagaras* (**450 km**) contra a rota via *Pitesti* (**418 km**).
* **`fase3_fronteira.py`**: Define o nó como tupla `(f, g, cidade, caminho)` e demonstra a ordenação da fronteira pelo índice `[0]`.
* **`fase4_expandir.py`**: Cria `expandir(no, explorados)` e `mostrar_fronteira(fronteira)`, executando 3 rodadas manuais com controle de cidades visitadas via `set()`.
* **`fase5_busca.py`**: Consolida o laço `while fronteira:` em `busca_a_estrela(inicio, objetivo)`, garantindo a escolha da rota ótima.

---

## 💻 Como Executar

```bash
# 1. Clone o repositório
git clone https://github.com/alexromagnoli/astar-romenia.git

# 2. Acesse a pasta do projeto
cd astar-romenia

# 3. Execute o algoritmo A* completo
python fase5_busca.py
```

### Saída Esperada (`fase5_busca.py`)

```text
Caminho: Arad -> Sibiu -> Rimnicu Vilcea -> Pitesti -> Bucharest
Custo : 418 km
Passos : 4 estradas
```

---

## 📊 Rastreamento da Execução (Trace Table)

| Iteração | Nó Retirado (`pop(0)`) | $g(n)$ | $h(n)$ | $f(n)$ | Fronteira Ordenada após Expansão | Conjunto `explorados` |
| :---: | :--- | :---: | :---: | :---: | :--- | :--- |
| **1** | `Arad` | `0` | `366` | **366** | `Sibiu(393)`, `Timisoara(447)`, `Zerind(449)` | `{Arad}` |
| **2** | `Sibiu` | `140` | `253` | **393** | `Rimnicu Vilcea(413)`, `Fagaras(415)`, `Timisoara(447)`, `Zerind(449)`, `Oradea(671)` | `{Arad, Sibiu}` |
| **3** | `Rimnicu Vilcea` | `220` | `193` | **413** | `Fagaras(415)`, `Pitesti(417)`, `Timisoara(447)`, `Zerind(449)`, `Craiova(526)`, `Oradea(671)` | `{Arad, Sibiu, Rimnicu Vilcea}` |
| **4** | `Fagaras` | `239` | `176` | **415** | `Pitesti(417)`, `Timisoara(447)`, `Zerind(449)`, `Bucharest(450)`, `Craiova(526)`, `Oradea(671)` | `{Arad, Sibiu, Rimnicu Vilcea, Fagaras}` |
| **5** | `Pitesti` | `317` | `100` | **417** | **`Bucharest(418)`**, `Timisoara(447)`, `Zerind(449)`, `Bucharest(450)`, `Craiova(526)`, `Craiova(615)`, `Oradea(671)` | `{Arad, Sibiu, Rimnicu Vilcea, Fagaras, Pitesti}` |
| **6** | **`Bucharest`** | `418` | `0` | **418** | **Objetivo atingido na remoção.** | — |

> **Por que o A\* não escolheu `Bucharest(450)` na Iteração 4?**
> Porque o teste de objetivo acontece **ao retirar o nó da fronteira**, e não ao gerá-lo. Como `Pitesti(417)` tinha menor custo total estimado que `Bucharest(450)`, ele foi expandido antes e revelou o caminho ótimo de **418 km**.

---

## 👤 Autor

[![GitHub](https://img.shields.io/badge/GitHub-Alex_Romagnoli-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/alexromagnoli)
