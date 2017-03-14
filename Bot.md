## BOTとは

### Botの概要

- Bot（ボット）は、robot（ロボット）の短縮形・略称で、転じてコンピュータやインターネット関連の自動化プログラムの一種のこと
- 人の代わりに何かをしてくれるプログラム（自動応答、定時実行、人のお願いを実行）
- SiriもコンシェルジュタイプのBot

### Botが増えてきた理由

Botに必要な要素人からのお願いの意図（Intent）を把握することだが、自然言語を理解し、構造化して意図とパラメーターを抽出するという処理技術が進歩してきて、実用段階に入った

自然言語処理のサービス（api.ai、wit.ai、Goole Cloud Natural Language API）などが登場し、研究者じゃない一般技術者でも利用できるように。

### Botが従来のWebサービスと違うところ

- ユーザは使い方を知らなくていい
- マニュアルはいらない

----

## api.ai

----
## wit.ai

- Facebook が買収
- wit.ai は自作の人工知能、ボットを作成することができるサービス
- テキストの入力、音声認識の入力をサポート


----
## Goole Cloud Natural Language API（まだβ版？）

- Entities（固有表現抽出）
- Sentiment（感情解析）
- Syntax（形態素解析、係り受け解析）

----

## GitHub社製！ bot開発・実行フレームワーク「Hubot」


### Hubotの特徴

- Adapterを切り替えることで様々なチャットツールに対応している
- Node.jsが動く環境ならnpmを使って「簡単に導入」できる
- CoffeeScriptかJavaScriptで「簡単にスクリプトを書いて拡張できる」


### Hubotの構造

- Robot…Hubot自身のコア。デフォルトでRedisやMongoDBに保存する機能あり。
- Adapter…チャットツールと対話するためのもの。3rdParty製がそろってるし、自作も可能。
- scripts…botの動作を規定する。Node.js上で動かす。

----






