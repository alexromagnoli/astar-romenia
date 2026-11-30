<div align="center">

<!-- Banner SVG Customizado: Rota Ã“tima A* na RomÃªnia -->
<img src="docs/banner.svg" alt="Rota Ótima A* - Arad até Bucharest" width="100%"/>

<br/>

# ðŸ§­ Algoritmo de Busca A* (`astar-romenia`)

**ImplementaÃ§Ã£o modular, incremental e 100% em Python puro do algoritmo de busca informada A\* aplicada ao problema clÃ¡ssico de roteamento entre cidades da RomÃªnia (*Arad* $\rightarrow$ *Bucharest*).**

<p>
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.x"/>
  <img src="https://img.shields.io/badge/Algoritmo-A*_Search-10B981?style=for-the-badge&logo=graph&logoColor=white" alt="Algoritmo A*"/>
  <img src="https://img.shields.io/badge/DependÃªncias-Zero_(StdLib)-F59E0B?style=for-the-badge&logo=box&logoColor=white" alt="Zero DependÃªncias"/>
  <img src="https://img.shields.io/badge/ReferÃªncia-Russell_%26_Norvig-6366F1?style=for-the-badge&logo=bookstack&logoColor=white" alt="Russell & Norvig"/>
  <img src="https://img.shields.io/badge/Status-ConcluÃ­do-22C55E?style=for-the-badge" alt="Status"/>
</p>

