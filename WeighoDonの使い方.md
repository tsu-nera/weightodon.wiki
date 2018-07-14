## はじめに
![top image](https://gyazo.com/504f4e2f4cdee1ae4771ce8b7703ba06/thumb/1000)

WeigtoDonは、体重を記録することができるWebサービスです。
- https://weigthodon.herokuapp.com

以下の特徴があります。
- Mastodon連携
- スマート体重計連携
- スマートスピーカー連携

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
- IFTTTにログインします
  - https://ifttt.com
- メニューから New Appletを選択します。
- thisを選択し、検索窓から `withing` を入力し、withingsを選択します。
- `Body Scale - New measurement` を選択します。
- thatを選択し、検索窓から `Webhooks`を入力し、Webhooksを選択します。
- `Make a web request` を選択します。
- 以下を入力し、Create actionを選択します。 
  - URL: 
  - Method:
  - Content Type:
  - Body:

## スマートスピーカーと連携しよう
スマートスピーカーからの音声入力をサポートします。
お風呂あがりやワークアウトのあとなど、スマホを直接操作できないときも大丈夫。
スマートスピーカーに話しかけるだけで体重記録ができます。

