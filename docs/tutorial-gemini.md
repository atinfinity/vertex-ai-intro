# チュートリアル1：Gemini API で生成AIを動かす

所要時間はおよそ20分です。ルートA、Bどちらでも同じコードで動きます。`genai.Client()` が環境変数を読んで、API キーか ADC かを自動で判断するからです。

コードを書く前に、コンソールの Vertex AI Studio（Agent Studio）でプロンプトを試してみるのもおすすめです。画面上の「コードを取得」から、同じ設定の Python コードをコピーできます。

## Step 1：はじめてのリクエスト

`hello_gemini.py` を作って実行します。

```python
from google import genai

client = genai.Client()  # 環境変数から設定を読み込む
MODEL = "gemini-3.5-flash"  # 公式のモデル一覧で最新の ID を確認

response = client.models.generate_content(
    model=MODEL,
    contents="Vertex AI を初心者向けに3行で説明して",
)
print(response.text)
print(response.usage_metadata)  # 入力・出力のトークン数（料金の目安）
```

```bash
python hello_gemini.py
```

説明文が表示されれば成功です。エラーが出たら、後半の「つまずきポイント」を見てください。

## Step 2：システム指示とパラメータ

`GenerateContentConfig` で、モデルの役割や出力のばらつきを指定します。

```python
from google.genai import types

response = client.models.generate_content(
    model=MODEL,
    contents="新入社員向けに、クラウドのメリットを教えて",
    config=types.GenerateContentConfig(
        system_instruction="あなたは親切な社内研修の講師です。箇条書き3つで答えます。",
        temperature=0.3,         # 低いほど回答が安定する
        max_output_tokens=512,   # 出力の上限（料金の上限にもなる）
    ),
)
print(response.text)
```

## Step 3：チャットとストリーミング

会話の履歴を保ったままやり取りし、回答を少しずつ表示します。

```python
chat = client.chats.create(model=MODEL)

chat.send_message("私の名前は田中です。Python を勉強中です。")
for chunk in chat.send_message_stream("私の名前と、次に学ぶと良いことを教えて"):
    print(chunk.text, end="", flush=True)
```

## Step 4：画像を入力する（マルチモーダル）

手元の画像ファイルを渡して説明させます。

```python
with open("receipt.jpg", "rb") as f:
    image = types.Part.from_bytes(data=f.read(), mime_type="image/jpeg")

response = client.models.generate_content(
    model=MODEL,
    contents=[image, "この画像に写っているものを日本語で説明して"],
)
print(response.text)
```

ルートBでは、`types.Part.from_uri(file_uri="gs://...", mime_type=...)` で Cloud Storage 上のファイルを直接渡すこともできます。PDF や動画も同じ書き方です。

## Step 5：構造化出力（JSON で受け取る）

アプリに組み込むときは、自由文より決まった形のデータのほうが扱いやすくなります。Pydantic で型を定義して渡すと、その形で返ってきます。

```python
from pydantic import BaseModel

class Term(BaseModel):
    name: str
    description: str
    level: int  # 1=初級, 2=中級, 3=上級

response = client.models.generate_content(
    model=MODEL,
    contents="機械学習の基本用語を5つ挙げて",
    config=types.GenerateContentConfig(
        response_mime_type="application/json",
        response_schema=list[Term],
    ),
)
for term in response.parsed:  # Term のリストとして取り出せる
    print(term.level, term.name, "-", term.description)
```

ここまでできれば、生成AIアプリの基本部品はそろいました。Gemini のチュートリアルではエンドポイントなどの常駐リソースを作らないので、後片付けは不要です。課金されるのはリクエストした分のトークンだけです。
