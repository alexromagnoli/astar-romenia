<div align="center">

<!-- Banner SVG Customizado: Rota Ótima A* na Romênia -->
<svg width="100%" height="210" viewBox="0 0 900 210" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <linearGradient id="bgGrad" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" stop-color="#0d1117"/>
      <stop offset="50%" stop-color="#161b22"/>
      <stop offset="100%" stop-color="#1f2937"/>
    </linearGradient>
    <linearGradient id="routeGrad" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" stop-color="#38bdf8"/>
      <stop offset="50%" stop-color="#34d399"/>
      <stop offset="100%" stop-color="#fbbf24"/>
    </linearGradient>
    <filter id="glow">
      <feGaussianBlur stdDeviation="2.5" result="coloredBlur"/>
      <feMerge>
        <feMergeNode in="coloredBlur"/>
        <feMergeNode in="SourceGraphic"/>
      </feMerge>
    </filter>
  </defs>

  <rect width="900" height="210" rx="14" fill="url(#bgGrad)" stroke="#30363d" stroke-width="1.5"/>

  <!-- Grid decorativo sutil -->
  <g stroke="#21262d" stroke-width="1">
    <line x1="0" y1="52" x2="900" y2="52"/>
    <line x1="0" y1="105" x2="900" y2="105"/>
    <line x1="0" y1="158" x2="900" y2="158"/>
    <line x1="180" y1="0" x2="180" y2="210"/>
    <line x1="360" y1="0" x2="360" y2="210"/>
    <line x1="540" y1="0" x2="540" y2="210"/>
    <line x1="720" y1="0" x2="720" y2="210"/>
  </g>

  <!-- Arestas secundárias (caminhos alternativos) -->
  <g stroke="#4b5563" stroke-width="1.5" stroke-dasharray="4,4" fill="none">
    <path d="M 110 135 L 270 55 L 450 55 L 790 135"/>
    <path d="M 110 135 L 270 175 L 450 175 L 620 135"/>
  </g>

  <!-- Rota Ótima A* (Arad -> Sibiu -> Rimnicu Vilcea -> Pitesti -> Bucharest) -->
  <path d="M 110 135 L 270 110 L 450 110 L 620 135 L 790 135" stroke="url(#routeGrad)" stroke-width="3.5" fill="none" filter="url(#glow)"/>

  <!-- Nós Secundários -->
  <circle cx="270" cy="55" r="5" fill="#6b7280"/>
  <text x="270" y="43" fill="#9ca3af" font-family="monospace" font-size="11" text-anchor="middle">Zerind</text>

  <circle cx="450" cy="55" r="5" fill="#6b7280"/>
  <text x="450" y="43" fill="#9ca3af" font-family="monospace" font-size="11" text-anchor="middle">Fagaras</text>

  <circle cx="270" cy="175" r="5" fill="#6b7280"/>
  <text x="270" y="193" fill="#9ca3af" font-family="monospace" font-size="11" text-anchor="middle">Timisoara</text>

  <circle cx="450" cy="175" r="5" fill="#6b7280"/>
  <text x="450" y="193" fill="#9ca3af" font-family="monospace" font-size="11" text-anchor="middle">Craiova</text>

  <!-- Nós da Rota Ótima -->
  <g font-family="monospace" font-size="12" font-weight="bold">
    <!-- Arad -->
    <circle cx="110" cy="135" r="8" fill="#38bdf8" stroke="#0d1117" stroke-width="2"/>
    <text x="110" y="118" fill="#f0f6fc" text-anchor="middle">Arad</text>
    <text x="110" y="158" fill="#38bdf8" font-size="10" text-anchor="middle">f=366</text>

    <!-- Sibiu -->
    <circle cx="270" cy="110" r="8" fill="#34d399" stroke="#0d1117" stroke-width="2"/>
    <text x="270" y="94" fill="#f0f6fc" text-anchor="middle">Sibiu</text>
    <text x="270" y="132" fill="#34d399" font-size="10" text-anchor="middle">f=393</text>

    <!-- Rimnicu Vilcea -->
    <circle cx="450" cy="110" r="8" fill="#34d399" stroke="#0d1117" stroke-width="2"/>
    <text x="450" y="94" fill="#f0f6fc" text-anchor="middle">Rimnicu Vilcea</text>
    <text x="450" y="132" fill="#34d399" font-size="10" text-anchor="middle">f=413</text>

    <!-- Pitesti -->
    <circle cx="620" cy="135" r="8" fill="#34d399" stroke="#0d1117" stroke-width="2"/>
    <text x="620" y="118" fill="#f0f6fc" text-anchor="middle">Pitesti</text>
    <text x="620" y="158" fill="#34d399" font-size="10" text-anchor="middle">f=417</text>

    <!-- Bucharest -->
    <circle cx="790" cy="135" r="9" fill="#fbbf24" stroke="#0d1117" stroke-width="2"/>
    <text x="790" y="118" fill="#fbbf24" text-anchor="middle">Bucharest</text>
    <text x="790" y="158" fill="#fbbf24" font-size="10" text-anchor="middle">Custo: 418 km</text>
  </g>

  <!-- Título Superior -->
  <text x="450" y="25" fill="#e5e7eb" font-family="system-ui, -apple-system, sans-serif" font-size="14" font-weight="bold" letter-spacing="2" text-anchor="middle">
    BUSCA HEURÍSTICA A* (A-STAR) • MAPA DA ROMÊNIA
  </text>
