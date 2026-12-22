flowchart TB
    MANAGE["開発エージェントの操作・並行管理
    例：T3 Code・Superset・Conductor・Vibe Kanban"]

    BUILD["エージェント構築・実行制御基盤
    例：LangGraph・Deep Agents／製品独自の実装"]

    subgraph APPS["利用者が使うアプリ・エージェント"]
        subgraph COMMON["エージェント機能を支える共通の実行構造：目標 → 行動選択 → 実行 → 結果確認 → 反復・停止"]
            subgraph FUNCTIONS["用途別の機能・製品例"]
                direction TB

                CHAT["対話・分析・成果物作成
                例：ChatGPTのチャット機能・Claude"]

                PERSONAL["提供会社が運用する継続的な個人支援
                例：Dots・Muse"]

                SELF["利用者が構成・運用できる汎用エージェント
                例：Hermes Agent"]

                CODE["ソフトウェア開発の実行
                例：Claude Code・Codex・OpenCode"]
            end
        end
    end

    BUILD -->|共通構造の実装・実行を支える| COMMON
    MANAGE -->|操作・管理| CODE

    MODEL["基盤モデル：理解・推論・生成・行動の選択
    例：GPT系・Claude系・Muse Spark系"]

    TOOLS["外部ツール・データ・実行環境
    例：検索・ブラウザ・ファイル・DB・業務API
    接続規格の例：MCP／サンドボックスの例：Daytona"]

    CHAT -->|利用| MODEL
    CHAT -->|利用| TOOLS
    PERSONAL -->|利用| MODEL
    PERSONAL -->|利用| TOOLS
    SELF -->|利用| MODEL
    SELF -->|利用| TOOLS
    CODE -->|利用| MODEL
    CODE -->|利用| TOOLS

    ROUTE["モデルへの接続・振り分け
    例：OpenRouter"]
    SELF -.->|任意の接続経路| ROUTE
    ROUTE --> MODEL

    MONITOR["実行追跡・評価・監視
    例：LangSmith"]
    MONITOR -.->|連携して観測| BUILD
