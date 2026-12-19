```mermaid
flowchart TD
    subgraph OrchestrationAgent
        OA[Orchestration Agent]
    end

    subgraph InventoryAgent
        IA[Inventory Agent]
        IA_tool1[get_all_inventory]
        IA_tool2[update_inventory]
        IA_tool3[assess_reorder]
    end

    subgraph QuotingAgent
        QA[Quoting Agent]
        QA_tool1[generate_quote]
        QA_tool2[lookup_price]
        QA_tool3[search_quote_history]
    end

    subgraph OrderingAgent
        OAgt[Ordering Agent]
        OAgt_tool1[create_transaction]
    end

    OA -->|Receives request| IA
    IA -->|Checks stock & reorder| IA_tool1
    IA_tool1 -->|Uses| get_all_inventory
    IA -->|Updates inventory| IA_tool2
    IA_tool2 -->|Uses| update_inventory
    IA -->|Assesses reorder| IA_tool3
    IA_tool3 -->|Uses| get_stock_level

    OA --> QA
    QA -->|Generates quote| QA_tool1
    QA_tool1 -->|Uses| generate_quote
    QA_tool1 -->|Uses| lookup_price
    QA_tool1 -->|Uses| search_quote_history

    OA --> OAgt
    OAgt -->|Places order| OAgt_tool1
    OAgt_tool1 -->|Uses| create_transaction

    IA_tool1 -->|Returns inventory snapshot| IA
    IA_tool3 -->|Returns reorder decision| IA
    QA_tool1 -->|Returns quote| QA
    OAgt_tool1 -->|Returns order ID| OAgt

    IA -->|Sends stock status| OA
    QA -->|Sends quote| OA
    OAgt -->|Sends order confirmation| OA
```
