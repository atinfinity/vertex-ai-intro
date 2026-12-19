# Vertex AI 入門

用語集・図解・ハンズオンで学ぶ Google Cloud の AI 基盤（Vertex AI / Gemini Enterprise Agent Platform）の入門記事です。

- 公開サイト: https://atinfinity.github.io/vertex-ai-intro/
- サイトジェネレーター: [Zensical](https://zensical.org/)

## ローカルでプレビュー

```bash
pip install zensical
zensical serve
```

http://localhost:8000 で確認できます。

## 構成

```
docs/            記事の Markdown（図は Mermaid で記述）
zensical.toml    サイト設定とナビゲーション
.github/workflows/docs.yml  main への push で GitHub Pages に自動デプロイ
```

ページを追加したら `zensical.toml` の `nav` にも追記してください。
