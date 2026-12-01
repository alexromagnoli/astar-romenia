# Topologia do Grafo (`mapa.py`)

Mapeamento das 20 cidades da Romênia e seus custos rodoviários em quilômetros (`g(n)`), com destaque nas arestas da rota ótima (`Arad -> Sibiu -> Rimnicu Vilcea -> Pitesti -> Bucharest = 418 km`).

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