</svg>

<br/>

# 🧭 Algoritmo de Busca A* (`astar-romenia`)

**Implementação modular, incremental e 100% em Python puro do algoritmo de busca informada A\* aplicada ao problema clássico de roteamento entre cidades da Romênia (*Arad* $\rightarrow$ *Bucharest*).**

<p>
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.x"/>
  <img src="https://img.shields.io/badge/Algoritmo-A*_Search-10B981?style=for-the-badge&logo=graph&logoColor=white" alt="Algoritmo A*"/>
  <img src="https://img.shields.io/badge/Dependências-Zero_(StdLib)-F59E0B?style=for-the-badge&logo=box&logoColor=white" alt="Zero Dependências"/>
  <img src="https://img.shields.io/badge/Referência-Russell_%26_Norvig-6366F1?style=for-the-badge&logo=bookstack&logoColor=white" alt="Russell & Norvig"/>
  <img src="https://img.shields.io/badge/Status-Concluído-22C55E?style=for-the-badge" alt="Status"/>
</p>

[Sobre o Projeto](#-sobre-o-projeto) •
[Stack & Ferramentas](#-tecnologias-e-ferramentas-utilizadas) •
[Arquitetura](#-arquitetura-e-diagramas-do-sistema) •
[As 5 Fases](#-detalhamento-técnico-das-5-fases) •
[Execução](#-como-executar) •
[Rastreamento A*](#-rastreamento-da-execução-trace-table)

</div>

---

## 📖 Sobre o Projeto

Este repositório apresenta a construção passo a passo do algoritmo **A\*** (*A-Star*), um dos algoritmos mais importantes de Inteligência Artificial e Teoria dos Grafos para busca de caminho mínimo em grafos ponderados.

Baseado nas **Figuras 3.2 e 3.22** do livro *Artificial Intelligence: A Modern Approach* (Stuart Russell & Peter Norvig), o código foi dividido em **5 arquivos progressivos** (`fase1` a `fase5`) alimentados por uma base de dados isolada (`mapa.py`). O objetivo pedagógico e técnico é desmistificar o funcionamento interno da busca heurística antes de encapsulá-la em um laço `while` definitivo.

### 📐 Formulação Matemática da Busca

Para cada nó $n$ avaliado na fronteira de busca, o algoritmo calcula a função de avaliação total $f(n)$:

$$f(n) = g(n) + h(n)$$

Onde:
* **$g(n)$**: Custo real acumulado do caminho desde o estado inicial (`Arad`) até o nó atual $n$, somando os pesos das arestas percorridas.
* **$h(n)$**: Função heurística admissível e consistente que estima o custo restante de $n$ até o objetivo (`Bucharest`), representada pela **distância em linha reta (euclidiana)** em quilômetros.
* **$f(n)$**: Custo total estimado da solução passando pelo nó $n$.

---

## 🛠️ Tecnologias e Ferramentas Utilizadas

O projeto foi construído intencionalmente sem bibliotecas externas (`networkx`, `heapq` ou `numpy`), utilizando exclusivamente estruturas nativas do **Python** para evidenciar a mecânica de listas, tuplas, conjuntos e dicionários:

<div align="center">

| Categoria | Tecnologia / Recurso | Finalidade no Repositório |
| :--- | :--- | :--- |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/python/python-original.svg" width="22" valign="middle"/> **Linguagem** | **Python 3.x** (`UTF-8`) | Implementação de toda a lógica de busca, manipulação de grafos e exibição tabular no terminal. |
| 🗂️ **Estruturas Nativas** | `dict`, `list`, `tuple`, `set` | `dict` para lista de adjacência e heurística $O(1)$; `tuple` imutável para nós; `set` para estados explorados $O(1)$. |
| 🧮 **Algoritmos** | **A\* (A-Star) / Timsort** | Busca informada com ordenação da fronteira via `list.sort(key=lambda no: no[0])`. |
| 📚 **Base Teórica** | **Russell & Norvig (AIMA)** | Modelagem exata das 20 cidades, 23 estradas bidirecionais e tabela heurística oficial até Bucareste. |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/git/git-original.svg" width="22" valign="middle"/> **Versionamento** | **Git & GitHub** | Controle de versão com `.gitignore` configurado para ambientes Python (`__pycache__`, `.venv`, IDEs). |

</div>

---

## 🏗️ Arquitetura e Diagramas do Sistema

### 📂 Estrutura de Diretórios

```text
astar-romenia/
├── 📄 mapa.py                # [Dados] Dicionários mapa_romenia (grafo) e heuristica_bucareste (h)
├── 📄 fase1_explorar.py      # [Fase 1] Inspeção de chaves, graus dos vértices e desempacotamento
├── 📄 fase2_caminhos.py      # [Fase 2] Cálculo de g(n), h(n) e f(n) em rotas manuais (Fagaras vs Pitesti)
├── 📄 fase3_fronteira.py     # [Fase 3] Estruturação da tupla nó (f, g, cidade, caminho) e ordenação
├── 📄 fase4_expandir.py      # [Fase 4] Modularização de expandir() e controle de ciclos com set()
├── 📄 fase5_busca.py         # [Fase 5] Implementação completa de busca_a_estrela(inicio, objetivo)
└── 📄 .gitignore             # Regras de arquivos ignorados pelo Git
```

---

### 1. Diagrama de Arquitetura e Dependências

Todos os scripts das fases importam diretamente `mapa_romenia` e `heuristica_bucareste` do módulo `mapa.py`, mantendo os dados desacoplados da lógica de busca.

```mermaid
flowchart LR
    subgraph DATA ["📦 Camada de Dados (mapa.py)"]
        direction TB
        MR["<b>mapa_romenia</b><br/><i>dict[str, list[tuple[str, int]]]</i><br/>20 vértices • 23 arestas"]
        HB["<b>heuristica_bucareste</b><br/><i>dict[str, int]</i><br/>Distância em linha reta h(n)"]
    end

    subgraph PHASES ["⚙️ Camada de Evolução Incremental"]
        direction TB
        F1["<b>fase1_explorar.py</b><br/>Leitura e desempacotamento de tuplas"]
        F2["<b>fase2_caminhos.py</b><br/>custo_da_estrada() • custo_do_caminho() • mostrar_g_h_f()"]
        F3["<b>fase3_fronteira.py</b><br/>Nó (f, g, cidade, caminho) • fronteira.sort()"]
        F4["<b>fase4_expandir.py</b><br/>expandir() • mostrar_fronteira() • set explorados"]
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

### 2. Fluxograma Exato da Função `busca_a_estrela` (`fase5_busca.py`)

O diagrama abaixo mapeia fielmente cada instrução e desvio condicional do algoritmo final. Observe o detalhe crítico de implementação: **o teste de objetivo (`cidade_atual == objetivo`) é executado no momento da remoção da fronteira (`pop(0)`)**, garantindo a otimalidade do caminho encontrado.

```mermaid
flowchart TD
    Start(["🚀 Início: busca_a_estrela(inicio, objetivo)"]) --> Init["fronteira = [(heuristica_bucareste[inicio], 0, inicio, [inicio])]<br/>explorados = set()"]
    Init --> CheckEmpty{"while fronteira:<br/>(Lista não vazia?)"}

    CheckEmpty -- "Não (False)" --> ReturnFail(["❌ Retorna (None, float('inf'))"])
    CheckEmpty -- "Sim (True)" --> SortAndPop["fronteira.sort(key=lambda no: no[0])<br/>f_atual, g_atual, cidade_atual, caminho = fronteira.pop(0)"]

    SortAndPop --> IsGoal{"cidade_atual == objetivo?"}
    IsGoal -- "Sim (True)" --> ReturnSuccess(["🏆 Retorna (caminho, g_atual)"])

    IsGoal -- "Não (False)" --> IsExplored{"cidade_atual in explorados?"}
    IsExplored -- "Sim (Descarta nó subótimo)" --> CheckEmpty

    IsExplored -- "Não (False)" --> MarkExplored["explorados.add(cidade_atual)"]
    MarkExplored --> IterateNeighbors["for vizinho, custo_estrada in mapa_romenia[cidade_atual]:"]

    IterateNeighbors --> CheckNeighbor{"vizinho not in explorados?"}
    CheckNeighbor -- "Não" --> NextIter{"Há mais vizinhos?"}
    CheckNeighbor -- "Sim" --> PushChild["novo_g = g_atual + custo_estrada<br/>novo_f = novo_g + heuristica_bucareste[vizinho]<br/>fronteira.append((novo_f, novo_g, vizinho, caminho + [vizinho]))"]

    PushChild --> NextIter
    NextIter -- "Sim" --> IterateNeighbors
    NextIter -- "Não" --> CheckEmpty

    style Start fill:#1e3a8a,stroke:#38bdf8,color:#fff
    style ReturnSuccess fill:#065f46,stroke:#34d399,color:#fff
    style ReturnFail fill:#7f1d1d,stroke:#f87171,color:#fff
    style IsGoal fill:#78350f,stroke:#fbbf24,color:#fff
```

---

### 3. Topologia Completa do Grafo (`mapa.py`)

Representação das **20 cidades** conectadas e seus respectivos pesos reais em quilômetros ($g(n)$), destacando em verde/dourado a rota ótima descoberta pelo algoritmo:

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

## 🔍 Detalhamento Técnico das 5 Fases

### 0️⃣ `mapa.py` — Base de Conhecimento
* **`mapa_romenia`**: Dicionário onde cada chave é o nome de uma cidade (`str`) e o valor é uma lista de tuplas `(vizinho, custo_km)`. Como o grafo é não-direcionado, cada estrada aparece nas listas de adjacência de ambas as extremidades.
* **`heuristica_bucareste`**: Dicionário mapeando cada uma das 20 cidades à sua distância em linha reta até `Bucharest` (variando de `0` em *Bucharest* até `380` em *Oradea*).

---

### 1️⃣ `fase1_explorar.py` — Navegação nos Dados
Introdução à manipulação do grafo sem nenhuma lógica de busca:
* Verifica a integridade dos dados (`len(mapa_romenia) == 20` e `len(heuristica_bucareste) == 20`).
* Demonstra indexação de listas e desempacotamento de tuplas (`for vizinho, custo in mapa_romenia['Arad']`).
* Calcula o grau de conectividade (número de estradas) de cada cidade e exibe os valores iniciais de $h(n)$ dos vizinhos de `Arad`.

---

### 2️⃣ `fase2_caminhos.py` — Funções de Custo $g(n)$, $h(n)$ e $f(n)$
Implementa as funções métricas fundamentais e compara manualmente duas rotas candidatas entre *Arad* e *Bucharest*:
* `custo_da_estrada(origem, destino)`: Retorna o peso em km entre duas cidades adjacentes ou `None` caso não haja conexão direta.
* `custo_do_caminho(caminho)`: Itera sobre pares consecutivos de uma lista de cidades somando o custo total $g(n)$.
* `mostrar_g_h_f(caminho)`: Imprime uma tabela formatada exibindo a evolução de $g(n)$, $h(n)$ e $f(n) = g(n) + h(n)$ cidade a cidade:
  * **Rota via Fagaras**: `Arad -> Sibiu -> Fagaras -> Bucharest` = **450 km** (subótima).
  * **Rota via Pitesti**: `Arad -> Sibiu -> Rimnicu Vilcea -> Pitesti -> Bucharest` = **418 km** (ótima).

---

### 3️⃣ `fase3_fronteira.py` — Modelagem do Nó e Fila de Prioridade
Define a representação estrutural de um estado na árvore de busca:
* **Estrutura do Nó**: Tupla imutável de 4 posições `(f, g, cidade, caminho)`. Colocar `f` na posição `[0]` permite ordenar diretamente a lista com `fronteira.sort(key=lambda no: no[0])`.
* Simula manualmente a retirada de `Arad` via `fronteira.pop(0)`, a geração dos 3 filhos (`Zerind`, `Sibiu`, `Timisoara`) e a seleção do próximo nó de menor $f$ (`Sibiu`, com $f = 393$).

---

### 4️⃣ `fase4_expandir.py` — Função de Expansão e Controle de Explorados
Encapsula a geração de sucessores e introduz o conjunto `explorados = set()` para evitar loops infinitos:
* `expandir(no, explorados)`: Desempacota o nó atual, itera pelos vizinhos no mapa, ignora cidades presentes em `explorados` e retorna a lista de novos nós filhos com $g$ e $f$ atualizados.
* `mostrar_fronteira(fronteira)`: Formata visualmente os nós ativos como `Cidade(f=...)`.
* Executa **3 rodadas manuais** (`for rodada in [1, 2, 3]`) demonstrando a evolução da fronteira antes de automatizar o processo.

---

### 5️⃣ `fase5_busca.py` — Algoritmo A\* Completo
Consolida toda a arquitetura na função `busca_a_estrela(inicio, objetivo)`:
* Mantém o laço `while fronteira:` até encontrar o objetivo ou esgotar todos os caminhos possíveis (retornando `None, float('inf')`).
* Realiza dupla proteção contra estados repetidos: verifica `if cidade_atual in explorados: continue` ao retirar da fronteira (caso uma mesma cidade tenha sido inserida por dois caminhos distintos antes de ser expandida) e filtra `if vizinho not in explorados:` na geração dos filhos.

---

## 💻 Como Executar

### Pré-requisitos
* **Python 3.6+** instalado no sistema operacional (Windows, Linux ou macOS).

### Passo a Passo

```bash
# 1. Clone o repositório
git clone https://github.com/alexromagnoli/astar-romenia.git

# 2. Acesse o diretório do projeto
cd astar-romenia

# 3. Execute qualquer uma das fases em ordem progressiva
python fase1_explorar.py
python fase2_caminhos.py
python fase3_fronteira.py
python fase4_expandir.py

# 4. Execute o algoritmo A* completo
python fase5_busca.py
```

### 🖥️ Saída Esperada (`fase5_busca.py`)

```text
Caminho: Arad -> Sibiu -> Rimnicu Vilcea -> Pitesti -> Bucharest
Custo : 418 km
Passos : 4 estradas
```

---

## 📊 Rastreamento da Execução (Trace Table)

A tabela abaixo ilustra exatamente o comportamento interno de `busca_a_estrela('Arad', 'Bucharest')` a cada iteração do laço `while`:

| Iteração | Nó Retirado (`pop(0)`) | $g(n)$ | $h(n)$ | $f(n)$ | Fronteira Ordenada após Expansão (`Cidade(f)`) | Conjunto `explorados` |
| :---: | :--- | :---: | :---: | :---: | :--- | :--- |
| **1** | `Arad` | `0` | `366` | **366** | `Sibiu(393)`, `Timisoara(447)`, `Zerind(449)` | `{Arad}` |
| **2** | `Sibiu` | `140` | `253` | **393** | `Rimnicu Vilcea(413)`, `Fagaras(415)`, `Timisoara(447)`, `Zerind(449)`, `Oradea(671)` | `{Arad, Sibiu}` |
| **3** | `Rimnicu Vilcea` | `220` | `193` | **413** | `Fagaras(415)`, `Pitesti(417)`, `Timisoara(447)`, `Zerind(449)`, `Craiova(526)`, `Oradea(671)` | `{Arad, Sibiu, Rimnicu Vilcea}` |
| **4** | `Fagaras` | `239` | `176` | **415** | `Pitesti(417)`, `Timisoara(447)`, `Zerind(449)`, `Bucharest(450)`, `Craiova(526)`, `Oradea(671)` | `{Arad, Sibiu, Rimnicu Vilcea, Fagaras}` |
| **5** | `Pitesti` | `317` | `100` | **417** | **`Bucharest(418)`**, `Timisoara(447)`, `Zerind(449)`, `Bucharest(450)`, `Craiova(526)`, `Craiova(615)`, `Oradea(671)` | `{Arad, Sibiu, Rimnicu Vilcea, Fagaras, Pitesti}` |
| **6** | **`Bucharest`** | `418` | `0` | **418** | 🎯 **Objetivo atingido na remoção!** Encerra retornando o caminho ótimo. | — |

> **💡 Por que o A\* não escolheu `Bucharest(450)` na Iteração 4?**
> Na Iteração 4, ao expandir `Fagaras`, o nó `Bucharest(f=450)` entra na fronteira, mas fica atrás de `Pitesti(f=417)`, `Timisoara(f=447)` e `Zerind(f=449)`. Como o teste de objetivo ocorre **apenas quando o nó é retirado da fronteira**, o algoritmo expande `Pitesti` na Iteração 5 e descobre um caminho mais curto para `Bucharest(f=418)`, que assume a dianteira na fila e é selecionado na Iteração 6.

---

## 📈 Análise de Complexidade

Considerando $b$ o fator de ramificação médio do grafo ($b \approx 2.3$ no mapa da Romênia) e $d$ a profundidade da solução ótima ($d = 4$ arestas):

* **Complexidade de Tempo**: $O(b^d)$ no pior caso, reduzida drasticamente na prática pela qualidade da heurística admissível $h(n)$. Como a fronteira utiliza `list.sort()` a cada iteração sobre $N$ elementos na fila, o custo de ordenação por iteração é $O(N \log N)$.
* **Complexidade de Espaço**: $O(b^d)$, pois o algoritmo mantém todos os nós gerados na lista `fronteira` e os vértices visitados no conjunto `explorados`.
* **Otimalidade e Completude**: **Garantidas**, pois a distância em linha reta nunca superestima a distância rodoviária real ($h(n) \le h^*(n)$ — heurística admissível) e satisfaz a desigualdade triangular ($h(n) \le c(n, a, n') + h(n')$ — heurística consistente).

---

## 👤 Autor

<div align="center">
  <a href="https://github.com/alexromagnoli">
    <img src="https://img.shields.io/badge/GitHub-Alex_Romagnoli-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Alex Romagnoli"/>
  </a>
</div>