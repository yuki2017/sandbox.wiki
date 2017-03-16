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


## api.ai

- googleが買収（2016.09）
- 意図を表すいくつかの例文を与えることで学習し、例文と完全一致する文章でなくても意図をくみ取ってくれる、というのが最も重要な機能
- Twitter LINE などのアダプターも充実
- 日本語にも対応してるが、英語ほどではない
- Api.aiがwit.ai と異なるのは「ドメイン」という概念。ドメインとは、すべてのApi.aiのアプリやデバイスで使用するために事前に定義された機能のパッケージ。
- 音声アシスタントであるAmazonのEchoとMicrosoftのCortanaと統合することができる


## wit.ai

- Facebook が買収（2015.01）
- wit.ai は自作の人工知能、ボットを作成することができるサービス
- テキストの入力、音声認識の入力をサポート
- 機能的にはapi.aiと近しい
- Storyという機能でユーザーとの会話のキャッチボールをシミュレーションするようなインターフェースが特徴的


## Amazon Lex
音声とテキストを使用するあらゆるアプリケーションの会話型インタフェースを構築するためのAWSサービス

- Amazon echo の中身？
- 2017.01段階でプレビュー版
- Webアプリやモバイルの他にもFacebook Messenger等のサードパーティのチャットプラットフォームにも組み込み可能
- バックエンドはLambdaやDynamoDBなどAWSの様々なリソースに渡す事ができる
- Lambdaと統合してて、Lambdaを通じてSaaSアプリにもつなげることが出来る

## Goole Cloud Natural Language API（まだβ版？）

- Entities（固有表現抽出）
- Sentiment（感情解析）
- Syntax（形態素解析、係り受け解析）


## Hubot
GitHub社製の bot開発・実行フレームワーク

### Hubotの特徴

- Adapterを切り替えることで様々なチャットツールに対応している
- Node.jsが動く環境ならnpmを使って「簡単に導入」できる
- CoffeeScriptかJavaScriptで「簡単にスクリプトを書いて拡張できる」


### Hubotの構造

- Robot…Hubot自身のコア。デフォルトでRedisやMongoDBに保存する機能あり。
- Adapter…チャットツールと対話するためのもの。サードパーティ製がそろってて自作も可能。
- scripts…botの動作を規定する。Node.js上で動かす。


## とりあえずapi.ai を使ってTwitterBotをつくってみる
twitter、api ai 、heroku だけでプログラムレスなTwitterBotが簡単に作れる。
下記のようなことをすると、そのtwitterアカウントに「日ハムがすき」ってメンション送ればレスがくる。

### twitter

- bot用のアカウントをつくる
- twitter developer にてアプリ登録する
- heroku の callbackURL を登録する（あとで）

### api.ai

- http://api.ai へGO
- GoogleのOAuth認証ですぐ登録
- Agent名、Agentタイプ（public、private）、言語を選択
- Entities を登録（日ハム、巨人）
- Intent を登録（私は日ハムがすきです）
- Integrate で twitterを選択
- twitter developer にて登録したアプリのTokenやSecretKeyなどをコピペ
- deploy to Heroku ボタンを押す

### heroku

- api.ai の Herokuボタンで自動的に遷移
- アカウントを作成する
- twitter developer にて登録したアプリのTokenやSecretKeyなどをコピペ
- deploy を押す

### 作ってみて思ったこと

- ノイズ入れたり、語尾変えたりするとだめ。完全一致してないと全然正しく反応しないじゃん（汗）←日本語対応まだなのかな？

## BOTの準備でがんばんなきゃいけないこと
結局プログラムレスで作れる環境ができてもちゃんとしたBOTにするにはデータが必要。

- Entities、Intent の登録（ベースとなる辞書を0からつくる？or どっかしらの情報を分解整理して突っ込む？）
- training による Intent、Entities の拡張（ためしに叩きまくって制度をあげる）



## リンク集

- GitHub社謹製！ bot開発・実行フレームワーク「Hubot」（2014.05）
	- http://gihyo.jp/dev/serial/01/hubot/0001
- Facebook: 自然言語解析ソフトの「Wit.ai」を買収（2015.01）
	- http://businessnewsline.com/news/201501070159130000.html
- ブラウザだけで完結する「bot開発環境」を無償提供した「Meya.ai」は、ボットのホスティングまで可能！（2016.04）
	- http://plus.appgiga.jp/masatolan/2016/04/13/56914/
- 現在のAI技術を前提にあらためてBotによるIoTアプリの可能性を考えてみた（2016.07）
	- http://qiita.com/nkjm/items/540ce04a2c7550d882e4
- Googleクラウド自然言語APIを使ってみた（2016.07）
	- http://qiita.com/howdy39/items/a1aef86fef1ce1b6d778
- 人工知能を無料でコードを書かずに作成できるapi.ai使ってみました【第１回】（2016.07）
	- https://www.ptengine.jp/blog/index.php/make-ai-vol1/
- 「会話型」はUIの最終形なのか？「api.ai」のCEOに聞く、IoTの未来
	- https://www.webprofessional.jp/ilya-gelfenbeyn-ceo-of-api-ai-on-ai-and-the-iot/
- 自然言語によるコンピューターとの会話を実現するAPI集のAPI.AIをGoogleが買収（2016.09）
	- http://jp.techcrunch.com/2016/09/20/20160919google-acquires-api-ai-a-company-helping-developers-build-bots-that-arent-awful-to-talk-to/
- 初年度のAlexa賞 – 250万米ドルを会話AI分野に投資（2016.09）
	- https://aws.amazon.com/jp/blogs/news/first-annual-alexa-prize-2-5-million-to-advance-conversational-ai/
- api ai を使ってコードを書かずにbotを作る
	- http://altarf.net/computer/%E6%8A%80%E8%A1%93%E7%9A%84%E3%81%AA%E3%83%9D%E3%82%A8%E3%83%A0/3485
- MicrosoftがBot Frameworkを推進、GoogleがAPI.aiを買収（2016.10）
	- https://www.infoq.com/jp/news/2016/10/bot-framework-api-ai
- 誰でも簡単に人工知能を使えるサービスがヤバすぎる！（2016.10）
	- http://programming-study.com/trouble/ai5/
- [Developers.IO]Amazon Lexのプレビューが通ったので使ってみた（2017.01）
	- http://dev.classmethod.jp/cloud/aws/first-impression-of-amazon-lex/











