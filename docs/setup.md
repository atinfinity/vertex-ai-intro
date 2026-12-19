# 事前準備

やりたいことによって、準備のルートが2つあります。Gemini だけ試すならルートA、AutoML も試すならルートBを選んでください。

|  | ルートA：express mode | ルートB：無料トライアル（フル機能） |
| --- | --- | --- |
| 使えるチュートリアル | 1（Gemini）のみ | 1 と 2（AutoML） |
| クレジットカード | 不要 | 本人確認のため必要（自分でアップグレードしない限り請求なし） |
| 無料の範囲 | 90日間、クォータ（利用上限）内 | 90日間、$300 分のクレジット |
| 認証方法 | API キー | gcloud の ADC |
| 利用条件 | Google Cloud を使ったことがない @gmail.com アカウント | Google Cloud の新規ユーザー |

過去に無料トライアルを使ったアカウントでは express mode の無料枠に登録できません。無料枠や条件は変わることがあるので、登録前に公式ページも確認してください。

## ルートA：express mode で始める

1. Google Cloud コンソールの express mode ページを開き、Gmail アカウントで登録する。API の有効化は自動で行われる。
2. コンソールで API キーを発行し、コピーする。
3. 手元の PC で SDK を入れ、環境変数を設定する。

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install --upgrade google-genai

export GOOGLE_GENAI_USE_VERTEXAI=True
export GOOGLE_API_KEY="ここにAPIキー"
```

API キーはパスワードと同じように扱い、GitHub などに公開しないでください。

## ルートB：無料トライアルで始める

1. Google Cloud の無料トライアルに登録する。$300 のクレジットが入った請求先アカウントが作られる。
2. コンソールで新しいプロジェクトを作り、プロジェクト ID を控える（例：`my-vertex-intro-123`）。
3. **予算アラートを設定する**。「お支払い → 予算とアラート」で、たとえば $50 を超えたらメールが届くようにしておく。
4. [gcloud CLI](https://cloud.google.com/sdk/docs/install) をインストールし、ログインと API の有効化を行う。

```bash
gcloud auth login
gcloud config set project my-vertex-intro-123
gcloud services enable aiplatform.googleapis.com storage.googleapis.com

# Python SDK が使う認証情報（ADC）を作る
gcloud auth application-default login
```

5. SDK を入れて、環境変数を設定する。

```bash
pip install --upgrade google-genai google-cloud-aiplatform

export GOOGLE_GENAI_USE_VERTEXAI=True
export GOOGLE_CLOUD_PROJECT=my-vertex-intro-123
export GOOGLE_CLOUD_LOCATION=global
```

`google-genai` は Gemini 用、`google-cloud-aiplatform` は AutoML など従来型ML用の SDK です。古い記事によく出てくる `vertexai.generative_models` は 2026年6月24日に削除されたので、Gemini には使わないでください。
