# Vertex AI 入門：用語集・図解・ハンズオンで学ぶGoogle CloudのAI基盤

この記事を読み終えると、Vertex AI の全体像と主要な用語を理解し、Python から Gemini を呼び出して、AutoML で表形式データのモデルを作れるようになります。

**対象読者**：Python は書けるが、Google Cloud（GCP）はほとんど触ったことがないエンジニア。

**この記事で扱うこと**

- Vertex AI の全体像（図解）
- 最初につまずきやすい用語の用語集
- チュートリアル1：Gemini API で生成AI（テキスト生成・画像入力・構造化出力）
- チュートリアル2：AutoML で表形式データの分類モデルを学習→デプロイ→予測
- 料金の目安と、課金を止めるための後片付け

!!! info "2026年の名称変更に注意"

    Vertex AI は 2026年4月22日の Google Cloud Next '26 で **Gemini Enterprise Agent Platform**（コンソール上の表記は「Agent Platform」）に名称変更されました。Google は今後の Vertex AI のサービスと機能追加をすべて Agent Platform 経由で提供するとしています。中身の多くは同じで、API のエンドポイント（`aiplatform.googleapis.com`）や SDK もそのまま使えます。この記事では、検索で情報を見つけやすい「Vertex AI」という呼び名を使い、必要に応じて新しい名前を併記します。

**個人の無料アカウントでも試せます**。Gemini API のチュートリアルは、課金設定なしで使える express mode（90日間）で動きます。AutoML のチュートリアルには、無料トライアルの $300 クレジットが必要です。詳しくは「事前準備」で説明します。

## Vertex AI とは

Vertex AI は、Google Cloud で AI を「作る・動かす・管理する」ための統合プラットフォームです。大きく分けると、Gemini などの学習済みモデルを呼び出す「生成AI」と、自分のデータでモデルを学習する「従来型ML」の2つの柱があります。

```mermaid
flowchart TB
    app["あなたのアプリ・ノートブック"] --> sdk["SDK / API<br/>google-genai（生成AI）<br/>google-cloud-aiplatform（ML）"]
    sdk --> genai
    sdk --> ml
    subgraph platform["Vertex AI（Gemini Enterprise Agent Platform）"]
        direction LR
        subgraph genai["生成AI ― チュートリアル1"]
            direction TB
            mg["Model Garden<br/>Gemini・他社・オープンモデルのカタログ"]
            studio["Vertex AI Studio（Agent Studio）<br/>ブラウザでプロンプトを試す"]
            agent["エージェント（ADK・Agent Runtime）<br/>ツールを使って自律的に動く AI"]
            mg ~~~ studio ~~~ agent
        end
        subgraph ml["従来型ML ― チュートリアル2"]
            direction TB
            ds["データセット<br/>CSV・BigQuery・画像など"] --> train["AutoML / カスタム学習"]
            train --> reg["Model Registry<br/>学習済みモデルの管理"]
            reg --> serve["エンドポイント / バッチ予測<br/>エンドポイントは常時課金"]
        end
    end
    platform --- base["Google Cloud の土台：プロジェクト・IAM・課金・Cloud Storage・BigQuery"]
    classDef gen fill:#e8f0fe,stroke:#1a73e8,color:#202124
    classDef trad fill:#fdeee6,stroke:#e8710a,color:#202124
    class mg,studio,agent gen
    class ds,train,reg,serve trad
```

左の生成AIは、作り終えたモデルを API で「使う」側です。右の従来型MLは、データから自分専用のモデルを「作る」側で、上から下へ順に進む流れになっています。どちらも同じプロジェクト、同じ権限管理（IAM）、同じ請求の上で動きます。

**よく比較される Google AI Studio との違い**：Google AI Studio（Gemini Developer API）は、個人や試作向けに Gemini を手軽に使うためのサービスです。Vertex AI は、権限管理やデータの保存場所の指定など、企業で使うための機能を備えています。どちらも同じ `google-genai` SDK から使えるので、あとから切り替えるのも簡単です。

## 記事の構成

- [用語集](glossary.md)
- [事前準備](setup.md)
- [チュートリアル1：Gemini API](tutorial-gemini.md)
- [チュートリアル2：AutoML とカスタム学習](tutorial-automl.md)
- [料金・後片付け・つまずきポイント](pricing.md)
- [次のステップと参考リンク](next-steps.md)
