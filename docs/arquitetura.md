# Arquitetura Modular (`astar-romenia`)

Relação de dependência entre a camada de dados (`mapa.py`) e os cinco scripts incrementais (`fase1_explorar.py` até `fase5_busca.py`).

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
