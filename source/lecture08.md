---
var:
  header-title: "2026-3I プログラミング3 第08回 講義資料"
  header-date: "2026年12月04日（金）1時限"
---

# 第08回 3I-プログラミング3

## 連絡・概要

### 連絡

後期中間試験、お疲れ様でした。

本科目の「後期中間成績」は、シラバス掲載のように **小テスト1～5** (計50点満点) を**30%**、[課題1](lecture05.html#課題1) (20点満点) を **70%** の割合で総合して評価します。

- 参考
  - 2年 [プログラミング1](https://takeshiwada1980.github.io/Programming1-2026/) で作成されたポートフォリオの [作品共有](https://omunet-my.sharepoint.com/:t:/g/personal/z21707r_omu_ac_jp/IQDC6QyXroEtTqpZ6Iz8GdDQAXyHAs3t6JGkZQvUPfEy4VA?e=CxhF07) <font size="-1">(学内のみ)</font>
  - 3年 [プログラミング3](https://takeshiwada1980.github.io/Programming3-2026/) で作成されたTodoアプリ (課題1) の [作品共有](https://omunet-my.sharepoint.com/:t:/g/personal/z21707r_omu_ac_jp/IQCpSh7zTNpZS7kiYVonZhn5AR_f9MU1rABTV83lC9srbqI?e=bCn4QQ) <font size="-1">(学内のみ)</font>

- 参考
  - [「耐量子暗号への移行早急に」、米ＩＴ大手が異例の共同声明 米当局が脅威警告](https://media.dglab.com/2026/12/03-reuters-01-7/) 12/03
  - [AIによる暗号の危機は真実だった！／米国家安全保障局が耐量子暗号への即時移行を勧告／RSA・楕円曲線も対象か/格子暗号の発見とは別の話](https://www.youtube.com/watch?v=r_cRSEhkntc) 12/03 YouTube

> 2026年12月2日（米国時間）、米国家安全保障局（NSA）は、耐量子計算機暗号への移行を「直ちに加速せよ」と[勧告](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)しました。きっかけは、OpenAI と Anthropic が「<font color="deeppink"><b>現在使われている一部の暗号技術の安全性に影響する新たな発見</b></font>」を米国政府に報告したことです。ホワイトハウス、NSA、CISAによる共同声明では、**超知能** (**Superintelligence：SI**) という言葉まで使われています。  
> 
> 同日、Amazon、Anthropic、Apple、Cloudflare、Google、Microsoft、OpenAI、Oracle の大手IT企業8社が、**この勧告を強く支持する共同声明を発表** しました。また、非公開のブリーフィングを受けたCloudflareのマシュー・プリンスCEOは「**RSA暗号や楕円曲線暗号を使っているものは、すべて影響を受けると考えておくべきだ**」と警告し、11月30日に Anthropic が公表した格子暗号に関する研究とはまったく異なる話であることも明かしました。  
> 
> なお、今回の発見の具体的な内容は、2026年12月4日現在、明らかにされていません。


### 就活・コンテスト応募時に提出するリポジトリの「README」について

次のチェックリストに該当する項目が多いと、就活 (インターンシップを含む) やコンテストへの応募において、アプリの魅力や自身の技術力が十分に伝わらず、アプリの利用やコードの確認にまで至らない可能性が高くなります。3項目以上該当する場合は、README の見直しをお勧めします。

::: {.balloon .char-01 .face-05 .tone-blue}

**アピール力に欠ける README**、**やっつけ仕事で作成した README**、**生成AIの出力をそのまま貼り付けたような README** は、就活やコンテストへの応募までにアップデートしておくことをお勧めします。

:::

- このアプリやサービスを使うことで「**ユーザはどのような体験や価値を得られるのか**」「**ユーザのどのような困りごとを (どのように) 解決するのか**」が書かれていない (伝わってこない)。
- **アプリを開発しようと思ったきっかけや、着想を得た体験・背景、特定の機能を実装しようと考えた理由** が書かれていない (伝わってこない)。
- アプリの「起動方法」や「動作確認に必要な手順」が記載されていない。
- アプリの使い方や操作方法の説明が不足している。
- 使用したプログラミング言語、フレームワーク、主要なライブラリが記載されていない。
- 技術面で注力したことや、チャレンジしたこと、工夫したことが具体的に記載されていない。
- Markdown の機能 (見出し、強調、箇条書き、リンク、コードブロックなど) が十分に活用されていない。
- **スクリーンショットや GIF・APNG などの画像 (アニメーション) が少なく、アプリの画面や動作の様子が伝わってこない**。

「**README**」は、単なるアプリの説明書ではなく、選考における「**プレゼン資料**」であると位置づけて、アプリの魅力や自身の技術力、開発にかけた思いが伝わるように仕上げてください。

また、「**README**」の改善には、生成AIを活用して添削や校正を受けることをお勧めします。そのうえで、教員やアドバイザからも助言をもらうとよいでしょう。

:::prompts

- 以下は、私が開発したウェブアプリの GitHub リポジトリです。  
https://github.com/XXXX/YYYY  
あなたは、IT企業でエンジニアの採用を担当する立場にあります。多数の応募者のリポジトリを限られた時間で確認することを想定して、このリポジトリの README を評価してください。アプリの魅力や開発者の技術力、発想力、課題解決力が十分に伝わる内容になっているか、実際にアプリを使ってみたい、ソースコードを詳しく見てみたいと思えるか、という観点から評価してください。  
また、ソースコードも確認したうえで、README で十分にアピールできていない点や、追加・改善すべき内容について具体的な助言をしてください。過度な称賛や遠慮は不要です。
- あなたは、IT企業でエンジニアのポートフォリオ面接の担当者です。  
https://github.com/XXXX/YYYY  
上記の GitHub リポジトリが応募者のポートフォリオとして提出されたことを想定し、実際の面接でどのような質問をするかを考えてください。README やソースコードの具体的な内容に基づいて、応募者が実装内容をどの程度理解しているか、技術選定や設計上の判断とその理由を自分の言葉で説明できるか、生成AIをどのように活用して開発を進めたかなどを確認するための質問を提示してください。また、それぞれの質問の意図も説明してください。

:::


### 今後の授業の流れ

前回講義では [microCMS](https://microcms.io/) を使ってブログアプリの「**バックエンド**」を構築・構成しました。ここからの授業では、**_Next.js_** を使って**自前でバックエンドを実装**していきます。

具体的には、**データ永続化**、ウェブAPI、ユーザ認証 (外部サービス利用)、投稿記事やカテゴリの **CRUD操作機能 (フロントエンドによるフォームの実装も含む)** などの実装を進めていきます。まずは、<span class="masked">リレーショナルデータベース (RDB)</span> を使ったバックエンドサイドの「**データの永続化**」からはじめていきます。

::: {.balloon .char-01 .face-02 .tone-yellow}
ここから、また一段と難易度が高くなりますが、頑張っていきましょう🔥

なお、繰り返しになりますが、本科目は学修単位科目であり、1 回の授業あたり「4 時間相当の授業時間外学習」をすることを前提としたボリュームと進行速度となっています。**1 週間の間隔をあけての 90 分の取り組みでは理解・習得できるものではないので、適宜、復習に努めてください**。
:::

「**バックエンド**」や「**データの永続化**」という概念は既に解説済みですが、もし、理解に自信がない場合は生成 AI を使って再確認しておいてください。


:::prompts
- ウェブアプリ開発の文脈における「バックエンド」とは何ですか。
- ウェブアプリ開発の文脈における「データの永続化」とは何ですか。
:::

:::{.note .type-tips}
**リレーショナルデータベース (RDB)** については、2年次の「情報2」の第13回と第14回でも取り上げています。講義資料と教科書 (キタミ式ITパスポート) の当該の章もあわせて復習しておくことをお勧めします。データベースに関して理論を含めた専門的な内容については、4年生の後期開講の「**データベース工学** (学修単位・2単位)」で学びます。

- [2026年度 4I データベース工学 講義資料](https://takeshiwada1980.github.io/DB-2026/)
:::

## データの永続化

[第04回講義](lecture04.html) と [第05回講義](lecture05.html) で取り組んだ「Todoアプリの開発」では、ウェブブラウザの機能である [ローカルストレージ](lecture05.html#localstorageを利用したデータの永続化) (Window.localStorage API) を使用して「データの永続化」を実装しました。つまり、フロントエンド側でデータの永続化を行なっていました。

しかし、ローカルストレージは **ウェブブラウザが管理する領域にデータを保存する仕組み** であるため、それを利用した Todo アプリでは、<span class="masked">PCから登録したタスクを、スマートフォンから確認する</span> といった使い方は、残念ながら <u>で・き・ま・せ・ん でした</u> 😭

::: {.balloon .char-01 .face-04 .tone-blue}
また、同じ PC であっても、Chrome と Edge の間でデータを共有することは <u>できませんでした</u>。「**インターネットに接続できる環境であれば、デバイスや場所を問わずに利用できる**」というのはウェブアプリの大きな利点ですが、ローカルストレージを使ったデータの永続化では、残念ながら、この利点を十分に活かすことができませんでした。
:::

そこで、一般的なウェブアプリでは、<span class="masked">バックエンド側の「データベース」などを利用してデータの永続化</span> を行ないます。この方式であれば、先に述べた問題を解消できるだけでなく、次のようなメリットも得られます。

第一に、**複数のユーザ間でデータを共有することが可能になります**。例えば、チームでタスク (Todo) を管理する場合、メンバー全員が同じタスクリストを参照し、互いの更新内容を共有することができるようになります。

第二に、**大量のデータを安全に管理することが可能になります**。ローカルストレージには **保存容量の制限** (= <span class="masked">文字列形式で約5MB</span> が一般的) がありましたが、データベースを利用すれば、ギガバイト単位、さらには、それを超える規模のデータも扱うことができます。また、**バックアップや復元の仕組み** を整えることで、障害や操作ミスによるデータ消失のリスクを低減することができます。

::: {.balloon .char-01 .face-05 .tone-blue}
もちろん、クラウド上にデータを保存する場合は、適切なセキュリティ対策は不可欠です。アクセス権限の設定や認証の仕組みに不備があると、第三者によるデータの閲覧、改ざん、削除など、深刻な被害につながる可能性があります。
:::

また、リレーショナルデータベースとは異なる仕組みですが、**オブジェクトストレージサービス** ( [Amazon S3](https://www.google.com/search?q=Amazon+S3とは)、Azure Blob Storage、Google Cloud Storage など) を利用することで、画像、音声、動画といったバイナリデータを効率的に保存・管理することもできます。

ここから取り組む「ブログアプリの開発」では、こうしたメリットを活かすために、バックエンド側で **リレーショナルデータベース (RDB) を利用したデータの永続化** を実装していきます。


#### 定着確認

- Window.localStorage API は「ウェブサーバ」と「ウェブブラウザ」のどちらで提供される機能か答えよ。
    - **答え**: <span class="masked">ウェブブラウザ</span> 
- Window.localStorage API は HTTP/HTTPS 経由で利用する API である。この説明は「適切」か「不適切」か答えよ。
    - **答え**: <span class="masked">不適切</span> 
- スマートフォンのブラウザからローカルストレージに保存した情報は、PCのブラウザからも適切な権限さえあれば参照できる。この説明は「適切」か「不適切」か答えよ。
    - **答え**: <span class="masked">不適切</span>
- 複数のユーザで同じタスクを共有する場合、保存先として「各ブラウザのローカルストレージ」と「バックエンドのデータベース」のどちらが適しているか答えよ。
    - **答え**: <span class="masked">バックエンドのデータベース</span>
- Amazon S3 など、画像・音声・動画を保存・管理するサービスを何というか答えよ。
    - **答え**: <span class="masked">オブジェクトストレージサービス</span>

## データベースについて

データベースの**アーキテクチャ** (内部の仕組み/データの整理方法) は、大きく分けると「**リレーショナルデータベース (RDB)**」と「**NoSQL**」の2つに分類することができます。

ここで取り組む「ブログアプリの開発」には、**リレーショナルデータベース** を利用していきます。


### NoSQL

**NoSQL** (ノーエスキューエル) の代表的なものとして「**ドキュメント指向DB** (ドキュメント型DB)」があります。ドキュメント指向DBは、ウェブブラウザのローカルストレージと同様に **固定的なスキーマを必要とせず**、<span class="masked">「JSON形式」や「XML形式」など</span> で表現されるデータを柔軟に格納できるという特徴を持っています。

ここで「**固定的なスキーマを必要としない**」とは、<span class="masked">格納するデータのスキーマ (構造や型) が統一されていなくてもよい</span> ということを意味します。

例えば、ドキュメント指向DBでは、以下のように **異なるスキーマを持つレコード (データ) を同じ保存領域に格納すること** ができます。

```json{.numberLines caption="1件目のレコード"}
{
  "id": "user1",
  "name": "寝屋川タヌキ",
  "age": 5,
  "hobbies": ["どんぐり収集", "毛づくろい"]
}
```

```json{.numberLines caption="2件目のレコード"}
{
  "id": "user2",
  "name": "萱島ウサギ",
  "email": "rabbit@example.com",
  "skills": {
    "jump": 3,
    "speed": 2,
    "stealth": 4
  }
}
```

1件目のレコードは `age` と `hobbies` という属性を持ち、2件目のレコードは、それらに代わって `email` と `skills` という属性を持っています。このように、ドキュメント指向DBでは **レコード (データ) ごとに異なる項目や構造を持たせること** ができます。また、<span class="masked">配列や階層構造 (ネスト構造) を持つデータ</span> を柔軟に格納できることも大きな特徴となっています。

さらに、多くのドキュメント指向DBでは **JSON形式 (JavaScript Object Notation 形式) や BSON などのJSONに関連する形式** が採用されており、JavaScript / TypeScript との親和性が高いことから、ウェブアプリ開発でも広く利用されています。特に、フロントエンドからバックエンド、データベースまで一貫して **JSONをベースとしたデータ構造を扱うことができる** ため、<span class="masked">データの形式や構造を変換する手間が少なくて済む</span> というメリットがあります。

::: prompts
- ドキュメント指向データベースの文脈において「BSON」について、JSONとの違いを含めて解説してください。
:::


::: {.balloon .char-01 .face-01 .tone-pink}
後述する **RDB** (リレーショナルデータベース) では、**同じテーブル (表) に格納されるすべてのレコードは、共通のカラム (列) を持つ** ことが要求されます。また、テーブルのスキーマ (カラムの名前、データ型、値に対する制約など) は、原則として、レコードを登録する前に定義しておく必要があります。
:::


ドキュメント指向DBの代表的なプロダクトとしては [MongoDB](https://www.google.com/search?q=MongoDBとは) (モンゴディービー) や [CouchDB](https://www.google.com/search?q=CouchDBとは) (カウチディービー) があります。

また、ドキュメント指向DBをクラウド上で利用できるサービスとして、[Google Firebase](https://www.google.com/search?q=Firebaseとは) の Cloud Firestore、[Amazon DynamoDB](https://www.google.com/search?q=Amazon+DynamoDBとは)、[MongoDB Atlas](https://www.google.com/search?q=MongoDB+Atlasとは) などがあり、様々なモバイルアプリやウェブアプリの開発に利用されています (Amazon DynamoDB は「キーバリューストア型DB」としての特徴も持っています)。

特に、Firebase のように、データベースに加えてユーザ認証やファイルストレージなど、アプリのバックエンドに必要となる様々な機能を提供するサービスは **BaaS** (＝<span class="masked">Backend as a Service</span>) と呼ばれます。

このほか、NoSQLには「**キーバリューストア型DB**」や「**グラフ型DB**」「**ワイドカラム型DB (カラムファミリー型DB)**」なども存在します。興味がある学生は、生成AIやウェブ検索を利用して、それぞれの概要や特徴を把握しておいてください。

::: prompts
- NoSQLの代表的な種類であるドキュメント指向DB、キーバリューストア型DB、グラフ型DB、ワイドカラム型DBについて、それぞれの特徴や代表的な用途を説明してください。
- ウェブアプリ開発の文脈において「BaaS」とは何ですか。専門用語をできるだけ避けて、初心者向けに提供される機能や導入するメリットを解説してください。
:::



#### 定着確認

- 原則としてスキーマの事前定義が要求されるのは「RDB」と「ドキュメント指向DB」のどちらか答えよ。
    - 答え: <span class="masked">RDB</span>
- RDBにおけるテーブルの「スキーマ」とは、どのようなものを指すか答えよ。
    - 答え: <span class="masked">カラム (列) の名前、データ型、制約など</span> 
- オブジェクト指向プログラミングにおける「オブジェクト」は、その属性 (プロパティ) として「配列」や「階層構造」を持つことがある。これらのオブジェクトをより直接的に扱えるのは「ドキュメント指向DB」と「RDB」のどちらか。
    - 答え: <span class="masked">ドキュメント指向DB</span> 
- ドキュメント指向DBの代表的なプロダクト (≠クラウドサービス) を答えよ。
    - 答え: <span class="masked">MongoDB、CouchDB</span> 
- ドキュメント指向DBで利用される、JavaScript と親和性の高いデータ形式を2つ答えよ。
    - 答え: <span class="masked">JSON、BSON</span>
- NoSQLデータベースにはいくつかの種類が存在する。そのなかでも代表的な3つの型を答えよ。
    - 答え: <span class="masked">ドキュメント指向DB、キーバリュー型DB、グラフ型DB</span>
- ウェブアプリ開発の文脈で「BaaS」とは何の略語か答えよ。
    - 答え: <span class="masked">Backend as a Service</span>

### RDB

RDB (Relational Database) は、**データをシンプルな「2次元の表形式」で管理することが特徴** のDBです。NoSQLの普及が進んだ現在でも、単に「DB」といえば RDB を指すことが多いほど一般的であり、銀行システムやECサイトなど、様々なシステムで広く採用されています。

表形式によるデータ管理には多くのメリットがある一方で、**可変長配列** や **階層構造を持つデータ** を、その構造のまま扱うことには「**適していない**」という欠点があります。

::: prompts
- プログラム開発者の視点では、オブジェクトデータをその構造のまま永続化できるドキュメント指向DBのほうが、RDBよりも扱いやすいように思えます。それでも、多くのシステムでRDBが採用されているのはなぜでしょうか。RDBの特徴やメリットを踏まえて解説してください。
:::

例えば、JavaScript / TypeScript で、次のようなオブジェクトデータを扱っているとします。このデータでは **第07行目**～**第11行目** のように、「カテゴリ」に関する情報が **階層構造を持ち、なおかつ、その配列の要素数が可変** となっています (＝<span class="masked">投稿記事によって、2個のカテゴリを持つ場合もあれば、3個のカテゴリを持つ場合もある</span> という構造です)。

```ts{.numberLines caption="階層構造および可変長配列を持つオブジェクトデータの例"}
[
  {
    id: "p-001",
    title: "JavaScriptだと動いたのに…な毎日",
    content: "TypeScriptに移行してから…",
    createdAt: "2024-03-19",
    categories: [
      { id: "c-001", name: "プログラミング" },
      { id: "c-002", name: "TypeScript" },
      { id: "c-003", name: "JavaScript" },
    ],
  },
  {
    id: "p-002",
    title: "リストの[-1]ってマイナスなのになんで動くの?",
    content: "Pythonのリストで…",
    createdAt: "2024-03-24",
    categories: [
      { id: "c-001", name: "プログラミング" },
      { id: "c-004", name: "Python" },
    ],
  },
];
```

このようなオブジェクトデータを **RDBを用いて永続化する場合**、一般的には <span class="masked">正規化</span> という考え方に基づいて、次のように **データを複数のテーブル (表) に分けて管理** します。

**■ posts テーブル**

| id | title | content | created_at |
|----|-------|---------|------------|
| p-001 | JavaScriptだと... | TypeScriptに移行... | 2024-03-19 |
| p-002 | リストの[-1]って... | Pythonのリストで... | 2024-03-24 |

**■ categories テーブル**

| id | name |
|----|------|
| c-001 | プログラミング |
| c-002 | TypeScript |
| c-003 | JavaScript |
| c-004 | Python |

**■ posts_categories テーブル**

| post_id | category_id |
|---------|-------------|
| p-001   | c-001 |
| p-001   | c-002 |
| p-001   | c-003 |
| p-002   | c-001 |
| p-002   | c-004 |

このテーブル設計において、`posts_categories` テーブルは、投稿記事とカテゴリを紐付ける橋渡しの役割を果たしています。このような **テーブル間の紐付けを管理するためのテーブル** を「**中間テーブル** (Join Table、Junction Table)」と呼びます。

中間テーブルを利用することで、**1つの投稿記事に複数のカテゴリを設定でき**、なおかつ、**1つのカテゴリを複数の投稿記事に設定できる** という <span class="masked">多対多 (N:N)</span> の関係を RDB で表現することができるようになります。

RDB では、このようにデータの構造を整理して、データの冗長性や更新時に生じる不整合を解消することを **データの正規化 (Normalization)** と呼びます。正規化によって、<span class="masked">不要なデータの重複</span> を減らし、**データの一貫性を維持しやすくする** ことができます。

::: {.balloon .char-01 .face-05 .tone-blue}

RDBにおける「**中間テーブル**」や「**多対多 (N:N)**」の概念については「[やさしい図解で学ぶ 中間テーブル 多対多 概念編](https://qiita.com/ramuneru/items/db43589551dd0c00fef9)」などを参照してください。詳しくは、4年生後期開講の「**データベース工学**」で学びます。

::::

このようにデータを管理することで、例えば、カテゴリ `c-001` の名前を「**プログラミング**」から「**コーディング**」に変更したいときには、`categories` テーブル内の1件のレコードを更新するだけで済みます。そのカテゴリが何千件、何万件の投稿記事に紐付けられていたとしても、個々の投稿記事のデータを更新する必要はありません。

一方で、RDB を利用する場合、プログラムからデータを保存したり、読み込んだりする際に、**オブジェクト形式と表形式の間でデータを変換する処理** が必要になります。

具体的には、データを保存する際には、<span class="masked">オブジェクトの内容を複数のテーブルに分けて記録するためのクエリ (SQL文) を作成し、それをRDBに発行する</span> 必要があります。逆に、データを読み込む際には、各テーブルから必要なデータを取得するためのクエリ (SQL文) を発行し、その実行結果として得られる **平坦な表形式のデータ (レコードの配列) を、階層構造を持つオブジェクトデータに再構築する** 必要があります。

:::: {.note .type-tips}
SQL (エス・キュー・エル: Structured Query Language) は、RDBに対してデータの検索・取得・挿入・更新・削除や、テーブルの作成・変更などを指示するための言語です。
::::

このような「オブジェクトデータ」と「リレーショナルデータ」の構造や表現方法の違いに起因する問題を <span class="masked">O/Rインピーダンスミスマッチ (Object-Relational Impedance Mismatch)</span> と呼びます。

::: prompts
- O/Rインピーダンスミスマッチに関する質問です。現在、TypeScriptを使ってブログアプリを開発しています。ブログ記事とカテゴリは多対多 (N:N) の関係にあり、RDBでは中間テーブルを利用して管理しています。先生から、RDBから取得した表形式のデータ (レコードの配列) を、プログラムで扱う階層構造を持つオブジェクトデータに再構築する必要があると説明されました。この変換について、具体的なデータ例を示しながら解説してください。変換処理のプログラムコードを知りたいのではなく、変換前後のデータ構造と、その変換が必要になる理由を理解したいです。
:::



#### 定着確認

- 投稿記事とカテゴリの多対多の関係を RDB で管理するために、両者を紐付けるテーブルを何というか答えよ。
    - **答え**: <span class="masked">中間テーブル</span>
- RDB で不要なデータの重複を減らし、データの一貫性を維持しやすくするために、データの構造を整理することを何というか答えよ。
    - **答え**: <span class="masked">データの正規化</span>
- オブジェクトデータとリレーショナルデータの構造や表現方法の違いに起因する問題を何というか答えよ。
    - **答え**: <span class="masked">O/R インピーダンスミスマッチ</span>

- 次の3つのテーブルは、投稿記事とカテゴリを正規化して保存したものである。「検索画面をつくった」という記事のカテゴリの「名前」をすべて答えよ (順不同)。
    - **答え**: <span class="masked">「データベース」、「TypeScript」</span>

    **posts テーブル (投稿記事)**

    | id | title |
    | --- | --- |
    | p-001 | はじめてのブログ制作 |
    | p-002 | 検索画面をつくった |
    | p-003 | 画面の配色を考える |

    **categories テーブル (カテゴリ)**

    | id | name |
    | --- | --- |
    | c-001 | プログラミング |
    | c-002 | デザイン |
    | c-003 | データベース |
    | c-004 | TypeScript |

    **posts_categories テーブル (中間テーブル)**

    | post_id | category_id |
    | --- | --- |
    | p-001 | c-001 |
    | p-002 | c-003 |
    | p-003 | c-002 |
    | p-002 | c-004 |
    | p-001 | c-004 |

### ORM

O/Rインピーダンスミスマッチを解消・軽減するための技術として **Object-Relational Mapping (ORM)** があります。これは、オブジェクト指向プログラミングにおける「オブジェクトモデル」と、RDBにおける「リレーショナルモデル」の間の **「溝」を埋める (両者の構造や表現方法の違いを吸収する) ための仕組み** になります。

この Object-Relational Mapping を実現するツールやライブラリは **Object-Relational Mapper (ORM)** と呼ばれます。ORMを利用することで、開発者はデータの変換処理やSQL文の生成をORMに任せることができ、**SQL文を直接記述することなく**、RDBに格納されるデータを <span class="masked">プログラミング言語のネイティブなオブジェクトとして扱うこと</span> ができます。

TypeScript / JavaScript 向けのORMとしては **Prisma (プリズマ)** や **Drizzle (ドリズル)** が広く利用されています。今回の「ブログアプリの開発」でも、Prismaを積極的に活用して、RDBとのデータのやり取りを実装していきます。


::: prompts
- ブログアプリを開発しようと思って勉強しているのですが、そのなかで ORM (Object-Relational Mapper) ってのがでてきました。まったく、イメージがつかないので、解説してください。どうも Prisma ってのを使うみたいです。
:::

#### 定着確認

- ORM を利用すると、SQL 文の生成やデータの変換処理を ORM に任せられる。この説明は「適切」か「不適切」か答えよ。
    - **答え**: <span class="masked">適切</span>

### Prisma のインストール

第07回までのプロジェクトを引き継ぎ、Next.js と eslint-config-next を 16.4.6 に揃えていきます (セキュリティ更新があったので)。**next.config.ts** は変更せず、Cache Components を無効にする設定と、既存の Tailwind 設定はそのまま利用していきます。

また、ORM である Prisma 関連のパッケージは 7.10.1 に固定して導入していきます。

::: {.balloon .char-01 .face-02 .tone-yellow}
Next.js の起動時などに、更新先のバージョンと「Upgrade now」「Skip」「Skip until next version」の選択肢が表示された場合は、**「Skip」を選択してください**。授業では、動作確認済みの 16.4.6 に環境をそろえるためです。

```
⚠ Installed Next.js version 16.4.3 is affected by a known security vulnerability.

Next.js security version upgrade available: 16.4.3 -> 16.5.0

    Upgrade now
  ❯ Skip
    Skip until next version
```

:::

まずは、プロジェクトフォルダのなかに [Prisma](https://www.npmjs.com/package/prisma) をインストールしていきます。VSCode でプロジェクトフォルダを開き、そのターミナルから、以下のコマンドを順番に実行してください。


```bash
npm i --save-exact next@16.4.6
```

```bash
npm i -D --save-exact eslint-config-next@16.4.6
```

```bash
npm i -D --save-exact prisma@7.10.1 dotenv@17.4.2
```

```bash
npm i --save-exact @prisma/adapter-better-sqlite3@7.10.1 @prisma/client@7.10.1
```

作業的に実行するのではなく、各コマンドについて「**何のために実行するのか**」「**各オプションにはどのような意味があるのか**」「**実行によって何が起こるのか**」を考えながら進めてください。不明な点は、生成AIなどを利用して調べてください。

::: prompts
- Next.js において、Prisma (v7) を ORM として用いて RDB (SQLite3) を利用しようと考えています。このためには `prisma`、`@prisma/adapter-better-sqlite3`、`@prisma/client` というライブラリが必要なことが分かったのですが、それぞれの役割の違いについて教えてください。また、`-D` オプションをつけてインストールすべきライブラリはどれですか。Prisma 7.10.1 を使用する前提で回答してください。
:::

また、データベースの「**初期データ** (Seed)」を作成する際に tsx を使用するので、こちらもプロジェクトのローカルにインストールしてください。

```bash
npm i -D --save-exact tsx@4.23.15
```

**tsx** は [第01回講義](lecture01.html#tsx-と-vitest-の追加) でも解説したように <span class="masked">TypeScript を手動で JavaScript に変換せずに Node.js 上で実行するためのツール</span> になります。


::: {.note .type-caution}
**注意: npm 12 を使用している場合**

`npm -v` でバージョンを確認してください。

**npm 12** では、依存パッケージのインストールスクリプトが既定でブロックされるという問題が発生します。上記の prisma 関連のパッケージのインストール後、次のコマンドを順番に実行し、その問題を解決してください。

```bash
npm install-scripts ls
```

```bash
npm install-scripts approve prisma @prisma/engines better-sqlite3 esbuild unrs-resolver
```

```bash
npm rebuild prisma @prisma/engines better-sqlite3 esbuild unrs-resolver
```

これらは、今回使用するパッケージのスクリプトを許可し、SQLite への接続などに必要な準備を行なうための手順となります。npm 11 以前では、この追加手順は不要です。

最終的に、以下のようなログが出力されれば OK です。

```
rebuilt dependencies successfully
```

:::

:::: {.note .type-caution}
**セキュリティ脆弱性に対する緊急対応**

npmコマンドを実行した際に「**XX high severity vulnerability**」や「**XX vulnerabilities (Y moderate, Z critical)**」のように表示されたときは <span class="masked">既存のライブラリにセキュリティ脆弱性</span> が検出されたことを意味します。開発環境としてインストール済みのパッケージのなかに脆弱性を持つものが存在し、それに対してアップデート対応を促すメッセージとなっています。

「**XX high severity vulnerability**」のようなメッセージが表示されたときは、まずは以下のコマンドで詳細を確認してください。

```bash
npm audit
```

監査結果を確認したら、教員の案内に従って対応してください。

::::

::: {.balloon .char-01 .face-01 .tone-pink}
`npm audit fix` は依存関係を変更し、`npm audit fix --force` はメジャーバージョンの変更も行なうことがあるため、現時点では実行しないでください。

- 実際にデプロイする段階においてまとめてアップデートしていきます。
:::


::: prompts
- 脆弱性が見つかったため、ライブラリをアップデートするように指示されました。`npm audit fix` と `npm audit fix --force` の違いについて教えてください。
:::

### Prisma の初期化処理 (セットアップ処理)

次に Prisma を **使用するための準備** を行なっていきます。
この初期化処理は、プロジェクトのローカル環境に Prisma をインストール後、基本的に <span class="masked">初回のみに実行すればよい</span> ものとなります。

VSCodeのターミナルから次のコマンドを実行してください。`npm` ではなく `npx` であることに注意してください。`--datasource-provider sqlite` のオプションにより、DB として **SQLite** (エスキューライト、スクライト) を使用する設定にするように指示しています。

なお、Prisma は「SQLite」の他に MySQL、PostgreSQL など様々な DB に対応しています。

```bash
npx prisma init --datasource-provider sqlite --output ../src/generated/prisma --no-skills
```

`--output` は Prisma Client の生成先を指定し、`--no-skills` は開発エージェント用スキルの追加を省略するオプションです。

このコマンドを実行すると、

- プロジェクトフォルダの直下に **prisma** というフォルダが作成され、さらに、そのなかに **schema.prisma** という **設定ファイル** が作成されます。
- プロジェクトフォルダの直下に **prisma7.config.ts** という設定ファイルも作成されます。
- プロジェクトフォルダの直下の **.env** ( [前回講義](lecture07.html#準備-環境変数の設定) で <span class="masked">環境変数の設定</span> を記述したファイル) に環境変数 `DATABASE_URL` が追記されます。

![img](figs/08/vscode_01.png)

### .env の内容確認

**.env** を開いて、Prisma の初期化処理によって追記された内容を確認してください。`#` から開始する行は **コメント** なので編集・削除しても問題ありません。

ファイルの最後のほうに `DATABASE_URL` という環境変数設定が追加され、そこに `"file:./dev.db"` がセット (代入) されていることが確認できると思います。

```sh{.numberLines caption=".env"}
# microCMS
NEXT_PUBLIC_MICROCMS_BASE_EP=https://XXXXX.microcms.io/api/v1
NEXT_PUBLIC_MICROCMS_API_KEY=YYYYY

# prisma ▼▼ 追加されていることを確認 ▼▼
DATABASE_URL="file:./dev.db"
```

これは <span class="masked">Prisma がデータベース接続に際して参照する環境変数</span> で、この値によって、Prisma は **dev.db** という「**SQLite のデータベースファイル** (現時点ではまだ作成されていません)」に接続するようになります。

### prisma7.config.ts の編集

**prisma7.config.ts** は、**Prisma 全体の挙動を制御する設定ファイル** となります。

以下の内容に書き換えて保存してください。**シーディング** (seeding) の設定として `seed: "tsx prisma/seed.ts",` を追加しています。シーディングとは、データベースに初期データを投入するための処理を指します。

```ts{.numberLines caption="prisma7.config.ts"}
// This file was generated by Prisma, and assumes you have installed the following:
// npm install --save-dev prisma dotenv
import "dotenv/config";
import { defineConfig } from "prisma/config";

export default defineConfig({
  schema: "prisma/schema.prisma",
  migrations: {
    path: "prisma/migrations",
    seed: "tsx prisma/seed.ts", // 追記
  },
  datasource: {
    url: process.env["DATABASE_URL"],
  },
});
```

**第10行目** では、**シーディングコマンド** ( `npx prisma db seed` ) を実行したときに参照されるファイル (**prisma/seed.ts**) を指定しています。現時点では、まだ **prisma/seed.ts** は存在しません。

**第13行目** では **.env** ファイルの `DATABASE_URL` から **DB接続情報** を読み取るように指示しています。現状では、`DATABASE_URL` に `file:./dev.db` が設定されています。

### schema.prisma の確認

**prisma** フォルダのなかの **schema.prisma** を開いて、次のような内容になっていることを確認してください。

- このファイルのなかで `//` から開始する行は **コメント** なので編集・追加削除して問題ありません。

```text{.numberLines caption="prisma/schema.prisma"}
generator client {
  provider = "prisma-client"
  output   = "../src/generated/prisma"
}

datasource db {
  provider = "sqlite"
}
```

**第02行目** では、JavaScript (TypeScript) に対応した「Prisma Client」を生成することを指定しています。Prisma Client クラスから生成されるインスタンスを通して <span class="masked">(SQLを記述することなく) TypeScript プログラムから DB のCRUD操作</span> ができるようになります。

**第03行目** では、次のセクションで **schema.prisma** に追記する「**DBのスキーマ定義**」から自動生成する **型情報などを出力するフォルダ** を指定しています。

**第07行目** では、使用するDB (Prismaが接続するDB) が「**SQLite**」であることを指定しています。

また、**schema.prisma** は、<span class="masked">データベースのスキーマ定義 (＝テーブルやフィールドの構造定義)</span> を記述するファイルとしての役割も持ちます。次のセクションでは **ブログアプリに必要となる各テーブルのスキーマを定義**していきます。

### schema.prisma の編集

**ブログアプリに必要な各種データ (投稿記事、カテゴリ) を保存するためのスキーマ (データ構造や制約)** を **schema.prisma** に記述していきます。まず、**schema.prisma** を次のように書き換えて、保存してください。

```text{.numberLines caption="prisma/schema.prisma"}
// このファイルを更新したら...
// 0. `npm run dev` や `npx prisma studio` を停止
// 1. dev.db を削除
// 2. npx prisma db push
// 3. npx prisma generate
// 4. npx prisma db seed

generator client {
  provider = "prisma-client"
  output   = "../src/generated/prisma"
}

datasource db {
  provider = "sqlite"
}

// 投稿記事テーブル
model Post {
  id             String @id @default(uuid())
  title          String
  content        String
  coverImageURL  String
  createdAt      DateTime @default(now())
  updatedAt      DateTime @updatedAt
  categories     PostCategory[]
}

// カテゴリテーブル
model Category {
  id         String @id @default(uuid())
  name       String @unique
  createdAt  DateTime @default(now())
  updatedAt  DateTime @updatedAt
  posts      PostCategory[]
}

// 投稿記事とカテゴリを紐づける中間テーブル
model PostCategory {
  id          String @id @default(uuid())
  postId      String
  categoryId  String
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
  category    Category @relation(fields: [categoryId], references: [id], onDelete: Cascade)
  post        Post     @relation(fields: [postId], references: [id], onDelete: Cascade)
}
```

**第17行目** 以降で「**投稿記事テーブル Post**」「**カテゴリテーブル Category**」「**投稿記事とカテゴリを紐づける中間テーブル PostCategory**」の <u>3つのテーブルのスキーマ (モデル) を定義</u> しています。この定義に基づき、Prisma によって DB にテーブルが作成され、また、<span class="masked">それらのテーブルを操作するための「メソッド」</span> や **テーブルから取得される「データ型」** が TypeScript で利用できるようになります。


**投稿記事テーブル** ( **Post** ) の定義の **第22行目** では、今後の展開の都合で「**src/app/\_types/CoverImage.ts** で定義したような `url`、`height`、`width` という属性を持った `coverImage`」ではなく、`coverImageURL` に変更している点に注意してください。

**schema.prisma** の詳細 (記述方法) については、ウェブ記事や生成AIを利用して概要だけ把握しておいてください。特に **第44行目** と **第45行目** では特徴的な設定がされているので注意してください。

::: prompts
- TypeScript で Prisma を使用するにあたって、次のような **schema.prisma** を受け取りました。「投稿記事テーブル」のスキーマ定義について、丁寧に解説してください。特にカラムの「型」や「制約」について説明してください。

    ～ schema.prisma の内容を貼付け ～

- つづいて「カテゴリテーブル」について同様に解説してください。

- つづいて「中間テーブル」について同様に解説してください。
:::

### データベースの作成と確認

**schema.prisma** を編集・保存したら、次のコマンドを実行してください (少し時間がかかります)。

```bash
npx prisma db push
```

正常終了すると「Your database is now in sync with your Prisma schema.」のような応答があります。このコマンドにより、**schema.prisma** に基づいて **実際にデータベースが新規作成され** (現在の設定の場合は **dev.db** というファイルがプロジェクトフォルダのルートに新規作成され)、その DB のなかに **「3つのテーブル」が作成** されます。

既にデータベースが存在する場合は `The database is already in sync with the Prisma schema.` となります。

さらに、次のコマンドを実行してください。この操作により **schema.prisma** に基づき、**プロジェクトのなかで参照可能なメソッドや型情報**などが **src/generated/prisma** のなかに生成されます。

```bash
npx prisma generate
```

:::: {.note .type-tips}
**補足: 自動生成される「型」の参照**

`npx prisma generate` を実行すると、プロジェクトのなかで **schema.prisma** に記述したスキーマ (モデル) に基づいて自動的に「型」が定義され、それを参照することができます。

例えば `import type { Category } from "@/generated/prisma/client";` とすれば、以下のように **カテゴリ** の「型」を参照できるようになります。

![img](figs/08/vscode_04.png) 

::::

つづいて、VSCode から、次のようにプロジェクトのルートに **dev.db** (SQLiteのDBファイル) が作成されていることを確認してください。

![img](figs/08/vscode_02.png)

Prismaによって作成されたDBの内容は「**Prisma Studio**」というツールを使って、ウェブブラウザから内容を確認することができます。Prisma Studio は、VSCodeのターミナルから、以下のコマンドで起動することができます (デフォルトでは 51212番ポート で起動します)。

```bash
npx prisma studio --url "file://./dev.db"
```

Prisma Studio のトップ画面の左パネルには、**テーブル一覧** (**モデル一覧**) が表示されます。いまは「投稿記事のテーブル」を確認したいので「**Post**」をクリックしてください。

![img](figs/08/prisma_01.png)

画面が切り替わり、下図のように「投稿記事テーブル (`Post`)」の「**カラム (列) の構成**」を確認することができます。現時点では、まだ投稿記事のレコードが1件も存在しませんが、レコード追加後は、その内容について確認・編集することもできます。

![img](figs/08/prisma_02.png)

- 「**Insert row**」のボタンを押下すると、この画面からレコードを追加することもできます (いまは追加しないでください)。
- レコードが存在するときは、その内容を編集することもできます。
    - Prisma Studio では **スキーマの変更 (カラムの追加や削除、名前変更など)** はできません。スキーマを変更するためには **schema.prisma** の編集が必要になります。

VSCode のターミナルで `Ctrl+C` を入力すると Prisma Studio を終了することができます。一旦、Prisma Studio を終了しておいてください。

#### 定着確認

- Prisma で、スキーマ定義を DB に反映するコマンドを答えよ。
    - **答え**: <span class="masked">npx prisma db push</span>
- Prisma で、スキーマ定義に基づくメソッドや型情報を生成するコマンドを答えよ。
    - **答え**: <span class="masked">npx prisma generate</span>
- Prisma Studio の画面から、テーブルのカラム名や型を変更できる。この説明は「適切」か「不適切」か答えよ。
    - **答え**: <span class="masked">不適切</span>

### DBの初期データ投入の準備 (src/lib/prisma.ts の新規作成)

Prisma を使って DB を操作するとき (たとえば、初期データを投入するとき) は、**PrismaClient クラスからインスタンスを生成し、それを利用**します。しかし、<u>DB 操作の処理毎に PrismaClient のインスタンスを生成すると、DB 接続数が無駄に増えてリソースを圧迫するという問題</u> が生じます。

くわえて、Next.js の開発モード (`npm run dev` で起動) では、**ホットリロード** (＝<span class="masked">ファイルの変更を検知して自動的にアプリケーションを再実行する機能</span>) のたびに PrismaClient が重複生成されて接続数が増えていくという問題があります。

そこで、**アプリ全体で 1 つだけ PrismaClient インスタンスを共有する仕組み** が必要になります。以下の **src/lib/prisma.ts** は、そのための実装になります。

プロジェクトフォルダ内に **src/lib/prisma.ts** というファイルを新規作成し、以下の内容を記述してください ( **lib** フォルダも新規作成する必要があります)。

```ts{.numberLines caption="src/lib/prisma.ts"}
import { PrismaClient } from "@/generated/prisma/client";
import { PrismaBetterSqlite3 } from "@prisma/adapter-better-sqlite3";

const globalForPrisma = global as unknown as {
  prisma: PrismaClient;
};

const adapter = new PrismaBetterSqlite3({
  url: process.env.DATABASE_URL || "file:./dev.db",
});

export const prisma =
  globalForPrisma.prisma ||
  new PrismaClient({
    adapter,
  });

if (process.env.NODE_ENV !== "production") {
  globalForPrisma.prisma = prisma;
}
```

保存操作も忘れずに実行してください。

### DBの初期データの作成

Prisma Studio の画面から1件ずつ手作業でレコードを追加することも可能ですが、ここでは**プログラムを使って初期データを生成して、それを DB に挿入していきます**。なお、データベースの初期データを作成して投入する作業を「**シーディング (seeding)**」といい、その際に使用する初期データを「**シードデータ (Seed Data)**」と呼びます。

**prisma** フォルダのなかに **seed.ts** というファイルを新規作成して・・・

![img](figs/08/vscode_03.png)

以下のコード (シーディングのためのTypeScriptプログラム) を貼付け、保存してください。

```ts{.numberLines caption="prisma/seed.ts"}
import { prisma } from "@/lib/prisma";

const main = async () => {
  // 各テーブルから既存の全レコードを削除
  await prisma.postCategory?.deleteMany();
  await prisma.post?.deleteMany();
  await prisma.category?.deleteMany();

  // カテゴリデータの作成 (テーブルに対するレコードの挿入)
  const c1 = await prisma.category.create({ data: { name: "カテゴリ1" } });
  const c2 = await prisma.category.create({ data: { name: "カテゴリ2" } });
  const c3 = await prisma.category.create({ data: { name: "カテゴリ3" } });

  // 投稿記事データの作成  (テーブルに対するレコードの挿入)
  const p1 = await prisma.post.create({
    data: {
      title: "投稿1",
      content: "投稿1の本文。<br/>投稿1の本文。投稿1の本文。",
      coverImageURL:
        "https://w1980.blob.core.windows.net/pg3/cover-img-red.jpg",
      categories: {
        create: [{ categoryId: c1.id }, { categoryId: c2.id }], // ◀◀ 注目
      },
    },
  });

  const p2 = await prisma.post.create({
    data: {
      title: "投稿2",
      content: "投稿2の本文。<br/>投稿2の本文。投稿2の本文。",
      coverImageURL:
        "https://w1980.blob.core.windows.net/pg3/cover-img-green.jpg",
      categories: {
        create: [{ categoryId: c2.id }, { categoryId: c3.id }], // ◀◀ 注目
      },
    },
  });

  console.log(JSON.stringify(p1, null, 2));
  console.log(JSON.stringify(p2, null, 2));
};

main()
  .catch((e) => {
    console.error(e);
    process.exit(1);
  })
  .finally(async () => {
    await prisma.$disconnect();
  });
```

上記のプログラム ( **prisma/seed.ts** ) は、Next.js からは切り離された**独立したプログラム**になります。

- **第10行目** ～ **第12行目** : 「カテゴリテーブル」に <span class="masked">3件分</span> のレコードを追加しています。
    - [先ほど編集](lecture08.html#schema.prisma-の編集) した **schema.prisma** の **第30行目**～**第34行目** で定義している `id` や `createdAt`、`updatedAt`、`posts` については **明示的に値を与えていないこと** に注意してください。
    - 詳しいことは省略しますが、`id` には `@default(uuid())` 設定により UUIDv4 が自動代入され、`createdAt` には `@default(now())` 設定により現在時刻が自動代入されます。
- **第15行目** ～ **第37行目** : 「投稿記事テーブル」に <span class="masked">2件分</span> のレコードを追加しています。
    - 投稿記事のカテゴリの設定 (**第22行目**と**第34行目**) では、`c1.id` や `c2.id` のように、**カテゴリテーブルにレコードを追加したときの戻り値** (`c1`、`c2`、`c3`) からIDを参照して行なっている点に注意してください。
- 中間テーブルに対しては <span class="masked">明示的にレコードを追加していないこと</span> を確認してください。
- DBに対する操作 (`deleteMany` や `create`) は、すべて PrismaClient (＝**第01行目** でインポートした PrismaClient のインスタンス **prisma** ) を通じて行なっていることを確認してください。
    - 「クラス」や「インスタンス」については、昨年度の [プログラミング1の講義資料](https://takeshiwada1980.github.io/Programming1-2024/lecture23.html#オブジェクト指向プログラミング-超々入門) を参照してください。

#### シーディングコマンドの実行と結果の確認

VSCodeのターミナルから次のコマンドを打ち込んで、**シーディング** (**DBの初期データの生成**) を実行してください。

```bash
npx prisma db seed
```

なお、**seed.ts** の **第39行目** と **第40行目** では、生成した投稿記事の内容を `console.log()` でログ出力していますが、このログは以下のように (ウェブブラウザの開発者ツールではなく) **VSCode のターミナルに出力**されることに注意してください。

![img](figs/08/vscode_06.png)

次に、Prisma Studio を起動 ( `npx prisma studio --url "file://./dev.db"` コマンドを実行) して、DB の各テーブルにレコードが追加されていることを確認してください。

![img](figs/08/prisma_03.png)

Prisma Studio では、日時が <span class="masked">ISO8601形式</span> で表示されることを確認してください。末尾の `+00:00` は **UTC（協定世界時）** を表すことに注意してください。

![img](figs/08/prisma_04.png)

**prisma/seed.ts** では、中間テーブル ( `PostCategory` ) に対して <u>レコードを追加する文を記述していませんが、実際には (以下のように) 当該テーブルに適切なレコードが追加されていること</u> に注意してください。

![img](figs/08/prisma_05.png)

このような中間テーブルに対するレコードの挿入なども Prisma が提供する ORM の機能となります。

以上のように、Prisma Client を利用することで、**SQL文を記述せずに、TypeScript プログラムから DB に対しての CRUD操作** (Create、Read、Update、Delete) が可能になります。

#### 定着確認

- データベースに初期データを投入する作業を何というか答えよ。
    - **答え**: <span class="masked">シーディング (seeding)</span>
- Prisma で、設定済みのシードプログラムを実行するコマンドを答えよ。
    - **答え**: <span class="masked">npx prisma db seed</span>

#### 演習 (<i class="fa-solid fa-stopwatch"></i>15分)

- 初期データとして「**カテゴリ4**」を追加するように **seed.ts** を編集し、その後、`npx prisma db seed` を再実行してください。そして、Prisma Studio から「**カテゴリ4**」が追加されていることを確認してください。

- 初期データとして「**投稿3**」を追加するように **seed.ts** を編集し、実行結果を確認してください。「**投稿3**」には「**カテゴリ1**」「**カテゴリ3**」「**カテゴリ4**」を設定してください。

- 初期データとして「**投稿4**」を追加するように **seed.ts** を編集し、実行結果を確認してください。「**投稿4**」には、**いずれのカテゴリも設定しない**ようにしてください。

どうしても実装できないときは [こちら<i class="fa-solid fa-person-chalkboard"></i>](https://github.com/TakeshiWada1980/Programming3-2026/blob/main/docs/codes/08/code01.ts) を参照してください。

### スキーマに変更を加えたときは...

テーブルに <u>新しくカラムを追加</u> したり、<u>カラムの名前を変更</u> するなどの **スキーマの定義に関わる変更** を **schema.prisma** に行ったときは、以下の手続きが必要になります。これらを実行すると <span class="masked">DBのすべての レコード と テーブル が完全消去される</span> ので注意してください。

1. ターミナルで `npm run dev` や Prisma Studio を実行しているときは停止する。
2. プロジェクトルートの **dev.db** を削除する。
3. ターミナルから `npx prisma db push` を実行する。
4. ターミナルから `npx prisma generate` を実行する。
    - この処理によって「型」の情報が更新されるので、それが確実に反映されるように [VSCodeの再読み込み](lecture03.html#vscodeの再読み込み) を (念のために) 実行する。
5. ターミナルから `npx prisma db seed` を実行する。

なお、`prisma migrate` というコマンドを使用すれば <span class="masked">既存のデータを保持したままスキーマの変更を適用することも可能</span> ですが、開発の初期段階 (消えて困るようなデータが DB に格納されていない状態) では上記の手続きの方が確実です。

`prisma migrate` の使い方については [公式リファレンス](https://www.prisma.io/docs/orm/prisma-migrate/getting-started) や生成AIなどで調べてください。

以上で、バックエンドで DB を機能させるための準備が完了しました。なお、ここでは、一時的に「SQLite」を使用しますが、最終的には [Supabase](https://supabase.com/) というクラウドサービスの「**PostgreSQL**」に切り替えていきます。

## バックエンド (ウェブAPI) の実装

ここからは、Next.js を使って、ブログアプリ関連の「**ウェブAPI**」の機能を実装していきます。つまり、前回講義で取り上げた「[郵便番号検索API](lecture07.html#郵便番号検索-api-の組込み)」や「[microCMS](lecture07.html#apiの利用テスト)」のように、特定のエンドポイント (URL) にHTTPリクエストを送ると、<span class="masked">JSONフォーマットでデータが取得できる</span> ような機能を Next.js の枠組みで実装していきます。

例えば `http://localhost:3000/api/categories` というエンドポイントに **HTTPリクエスト (GET)** を送ると、以下のような **HTTP レスポンス** (主にJSONデータ) が取得できるような機能を Next.js で実装していきます。

<!-- 図更新待ち: app_01.png。再撮影: 演習でカテゴリ4まで追加した後、開発サーバの /api/categories を Chrome で開き、プリティ プリントを有効にする。id・name・createdAt・updatedAt を持つカテゴリ4件が新しい順に返る画面を写す。同じ図を参照する2箇所で共用する。 -->
![img](figs/08/app_01.png)

### APIの設計

カテゴリに関して次のようにCRUD操作に対応する4個のウェブAPIを実装していきます。カテゴリの新規作成・変更・削除に関係するAPIについては <span class="masked">管理者としてログインしているときだけ利用可能な </span> ようにしていきます。

|エンドポイント|HTTP<br>Method|処理|管理者<br>権限|リクエスト<br>ボディ|
|---|---|---|---|---|
|/api/categories|GET|カテゴリの一覧を取得する| | |
|/api/admin/categories|POST|カテゴリを追加する|必要|必要|
|/api/admin/categories/[id]|PUT|カテゴリの名前を変更する|必要|必要|
|/api/admin/categories/[id]|DELETE|カテゴリを削除する|必要| |

ただし、管理者だけが利用できるように制限する処理は **ログイン機能を実装してから追加** します。<u>今回講義のなかでは、誰でも利用可能なAPIとして実装</u> します。

なお、ここでは「カテゴリ」のCRUD操作について解説しますが、次回以降、(宿題で) **投稿記事に関するCRUD操作を各自で実装してもらう予定なので**、しっかりと理解しながら読み進めるようにしてください。

### カテゴリの一覧を取得するウェブAPIの実装

Next.js (App Router) では **src/app/api** の配下に **route.ts** (≠**page.tsx**) という名前のファイルを配置することで、**ウェブAPIのエンドポイントを作成** することができます。

例えば、以下のように **src/app/api/categories/route.ts** というファイルを作成して、そこに `GET` 関数を定義すると <span class="masked">http://localhost:3000/api/categories</span> というURLで利用可能なエンドポイントが作成できます（**GET Method** の HTTPリクエストを受付けて処理できるようになります）。

```
📂 src/
└─ 📂 app/
    └─ 📂 api/
        └─ 📂 categories/
            └─ route.ts
```

上記のようにフォルダとファイル (**route.ts**) を作成して、以下の内容を貼付けて保存してください。

```ts{.numberLines caption="src/app/api/categories/route.ts (HTTP GET Request によるカテゴリの一覧取得)"}
import { prisma } from "@/lib/prisma";
import { NextResponse, NextRequest } from "next/server";

// [GET] /api/categories カテゴリ一覧の取得
export const GET = async (req: NextRequest) => {
  try {
    const categories = await prisma.category.findMany({
      orderBy: {
        createdAt: "desc", // 降順 (新しい順)
      },
    });
    return NextResponse.json(categories);
  } catch (error) {
    console.error(error);
    return NextResponse.json(
      { error: "カテゴリの取得に失敗しました" },
      { status: 500 }, // 500: Internal Server Error
    );
  }
};
```

まずは、開発モード (`npm run dev`) でアプリを立ち上げて [http://localhost:3000/api/categories](http://localhost:3000/api/categories) にアクセスして、以下のように <span class="masked">「カテゴリの一覧」が JSON形式で得られること</span> を確認してください。

なお、Chromeでは、画面上部の「**プリティ プリント**」にチェックを入れないと下図のように整形表示されないので注意してください。

![img](figs/08/app_01.png)

以下、**route.ts** のコードを解説していきます。

まず、**第01行目**では、前のセクションで作成した **src/lib/prisma.ts** のなかで定義した **PrismaClient** (＝O/R Mapper) のインスタンスである **prisma** をインポートしています。基本的には、この **prisma** を通じて DB とデータのやりとりをします。

**第07行目** から **第11行目** では、DB のカテゴリテーブルから **レコード全件** を取得して、定数 `categories` に格納しています。ここでは、**第01行目** でインポートした **prisma** が持つ `findMany` というメソッドを使っていますが、このメソッドは「**非同期メソッド**」なので、<span class="masked">`await` が必要になること</span> に注意してください。ここでは、`findMany` に対して引数で「`createdAt` 属性に基づいて**降順にソート**」するようにも指示しています。戻り値を代入している `categories` ですが、下図のようにエディタ上でマウスカーソルを重ねると **オブジェクトの「配列」** になっていることが確認できます。

![img](figs/08/vscode_07.png)

このように **第07行目** の `categories` の型は TypeScript により「**型推論**」されますが、もし**明示的に「型」を指定したい場合**は、ファイルの冒頭に `import { Category } from "@/generated/prisma/client";` を追加したうえで `const categories: Category[] = ...` のようにします (次の図を参照)。 \

![img](figs/08/vscode_08.png)

**第05行目**では、アロー関数形式で `GET` という関数を定義して処理を記述していますが、ここでの **名前の設定** は非常に重要です。`GET` という関数名を付けることで「**HTTP GET リクエスト**」を受付けるようになります。これを `Get` や `get`、`GetCategories` などに変更すると**機能しなくなるので注意**してください。

```ts{.numberLines caption="src/app/api/categories/route.ts (抜粋)" startFrom="5"}
export const GET = async (req: NextRequest) => {
```

GET 以外の HTTP Method (POST、PUT、DELETE) を受け付けるウェブAPIを実装するときは、そのメソッドにあわせて関数名を設定する必要があります。HTTP Method の概要が分からないときは、生成AIを使って概要を把握しておいてください。

**route.ts** のなかに記述する GET / POST / PUT / DELETE 関数は、基本的に `NextRequest` を引数にして「**HTTP Request**」の情報を読み取り、`NextResponse` で「**HTTP Response**」を生成するように構成します。

::: prompts
- Next.js (App Router) でウェブAPIを実装しようとしています。そのための前提知識として HTTP Method について解説してください。
:::

#### 定着確認

- Next.js (App Router) でウェブ API の処理を記述するファイル名は「route.ts」と「page.tsx」のどちらか答えよ。
    - **答え**: <span class="masked">route.ts</span>
- Prisma の findMany メソッドの実行結果を取得する際に、組み合わせて使うキーワードを答えよ。
    - **答え**: <span class="masked">await</span>
- CRUD操作に対応する4つの HTTP Method を答えよ。
    - 答え: <span class="masked">POST、GET、PUT、DELETE</span>
- 新しいリソースを作成するために使用される HTTP Method を答えよ。
    - 答え: <span class="masked">POST</span>
- 既存のリソースを更新するために使用される HTTP Method を答えよ。
    - 答え: <span class="masked">PUT</span>
- リソースを取得するために使用される HTTP Method を答えよ。
    - 答え: <span class="masked">GET</span>
- リソースを削除するために使用される HTTP Method を答えよ。
    - 答え: <span class="masked">DELETE</span>

HTTPに関する文脈において「**リソース**」とは <span class="masked">URLでアクセス可能なデータや情報、ファイル</span> を指します。

### httpYac を使ったAPIのテスト

[前回講義](lecture07.html#apiの利用テスト) のなかで導入した **httpYac** (VSCodeの拡張機能) を使って、前のセクションで実装した APIのエンドポイント `/api/categories` のテスト (動作検証) を行ないます。予め開発モードでアプリを起動 (`npm run dev`) しておいてください。

**devtools/httpyac/LocalApi.http** というファイルを新規作成して、以下のように HTTP Method として「**GET**」により、エンドポイント `http://localhost:3000/api/categories` にリクエストを送るためのコードを記述してください。

```text{.numberLines caption="devtools/httpyac/LocalApi.http"}
# [Ctrl]+[Alt]+[R] で各セクションを実行

### カテゴリ一覧の取得
GET http://localhost:3000/api/categories
```

つづいて、当該セクションをアクティブにして `[Ctrl]+[Alt]+[R]` を押下するか、**send** を押下してリクエストを実行してください。

![img](figs/08/httpYac-01.png)

成功すると、次のような応答が返ってきます (あらかじめ `npm run dev` で開発モードでアプリを起動しておく必要があります)。

![img](figs/08/httpYac-02.png)

レスポンスでは、**ステータスコード** (上記の「**200 - OK**」の箇所) が重要となります。基本的には200番台が「**成功**」、その他、400番台、500番台が「**失敗**」を表します。知能情報実験実習2の後期のテーマ (サーバ構築基礎実習) のなかでもステータスコードについて習っていると思います。概要を把握しておいてください。

::: prompts
- HTTPレスポンスのステータスコードについて、主要なものを解説してください。
:::

#### 定着確認

- HTTPレスポンスのステータス「OK」を表わす番号を答えよ。
    - 答え: <span class="masked">200</span> 
- HTTPレスポンスのステータス「Unauthorized」を表わす番号を答えよ。
    - 答え: <span class="masked">401</span> 
- HTTPレスポンスのステータス「Bad Request」を表わす番号を答えよ。
    - 答え: <span class="masked">400</span> 
- HTTPレスポンスのステータス「Internal Server Error」を表わす番号を答えよ。
    - 答え: <span class="masked">500</span> 
- HTTPレスポンスのステータス「Method Not Allowed」を表わす番号を答えよ。
    - 答え: <span class="masked">405</span> 

#### 演習 (<i class="fa-solid fa-stopwatch"></i>5分)

バックエンドで処理される **route.ts** のなかに `console.log()` を記述すると、そのログが **VSCodeのターミナル** に出力されることを確認してください。


:::: {.note .type-tips}
VSCode の補完機能により、意図せずに `import console from "inspector"` などがファイルに追加されていることがあります。それらがインポートされていると `console.log()` を実行しても **VSCodeのターミナルにログが出力されないこと** があるので注意してください。console に関して見慣れないインポートがあれば削除してください。
::::

#### 演習 (<i class="fa-solid fa-stopwatch"></i>10分)

PrismaClient の各種メソッドのうち、`findMany` のようにDBとデータのやりとりをするメソッドは基本的に「**非同期処理**」になっています。非同期メソッドは `await` と組み合わせないと期待する動作をしません (`await`の付け忘れは、初心者がハマるポイントです)。

- **同期処理**と**非同期処理** (＝ `await` と `async` の基本的な使用法) については [前回講義](lecture07.html#同期処理と非同期処理) で学習済みです。理解に不安がある人は復習しておいてください。

以下のコードのように `findMany` メソッドに `await` を付け忘れると、どのようになるか (＝コンパイルエラーになるのか、ランタイムエラー (実行時エラー) になるのか、エラーが発生しないのか) を実際に確認してみてください。

```ts{.numberLines caption="api/categories/route.ts (awaitを付け忘れ)"}
import { prisma } from "@/lib/prisma";
import { NextResponse, NextRequest } from "next/server";

// [GET] /api/categories カテゴリ一覧の取得
export const GET = async (req: NextRequest) => {
  try {
    const categories = prisma.category.findMany({ // ◀ 意図的にawait忘れ
      orderBy: {
        createdAt: "desc",
      },
    });
    return NextResponse.json(categories);
  } catch (error) {
    console.error(error);
    return NextResponse.json(
      { error: "カテゴリの取得に失敗しました" },
      { status: 500 },
    );
  }
};
```




コンパイルエラーも、実行時エラーも発生せず、**原因を見つけづらいバグ**が生じること (=<span class="masked">ステータスコードは200でも、レスポンスはカテゴリの配列にならない</span>) に注意してください。

一方で、次のように `categories` に **明示的に型を与えると**、`await` を忘れているときに **コンパイルエラーが発生して注意喚起してくれること** (問題箇所が把握しやすいこと、問題を早期発見できること) を確認してください。

```ts{.numberLines caption="api/categories/route.ts (awaitを付け忘れ・型を明示)"}
import { prisma } from "@/lib/prisma";
import { NextResponse, NextRequest } from "next/server";
import type { Category } from "@/generated/prisma/client"; // ◀ 型をインポート

// [GET] /api/categories カテゴリ一覧の取得
export const GET = async (req: NextRequest) => {
  try {
    // ▼ 型を明示している
    const categories: Category[] = prisma.category.findMany({
      orderBy: {
        createdAt: "desc", // 降順 (新しい順)
      },
    });
    return NextResponse.json(categories);
  } catch (error) {
    console.error(error);
    return NextResponse.json(
      { error: "カテゴリの取得に失敗しました" },
      { status: 500 }, // 500: Internal Server Error
    );
  }
};
```

この例のように <span class="masked">「型」を明示するような堅牢なコード</span> を記述することで、結果として効率的に開発を進めることができます。**可読性を損なわない範囲で「型」を明示**するようにしてください。

#### 演習 (<i class="fa-solid fa-stopwatch"></i>10分)

次のように意図的にエラーを発生させるコード (**第12行目**) を追加してください。そのうえで、**httpYac** から HTTPリクエスト を送信し、そのレスポンスがどのようになるか (**ステータスコード**や**レスポンスのボディ**がどのようになるか) を確認してください。

また、VSCodeのターミナルのログも確認してください。

```ts{.numberLines caption="api/categories/route.ts (意図的にエラーを発生)"}
import { prisma } from "@/lib/prisma";
import { NextResponse, NextRequest } from "next/server";
import type { Category } from "@/generated/prisma/client"; 

export const GET = async (req: NextRequest) => {
  try {
    const categories: Category[] = await prisma.category.findMany({
      orderBy: {
        createdAt: "desc",
      },
    });
    throw new Error("意図的にエラーを発生させる!!!"); // ◀ 追加
    return NextResponse.json(categories);
  } catch (error) {
    console.error(error);
    return NextResponse.json(
      { error: "カテゴリの取得に失敗しました" },
      { status: 500 } // 500: Internal Server Error
    );
  }
};
```

- 例外処理 `try ~ catch` の概念については [プログラミング1](https://takeshiwada1980.github.io/Programming1-2024/lecture28.html#例外処理) で学習済みです。理解に不安がある場合は、生成AIなどを利用して概要を理解してください。

::: prompts
- TypeScriptにおける例外処理について解説してください。特に `try`、`catch`、`throw` のキーワードと使い方について解説してください。
:::

#### 演習 (<i class="fa-solid fa-stopwatch"></i>15分)

先ほど追加した `throw new Error(...)` を削除し、正常にカテゴリ一覧を取得できる状態に戻してください。

**api/categories/route.ts** について、HTTPリクエストを正常に処理できた場合の「戻り値 (=`NextResponse`)」を、次のように変更したとき、レスポンスの「ステータスコード」と「レスポンスのボディ」がどのように変化するか (あるいは変化しないのか) を **httpYac** から確認してください。


```ts{.numberLines caption="変更前"}
return NextResponse.json(categories);
```

また、**各変更に「どのような意味があるか (あるいは意味がないか)」** についても、生成AIを利用して考察してみてください。

::: prompts
- Next.js (App Router) の Route Handlers の戻り値として `return NextResponse.json(categories);` を `return NextResponse.json(categories, { status: 200 });` に書き換えることには、どのような意味や意図があると考えられますか。
:::

---

**変更1** : `NextResponse.json` メソッドの**第2引数**に「**ステータスコード「200」**」を明示的に与える。

```ts{.numberLines caption="変更1"}
return NextResponse.json(categories, { status: 200 });
```

---

**変更2** : `NextResponse.json` メソッドの **第1引数** を次のように変更する。

```ts{.numberLines caption="変更2a"}
return NextResponse.json({ contents: categories });
```

```ts{.numberLines caption="変更2b"}
return NextResponse.json({
  isSuccess: true,
  contents: categories,
});
```

#### EX演習 (宿題: <i class="fa-solid fa-stopwatch"></i>20分)

`prisma.category.findMany` の **第1引数** に与えるオブジェクトを次のように変更すると、`categories` に格納されるデータがどのように変わるかを確認してください (httpYacでレスポンスのボディを確認してください)。

なお、ここでは `categories: Category[] = ...` のように型を指定するとコンパイルエラーになるので注意してください。

```ts{.numberLines caption="selectプロパティの追加1"}
const categories = await prisma.category.findMany({
  select: {
    id: true,
    name: true,
  },
  orderBy: {
    createdAt: "desc",
  },
});
```

```ts{.numberLines caption="selectプロパティの追加2"}
const categories = await prisma.category.findMany({
  select: {
    id: true,
    name: true,
    posts: {
      select: {
        post: {
          select: {
            id: true,
            title: true,
          },
        },
      },
    },
  },
  orderBy: {
    createdAt: "desc",
  },
});
```

```ts{.numberLines caption="_countプロパティの追加"}
const categories = await prisma.category.findMany({
  select: {
    id: true,
    name: true,
    _count: {
      select: {
        posts: true,
      },
    },
  },
  orderBy: {
    createdAt: "desc",
  },
});
```

::: prompts
- Next.js において Prisma を使ってバックエンド開発をしています。**schema.prisma** は次のようになっています。 \
  ～ (ここに **schema.prisma** を貼付け) ～ \
  次のように PrismaClient の `findMany` メソッドを実行すると、`categories` にはどのような値が得られますか。特に、メソッド引数の `select` と `_count` の意味について解説してください。
:::

:::: {.note .type-caution}
**演習を完了したら...**

演習に取り組んだ後は **"/api/categories"** の **レスポンスボディが以下の形式になるように、一旦、戻しておいてください**。次回講義では、この形式のレスポンスであることを前提にフロントエンドを実装します。

```json{.numberLines caption="/api/categories の GETレスポンスのボディ"}
[
  {
    "id": "db450dc7-a73b-4311-8b70-3af652efd144",
    "name": "カテゴリ4",
    "createdAt": "2024-12-08T12:00:42.713Z",
    "updatedAt": "2024-12-08T12:00:42.713Z"
  },
  {
    "id": "412b3199-5ae1-45eb-a224-8f53ba3790d0",
    "name": "カテゴリ3",
    "createdAt": "2024-12-08T12:00:42.707Z",
    "updatedAt": "2024-12-08T12:00:42.707Z"
  },
  // ...略...
  {
    "id": "ad28ee69-359f-4d66-aaea-1680c97347b8",
    "name": "カテゴリ1",
    "createdAt": "2024-12-08T12:00:42.695Z",
    "updatedAt": "2024-12-08T12:00:42.695Z"
  }
]
```

カスタマイズしたコードは削除せずに **コメントアウトして残しておくことをお勧めします**。あとの授業のなかで、ブログアプリをカスタマイズ・拡張してもらう課題の出題があります。
::::


### カテゴリを追加するウェブAPIの実装

**カテゴリを追加 (新規作成) するウェブAPI**を実装します。

このAPIは、将来的に (次々回以降の講義で) <span class="masked">管理者でログインしている場合のみ受理される</span> ように拡張していくので、エンドポイントを `/api/admin/categories` のように設計したいと思います。また、リソースの追加処理に相当するので HTTP Method の <span class="masked">POST</span> に対応させるように実装します。

次の位置に **route.ts** を新規作成してください。

```
📂 src/
└─ 📂 app/
    └─ 📂 api/
        ├─ 📂 categories/
        │   └─ route.ts ( GET 作成済み )
        └─ 📂 admin/
            └─ 📂 categories/
                └─ route.ts ◀◀◀ 新規作成
```

次のプログラムを **route.ts** に貼り付けてください。コードの解説は後回しにします。

```ts{.numberLines caption="api/admin/categories/route.ts (カテゴリの追加)"}
import { prisma } from "@/lib/prisma";
import { NextResponse, NextRequest } from "next/server";
import { Category } from "@/generated/prisma/client";

type RequestBody = {
  name: string;
};

export const POST = async (req: NextRequest) => {
  try {
    const { name }: RequestBody = await req.json();
    const category: Category = await prisma.category.create({
      data: {
        name,
      },
    });
    return NextResponse.json(category);
  } catch (error) {
    console.error(error);
    return NextResponse.json(
      { error: "カテゴリの作成に失敗しました" },
      { status: 500 },
    );
  }
};
```

開発モード (`npm run dev`) でアプリを起動して、以下のように **httpYac** からAPIをテストしてください。この APIは、**リソース (カテゴリ) を追加するもの** なので、HTTP Method を「**POST**」にしていることに注意してください。また、エンドポイントのパスに `admin` を含めている点にも注意してください。

さらに、**HTTPリクエストのボディ (Body)** に、新規作成するカテゴリの **名前** (`name`) をJSON形式で与えていることに注目してください。

```text{.numberLines caption="devtools/httpyac/LocalApi.http"}
# [Ctrl]+[Alt]+[R] で各セクションを実行

### カテゴリ一覧の取得
GET http://localhost:3000/api/categories

### カテゴリの作成
POST http://localhost:3000/api/admin/categories
Content-Type: application/json

{
  "name": "カテゴリ5"
}
```

なお、既存のカテゴリの名前 (＝例えば、シーディングで挿入した「カテゴリ1」など) をボディに設定してリクエストを送信すると <span class="masked">Unique constraint failed on the fields: (`name`)</span> というエラーで失敗します (その原理で、**同じリクエストを2回送信したときにも失敗します**)。これは **schema.prisma** の **第31行目** で `@unique` (ユニーク制約 (値の重複を許可しない制約)) を与えているためです。

::: prompts
- Prisma の `schema.prisma` で `name String @unique` のようにカラムを設定しています。このカラムに適用される制約について解説してください。
:::

つづいて、Prisma Studio を起動して (`npx prisma studio --url "file://./dev.db"`を実行して) **カテゴリテーブルにレコードが追加されていること**を確認してください。あるいは `/api/categories` に <span class="masked">GETリクエスト</span> を送って、そのレスポンスから <span class="masked">カテゴリが正常に追加されていること</span> を確認してください。

<!-- 図更新待ち: prisma_06.png。再撮影: httpYac で name がカテゴリ5の POST を1回送信した後、Studio の Category を再読込してカテゴリ5の追加を写す。削除・更新演習を行なう前に撮影する。 -->
![img](figs/08/prisma_06.png)

:::: {.note .type-tips}
**VSCode: ターミナルの追加と切り替え**

VSCodeでは、下図のように「**＋**」ボタンを押下するとターミナル (セッション) を追加することができます。そして、1個目のターミナルで `npm run dev` を実行して、2個目のターミナルで `npx prisma studio --url "file://./dev.db"` を実行するような使い方ができます。

<!-- 図更新待ち: vscode_13.png。再撮影: VSCode のターミナル追加の＋ボタンと切替一覧を写す。1つで npm run dev、別の1つで npx prisma studio --url "file://./dev.db" を実行していることを示す。 -->
![img](figs/08/vscode_13.png)

::::

#### 演習

- HTTPリクエストのボディを以下のように設定して POST したとき、レスポンスがどのようになるかを httpYac を利用して確認してください。

```json{caption="nameプロパティがない"}
{
  "title": "カテゴリ9"
}
```

- HTTPリクエストのボディを以下のように設定して POST したとき、どのようなレスポンスになるかを httpYac を利用して確認してください。

```json{caption="想定外のプロパティ age を含む"}
{
  "age": 20,
  "name": "カテゴリ9"
}
```

- HTTP Method を「**POST**」から「**GET**」に切り替えて `/api/admin/categories` にリクエストすると、どのようなレスポンスになるか (特に、どのようなステータスコードになるか) を httpYac を利用して確認してください。

### カテゴリを追加するウェブAPIの実装 (コードの解説)

解説のためにコードを再掲します。

```ts{.numberLines caption="api/admin/categories/route.ts (カテゴリの追加・再掲)"}
import { prisma } from "@/lib/prisma";
import { NextResponse, NextRequest } from "next/server";
import { Category } from "@/generated/prisma/client";

type RequestBody = {
  name: string;
};

export const POST = async (req: NextRequest) => {
  try {
    const { name }: RequestBody = await req.json();
    const category: Category = await prisma.category.create({
      data: {
        name,
      },
    });
    return NextResponse.json(category);
  } catch (error) {
    console.error(error);
    return NextResponse.json(
      { error: "カテゴリの作成に失敗しました" },
      { status: 500 },
    );
  }
};
```

**第05行目** から **第07行目** で、HTTPリクエストの **ボディ** として受け取るオブジェクトの型を `RequestBody` として定義しています。

そして、**第11行目** で、実際にリクエストのボディから `name` の値を取得しています。この取得に際しては、TypeScript (JavaScript) の **分割代入** というテクニックが使われています (分割代入については生成AIを利用して理解しておいてください)。**第11行目** の処理を分割代入を使わずに分解して書けば、以下のようになります。

```ts{.numberLines caption="api/admin/categories/route.ts (抜粋)" startFrom="11" }
const requestBody : RequestBody = await req.json();
const name = requestBody.name;
```

なお、`req.json` メソッドも非同期なので `await` を忘れないようにしてください。

::: prompts
- TypeScript (JavaScript) における `const { id, name } = user` のような「分割代入」について解説してください。

- TypeScript (JavaScript) の「分割代入」には、どのようなメリットとデメリットがありますか。
:::

**第12行目** から **第15行目** では、PrismaClient の `create` というメソッドを使ってカテゴリを追加しています。`create` メソッドでは、実際に追加されたレコード (単体のカテゴリ) が戻り値となります (厳密には、`create` メソッドの戻り値を `await` した戻り値がレコードになります)。そして、その値をそのまま **第17行目** でHTTPレスポンスのボディに設定しています。

#### 定着確認

- NextRequest のインスタンス req から、JSON 形式のリクエストボディを読み取るには、await req.json() と await req.text() のどちらを使うか答えよ。
    - **答え**: <span class="masked">await req.json()</span>
- Prisma のスキーマで name に @unique を指定した場合、同じ name を持つカテゴリを複数登録できるか答えよ。
    - **答え**: <span class="masked">登録できない</span>

### カテゴリを削除するウェブAPIの実装

`api/admin/categories/[id]` のようなエンドポイントに、**カテゴリを削除するAPI** を実装します。このAPIも管理者だけが実行できるように拡張する予定なので、次のように `admin` を含むパスに配置します。

```
📂 src/
└─ 📂 app/
    └─ 📂 api/
        ├─ 📂 categories/
        │   └─ route.ts ( GET 作成済み )
        └─ 📂 admin/
            └─ 📂 categories/
                ├─ route.ts ( POST 作成済み )
                └─ 📂 [id]/
                    └─ route.ts ◀ 新規作成
```

[前回講義](lecture07.html#投稿記事の詳細を表示する機能の実装)で解説したように、Next.js において `[id]` のような角括弧で囲んだ表記は **パラメータプレースホルダ** といい、そこには動的に値が入ることを意味します。例えば、削除したいカテゴリの `id` が `24f932b8-...-569f07ba16a7` の場合、具体的なエンドポイントは次のようになります。

- `/api/admin/categories/24f932b8-...-569f07ba16a7`

**route.ts** に次のプログラムを貼付けて保存してください。

```ts{.numberLines caption="api/admin/categories/[id]/route.ts (カテゴリの削除)"}
import { prisma } from "@/lib/prisma";
import { NextResponse, NextRequest } from "next/server";
import { Category } from "@/generated/prisma/client";

type RouteParams = {
  params: Promise<{
    id: string;
  }>;
};

export const DELETE = async (req: NextRequest, routeParams: RouteParams) => {
  try {
    const { id } = await routeParams.params;
    const category: Category = await prisma.category.delete({ where: { id } });
    return NextResponse.json({ msg: `「${category.name}」を削除しました。` });
  } catch (error) {
    console.error(error);
    return NextResponse.json(
      { error: "カテゴリの削除に失敗しました" },
      { status: 500 },
    );
  }
};
```

URLパスのパラメータプレースホルダ `[id]` で与えられる値は、**第05行目**の `RouteParams` の型定義、**第11行目** の `DELETE` 関数定義の「**第2引数**」、**第13行目** の `const { id } = await routeParams.params` によって取得できます。例えば、`/api/admin/categories/aaa` というエンドポイントにリクエストがあれば、**第13行目** の `id` には `"aaa"` という文字列が代入されます。

削除処理は **第14行目** にある `prisma.category.delete()` メソッドにより実行されます。このメソッドは、**指定された条件に一致する「単一のレコード」を削除する機能** を持っています。

:::: {.note .type-tips}
**deleteメソッドに対する条件の与え方**

deleteメソッドには、引数を使って「削除対象を指定する条件」を与えます。例えば、`"c-1234"` という `id` のレコード (カテゴリ) を削除したいときは、次のように引数を指定します。

```ts{.numberLines caption="deleteメソッドの引数の指定の説明1"}
prisma.category.delete({ where: { id: "c-1234" } });
```

この処理は、`id` という変数を使って次のようにも書けます。

```ts{.numberLines caption="deleteメソッドの引数の指定の説明2"}
const id = "c-1234";
prisma.category.delete({ where: { id: id } });
```

TypeScript (JavaScript) では、オブジェクトの「**プロパティ名**」と「**値の変数名**」が同じ場合、省略記法を使うことができます。つまり、`id: id` を、単に `id` と書くことができます (省略表記が利用できます)。これを適用すれば、先のコードは、次のように記述することができます。

```ts{.numberLines caption="deleteメソッドの引数の指定の説明3"}
const id = "c-1234";
prisma.category.delete({ where: { id } });
```

慣れるまでは非常に分かりづらいと思いますが、実務では頻繁に利用される記法なので覚えておいてください。**第14行目** は、この略表記を使って記述されています。

なお、このような記法を <span class="masked">オブジェクトリテラルのプロパティ省略記法 (Property Shorthand)</span> といいます。
::::

なお、`delete` メソッドは削除に成功したとき、当該のレコードを戻り値とします。**第15行目** では、その戻り値を利用して、`「カテゴリ5」を削除しました。` のような HTTP レスポンスを返すようにしています。

---

ファイルの編集が完了したら開発モードでアプリを起動して、**httpYac** からテストを実行してください。HTTP Method を「**DELETE**」とします。

エンドポイントの `[id]` の部分 (＝削除したいカテゴリのID `@category_id`) については、Prisma Studio から調べて設定してください。

```text{.numberLines caption="devtools/httpyac/LocalApi.http"}
# [Ctrl]+[Alt]+[R] で各セクションを実行

### カテゴリ一覧の取得
GET http://localhost:3000/api/categories

### カテゴリの作成
POST http://localhost:3000/api/admin/categories
Content-Type: application/json

{
  "name": "カテゴリ5"
}

### カテゴリの削除
@category_id = 46562fea-edf7-4d72-9ac3-8add07b38260
DELETE http://localhost:3000/api/admin/categories/{{category_id}}
```


存在しない `id` をエンドポイントに指定した場合、どのようなレスポンスとなるか確認しておいてください。

### カテゴリを編集するウェブAPIの実装

カテゴリの **名前を変更 (更新) するためのウェブAPI** を実装します。具体的には、次のようなエンドポイントに対して、新しい名前の情報を持ったボディを「**PUTリクエスト**」で送信することで、これを実現します。

- `/api/admin/categories/24f932b8-...-569f07ba16a7`

既に気づいたかもしれませんが、このエンドポイントは <span class="masked">DELETEメソッドと共通</span> になります。**route.ts** には複数のメソッドを含めることが可能なので **api/admin/categories/[id]/route.ts** を次のように編集してください。

```ts{.numberLines caption="api/admin/categories/[id]/route.ts (PUT関数の追加)"}
import { prisma } from "@/lib/prisma";
import { NextResponse, NextRequest } from "next/server";
import { Category } from "@/generated/prisma/client";

type RouteParams = {
  params: Promise<{
    id: string;
  }>;
};

// ▼▼▼ 追加: ここから ▼▼▼
type RequestBody = {
  name: string;
};

export const PUT = async (req: NextRequest, routeParams: RouteParams) => {
  try {
    const { id } = await routeParams.params;
    const { name }: RequestBody = await req.json();
    const category: Category = await prisma.category.update({
      where: { id },
      data: { name },
    });
    return NextResponse.json(category);
  } catch (error) {
    console.error(error);
    return NextResponse.json(
      { error: "カテゴリの名前変更に失敗しました" },
      { status: 500 },
    );
  }
};
// ▲▲▲ 追加: ここまで ▲▲▲

export const DELETE = async (req: NextRequest, routeParams: RouteParams) => {
  try {
    const { id } = await routeParams.params;
    const category: Category = await prisma.category.delete({ where: { id } });
    return NextResponse.json({ msg: `「${category.name}」を削除しました。` });
  } catch (error) {
    console.error(error);
    return NextResponse.json(
      { error: "カテゴリの削除に失敗しました" },
      { status: 500 },
    );
  }
};
```

**第20行目** の `update` メソッドでは、引数に与えるオブジェクトの `where` プロパティで「**更新対象のレコードを指定**」し、`data` プロパティで「**更新する値 (上書きする値)**」を指定しています。

ここでも、先と同じく `{id: id}` を `{ id }` のように略表記するテクニック、`{ name: name }` を `{ name }` のように略表記するテクニックが使用されています。

ファイルの編集が完了したら開発モードでアプリを起動して、**httpYac** でテストしてください。

```text{.numberLines caption="devtools/httpyac/LocalApi.http"}
# [Ctrl]+[Alt]+[R] で各セクションを実行

### カテゴリ一覧の取得
GET http://localhost:3000/api/categories

### カテゴリの作成
POST http://localhost:3000/api/admin/categories
Content-Type: application/json

{
  "name": "カテゴリ6"
}

### カテゴリの削除
@category_id = 46562fea-edf7-4d72-9ac3-8add07b38260
DELETE http://localhost:3000/api/admin/categories/{{category_id}}

### カテゴリの名前を変更
@category_id = 05400979-05c1-4c14-a477-6ed54013a963
PUT http://localhost:3000/api/admin/categories/{{category_id}}
Content-Type: application/json

{
  "name": "カテゴリA"
}
```


#### 定着確認

- Prisma の update メソッドで、更新対象の条件を指定するプロパティ名と、更新する値を指定するプロパティ名をそれぞれ答えよ。
    - **答え**: <span class="masked">更新対象の条件は where、更新する値は data</span>
- カテゴリの更新と削除で同じ URL を使う場合、処理を区別するために何を変えるか答えよ。
    - **答え**: <span class="masked">HTTP Method (更新は PUT、削除は DELETE)</span>

## 次回の授業

次回の授業では、投稿記事関連のウェブAPIの設計と実装をおこないます。また、フロントエンドから、それらAPIを利用する画面の実装も行ないます。