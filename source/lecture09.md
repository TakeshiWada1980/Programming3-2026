---
var:
  header-title: "2026-3I プログラミング3 第09回 講義資料"
  header-date: "2026年12月11日（金）1時限"
---

# 第09回 3I-プログラミング3

## 連絡・概要

- 次回は、小テストはありません。

### ここまでの授業の流れ

第06回で「ブログアプリ」の開発環境を構築し、投稿表示の基本画面を作成し、第07回ではトップページと記事詳細ページを microCMS の API に接続しました。

また、前回の第08回では「ブログアプリ」のバックエンド開発として、以下の表のように投稿記事の「**カテゴリ**」の **CRUD に関連するウェブ API の設計と実装**を行ないました。

|エンドポイント|HTTP<br>Method|API の処理|管理者<br>権限|リクエスト<br>ボディ|
|---|:---:|---|---|:---:|
|/api/categories|GET|カテゴリの一覧を取得する [*][category-get]| | |
|/api/admin/categories|POST|カテゴリを追加する [*][category-post]|必要 (未実装)|必要|
|/api/admin/categories/[id]|PUT|カテゴリの名前を変更する [*][category-put]|必要 (未実装)|必要|
|/api/admin/categories/[id]|DELETE|カテゴリを削除する [*][category-delete]|必要 (未実装)| |


[category-get]: lecture08.html#カテゴリの一覧を取得するウェブapiの実装
[category-post]: lecture08.html#カテゴリを追加するウェブapiの実装
[category-delete]: lecture08.html#カテゴリを削除するウェブapiの実装
[category-put]: lecture08.html#カテゴリを編集するウェブapiの実装

各 API の実装では、O/R Mapper である **PrismaClient** を通して <span class="masked">リレーショナルデータベース (RDB) に対するCRUD操作</span> について学びました。

