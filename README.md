# OEE na Vale Norte Alimentos
A Vale Norte Alimentos tem quatro linhas de embalagem, que rodam de segunda à sábado, das 6:00 às 22:00hs. Cada área tem sua planilha,e os números não batem. A diretoria quer uma fonte única que responda:
- Qual o OEE de linha?
- Quais os motivos de parada custam mais tempo?
- Qual produto mais reprova, e quando damos de sobrepeso?
- Quanto tempo de máquina parada ninguém apontou?

|Linha|O que embala|Produtos|
|---|---|---|
|L1|Biscoito recheado|3|
|L2|Biscoito salgado|3|
|L3|Massas|3|
|L4|Achocolatado em pó|2|

## Arquitetura do projeto

```mermaid
flowchart LR
    subgraph Fontes
        A[("ERP")]
        B["IoT"]
        C["MES"]
        D["Laboratório"]
    end

    subgraph s3 ["MinIO"]
        E["Landing"]
        F["Bronze"]
        G["Quarentena"]
        H["Silver"]
    end

    subgraph PostreSQL
        I[("Gold")]
    end

    subgraph Consumo
        J(["Power BI"])
        K(["Relatórios"])
    end

    A-.->E
    B-.->E
    C-.->E
    D-.->E
    E-->F
    F-.->G
    F-->H
    H-->I
    I-.->J
    I-.->K
```
