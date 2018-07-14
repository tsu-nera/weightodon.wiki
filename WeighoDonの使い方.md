## はじめに
![top image](https://gyazo.com/504f4e2f4cdee1ae4771ce8b7703ba06/thumb/1000)

WeigtoDonは、体重を記録することができるWebサービスです。
- https://weigthodon.herokuapp.com

以下の特徴があります。
- Mastodon連携
- スマート体重計連携
- スマートスピーカー連携

## アクセストークンの取得方法
Webサービスと、スマート体重計やスマートスピーカーを連携させるには、Webサービスが発行するアクセストークンが必要です。
アクセストークンは、ダッシュポードのメニューから、`トークン発行` を選択することで取得できます。

## Mastodonと連携しよう
Twitterのクローンであるマストドンと連携できます。
ソーシャルメディアに自分の体重を晒すのに抵抗がある人は安心してください。
完全匿名性のコミュニティをあなたのために用意しています。

- https://weightodon.site

MastodonとWebサービスを連携させることで、以下の機能が有効になります。

- Webサービスから体重を投稿すると、Mastodonにも自動投稿される
- WebサービスのダッシュポードからMastodonのタイムラインが表示される。

### 連携方法
1. Mastodonに登録する
2. Mastodonと連携する

## スマート体重計と連携しよう
スマート体重計からの体重自動入力をサポートします。
体重記録でもっとも煩わしい作業は、体重をスマホから入力することでした。
WeightoDonとスマート体重計を連携させることで、その入力作業は自動化できます。

以下のサービスと連携できます。
- Nokia(Withings)
- Fitbit
- iOS Health(iPhone ヘルスケア)

### 連携方法
ここでは，Nokia(withings)との連携方法を説明します。他のサービスは適宜読み替えてください。

- IFTTTにログインします
  - https://ifttt.com
- メニューから New Appletを選択します。
- thisを選択し、検索窓から `withing` を入力し、withingsを選択します。
- `Body Scale - New measurement` を選択します。
- thatを選択し、検索窓から `Webhooks`を入力し、Webhooksを選択します。
- `Make a web request` を選択します。
- 以下を入力し、Create actionを選択します。 
  - URL: https://weightodon.herokuapp.com/remotes?token=[Webサービスで発行したトークン]
  - Method: POST
  - Content Type: application/json
  - Body: {"weight":{{WeightKg}}}

以上で、設定は完了です。さあ、体重計に乗って、体重が投稿されるか確かめてみましょう。

（体重がWebサービスに投稿されるのには、時間がかかるようです。1時間ほど待ちましょう）

## スマートスピーカーと連携しよう
スマートスピーカーからの音声入力をサポートします。
お風呂あがりやワークアウトのあとなど、スマホを直接操作できないときも大丈夫。
スマートスピーカーに話しかけるだけで体重記録ができます。

以下のサービスと連携できます。
- Google Home
- Amazon Alexa

### 連携方法
ここでは，Google Homeとの連携方法を説明します。他のサービスは適宜読み替えてください。

- IFTTTにログインします
  - https://ifttt.com
- メニューから New Appletを選択します。
- thisを選択し、検索窓から `Google Assistant` を入力し、Google Assistantを選択します。
- `Say a phrase with a number` を選択します。
- 以下を入力し、`Create trigger` を選択します。
  - What do you want to say?: 今日の体重は # kg
  - Wtat do you want the Assistant to say in respose?: 体重を記録しました
  - Language: Japanese
- thatを選択し、検索窓から `Webhooks`を入力し、Webhooksを選択します。
- `Make a web request` を選択します。
- 以下を入力し、Create actionを選択します。 
  - URL: https://weightodon.herokuapp.com/remotes?token=[Webサービスで発行したトークン]
  - Method: POST
  - Content Type: application/json
  - Body: {"weight":{{NumberField}}}

以上で、設定は完了です。さあ、Google Homeに `Ok Google, 今日の体重はxxkg`と話しかけてみましょう。