::: {.balloon .char-01 .face-05 .tone-blue}
現状では RDB として <u>SQLite</u> を使用していますが、以降の講義で [Supabase](https://www.google.com/search?q=Supabaseとは) の <u>PostgreSQL</u> に切り替える予定です。
:::

今回講義 (宿題を含む) では「**投稿記事**」に関連するウェブAPIの実装と、各APIと連携するフロントエンド開発 (＝**編集用のフォームを含む画面の実装**) について解説していきます。

## 投稿記事に関連するウェブAPIの実装

「**投稿記事**」に関連する CRUD 操作のインターフェイスとして、次のようなウェブAPIを実装していきます。

|エンドポイント|HTTP<br>Method|API の処理|管理者<br>権限|リクエスト<br>ボディ|
|---|:---:|---|:---:|:---:|
|/api/posts|GET|投稿記事の一覧を取得する| | |
|/api/posts/[id]|GET|投稿記事 (単体) を取得する| | |
|/api/admin/posts|POST|投稿記事を追加する|必要|必要|
|/api/admin/posts/[id]|PUT|投稿記事の内容を変更 (編集) する|必要|必要|
|/api/admin/posts/[id]|DELETE|投稿記事を削除する|必要| |

投稿記事については、`id` を指定して <span class="masked">投稿記事 (単体) を取得</span> するAPI (GET Method 対応) も実装していきます。表の「管理者権限」は設計上の要件です。認証・アクセス制御は次回以降に扱います。

### 準備

足並みを揃えるために、プロジェクトフォルダのルートで次のコマンドを実行し、データベースのレコードを初期化 (シーディングを再実行) してください。これにより、**Post** テーブルに 4 件、**Category** テーブルに 4 件、**PostCategory** テーブルに 7 件のレコードが存在する状態になるはずです。

```bash
npx prisma db seed
```

**注意** シーディングを再実行すると、既存の投稿・カテゴリ・関連のレコードが入れ替わり、UUID も振り直されます。リクエスト例の ID は、各自の `GET /api/posts` や `GET /api/categories` のレスポンスから取得してください。

::: {.balloon .char-01 .face-05 .tone-blue}

データベース (各テーブル) の内容は、次のコマンドで Prisma Studio を起動し、そこから確認することができました。

```bash
npx prisma studio --url "file://./dev.db"
```

以下のように、**Post** テーブルに 4 件のレコードがあることを確認してください。もし「投稿2」までしか存在しない場合は、前回講義の [演習](lecture08.html#演習-15分) を飛ばしている可能性があります。

![img](figs/09/table_01.png)


演習を飛ばしている場合は **prisma/seed.ts** を [こちら](https://github.com/TakeshiWada1980/Programming3-2026/tree/main/docs/codes/08/code01.ts) に差し替えて、再度、シーディングを実行してください。

:::

### 投稿記事の一覧を取得するウェブAPIの実装

はじめに、**GET Method** に対応した **投稿記事の「一覧」を取得するためのエンドポイント** ( `/api/posts` ) を実装していきます。基本的には前回講義で実装した[カテゴリの一覧の取得](lecture08.html#カテゴリの一覧を取得するウェブapiの実装)と同じ構造となります。

`src/app/api/posts/route.ts` を新規作成して、次のプログラムを貼付けてください。また、プログラムを読み解いてください。

```ts{.numberLines caption="src/app/api/posts/route.ts (投稿記事の「一覧」の取得)"}
import { prisma } from "@/lib/prisma";
import { NextResponse, NextRequest } from "next/server";
import type { Post } from "@/generated/prisma/client";

export const GET = async (req: NextRequest) => {
  try {
    const posts: Post[] = await prisma.post.findMany({
      orderBy: {
        createdAt: "desc",
      },
    });
    return NextResponse.json(posts);
  } catch (error) {
    console.error(error);
    return NextResponse.json(
      { error: "投稿記事の一覧の取得に失敗しました" },
      { status: 500 },
    );
  }
};
```

[httpYac](lecture07.html#apiの利用テスト) を使って `/api/posts` にGETリクエストを送って、次のような <u>「**id**」「**title**」「**content**」「**coverImageURL**」「**createdAt**」「**updatedAt**」を属性に持ったオブジェクトの配列 (JSON形式)</u> がレスポンスとして得られることを確認してください。

```text{.numberLines caption="devtools/httpyac/LocalApi.http (抜粋)"}
### 投稿記事一覧の取得
GET http://localhost:3000/api/posts
```

4 件の投稿が JSON 形式でレスポンスされることを確認してください。以下は先頭と末尾の投稿を抜き出した例です。ID や日時は、実行した環境で取得した値になります。

```json{.numberLines caption="GET /api/posts のレスポンス (一部抜粋)"}
[
  {
    "id": "d6993236-ac1c-40cf-a4af-7ff405b7e96f",
    "title": "投稿4",
    "content": "投稿4の本文。<br/>投稿4の本文。投稿4の本文。",
    "coverImageURL": "https://...",
    "createdAt": "2024-12-05T05:58:44.095Z",
    "updatedAt": "2024-12-05T05:58:44.095Z"
  },
  {
    "id": "18cd63c0-d364-4c29-9e92-fa68b8d65cfc",
    "title": "投稿1",
    "content": "投稿1の本文。<br/>投稿1の本文。投稿1の本文。",
    "coverImageURL": "https://...",
    "createdAt": "2024-12-05T05:58:44.073Z",
    "updatedAt": "2024-12-05T05:58:44.073Z"
  }
]
```

:::{.note .type-caution}
**注意**

microCMS の `/api/posts` のレスポンスは、次のような構造の JSON でした。構造の違いに注意してください。

```json{.numberLines caption="microCMS の /api/posts のレスポンス例"}
{
  "contents": [
    {
      "id": "3x24sup0aq26",
      "createdAt": "2024-11-14T09:34:17.968Z",
      "updatedAt": "2024-11-14T09:43:00.987Z",
      "publishedAt": "2024-11-14T09:34:17.968Z",
      "revisedAt": "2024-11-14T09:43:00.987Z",
      "title": "投稿1",
      "content": "<p>春はあけぼの...",
      "coverImage": {
        "url": "https://images.microcms-assets.io/...",
        "height": 768,
        "width": 1365
      }
    }
  ],
  "totalCount": 1,
  "offset": 0,
  "limit": 10
}
```

- microCMS は投稿記事の配列を `contents` プロパティに入れて返します。
- ここで実装した `GET /api/posts` は投稿記事の配列を直接返します。
:::

ところで、このレスポンスを利用して以下のような画面 (＝投稿記事の一覧表示の画面 / トップページ) を構成しようとすると <span class="masked">「カテゴリ」に関する情報が不足していること</span> に気づけたでしょうか。

::: {.balloon .char-01 .face-05 .tone-blue}
httpYac を使って `/api/posts` から取得した情報 (JSON) のなかに、現状では「カテゴリ」に関する情報が存在しないことを確認してください。
:::


また、`coverImageURL` と `updatedAt` が、冗長な情報 (記事一覧を表示する際には不必要な情報) であることに気づけたでしょうか。

![img](figs/06/app_09.png)

上図は第06回で作成した記事一覧の表示例です。

RDB では、情報を **正規化** して格納している関係上、投稿記事テーブル ( **Post** ) **だけ**を参照しても <span class="masked">記事に紐づく「カテゴリ」の情報</span> を得ることは <u>**で・き・ま・せ・ん**</u>。


このようなとき、RDB では 中間テーブルを介した **テーブルの結合操作** というものが必要となってきます。SQL 文では `JOIN` というキーワードでテーブルの結合処理をします。

:::prompts

- リレーショナルデータベースにおいてテーブルの結合 (JOIN) は、どのようなときに必要となりますか。投稿記事とカテゴリが「多対多」の関係になっているブログデータを扱う場合を例に考えてみてください。
:::

しかし、このブログアプリ開発では、ORM である Prisma を利用しているため、( `JOIN` を使った SQL文 を記述することなく) 比較的簡単に **投稿記事に紐づくカテゴリ情報の取得が可能** となります🙌。

::: {.balloon .char-01 .face-02 .tone-yellow}
具体的には **src/app/api/posts/route.ts** の **第07行目** にある `findMany` メソッドの第1引数に「**selectオプション**」を追加することによって、投稿記事に紐づくカテゴリ情報の取得が可能になります。
:::

実際に、次のように `findMany` の「第1引数」を変更してみてください。そして、投稿記事の情報 ( `coverImageURL` と `updatedAt` を除いたもの) に加えて、<span class="masked">それに紐づけられたカテゴリの「id」と「name」</span> がレスポンスとして返ってくることを httpYac を使って確認してください。

```ts{.numberLines startFrom="7" caption="src/app/api/posts/route.ts (findManyの引数を変更) 抜粋"}
const posts = await prisma.post.findMany({ // ◀ 推論を利用して posts の型を決定
  select: {
    id: true,
    title: true,
    content: true,
    createdAt: true,
    categories: {
      select: {
        category: {
          select: {
            id: true,
            name: true,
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

なお、上記のように第1引数を変更したときは、`findMany`メソッドの「戻り値」に **カテゴリの情報が含まれるようになる** ため、**第07行目** の `const posts: Post[] = ...` を `const posts = ...` のように変更してください。

すなわち <span class="masked">「型推論」を利用して posts の型を決定する</span> ようにしてください。`posts: Post[]` のままでは、`select` で省いたフィールドが型に必要なためエラーになります。また、使わなくなった `Post` のインポートも削除しておいてください。

<div class="note type-senior">
**中級者向け: 型推論を使用せずに select を指定したときの「型」を明示したい**

`findMany` の引数に `select` を含むオブジェクトを指定するとき、型推論を使わずに `posts` に対して明示的に型を指定したいときは[こちら](https://github.com/TakeshiWada1980/Programming3-2026/tree/main/docs/codes/09/code01.ts) のようにしてください。

なお、これは中級以上の内容になってくるので、無理に利用する必要はありません。
</div>

**httpYac** を使って、`/api/posts` のレスポンスのボディが、次のような内容になっていること (＝<span class="masked">投稿記事に紐づくカテゴリの「id」と「name」も取得できること</span>) を確認してください。

```json{.numberLines caption="select を指定したときの /api/posts のレスポンス (一部抜粋)"}
[
  {
    "id": "d6993236-ac1c-40cf-a4af-7ff405b7e96f",
    "title": "投稿4",
    "content": "投稿4の本文。<br/>投稿4の本文。投稿4の本文。",
    "createdAt": "2024-12-05T05:58:44.095Z",
    "categories": []
  },
  {
    "id": "18cd63c0-d364-4c29-9e92-fa68b8d65cfc",
    "title": "投稿1",
    "content": "投稿1の本文。<br/>投稿1の本文。投稿1の本文。",
    "createdAt": "2024-12-05T05:58:44.073Z",
    "categories": [
      {
        "category": {
          "id": "f5ee7b9c-ee8e-466e-aafc-6aa112005d5a",
          "name": "カテゴリ1"
        }
      },
      {
        "category": {
          "id": "d3e10601-3cfa-48f3-9ede-886647a1063b",
          "name": "カテゴリ2"
        }
      }
    ]
  }
]
```

#### 補足: selectプロパティに関する解説 1

PrismaClient の **findManyメソッド** や **findUniqueメソッド** (＝レコード単体の取得に使用) の引数に設定可能な `select` プロパティは、SQL文の `SELECT` に相当するもので、戻り値に得たい <span class="masked">カラム (属性)</span> を選択 (指定) するために使用します。

`findMany`/`findUnique` の第1引数として与えるオブジェクトに `select` プロパティを含めなければ <span class="masked">そのテーブルが持っている全てのカラム (列)</span> が戻り値となります。

::: {.balloon .char-01 .face-05 .tone-blue}
例えば `prisma.post.findMany` メソッドにおいて、`select` を指定しなければ「id」「title」「content」「coverImageURL」「createdAt」「updatedAt」の **6個のプロパティを持ったオブジェクトの配列** が「戻り値」となります。
:::

一方で、メソッドの引数に `select: { id: true, title: true, content: true }` を与えれば、「id」「title」「content」の **3つだけのプロパティを持ったオブジェクト (単体/配列)** が「戻り値」となります。

ここで <span class="masked">「そのテーブルが持つすべてのカラム (列)とは何か？」</span> ということについて正しく理解しておく必要があります。[前回講義](lecture08.html#schema.prisma-の編集) では `prisma/schema.prisma` というファイルで、各テーブルのスキーマ (＝構造・型・制約) を次のように定義しました。

```text{.numberLines caption="prisma/schema.prisma (抜粋・再掲)"}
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

これらの定義を **ER図 (風)** に表現すると以下のようになります。

![img](figs/09/db_01.png)

- 図中の `updateAt` は `updatedAt` の誤記です。次節の図でも同様です。

::: {.balloon .char-01 .face-05 .tone-blue}
**ER図** (Entity Relationship Diagram) については、次年度に [データベース工学](https://takeshiwada1980.github.io/DB-2026/) で詳しく学びます。ここでは「RDBの設計図」と考えてください。

現時点では `schema.prisma` の記述と、上記に示したER図の対応関係が (なんとなく) 分かれば問題ありません。
:::

ER図のなかで **赤色で prisma と示したカラム**、具体的には、投稿記事テーブルの `categories` カラム、中間テーブルの `category` と `post` カラム、カテゴリテーブルの `posts` のカラムは **扱いに注意が必要** です。

これらのカラムは、**Prisma が O/R Mapper として内部的に使用する参照情報** (＝ユーザにオブジェクト指向的なデータアクセスを提供するための設定情報) であり、<span class="masked">実際の RDB のテーブルには存在しないカラム</span> となっています。

実際に SQLite の[コマンドラインツール](https://www.sqlite.org/download.html)である `sqlite3.exe` を使ってプロジェクトルートにある `dev.db` に接続して「投稿記事テーブル」のスキーマを確認すると (`.schema Post` コマンドを実行すると)、次のような結果になります。

```
sqlite> .schema Post
CREATE TABLE IF NOT EXISTS "Post" (
    "id" TEXT NOT NULL PRIMARY KEY,
    "title" TEXT NOT NULL,
    "content" TEXT NOT NULL,
    "coverImageURL" TEXT NOT NULL,
    "createdAt" DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    "updatedAt" DATETIME NOT NULL
);
```

この結果から **id** や **title** などのカラムは存在しますが、**categories** というカラムは「**存在しないこと**」が確認できます。紐づくカテゴリの情報を Prisma Client で取得するには、リレーションフィールドを `select` オプションまたは `include` オプションで指定します。

::: {.balloon .char-01 .face-05 .tone-blue}
**schema.prisma** に記述したフィールドのすべてが、実際の RDB のカラム (列) に対応するわけではありません。

`categories PostCategory[]` や `posts PostCategory[]`、`@relation(...)` 属性が付与されたフィールドなど、モデル間の関係を表すフィールド (**リレーションフィールド**) に対応するカラムは作成されません。
:::

#### 補足: selectプロパティに関する解説 2

`prisma.post.findMany` を使って、「Categoryテーブル」のなかの `id` と `name` の情報を同時に取得するためには、以下の ➊ → ➋ → ➌ のように**段階的にアプローチ**する必要があります。

![img](figs/09/db_02.png)

この ➊ → ➋ → ➌ のアプローチが、さきほどの `select` (**第13行目**から**第22行目**) に対応しています。

```ts{.numberLines startFrom="7" caption="src/app/api/posts/route.ts (findManyの引数を変更) 抜粋"}
const posts = await prisma.post.findMany({
  select: {
    id: true,
    title: true,
    content: true,
    createdAt: true,
    categories: { // ◀ ➊
      select: {
        category: { // ◀ ➋
          select: {
            id: true,    // ◀ ➌
            name: true,  // ◀ ➌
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

`select` オプションの指定は理解が難しいと思うので、生成AIなどのサポートを受けてください。

:::prompts
- ORM である Prisma の `findMany` の引数に設定可能な `select`、`include`、`_count` について丁寧に解説してください。投稿記事とカテゴリが「多対多」の関係になっているブログデータを扱う場合を例に解説してください。
- 上記以外に `findMany` メソッドでは、どのようなオプションが利用できますか。
:::

### 投稿記事を新規作成するウェブAPIの実装

投稿記事を**新規作成** (POST メソッドで記事を**新規投稿**) するためのウェブ API を実装していきます。

エンドポイントは `/api/admin/posts` として、以下のようなリクエストボディを受け付ける想定で設計します。投稿記事に「カテゴリを 1 個も設定しないこと」も許容し、その場合は `"categoryIds": []` のように **空配列** を与えるものとします。

```json{.numberLines caption="/api/admin/posts に対する POST リクエストのボディ例"}
{
  "title": "投稿X",
  "content": "投稿Xの本文。<br/>投稿Xの本文。投稿Xの本文。",
  "coverImageURL": "https://....",
  "categoryIds": [
    "d3e10601-3cfa-48f3-9ede-886647a1063b",
    "5a8d8365-e435-4ed4-a05e-34237c1b2ff0"
  ]
}
```

投稿記事の追加では、次のような点を考慮する必要があることから、前回講義の [カテゴリの追加](lecture08.html#カテゴリを追加するウェブapiの実装) よりも複雑な処理が必要となります。

1. リクエストボディのバリデーション (データ検証) の処理
2. **categoryIds** の要素に一致する ID のカテゴリが存在しない場合の処理
3. 中間テーブルにレコードを追加する処理

---

まず、「**1番目**」の**バリデーション**ですが、これは「カテゴリの追加」でも**本来は必要だった処理**になります。具体的には、リクエストボディについて、以下のような検証 (チェック) を行なう処理です。

- 必要なプロパティを持っているか？
- プロパティが期待する型であるか？
- 文字数制限 (例えば2文字以上32文字以内) が守られているか？
- URLとして適切な形式になっているか？

リクエストボディに対するバリデーション処理については、**紙面の都合で省略**します。余裕のある学生は、以下のプロンプトなどを参考にバリデーションを実装し、不正なデータを受け取った場合には `400 Bad Request` を返すようにしてみてください。

:::prompts
- Next.js 16 の App Router を用いて構築するウェブ API において、POST リクエストを受け取った際に、リクエストボディに対するバリデーションを実行し、データが所定の条件を満たさない場合には `400 Bad Request` を返すようにしたいです。初心者にも理解できるサンプルコードと、その処理内容についての解説を示してください。
:::

---

次に「**2番目** (categoryIds の要素に一致する ID のカテゴリが存在しない場合の処理) 」ですが、これは「**実在するカテゴリだけを投稿記事に紐づける**」あるいは <span class="masked">「実在しないカテゴリがあれば、エラーとしてリクエストを拒否する」</span> という設計が考えられますが、ここではリクエストを拒否する方針で設計します。

---

そして「**3番目**」は必須の処理となります。

以上を踏まえて、**src/app/api/admin/posts/route.ts** を作成し、次のコードを記述してください。

```ts{.numberLines caption="src/app/api/admin/posts/route.ts (投稿記事の追加)"}
import { prisma } from "@/lib/prisma";
import { NextResponse, NextRequest } from "next/server";
import type { Post } from "@/generated/prisma/client";

type RequestBody = {
  title: string;
  content: string;
  coverImageURL: string;
  categoryIds: string[];
};

export const POST = async (req: NextRequest) => {
  try {
    const requestBody: RequestBody = await req.json();

    // 分割代入
    const { title, content, coverImageURL, categoryIds } = requestBody;

    // categoryIds で指定されるカテゴリがDB上に存在するか確認
    const categories = await prisma.category.findMany({
      where: {
        id: {
          in: categoryIds,
        },
      },
    });
    if (categories.length !== categoryIds.length) {
      return NextResponse.json(
        { error: "指定されたカテゴリのいくつかが存在しません" },
        { status: 400 }, // 400: Bad Request
      );
    }

    // 投稿記事テーブルにレコードを追加
    const post: Post = await prisma.post.create({
      data: {
        title, // title: title の省略形であることに注意。以下も同様
        content,
        coverImageURL,
      },
    });

    // 中間テーブルにレコードを追加
    for (const categoryId of categoryIds) {
      await prisma.postCategory.create({
        data: {
          postId: post.id,
          categoryId: categoryId,
        },
      });
    }

    return NextResponse.json(post);
  } catch (error) {
    console.error(error);
    return NextResponse.json(
      { error: "投稿記事の作成に失敗しました" },
      { status: 500 },
    );
  }
};
```

**第05行目** から **第10行目** では、POSTリクエストの「ボディ」として想定される **JSONデータ** に適合する「型」を定義しています (他のAPIでも同じ型を使う場合は、別ファイルに型を定義してインポートするほうが望ましいです)。また、**第14行目** では、リクエストのボディ (＝<span class="masked">JSON形式の文字列</span>) を、JavaScriptオブジェクトに変換して `requestBody` に代入しています。

**第20行目** から **第32行目** では「**リクエストボディの categoryIds に含まれるIDのカテゴリが DB に存在するか**」を確認し、存在しないカテゴリがひとつでもあれば、処理を中断してステータスコード「[400](https://developer.mozilla.org/ja/docs/Web/HTTP/Status/400)」をレスポンスするようにしています。

ここでは `prisma.category.findMany` の引数を `where: {id: {in: categoryIds } }` とすることで「**categoryIds 配列の各要素に対応するカテゴリIDを一括検索する処理**」を実行しています。これにより、<span class="masked">forループなどの繰り返し処理を使用することなく</span> 一度の操作で複数のレコードを効率的に取得することができます。

そして、取得したレコード数と `categoryIds` の要素数を比較し、一致しない場合はステータスコード「400」を返しています。ここでは、`categoryIds` に同じ ID を重複して指定しないことを前提とします。

::: {.balloon .char-01 .face-05 .tone-blue}

次の **PrismaClientの処理** (TypeScriptプログラム) は、

```ts
prisma.category.findMany(
  {
    where: { id: { in: ["c-001","c-002","c-003"] }}
  }
);
```

次のような **SQL** と同等になります。

```sql
SELECT * FROM Category WHERE id IN ('c-001', 'c-002', 'c-003');
```
:::

**第44行目** から **第51行目** では、中間テーブル (**PostCategory**) に、投稿記事とカテゴリを紐づけるためのレコードを挿入しています。

各処理の概要が理解できたら、**httpYac** と **Prisma Studio** を利用してエンドポイント `/api/admin/posts` の動作確認を行なってください。この際、投稿が成功すると、ステータスコードは **200 OK** となり、レスポンスには作成した `Post` のレコードが含まれます。

また、あえて存在しないカテゴリ ID を含めて送信し、**400 Bad Request** とエラーメッセージが返ることも確認してください。

```text{.numberLines caption="devtools/httpyac/LocalApi.http (抜粋・例)"}
### 記事の投稿
POST http://localhost:3000/api/admin/posts
Content-Type: application/json

{
  "title": "投稿X",
  "content": "投稿Xの本文。<br/>投稿Xの本文。投稿Xの本文。",
  "coverImageURL": "https://w1980.blob.core.windows.net/pg3/cover-img-red.jpg",
  "categoryIds": [
    "d3e10601-3cfa-48f3-9ede-886647a1063b",
    "5a8d8365-e435-4ed4-a05e-34237c1b2ff0"
  ]
}
```

- <font color="deeppink"><b>注意</b></font>：`categoryIds` の UUID (上記の **第10行目** と **第11行目**) は、各自の `GET /api/categories` のレスポンスに含まれる `id` に置き換えてください。

#### 演習 (<i class="fa-solid fa-stopwatch"></i>10分)

次のような「**誤った書式のJSON文字列**」をボディに与え、**500 Internal Server Error** が返ることと、VS Code のターミナルにどのようなエラーメッセージが出力されるかを確認してください。

```json{.numberLines caption="書式に誤りのあるJSON: プロパティ名をダブルクォーテーションで囲んでいない"}
{
  title: "投稿X",
  content: "投稿Xの本文。<br/>投稿Xの本文。投稿Xの本文。",
  coverImageURL: "https://....",
  categoryIds: [
    "d3e10601-3cfa-48f3-9ede-886647a1063b",
    "5a8d8365-e435-4ed4-a05e-34237c1b2ff0"
  ]
}
```

```json{.numberLines caption="書式に誤りのあるJSON: 配列の末尾にカンマが付いている"}
{
  "title": "投稿X",
  "content": "投稿Xの本文。<br/>投稿Xの本文。投稿Xの本文。",
  "coverImageURL": "https://....",
  "categoryIds": [
    "d3e10601-3cfa-48f3-9ede-886647a1063b",
    "5a8d8365-e435-4ed4-a05e-34237c1b2ff0",
  ]
}
```


:::{.note .type-senior}

**中級者向け: より高度でエレガントな実装✨**

投稿記事とカテゴリを紐付ける「中間テーブルへのレコードの挿入」については、前回講義の[DBの初期データの作成](lecture08.html#dbの初期データの作成)で示した `seed.ts` の **第21行目** から **第23行目** のように <span class="masked">Prisma のリレーションを使用した一括作成機能</span> を利用することで、実行効率の良い実装ができます。

実装例は [こちら](https://github.com/TakeshiWada1980/Programming3-2026/tree/main/docs/codes/09/code02.ts) を参照してください。

また、このように実装すると「**カテゴリが存在することを事前確認せずに処理すること**」が可能になります。投稿記事を作成する際に、存在しないカテゴリIDが与えられると、**データベースの外部キー制約**によってエラーが発生し、それを適切にハンドリングすることでステータスコード「400」を返すことができるようになります。
:::

### 宿題⛄: 単一の投稿記事を取得するウェブAPIの実装

`/api/posts/[id]` というエンドポイントに対して、単一の投稿記事を取得するウェブAPI (**GET Method**に対応) を **src/app/api/posts/[id]/route.ts** に実装してください。

URLパスで与える `id` に一致する投稿記事が存在するときは、ステータスコード「**200 OK**」で以下のような JSON をレスポンスするようにしてください。

```json{.numberLines caption="GET /api/posts/[id] の 200 のレスポンス(例)"}
{
  "id": "58169a35-8f4c-4f62-b50b-876f254ef3a3",
  "title": "投稿1",
  "content": "投稿1の本文。<br/>投稿1の本文。投稿1の本文。",
  "coverImageURL": "https://...",
  "createdAt": "2024-12-08T12:00:42.720Z",
  "updatedAt": "2024-12-08T12:00:42.720Z",
  "categories": [
    {
      "category": {
        "id": "ad28ee69-359f-4d66-aaea-1680c97347b8",
        "name": "カテゴリ1"
      }
    },
    {
      "category": {
        "id": "f6a99736-ad29-493b-8323-c3b10c6390c2",
        "name": "カテゴリ2"
      }
    }
  ]
}
```

また、パラメータプレースホルダで指定した **id** に一致するような**投稿記事が存在しなかったとき**は、ステータスコード「**404 Not Found**」で以下のような JSON をレスポンスするようにしてください。

```json{.numberLines caption="GET /api/posts/[id] の 404 のレスポンス(例)"}
{
  "error": "id='0120-00-9696'の投稿記事は見つかりませんでした"
}
```

- URLパスの**パラメータプレースホルダ** `[id]` の処理については、前回講義の [こちら](lecture08.html#カテゴリを削除するウェブapiの実装) を参考にしてください。
- ルートハンドラの第2引数で `params` を `Promise<{ id: string }>` として受け取り、`await` して `id` を取り出してください。動作確認には、各自の `GET /api/posts` のレスポンスに含まれる `id` を使います。
- 単一のレコードの取得には `findUnique` メソッドを使用してください。
   - 条件に一致するレコードが見つからなかったとき、`findUnique` の戻り値は `null` になります (厳密には `await` した Promise の結果として `null` が返されます)。

::: {.balloon .char-01 .face-04 .tone-blue}
どうしても実装できないときは [こちら](https://github.com/TakeshiWada1980/Programming3-2026/tree/main/docs/codes/09/code03.ts) を参考にしてください。
:::

### 宿題⛄: 投稿記事を削除するウェブAPIの実装

`/api/admin/posts/[id]` というエンドポイントに対して、**「投稿記事」を削除するウェブAPI** (**DELETE Method** に対応) を **src/app/api/admin/posts/[id]/route.ts** に実装してください。実装にあたっては、前回講義の[カテゴリ削除のAPI](lecture08.html#カテゴリを削除するウェブapiの実装)を参考にしてください。

- エンドポイントが `/api/posts/[id]` ではなく `/api/admin/posts/[id]` であることに注意してください。

<div class="note type-tips"> 
**中間テーブルのレコードの削除について**

前回講義において **中間テーブル** ( **PostCategory**) は **prisma/schema.prisma** のなかで次のように定義しました。

```text{.numberLines caption="prisma/schema.prisma 抜粋" startFrom="37"}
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

この設定のうち、**投稿記事の削除**に関連して重要になってくるのが **第45行目** の `onDelete: Cascade` というオプションです。このオプションは <span class="masked">もし参照先の「Postレコード」が削除された場合、それに関連する「PostCategoryレコード」も自動的に削除する</span> というものになります。

たとえば、各テーブルに次のようなレコードがあるとき...

**■ Post テーブル**

| id | title | content | createdAt |
|----|-------|---------|------------|
| p-001 | JavaScriptだと... | TypeScriptに移行... | 2024-03-19 |
| p-002 | リストの[-1]って... | Pythonのリストで... | 2024-03-24 |

**■ Category テーブル**

| id | name |
|----|------|
| c-001 | プログラミング |
| c-002 | TypeScript |
| c-003 | JavaScript |
| c-004 | Python |

**■ PostCategory テーブル** (中間テーブル)

| postId | categoryId |
|---------|-------------|
| p-001   | c-001 |
| p-001   | c-002 |
| p-001   | c-003 |
| p-002   | c-001 |
| p-002   | c-004 |

**Post** テーブルから `id = p-002` のレコードを削除すると、**それに連動して** **PostCategory** テーブルのなかの関連レコードも次のように**自動削除**されるというオプションになります。

**■ PostCategory テーブル** (Postテーブルから `p-002` のレコードを削除した後 )

| postId | categoryId |
|---------|-------------|
| p-001   | c-001 |
| p-001   | c-002 |
| p-001   | c-003 |

中間テーブルのレコードには、以上のような `onDelete: Cascade` が設定されているため、「投稿記事の削除」に際して <span class="masked">中間テーブルのレコードに対する明示的な削除処理</span> は不要です。

なお、この連動削除は「**単方向**」のものなので、**PostCategory** テーブルのレコードを削除しても、**Post** テーブルや **Category** テーブルのレコードが削除されるようなことは**ありません**。

</div>

`DELETE /api/admin/posts/[id]` で、`id` に一致する投稿記事が「**削除できたとき**」は、ステータスコード「**200 OK**」で以下のような JSON をレスポンスするようにしてください。

```json{.numberLines caption="DELETE /api/admin/posts/[id] の 200 のレスポンス(例)"}
{
  "msg": "「投稿X」を削除しました。"
}
```

また、id に一致する投稿記事が存在しないなどの理由で「**削除できなかったとき**」は、ステータスコード「**500 Internal Server Error**」で以下の JSON をレスポンスするようにしてください。

```json{.numberLines caption="DELETE /api/admin/posts/[id] の 500 のレスポンス(例)"}
{
  "error": "投稿記事の削除に失敗しました"
}
```

::: {.balloon .char-01 .face-05 .tone-blue}
どうしても実装できないときは [こちら](https://github.com/TakeshiWada1980/Programming3-2026/tree/main/docs/codes/09/code04.ts) を参考にしてください。
:::

### 宿題⛄: 投稿記事の内容を変更 (更新) するウェブAPIの実装

`/api/admin/posts/[id]` というエンドポイントに、**投稿記事を変更 (更新) するウェブAPI** (**PUT Method** に対応) を実装してください。このエンドポイントは <span class="masked">先ほどの「投稿記事の削除」と同じエンドポイント</span> となります。`DELETE` 関数を記述したファイルのなかに `PUT` 関数を実装してください。

PUTリクエストのボディは、POSTメソッドと同じ形式のJSONデータを想定してください。

```json{.numberLines caption="PUT /api/admin/posts/[id] へのリクエストのボディ(例)"}
{
  "title": "投稿Z",
  "content": "投稿Zの本文。<br/>投稿Zの本文。投稿Zの本文。",
  "coverImageURL": "https://....",
  "categoryIds": [
    "d3e10601-3cfa-48f3-9ede-886647a1063b",
    "5a8d8365-e435-4ed4-a05e-34237c1b2ff0"
  ]
}
```

データベースに `id` に一致する投稿記事が存在し「**内容を変更できたとき**」は、ステータスコード「**200 OK**」で以下のようなJSONデータ (更新された内容) をレスポンスするようにしてください。カテゴリの情報は不要です。

```json{.numberLines caption="PUT /api/admin/posts/[id] の 200 のレスポンス(例)"}
{
  "id": "0d2f8c7e-08c4-4aa5-8ed7-a46d9a1ef3be",
  "title": "投稿Z",
  "content": "投稿Zの本文。<br/>投稿Zの本文。投稿Zの本文。",
  "coverImageURL": "https://....",
  "createdAt": "2024-12-10T08:51:42.829Z",
  "updatedAt": "2024-12-11T05:33:45.884Z"
}
```

「**内容を変更できなかったとき**」は、ステータスコード「**500 Internal Server Error**」で以下のJSONデータをレスポンスするようにしてください。

```json{.numberLines caption="PUT /api/admin/posts/[id] の 500 のレスポンス(例)"}
{
  "error": "投稿記事の変更に失敗しました"
}
```

実装に際しては次のことに注意してください。

- `prisma.post.update` の `data.categories` に `deleteMany: {}` と `create` を指定します。指定した投稿の現在の関連を削除し、`categoryIds` から新しい関連を作成してください。すべてのカテゴリを外す場合は `"categoryIds": []` を送ります。
- 投稿記事の更新と関連の付け替えは、Prisma のネストした書き込みで **1つのトランザクション** として実行されます。更新に失敗したときに、元の記事とカテゴリの関連が残っていることを `GET /api/posts/[id]` で確認してください。

:::{.note .type-tips}

**参考**

httpYac のコード例です。`@post_id` は各自の `GET /api/posts`、`categoryIds` は `GET /api/categories` のレスポンスに含まれる `id` に置き換えてください。

```text{.numberLines caption="devtools/httpyac/LocalApi.http (抜粋・例)"}
### 投稿記事の更新
@post_id = d1e9ff60-2f17-419a-bacd-ee54cd741484
PUT http://localhost:3000/api/admin/posts/{{post_id}}
Content-Type: application/json

{
  "title": "投稿Z",
  "content": "投稿Zの本文。<br/>投稿Zの本文。投稿Zの本文。",
  "coverImageURL": "https://w1980.blob.core.windows.net/pg3/cover-img-red.jpg",
  "categoryIds": [
    "51f8302e-6296-4f1b-bc1c-c65fedc1850b",
    "cc8cd654-7f15-4bea-8ab5-38e94a2ed8ea"
  ]
}
```

:::

::: {.balloon .char-01 .face-05 .tone-blue}

どうしても実装できないときは [こちら](https://github.com/TakeshiWada1980/Programming3-2026/tree/main/docs/codes/09/code05.ts) を参考にしてください。
:::

:::prompts

- RDBにおけるトランザクションの概念について教えてください。
- Prisma でトランザクションを使う方法を解説してください。投稿記事とカテゴリが「多対多」の関係になっているブログデータで更新 (UPDATE) を実行するケースを題材に解説してください。
:::


### 情報の整理: APIリストとサイトマップ

宿題 ([1](#宿題-単一の投稿記事を取得するウェブapiの実装), [2](#宿題-投稿記事を削除するウェブapiの実装), [3](#宿題-投稿記事の内容を変更-更新-するウェブapiの実装)) を含めてここまでの実装を終えると、次のような **9 件のウェブAPI** が利用可能な状態になっているはずです。

|エンドポイント|HTTP<br>Method|処理|管理者<br>権限|リクエスト<br>ボディ||
|---|:---:|---|:---:|:---:|---|
|/api/categories|GET|カテゴリの一覧を取得する| | |第08回講義|
|/api/admin/categories|POST|カテゴリを追加する|必要|必要|第08回講義|
|/api/admin/categories/[id]|PUT|カテゴリの名前を変更する|必要|必要|第08回講義|
|/api/admin/categories/[id]|DELETE|カテゴリを削除する|必要| |第08回講義|
|/api/posts|GET|投稿記事の一覧を取得する| | |第09回講義|
|/api/posts/[id]|GET|投稿記事 (単体) を取得する| | |**宿題**⛄ (課題2)|
|/api/admin/posts|POST|投稿記事を追加する|必要|必要|第09回講義|
|/api/admin/posts/[id]|PUT|投稿記事の内容を変更 (編集) する|必要|必要|**宿題**⛄ (課題2)|
|/api/admin/posts/[id]|DELETE|投稿記事を削除する|必要| |**宿題**⛄ (課題2)|


### ふたたびフロントエンド開発に...

ウェブAPIを利用する形で、次のようなフロントエンド開発 (**React によるウェブ画面の設計・構築**) を進めていきます。なお、**宿題**⛄ の部分が**まだ完了していなくても着手することが可能**です。

|URL|処理|管理者権限|
|---|---|:---:|
|/|投稿記事の一覧表示 <font size="-1">(**実装済み・但し要修正**)</font>||
|/about|制作者プロフィール<br>このサイトについて <font size="-1">(**実装済み**)</font>||
|/posts/[id]|投稿記事の詳細表示 <font size="-1">(**実装済み・但し要修正**)</font>||
|/admin/posts|投稿記事の一覧表示<br>編集ページへのリンク、削除機能 (オプション)|必要|
|/admin/posts/new|投稿記事の新規作成|必要|
|/admin/posts/[id]|投稿記事の編集 (削除を含む)|必要|
|/admin/categories|カテゴリの一覧表示<br>編集ページへのリンク、削除機能 (オプション)|必要|
|/admin/categories/new|カテゴリの新規作成|必要|
|/admin/categories/[id]|カテゴリの編集 (削除を含む)|必要|

## カテゴリの新規作成フォームの実装

フロントエンド開発に戻ります。`/admin/categories/new` に **カテゴリを新規作成 (追加) するためのフォーム** を配置したページを実装していきます。

![img](figs/09/app_01.png)

この画面では、実装済みの API を以下のように利用します。

1. 既存の**カテゴリ (一覧) の取得**に <span class="masked">GET /api/categories</span> を使用
1. **カテゴリの新規作成 (追加)** に <span class="masked">POST /api/admin/categories</span> を使用

### 準備

ここでは、**以下のウェブAPIが実装されていること**を前提とします (いずれのAPIも前回授業のなかで実装済みです)。

|エンドポイント|HTTP Method|処理|
|---|---|---|
|/api/categories|GET|カテゴリの一覧を取得する|
|/api/admin/categories|POST|カテゴリを追加する|

念のために `/api/categories` のレスポンスが、次のような形式のJSONになっていることを **httpYac** から確認しておいてください。もし、形式が違っていれば、前回の [講義資料](lecture08.html#カテゴリの一覧を取得するウェブapiの実装) を参照して修正しておいてください。

```json{.numberLines caption="GET /api/categories のレスポンス (一部抜粋)"}
[
  {
    "id": "db450dc7-a73b-4311-8b70-3af652efd144",
    "name": "カテゴリ4",
    "createdAt": "2024-12-08T12:00:42.713Z",
    "updatedAt": "2024-12-08T12:00:42.713Z"
  },
  {
    "id": "ad28ee69-359f-4d66-aaea-1680c97347b8",
    "name": "カテゴリ1",
    "createdAt": "2024-12-08T12:00:42.695Z",
    "updatedAt": "2024-12-08T12:00:42.695Z"
  }
]
```

また、カテゴリを新規作成 (追加) するための API ( `/api/admin/categories` ) は、次のようなリクエストボディを受け付けることを確認しておいてください。問題があれば、前回の [講義資料](lecture08.html#カテゴリを追加するウェブapiの実装-コードの解説) を参照して修正してください。

```json{.numberLines caption="POST /api/admin/categories のリクエストボディ (例)"} 
{
  "name": "カテゴリ5"
}
```

**httpYac** を使用した POST リクエストの確認方法は次のとおりです (再掲)。すでに同じ名前のカテゴリが DB に存在する場合は、未登録の名前に変更してください。

```text{.numberLines caption="devtools/httpyac/LocalApi.http (抜粋・例)"}
### カテゴリ一覧の取得
GET http://localhost:3000/api/categories

### カテゴリの作成
POST http://localhost:3000/api/admin/categories
Content-Type: application/json

{
  "name": "カテゴリ5"
}
```

以下、ステップバイステップで段階的にカテゴリの追加フォームを実装していきます。フォームで条件に応じて CSS クラスを切り替える処理には、第06回と同じく `cn` を使います。

### カテゴリの追加フォームの実装 (第1段階)

プロジェクトフォルダに `src/app/admin/categories/new/page.tsx` を作成して [こちらのコード](https://github.com/TakeshiWada1980/Programming3-2026/tree/main/docs/codes/09/code06.tsx) を貼付け、開発モード (`npm run dev`) でアプリを起動し、`/admin/categories/new` にアクセスして動作確認してください (ただし、現時点で全機能が動作するわけではありません)。

![img](figs/09/app_01a.png)

1. ページ (＝Reactコンポーネント) の実装となるので、ファイル名を `route.ts` ではなく `page.tsx` とすることに注意してください。 
1. `/admin/categories/new` にアクセスすると、内部的に `GET /api/categories` がコールされ、カテゴリの一覧が画面に表示されることを確認してください。
    - 各カテゴリをクリックすると `/admin/categories/[id]` に遷移することを確認してください (遷移先のページは未実装なので **404 Not Found** となります)。
1. テキストボックスに「名前」を入力してボタンを押下すると、開発者ツール ( `F12` で起動) のコンソールに <span class="masked">`POST /api/admin/categories => {"name":"カテゴリ5"}`</span> のようなログが出力されることを確認してください。
    - ただし、現状の実装では **<u>実際の「POST処理」は実行されていないこと</u>** に注意してください。
1. 新しいカテゴリの名前についての **バリデーション (値の検証)** が実装されていないことを確認してください。
    - テキストボックスが空欄でも「**カテゴリを作成**」のボタンが押下できてしまいます。
    - 既存のカテゴリと同じ名前でも「**カテゴリを作成**」のボタンが押下できてしまいます。

以上のように、**このコードには「POST処理」と「バリデーション処理」が実装されていません**。そのことを踏まえて、まずはじっくりとコードの読解に努めてください。特にしっかりと理解して欲しい部分は以下のようになります。

- **第28行目**から**第46行目**の「カテゴリ一覧を取得する処理」
    - [第07回講義](lecture07.html#ブログ記事一覧の表示) (microCMS からのデータフェッチ) の復習となります。`isLoading` の初期値を `true` にして、取得処理が完了するまで読み込み中の表示を出します。
- **第53行目**から**第65行目**の「ボタンを押下したときの処理」
- **第99行目**から**第130行目**の「`<form>`要素を使った入力フォームの構成」


:::prompts
- Next.js (React) を使用してブログアプリ開発をしています。そこで、`<input type="text">` や `<button>` などの要素を使って、記事の投稿フォームを構成しています。\
これらの要素を `<form>` の子要素にすることの意味について教えてください。`<button>` に `onClick` 属性を設定すれば送信処理を実装できるのに、わざわざ `<form>` を使うことに理由があるのでしょうか。
:::

ある程度の理解ができたら、次のセクションに進んでください。

### カテゴリの追加フォームの実装 (第2段階)

バリデーション (値の検証) を実装したコードを [こちら](https://github.com/TakeshiWada1980/Programming3-2026/tree/main/docs/codes/09/code07.tsx)に示します。

開発モードで実行して動作を確認してください。**文字数が規定範囲にない場合**、<span class="masked">既存のカテゴリと同じ名前を設定した場合</span> にバリデーションエラーとなります。

![img](figs/09/app_02.png)

バリデーションをパスしない状態では **ボタンが押下できないこと** を確認してください (ボタンが薄色表示になり、マウスカーソルをあわせると<i class="fa-solid fa-ban"></i>マークになる)。 テキストボックスやボタンのバリデーションについては [第05回講義](lecture05.html#バリデーション)(Todoアプリ開発) のほぼ復習となります。

ある程度の理解ができたら、次のセクションに進んでください。

### カテゴリの追加フォームの実装 (第3段階)

`/api/admin/categories` に対する **POST処理** を追加実装したコードを [こちら](https://github.com/TakeshiWada1980/Programming3-2026/tree/main/docs/codes/09/code08.tsx) に示します。開発モードで実行して動作を確認してください。

![img](figs/09/app_03.png)

カテゴリを作成すると、入力欄が空になり、再取得した一覧に作成したカテゴリが表示されます。以下のコマンドで Prisma Studio を起動し、

```bash
npx prisma studio --url "file://./dev.db"
```

**Category** テーブルにもレコードが追加されていることを確認してください。

![img](figs/09/app_04.png)

**第71行目** から **第99行目** が主な追加実装となります。次の処理をじっくり読み解いてください。`fetch` 関数の第2引数が、`GET` の場合とは、どのように違うかに注意してください。

```ts{.numberLines caption="src/app/admin/categories/new/page.tsx (カテゴリの追加・抜粋)" startFrom="71"}
// ▼▼ 追加 ウェブAPI (/api/admin/categories) にPOSTリクエストを送信する処理
try {
  const requestUrl = "/api/admin/categories";
  const res = await fetch(requestUrl, {
    method: "POST",
    cache: "no-store",
    headers: {
      "Content-Type": "application/json",
    },
    body: JSON.stringify({ name: newCategoryName }),
  });

  if (!res.ok) {
    throw new Error(`${res.status}: ${res.statusText}`); // -> catch節に移動
  }

  setNewCategoryName("");
  setIsLoading(true);
  await fetchCategories(); // カテゴリの一覧を再取得
} catch (error) {
  const errorMsg =
    error instanceof Error
      ? `カテゴリのPOSTリクエストに失敗しました\n${error.message}`
      : `予期せぬエラーが発生しました\n${error}`;
  console.error(errorMsg);
  window.alert(errorMsg);
} finally {
  setIsSubmitting(false);
}
```

## カテゴリの変更・削除フォームの実装

`/admin/categories/[id]` でアクセス可能な **カテゴリの編集・削除フォーム** を `src/app/admin/categories/[id]/page.tsx` に実装していきます。この画面では、既存のカテゴリの「名前の変更」と「削除」の操作ができるようにフォームを構築していきます。

![img](figs/09/app_05.png)

不正な id が指定されたときの画面の例です。

![img](figs/09/app_06.png)

ここでは、**以下のウェブAPIが実装されていること**を前提とします。

|エンドポイント|HTTP Method|処理|
|---|---|---|
|/api/categories|GET|カテゴリの一覧を取得する|
|/api/admin/categories/[id]|PUT|カテゴリの名前を変更する|
|/api/admin/categories/[id]|DELETE|カテゴリを削除する|

実装例を [こちら](https://github.com/TakeshiWada1980/Programming3-2026/tree/main/docs/codes/09/code09.tsx) に示します。まずは、コード例を参照せずに**自分で実装にチャレンジ**してみてください。

そのプロセスのなかで <span class="masked">「どうやって実装すれば良いのか分からない」</span> ということが明確になるので (頭のなかで整理されるので)、それから実装例を見たほうが圧倒的に知識定着率が高くなります。

現在のカテゴリ名は、取得したカテゴリの一覧から URL の `id` に一致する項目を探して表示します。名前を変更したあとは一覧を再取得し、現在の名前にも変更が反映されることを確認してください。

削除に成功すると `/admin/categories` に移動します。この一覧ページは [課題2に向けた準備](#課題2に向けた準備) で作成してもらうため、この時点では遷移先が **404 Not Found** になります。

::: {.balloon .char-01 .face-05 .tone-blue}
実際に、カテゴリが削除されたかどうかは `/admin/categories/new` に戻って一覧を表示するか、`GET /api/categories` のレスポンスから確認してください。
:::

## 投稿記事の新規作成フォームの実装

`/admin/posts/new` に、次のような **投稿記事の新規作成フォーム** を実装していきます。基本的には、カテゴリの追加フォームの実装の拡張版になります。

![img](figs/09/app_07.png)

- **画像をアップロードする機能**については、次回以降の講義で解説します。現段階では「画像のURL」を与えるように実装してください。なお、宿題で記事詳細を自作 API に切り替えたあと、`next/image` の画像最適化を使って外部画像を表示する場合は、画像の配信元を <span class="masked">**next.config.ts** の `remotePatterns`</span> で許可してください。詳しくは[第07回講義](lecture07.html#動作確認と画像取得に関する設定変更)の解説を参照してください。

実装例を [こちら](https://github.com/TakeshiWada1980/Programming3-2026/tree/main/docs/codes/09/code10.tsx) に示します。まずは、コード例を参照せずに **自分で実装にチャレンジ** してみてください。

フォームは **src/app/admin/posts/new/page.tsx** に実装します。カテゴリを選んで投稿すると、`POST /api/admin/posts` が返した `id` を使って `/posts/[id]` に移動します。

この時点では詳細ページがまだ **microCMS** からデータを取得するため、SQLite に保存した記事は遷移先では表示されません。

Prisma Studio を起動し、**`Post` テーブル** に投稿した記事が追加されたことを確認してください。`GET /api/posts/[id]` の実装、詳細ページの切り替え、投稿後にその記事が表示されることの確認は、[課題2に向けた準備](#課題2に向けた準備) のなかで行います。

## 課題2に向けた準備

::: {.balloon .char-01 .face-01 .tone-pink}
これまでと比較して格段に「高難易度の課題」です。その分だけ、理解して実装できたときには大きく成長していることは間違いないので頑張って取り組んでください。
:::

まず、次の API を全て実装してください。**★**印の API は **ここまでの講義で実装済み** です。<u>実質 3 件が新規実装が必要なAPI</u> になります。なお、レスポンスのボディについては、[こちら](lecture08.html#ex演習-宿題-20分) のように**自由に仕様変更しても問題ありません**。ただし <span class="masked">データベースのスキーマ (schema.prisma)</span> については変更しないでください。

|APIエンドポイント|HTTP<br>Method|処理|リクエスト<br>ボディ||
|---|---|---|:---:|:---:|
|/api/categories|GET|カテゴリの一覧を取得| |**★**|
|/api/admin/categories|POST|カテゴリを追加|必要|**★**|
|/api/admin/categories/[id]|PUT|カテゴリの名前を変更|必要|**★**|
|/api/admin/categories/[id]|DELETE|カテゴリを削除| |**★**|
|/api/posts|GET|投稿記事の一覧を取得| |**★**|
|/api/posts/[id]|GET|投稿記事 (単体) を取得| |<font color="deeppink" size="-1">未実装</font>|
|/api/admin/posts|POST|投稿記事を追加|必要|**★**|
|/api/admin/posts/[id]|PUT|投稿記事の内容を更新|必要|<font color="deeppink" size="-1">未実装</font>|
|/api/admin/posts/[id]|DELETE|投稿記事を削除| |<font color="deeppink" size="-1">未実装</font>|

つづいて上記のAPIを利用する形で、次のウェブページ (Reactコンポーネント) を全て実装してください。**ページのデザインやレイアウトに制約・制限はありません** (自由にデザインしてください)。

**★**印は既に実装済みのページ、**☆**印は <span class="masked">microCMS API からの切り替えが必要なページ</span> です。次の点を確認しながら切り替えてください。

- トップページの取得先を `/api/posts` に変更します。レスポンスは `contents` に包まれた形式から **JSON 配列** に変わります。
- 記事詳細ページの取得先を `/api/posts/[id]` に変更します。どちらのページでも、取得時に指定していた `X-MICROCMS-API-KEY` ヘッダを外してください。
- 自作 API では、一覧と詳細のどちらもカテゴリの `id` と `name` が `categories[].category` に入っています。表示処理や型定義をこの構造に合わせてください。詳細の画像 URL は `coverImage.url` から `coverImageURL` に変わり、画像の幅と高さはレスポンスに含まれません。`next/image` を使う場合は、`width` と `height` を指定するか、`fill` を使って表示してください。
- 切り替えたあとに `/admin/posts/new` から投稿し、遷移先でその記事が表示されることを確認してください。トップページの一覧からも記事を開いて確認してください。

|Page URL|処理|管理者<br>権限||
|---|---|:---:|:---:|
|/|投稿記事の一覧表示||**☆**|
|/posts/[id]|投稿記事の詳細表示||**☆**|
|/about|制作者プロフィール<br>このサイトについて||**★**|
|/admin/posts|投稿記事の一覧表示<br>編集ページへのリンク、削除機能 (オプション)|必要||
|/admin/posts/new|投稿記事の新規作成|必要|**★**|
|/admin/posts/[id]|投稿記事の編集 (削除を含む)|必要||
|/admin/categories|カテゴリの一覧表示<br>編集ページへのリンク、削除機能 (オプション)|必要||
|/admin/categories/new|カテゴリの新規作成|必要|**★**|
|/admin/categories/[id]|カテゴリの編集 (削除を含む)|必要|**★**|

以上の実装にチャレンジしてください (生成AIをフル活用してください)。

デザインや機能によっては、**これまでの授業で習っていない (紹介されていない) ライブラリやテクニックが必要になります**。そこは、生成AIのサポートを受けて乗り越えてください。

**_課題2_** として、上記の各ページの「**スクリーンショット**」と「**各コードへのリンク**」を提出してもらう予定です。提出期限 (12月27日 23:00 〆切) と提出方法の詳細は、次回の講義で案内します。

::: {.balloon .char-01 .face-05 .tone-blue}

どうしても実装できないときは、[こちらのリポジトリ](https://github.com/TakeshiWada1980/next-blog-app-2026/tree/lecture09) と、以下のデザイン例 (スクリーンショット) を参考にしてください。一覧画面の図には、オプションの削除ボタンも含まれています。

- `/admin/categories` の [デザイン例](figs/09/blog-app_02.png)
- `/admin/posts` の [デザイン例](figs/09/blog-app_01.png)
- `/admin/posts/[id]` の [デザイン例](figs/09/blog-app_03.png)

:::

:::{.note .type-senior}
**さらなるスキル向上を目指すなら...**

- 同じ型定義が複数箇所で必要になったときは `_types` フォルダのなかに型定義専用のファイルを作成し、そこから型をインポートして使うようにしてみてください。これにより、型の一貫性が保たれ、変更管理も容易になります (つまり「保守性」と「再利用性」が向上します)。
- 複数のページで共通して使用するUIコンポーネント (例えばボタンやカテゴリタグなど) は `_components` フォルダに切り出して、再利用可能なモジュールとして管理するようにしてみてください。
- 現在、記事の投稿フォームは `onChange` と `useState` で値の管理やバリデーション (文字数のチェックなど) をしています。これは基本形として大事ですが、多くの現場では [react-hook-form と zod](https://www.google.com/search?q=zod+react+hook+form) というライブラリが使用されています。定番のライブラリとなるので、ぜひ試してみてください。
- `fetch` 関数によるデータ取得 (HTTP GET) がマスターできたら、次は `useSWR` という Hook の利用にチャレンジしてみてください。「キャッシュ管理」や「自動再取得」などの便利な機能 (UXを向上につながる機能) が揃っており、実務でもよく利用されているライブラリになります。
:::

:::{.note .type-senior}
**生成AIからコードレビューを受けてみてください**

生成AIを利用して[コードレビュー](https://www.google.com/search?q=エンジニア+コードレビューとは)を受けてみてください。要求される実行結果が得られるプログラムが書けても「**果たしてベストな書き方になっているのか**」「**実際の現場で通用するレベルのコードになっているのか**」という疑問や不安が残っていると思います。そのような場合、次のようなプロンプトを利用して、コードレビューを受けてみてください。

:::


::: prompts
- 私は、就職活動やインターンシップへの応募に使用するポートフォリオとして、現在、Next.js 16 を用いた「ブログアプリ」を開発している学生です。**生成AIは疑問の解消や技術的な調査に利用していますが、設計・実装は基本的に自分自身で行っています。**

  以下の GitHub リポジトリについて、開発途中であることを踏まえ、現場のエンジニアおよび採用面接担当者の視点から「コードレビュー」と「評価」をしてください。

  https://github.com/xxxx/yyyy

  特に、以下の観点を重視してください。

    - Next.js のベストプラクティスに沿った設計・実装になっているか
    - パフォーマンス、保守性、可読性、セキュリティの観点から改善すべき点はないか
    - 現時点での設計・実装内容から、開発者の技術力や設計力をどのように評価できるか
    - ポートフォリオ面接に向けて、理解を深めておくべき技術や、自分の言葉で説明できるようにしておくべき設計・実装上の判断は何か

  また、リポジトリの具体的な内容に基づき、実際のポートフォリオ面接で想定される質問を、その質問の意図とあわせて提示してください。
:::



::: prompts
- 私は、就職活動やインターンシップへの応募に使用するポートフォリオとして、現在、Next.js 16 を用いた「ブログアプリ」を開発している学生です。**開発にはAIエージェントを積極的に活用しており、要件や設計方針などを指示し、実装の大半をAIエージェントに委ねています。**

  以下の GitHub リポジトリについて、開発途中であることを踏まえ、現場のエンジニアおよび採用面接担当者の視点から「コードレビュー」と「評価」をしてください。

  https://github.com/xxxx/yyyy

  特に、以下の観点を重視してください。

    - Next.js のベストプラクティスに沿った設計・実装になっているか
    - パフォーマンス、保守性、可読性、セキュリティの観点から改善すべき点はないか
    - AIエージェントに適切な要件や設計方針、制約条件を指示するために、開発者自身が身につけておくべき技術的な知識や設計力は何か
    - AIエージェントが生成したコードの妥当性や品質を評価・検証し、不具合の修正や仕様変更を的確に指示するために、開発者自身が理解しておくべきことは何か

  また、リポジトリの具体的な内容に基づき、実装内容の理解度や設計上の判断力、AIエージェントの活用能力を確認するために、実際のポートフォリオ面接で想定される質問を、その質問の意図とあわせて提示してください。
:::
