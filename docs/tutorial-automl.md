# チュートリアル2：AutoML とカスタム学習

ここでは、銀行のマーケティングデータから「顧客が定期預金を申し込むか」を予測する分類モデルを AutoML で作ります。ルートB（無料トライアル）が必要で、所要時間は学習待ちを含めて2～3時間です。

!!! warning "費用に注意"

    表形式データの AutoML 学習は 1ノード時間あたり約 $21 です。予算を最小の 1ノード時間にすれば、学習費はおよそ $21 までに収まります。エンドポイントはデプロイしている間ずっと課金されるので、終わったら必ず Step 5 で削除してください。

```mermaid
flowchart LR
    init["Step 1<br/>aiplatform.init()<br/>最初に1回だけ"] --> ds
    ds["Step 2 データセット登録<br/>TabularDataset.create()<br/>課金はほぼなし"] --> train["Step 3 AutoML で学習<br/>AutoMLTabularTrainingJob.run()<br/>学習中だけ課金"]
    train --> reg["Model Registry<br/>学習後に自動で登録<br/>課金はほぼなし"]
    reg --> ep["Step 4 エンドポイント<br/>model.deploy() / endpoint.predict()<br/>デプロイ中ずっと課金"]
    reg --> batch["バッチ予測<br/>model.batch_predict()<br/>エンドポイント不要"]
    ep --> clean["Step 5 後片付け<br/>undeploy_all() → delete()"]
    classDef hot fill:#fce8e6,stroke:#d93025,stroke-width:2px,color:#202124
    class ep hot
```

学習が終わるとモデルは Model Registry に入り、そこから「エンドポイントで即時予測」か「バッチ予測」のどちらかで使います。赤い枠のエンドポイントだけは、使っていない間も課金され続けます。

## Step 1：初期化

以降のコードは Jupyter や Colab でセルごとに実行すると楽です。公開データが米国にあるため、リージョンは `us-central1` にします。

```python
from google.cloud import aiplatform

PROJECT = "my-vertex-intro-123"
REGION = "us-central1"

aiplatform.init(project=PROJECT, location=REGION)
```

## Step 2：データセットを作る

Google が公開しているサンプル CSV を、そのまま表形式データセットとして登録します。`Deposit` 列が予測したい答え（ターゲット列）です。

```python
dataset = aiplatform.TabularDataset.create(
    display_name="bank-marketing",
    gcs_source=["gs://cloud-ml-tables-data/bank-marketing.csv"],
)
print(dataset.column_names)
```

## Step 3：AutoML で学習する

```python
job = aiplatform.AutoMLTabularTrainingJob(
    display_name="bank-automl",
    optimization_prediction_type="classification",
)

model = job.run(
    dataset=dataset,
    target_column="Deposit",
    budget_milli_node_hours=1000,  # 1000 = 1ノード時間（最小値）
    model_display_name="bank-model",
)
```

`job.run()` は学習が終わるまで待ちます。待っている間に、コンソールの「トレーニング」画面で進捗を見られます。学習が終わると、モデルは自動で Model Registry に登録されます。コンソールでモデルを開くと、混同行列や「どの列が予測に効いたか」（特徴量の重要度）を確認できます。

## Step 4：デプロイして予測する

```python
endpoint = model.deploy(machine_type="n1-standard-4")  # ここから課金が始まる

customer = {
    "Age": "39", "Job": "management", "MaritalStatus": "married",
    "Education": "tertiary", "Default": "no", "Balance": "1500",
    "Housing": "yes", "Loan": "no", "Contact": "cellular",
    "Day": "15", "Month": "may", "Duration": "300",
    "Campaign": "1", "PDays": "-1", "Previous": "0", "POutcome": "unknown",
}
prediction = endpoint.predict(instances=[customer])
print(prediction.predictions)  # クラスごとの確率が返る
```

大量のデータをまとめて予測したいだけなら、エンドポイントを作らずに `model.batch_predict()` を使うほうが安く済みます。

## Step 5：後片付け（必須）

```python
endpoint.undeploy_all()
endpoint.delete()
model.delete()
dataset.delete()
```

コンソールの「オンライン予測」画面で、エンドポイントが残っていないことを確認しましょう。

## 発展：カスタム学習で自分のコードを動かす

AutoML では細かい制御ができないときは、自分で書いた学習スクリプトを Google Cloud のマシンで実行します。流れは AutoML と同じで、「学習→ Model Registry→エンドポイント」と進みます。違うのは、学習の中身を自分で書くことだけです。

学習スクリプト `train.py` では、学習したモデルを環境変数 `AIP_MODEL_DIR` が指す場所に保存します。Vertex AI はそこからモデルを拾って登録します。

```python
# train.py（scikit-learn の例）
import os, joblib
from sklearn.datasets import load_iris
from sklearn.ensemble import RandomForestClassifier
from google.cloud import storage

X, y = load_iris(return_X_y=True)
clf = RandomForestClassifier().fit(X, y)

joblib.dump(clf, "model.joblib")
bucket_name, prefix = os.environ["AIP_MODEL_DIR"][5:].split("/", 1)
storage.Client().bucket(bucket_name).blob(f"{prefix.rstrip('/')}/model.joblib").upload_from_filename("model.joblib")
```

```python
# 手元から学習ジョブを投げる
aiplatform.init(project=PROJECT, location=REGION, staging_bucket="gs://自分のバケット")

job = aiplatform.CustomTrainingJob(
    display_name="iris-sklearn",
    script_path="train.py",
    container_uri="<学習用の事前構築済みコンテナ>",
    model_serving_container_image_uri="<予測用の事前構築済みコンテナ>",
)
model = job.run(machine_type="n1-standard-4", replica_count=1)
```

コンテナの URI は、公式ドキュメントの「事前構築済みコンテナ」一覧から、フレームワークとバージョンに合うものを選びます。カスタム学習の課金は、使ったマシンの種類と時間で決まります。小さな CPU マシンなら AutoML よりずっと安くなります。