[Sobre o Projeto](#-sobre-o-projeto) â€¢
[Stack & Ferramentas](#-tecnologias-e-ferramentas-utilizadas) â€¢
[Arquitetura](#-arquitetura-e-diagramas-do-sistema) â€¢
[As 5 Fases](#-detalhamento-tÃ©cnico-das-5-fases) â€¢
[ExecuÃ§Ã£o](#-como-executar) â€¢
[Rastreamento A*](#-rastreamento-da-execuÃ§Ã£o-trace-table)

</div>

---

## ðŸ“– Sobre o Projeto

Este repositÃ³rio apresenta a construÃ§Ã£o passo a passo do algoritmo **A\*** (*A-Star*), um dos algoritmos mais importantes de InteligÃªncia Artificial e Teoria dos Grafos para busca de caminho mÃ­nimo em grafos ponderados.

Baseado nas **Figuras 3.2 e 3.22** do livro *Artificial Intelligence: A Modern Approach* (Stuart Russell & Peter Norvig), o cÃ³digo foi dividido em **5 arquivos progressivos** (`fase1` a `fase5`) alimentados por uma base de dados isolada (`mapa.py`). O objetivo pedagÃ³gico e tÃ©cnico Ã© desmistificar o funcionamento interno da busca heurÃ­stica antes de encapsulÃ¡-la em um laÃ§o `while` definitivo.

### ðŸ“ FormulaÃ§Ã£o MatemÃ¡tica da Busca

Para cada nÃ³ $n$ avaliado na fronteira de busca, o algoritmo calcula a funÃ§Ã£o de avaliaÃ§Ã£o total $f(n)$:

$$f(n) = g(n) + h(n)$$

Onde:
* **$g(n)$**: Custo real acumulado do caminho desde o estado inicial (`Arad`) atÃ© o nÃ³ atual $n$, somando os pesos das arestas percorridas.
* **$h(n)$**: FunÃ§Ã£o heurÃ­stica admissÃ­vel e consistente que estima o custo restante de $n$ atÃ© o objetivo (`Bucharest`), representada pela **distÃ¢ncia em linha reta (euclidiana)** em quilÃ´metros.
* **$f(n)$**: Custo total estimado da soluÃ§Ã£o passando pelo nÃ³ $n$.

---

## ðŸ› ï¸ Tecnologias e Ferramentas Utilizadas

O projeto foi construÃ­do intencionalmente sem bibliotecas externas (`networkx`, `heapq` ou `numpy`), utilizando exclusivamente estruturas nativas do **Python** para evidenciar a mecÃ¢nica de listas, tuplas, conjuntos e dicionÃ¡rios:

<div align="center">

| Categoria | Tecnologia / Recurso | Finalidade no RepositÃ³rio |
| :--- | :--- | :--- |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/python/python-original.svg" width="22" valign="middle"/> **Linguagem** | **Python 3.x** (`UTF-8`) | ImplementaÃ§Ã£o de toda a lÃ³gica de busca, manipulaÃ§Ã£o de grafos e exibiÃ§Ã£o tabular no terminal. |
| ðŸ—‚ï¸ **Estruturas Nativas** | `dict`, `list`, `tuple`, `set` | `dict` para lista de adjacÃªncia e heurÃ­stica $O(1)$; `tuple` imutÃ¡vel para nÃ³s; `set` para estados explorados $O(1)$. |
| ðŸ§® **Algoritmos** | **A\* (A-Star) / Timsort** | Busca informada com ordenaÃ§Ã£o da fronteira via `list.sort(key=lambda no: no[0])`. |
| ðŸ“š **Base TeÃ³rica** | **Russell & Norvig (AIMA)** | Modelagem exata das 20 cidades, 23 estradas bidirecionais e tabela heurÃ­stica oficial atÃ© Bucareste. |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/git/git-original.svg" width="22" valign="middle"/> **Versionamento** | **Git & GitHub** | Controle de versÃ£o com `.gitignore` configurado para ambientes Python (`__pycache__`, `.venv`, IDEs). |

</div>

---

## ðŸ—ï¸ Arquitetura e Diagramas do Sistema

### ðŸ“‚ Estrutura de DiretÃ³rios

```text
astar-romenia/
â”œâ”€â”€ ðŸ“„ mapa.py                # [Dados] DicionÃ¡rios mapa_romenia (grafo) e heuristica_bucareste (h)
â”œâ”€â”€ ðŸ“„ fase1_explorar.py      # [Fase 1] InspeÃ§Ã£o de chaves, graus dos vÃ©rtices e desempacotamento
â”œâ”€â”€ ðŸ“„ fase2_caminhos.py      # [Fase 2] CÃ¡lculo de g(n), h(n) e f(n) em rotas manuais (Fagaras vs Pitesti)
â”œâ”€â”€ ðŸ“„ fase3_fronteira.py     # [Fase 3] EstruturaÃ§Ã£o da tupla nÃ³ (f, g, cidade, caminho) e ordenaÃ§Ã£o
â”œâ”€â”€ ðŸ“„ fase4_expandir.py      # [Fase 4] ModularizaÃ§Ã£o de expandir() e controle de ciclos com set()
â”œâ”€â”€ ðŸ“„ fase5_busca.py         # [Fase 5] ImplementaÃ§Ã£o completa de busca_a_estrela(inicio, objetivo)
â””â”€â”€ ðŸ“„ .gitignore             # Regras de arquivos ignorados pelo Git
```

---

### 1. Diagrama de Arquitetura e DependÃªncias

Todos os scripts das fases importam diretamente `mapa_romenia` e `heuristica_bucareste` do mÃ³dulo `mapa.py`, mantendo os dados desacoplados da lÃ³gica de busca.

```mermaid
flowchart LR
    subgraph DATA ["ðŸ“¦ Camada de Dados (mapa.py)"]
        direction TB
        MR["<b>mapa_romenia</b><br/><i>dict[str, list[tuple[str, int]]]</i><br/>20 vÃ©rtices â€¢ 23 arestas"]
        HB["<b>heuristica_bucareste</b><br/><i>dict[str, int]</i><br/>DistÃ¢ncia em linha reta h(n)"]
    end

    subgraph PHASES ["âš™ï¸ Camada de EvoluÃ§Ã£o Incremental"]
        direction TB
        F1["<b>fase1_explorar.py</b><br/>Leitura e desempacotamento de tuplas"]
        F2["<b>fase2_caminhos.py</b><br/>custo_da_estrada() â€¢ custo_do_caminho() â€¢ mostrar_g_h_f()"]
        F3["<b>fase3_fronteira.py</b><br/>NÃ³ (f, g, cidade, caminho) â€¢ fronteira.sort()"]
        F4["<b>fase4_expandir.py</b><br/>expandir() â€¢ mostrar_fronteira() â€¢ set explorados"]
        F5["<b>fase5_busca.py</b><br/>busca_a_estrela(inicio, objetivo)"]
    end

    DATA --> F1
    DATA --> F2
    DATA --> F3
    DATA --> F4
    DATA --> F5

    style DATA fill:#161b22,stroke:#38bdf8,stroke-width:2px,color:#f0f6fc
    style PHASES fill:#161b22,stroke:#34d399,stroke-width:2px,color:#f0f6fc
```

---

### 2. Fluxograma Exato da FunÃ§Ã£o `busca_a_estrela` (`fase5_busca.py`)

O diagrama abaixo mapeia fielmente cada instruÃ§Ã£o e desvio condicional do algoritmo final. Observe o detalhe crÃ­tico de implementaÃ§Ã£o: **o teste de objetivo (`cidade_atual == objetivo`) Ã© executado no momento da remoÃ§Ã£o da fronteira (`pop(0)`)**, garantindo a otimalidade do caminho encontrado.

```mermaid
flowchart TD
    Start(["ðŸš€ InÃ­cio: busca_a_estrela(inicio, objetivo)"]) --> Init["fronteira = [(heuristica_bucareste[inicio], 0, inicio, [inicio])]<br/>explorados = set()"]
    Init --> CheckEmpty{"while fronteira:<br/>(Lista nÃ£o vazia?)"}

    CheckEmpty -- "NÃ£o (False)" --> ReturnFail(["âŒ Retorna (None, float('inf'))"])
    CheckEmpty -- "Sim (True)" --> SortAndPop["fronteira.sort(key=lambda no: no[0])<br/>f_atual, g_atual, cidade_atual, caminho = fronteira.pop(0)"]

    SortAndPop --> IsGoal{"cidade_atual == objetivo?"}
    IsGoal -- "Sim (True)" --> ReturnSuccess(["ðŸ† Retorna (caminho, g_atual)"])

    IsGoal -- "NÃ£o (False)" --> IsExplored{"cidade_atual in explorados?"}
    IsExplored -- "Sim (Descarta nÃ³ subÃ³timo)" --> CheckEmpty

    IsExplored -- "NÃ£o (False)" --> MarkExplored["explorados.add(cidade_atual)"]
    MarkExplored --> IterateNeighbors["for vizinho, custo_estrada in mapa_romenia[cidade_atual]:"]

    IterateNeighbors --> CheckNeighbor{"vizinho not in explorados?"}
    CheckNeighbor -- "NÃ£o" --> NextIter{"HÃ¡ mais vizinhos?"}
    CheckNeighbor -- "Sim" --> PushChild["novo_g = g_atual + custo_estrada<br/>novo_f = novo_g + heuristica_bucareste[vizinho]<br/>fronteira.append((novo_f, novo_g, vizinho, caminho + [vizinho]))"]

    PushChild --> NextIter
    NextIter -- "Sim" --> IterateNeighbors
    NextIter -- "NÃ£o" --> CheckEmpty

    style Start fill:#1e3a8a,stroke:#38bdf8,color:#fff
    style ReturnSuccess fill:#065f46,stroke:#34d399,color:#fff
    style ReturnFail fill:#7f1d1d,stroke:#f87171,color:#fff
    style IsGoal fill:#78350f,stroke:#fbbf24,color:#fff
```

---

### 3. Topologia Completa do Grafo (`mapa.py`)

RepresentaÃ§Ã£o das **20 cidades** conectadas e seus respectivos pesos reais em quilÃ´metros ($g(n)$), destacando em verde/dourado a rota Ã³tima descoberta pelo algoritmo:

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
    Sibiu ===|80 km| Rimnicu_Vilcea["Rimnicu Vilcea"]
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

    style Arad fill:#0284c7,stroke:#38bdf8,stroke-width:2px,color:#fff
    style Sibiu fill:#059669,stroke:#34d399,stroke-width:2px,color:#fff
    style Rimnicu_Vilcea fill:#059669,stroke:#34d399,stroke-width:2px,color:#fff
    style Pitesti fill:#059669,stroke:#34d399,stroke-width:2px,color:#fff
    style Bucharest fill:#d97706,stroke:#fbbf24,stroke-width:3px,color:#fff
```

---

## ðŸ” Detalhamento TÃ©cnico das 5 Fases

### 0ï¸âƒ£ `mapa.py` â€” Base de Conhecimento
* **`mapa_romenia`**: DicionÃ¡rio onde cada chave Ã© o nome de uma cidade (`str`) e o valor Ã© uma lista de tuplas `(vizinho, custo_km)`. Como o grafo Ã© nÃ£o-direcionado, cada estrada aparece nas listas de adjacÃªncia de ambas as extremidades.
* **`heuristica_bucareste`**: DicionÃ¡rio mapeando cada uma das 20 cidades Ã  sua distÃ¢ncia em linha reta atÃ© `Bucharest` (variando de `0` em *Bucharest* atÃ© `380` em *Oradea*).

---

### 1ï¸âƒ£ `fase1_explorar.py` â€” NavegaÃ§Ã£o nos Dados
IntroduÃ§Ã£o Ã  manipulaÃ§Ã£o do grafo sem nenhuma lÃ³gica de busca:
* Verifica a integridade dos dados (`len(mapa_romenia) == 20` e `len(heuristica_bucareste) == 20`).
* Demonstra indexaÃ§Ã£o de listas e desempacotamento de tuplas (`for vizinho, custo in mapa_romenia['Arad']`).
* Calcula o grau de conectividade (nÃºmero de estradas) de cada cidade e exibe os valores iniciais de $h(n)$ dos vizinhos de `Arad`.

---

### 2ï¸âƒ£ `fase2_caminhos.py` â€” FunÃ§Ãµes de Custo $g(n)$, $h(n)$ e $f(n)$
Implementa as funÃ§Ãµes mÃ©tricas fundamentais e compara manualmente duas rotas candidatas entre *Arad* e *Bucharest*:
* `custo_da_estrada(origem, destino)`: Retorna o peso em km entre duas cidades adjacentes ou `None` caso nÃ£o haja conexÃ£o direta.
* `custo_do_caminho(caminho)`: Itera sobre pares consecutivos de uma lista de cidades somando o custo total $g(n)$.
* `mostrar_g_h_f(caminho)`: Imprime uma tabela formatada exibindo a evoluÃ§Ã£o de $g(n)$, $h(n)$ e $f(n) = g(n) + h(n)$ cidade a cidade:
  * **Rota via Fagaras**: `Arad -> Sibiu -> Fagaras -> Bucharest` = **450 km** (subÃ³tima).
  * **Rota via Pitesti**: `Arad -> Sibiu -> Rimnicu Vilcea -> Pitesti -> Bucharest` = **418 km** (Ã³tima).

---

### 3ï¸âƒ£ `fase3_fronteira.py` â€” Modelagem do NÃ³ e Fila de Prioridade
Define a representaÃ§Ã£o estrutural de um estado na Ã¡rvore de busca:
* **Estrutura do NÃ³**: Tupla imutÃ¡vel de 4 posiÃ§Ãµes `(f, g, cidade, caminho)`. Colocar `f` na posiÃ§Ã£o `[0]` permite ordenar diretamente a lista com `fronteira.sort(key=lambda no: no[0])`.
* Simula manualmente a retirada de `Arad` via `fronteira.pop(0)`, a geraÃ§Ã£o dos 3 filhos (`Zerind`, `Sibiu`, `Timisoara`) e a seleÃ§Ã£o do prÃ³ximo nÃ³ de menor $f$ (`Sibiu`, com $f = 393$).

---

### 4ï¸âƒ£ `fase4_expandir.py` â€” FunÃ§Ã£o de ExpansÃ£o e Controle de Explorados
Encapsula a geraÃ§Ã£o de sucessores e introduz o conjunto `explorados = set()` para evitar loops infinitos:
* `expandir(no, explorados)`: Desempacota o nÃ³ atual, itera pelos vizinhos no mapa, ignora cidades presentes em `explorados` e retorna a lista de novos nÃ³s filhos com $g$ e $f$ atualizados.
* `mostrar_fronteira(fronteira)`: Formata visualmente os nÃ³s ativos como `Cidade(f=...)`.
* Executa **3 rodadas manuais** (`for rodada in [1, 2, 3]`) demonstrando a evoluÃ§Ã£o da fronteira antes de automatizar o processo.

---

### 5ï¸âƒ£ `fase5_busca.py` â€” Algoritmo A\* Completo
Consolida toda a arquitetura na funÃ§Ã£o `busca_a_estrela(inicio, objetivo)`:
* MantÃ©m o laÃ§o `while fronteira:` atÃ© encontrar o objetivo ou esgotar todos os caminhos possÃ­veis (retornando `None, float('inf')`).
* Realiza dupla proteÃ§Ã£o contra estados repetidos: verifica `if cidade_atual in explorados: continue` ao retirar da fronteira (caso uma mesma cidade tenha sido inserida por dois caminhos distintos antes de ser expandida) e filtra `if vizinho not in explorados:` na geraÃ§Ã£o dos filhos.

---

## ðŸ’» Como Executar

### PrÃ©-requisitos
* **Python 3.6+** instalado no sistema operacional (Windows, Linux ou macOS).

### Passo a Passo

```bash
# 1. Clone o repositÃ³rio
git clone https://github.com/alexromagnoli/astar-romenia.git

# 2. Acesse o diretÃ³rio do projeto
cd astar-romenia

# 3. Execute qualquer uma das fases em ordem progressiva
python fase1_explorar.py
python fase2_caminhos.py
python fase3_fronteira.py
python fase4_expandir.py

# 4. Execute o algoritmo A* completo
python fase5_busca.py
```

### ðŸ–¥ï¸ SaÃ­da Esperada (`fase5_busca.py`)

```text
Caminho: Arad -> Sibiu -> Rimnicu Vilcea -> Pitesti -> Bucharest
Custo : 418 km
Passos : 4 estradas
```

---

## ðŸ“Š Rastreamento da ExecuÃ§Ã£o (Trace Table)

A tabela abaixo ilustra exatamente o comportamento interno de `busca_a_estrela('Arad', 'Bucharest')` a cada iteraÃ§Ã£o do laÃ§o `while`:

| IteraÃ§Ã£o | NÃ³ Retirado (`pop(0)`) | $g(n)$ | $h(n)$ | $f(n)$ | Fronteira Ordenada apÃ³s ExpansÃ£o (`Cidade(f)`) | Conjunto `explorados` |
| :---: | :--- | :---: | :---: | :---: | :--- | :--- |
| **1** | `Arad` | `0` | `366` | **366** | `Sibiu(393)`, `Timisoara(447)`, `Zerind(449)` | `{Arad}` |
| **2** | `Sibiu` | `140` | `253` | **393** | `Rimnicu Vilcea(413)`, `Fagaras(415)`, `Timisoara(447)`, `Zerind(449)`, `Oradea(671)` | `{Arad, Sibiu}` |
| **3** | `Rimnicu Vilcea` | `220` | `193` | **413** | `Fagaras(415)`, `Pitesti(417)`, `Timisoara(447)`, `Zerind(449)`, `Craiova(526)`, `Oradea(671)` | `{Arad, Sibiu, Rimnicu Vilcea}` |
| **4** | `Fagaras` | `239` | `176` | **415** | `Pitesti(417)`, `Timisoara(447)`, `Zerind(449)`, `Bucharest(450)`, `Craiova(526)`, `Oradea(671)` | `{Arad, Sibiu, Rimnicu Vilcea, Fagaras}` |
| **5** | `Pitesti` | `317` | `100` | **417** | **`Bucharest(418)`**, `Timisoara(447)`, `Zerind(449)`, `Bucharest(450)`, `Craiova(526)`, `Craiova(615)`, `Oradea(671)` | `{Arad, Sibiu, Rimnicu Vilcea, Fagaras, Pitesti}` |
| **6** | **`Bucharest`** | `418` | `0` | **418** | ðŸŽ¯ **Objetivo atingido na remoÃ§Ã£o!** Encerra retornando o caminho Ã³timo. | â€” |

> **ðŸ’¡ Por que o A\* nÃ£o escolheu `Bucharest(450)` na IteraÃ§Ã£o 4?**
> Na IteraÃ§Ã£o 4, ao expandir `Fagaras`, o nÃ³ `Bucharest(f=450)` entra na fronteira, mas fica atrÃ¡s de `Pitesti(f=417)`, `Timisoara(f=447)` e `Zerind(f=449)`. Como o teste de objetivo ocorre **apenas quando o nÃ³ Ã© retirado da fronteira**, o algoritmo expande `Pitesti` na IteraÃ§Ã£o 5 e descobre um caminho mais curto para `Bucharest(f=418)`, que assume a dianteira na fila e Ã© selecionado na IteraÃ§Ã£o 6.

---

## ðŸ“ˆ AnÃ¡lise de Complexidade

Considerando $b$ o fator de ramificaÃ§Ã£o mÃ©dio do grafo ($b \approx 2.3$ no mapa da RomÃªnia) e $d$ a profundidade da soluÃ§Ã£o Ã³tima ($d = 4$ arestas):

* **Complexidade de Tempo**: $O(b^d)$ no pior caso, reduzida drasticamente na prÃ¡tica pela qualidade da heurÃ­stica admissÃ­vel $h(n)$. Como a fronteira utiliza `list.sort()` a cada iteraÃ§Ã£o sobre $N$ elementos na fila, o custo de ordenaÃ§Ã£o por iteraÃ§Ã£o Ã© $O(N \log N)$.
* **Complexidade de EspaÃ§o**: $O(b^d)$, pois o algoritmo mantÃ©m todos os nÃ³s gerados na lista `fronteira` e os vÃ©rtices visitados no conjunto `explorados`.
* **Otimalidade e Completude**: **Garantidas**, pois a distÃ¢ncia em linha reta nunca superestima a distÃ¢ncia rodoviÃ¡ria real ($h(n) \le h^*(n)$ â€” heurÃ­stica admissÃ­vel) e satisfaz a desigualdade triangular ($h(n) \le c(n, a, n') + h(n')$ â€” heurÃ­stica consistente).

---

## ðŸ‘¤ Autor

<div align="center">
  <a href="https://github.com/alexromagnoli">
    <img src="https://img.shields.io/badge/GitHub-Alex_Romagnoli-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Alex Romagnoli"/>
  </a>
</div>
