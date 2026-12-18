---
var:
  header-title: "2026-3I プログラミング3 第10回 講義資料"
  header-date: "2026年12月18日（金）1時限"
---

# 第10回 3I-プログラミング3

## 連絡・概要

- [課題2](lecture10.html#課題2) についての連絡があります。
- 次回は、**小テスト** はありません。

### 今後の流れ

今回の講義は、第09回の「[課題2に向けた準備](lecture09.html#課題2に向けた準備)」までの内容が「完了」していることを前提に進めます。

::: {.balloon .char-01 .face-02 .tone-yellow}
ここまでの開発によって、ローカル環境に構築した「ブログアプリ」について、**「投稿記事」と「カテゴリ」の CRUD操作 (＝Create / Read / Update / Delete) に関して、フロントエンドとバックエンドの両方で概ね実装が完了**したことになります。
:::

ブログアプリ開発の次のステップとしては <span class="masked">ユーザ認証機能</span> を実装していきます。今回は、ログインしたユーザにだけ管理画面を表示します。記事やカテゴリの新規作成・編集・削除を管理者に制限するための **API 側の認可** は、次回の講義で実装します。

また、次回講義では「**画像のアップロード機能**」を実装し、次々回の講義では <span class="masked">Vercel というホスティングサービスに「ブログアプリ」をデプロイ (配置・展開)</span> し、手持ちのスマートフォンなどから「ブログアプリ」にアクセスできるように公開していきます。

::: {.balloon .char-01 .face-05 .tone-blue}
ユーザ認証機能の実装には [Supabase](https://supabase.com/) や [Firebase Authentication](https://firebase.google.com/docs/auth)、アプリのデプロイには [Vercel](https://vercel.com/) や [Cloudflare Workers](https://workers.cloudflare.com/) など、様々なクラウドサービスを利用する選択肢があります。

この授業では、**学習のしやすさ** や **現在開発しているブログアプリとの親和性など** を考慮して、Supabase と Vercel を利用していきます。いずれも無料プランが用意されており、一定の制限の範囲内であれば <span class="masked">クレジットカードの登録も不要</span> で利用できます。
:::

## 準備

管理者用の各種画面にアクセスするためのポータル画面として、プロジェクトに **src/app/admin/page.tsx** を作成して、次のコードを貼り付けてください。

```ts{.numberLines caption="src/app/admin/page.tsx (管理者用機能の一覧ページ)"}
"use client";
import Link from "next/link";
import { FontAwesomeIcon } from "@fortawesome/react-fontawesome";
import { faArrowRight } from "@fortawesome/free-solid-svg-icons";

const Page: React.FC = () => {
  return (
    <main>
      <div className="mb-2 text-2xl font-bold">管理者用機能の一覧</div>
      <ul>
        <li>
          <FontAwesomeIcon icon={faArrowRight} className="mr-2" />
          <Link className="text-blue-500 underline" href="/admin/posts">
            /admin/posts
          </Link>
        </li>
        <li>
          <FontAwesomeIcon icon={faArrowRight} className="mr-2" />
          <Link className="text-blue-500 underline" href="/admin/posts/new">
            /admin/posts/new
          </Link>
        </li>
        <li>
          <FontAwesomeIcon icon={faArrowRight} className="mr-2" />
          <Link className="text-blue-500 underline" href="/admin/categories">
            /admin/categories
          </Link>
        </li>
        <li>
          <FontAwesomeIcon icon={faArrowRight} className="mr-2" />
          <Link
            className="text-blue-500 underline"
            href="/admin/categories/new"
          >
            /admin/categories/new
          </Link>
        </li>
      </ul>
    </main>
  );
};

export default Page;
```

開発モードでアプリを起動し ( `npm run dev` を実行し)、[http://localhost:3000/admin](http://localhost:3000/admin) にアクセスすると、次のように各管理者機能へのリンクが配置された画面が表示されることを確認してください。

![img](figs/10/app_01.png)

## プロジェクトのビルド

第09回講義までの作業を通じて、**next-blog-app プロジェクト** に <span class="masked">約30～40</span> 個のファイルを **作成・追加** してきたことになります。

開発中は、主に `npm run dev` コマンドを使って「**開発モード**」でアプリを起動し、正常に動作することや、エラーやワーニングが発生していないことを確認してきました。しかし、ここから先の開発に進む前に、**本番環境用** (**プロダクション環境用**) のビルドを実行し、**プロジェクトに問題がないことを改めて確認** しておきます。

ここで、一旦、[第06回講義](lecture06.html#npm-run-build) で解説したように、以下のコマンドを使って **本番環境用のビルド** を実行し、エラーなく完了することを確認しておきます。


```bash
npm run build
```

::: {.balloon .char-01 .face-05 .tone-blue}
以上のコマンドを実行して、そのログ (コンソール出力) に <span class="masked">エラーやワーニングが報告されないこと</span> を確認してください。もし問題があれば、生成AIなどを利用して解決してください (ワーニングについては、必要に応じて無視も可能です)。
:::

なお、ビルド結果は `.next` フォルダに出力されます。以下のコマンドを使って本番モード (プロダクションモード) でアプリの実行が可能です。

```bash
npm run start
```

## 認証機能 (ログイン機能) の実装

**認証機能 (ログイン機能)** を実装していきます。

ここでは [Supabase](https://supabase.com/) という BaaS (＝<span class="masked">Backend as a Service</span>) を利用して認証機能を実装します。Supabase は、ウェブアプリ／ウェブサービスの開発で一般に必要となる「**リレーショナルデータベース**」「**ファイルストレージ**」「**認証機能**」「**サーバレスファンクション**」などのバックエンド機能を包括的に提供してくれるサービスとなっています。

::: prompts
- BaaS (Backend as a Service) とは何ですか。情報系の高専 3 年生向けのレベルで解説してください。
- Supabase とは、どのような機能を提供してくれるサービスですか。できるだけ専門用語をさけて分かりやすく教えてください。
:::

このブログアプリ開発では、Supabaseの「**認証機能**」を投稿記事やカテゴリの新規作成・編集・削除の制限に利用する他に、「**リレーショナルデータベース機能**」を <span class="masked">投稿記事やカテゴリの管理</span> に利用、また「**ファイルストレージ機能**」を <span class="masked">記事に添付する画像 (CoverImg) の管理</span> に利用していきます。

::: {.note .type-tips}
**データベースシステムの変更 (SQLite → PostgreSQL)**

ここまでの開発では、データベースシステムとして「SQLite」を使用してきました。しかし、SQLite は **ファイルベースのデータベースシステム** であり、これまでと同じ構成で本番環境において利用するためには、<span class="masked">アプリケーション (Node.js) から直接読み書きできる永続的なストレージ領域</span> が必要になります。

Vercel のようなサーバレス型のホスティングサービスでは、アプリケーションの実行環境にそのようなストレージ領域が提供されないため、データベースをアプリケーションの実行環境とは分離して運用する構成が一般的です。そこで、以降の開発では、Supabase の無料プランで利用可能な **PostgreSQL** というクライアント・サーバ型の RDBMS (Relational Database Management System) に移行します。

PostgreSQL は、小規模なウェブアプリケーションから大規模な業務システムまで、幅広い本番環境で採用されている高機能なオープンソースのデータベースシステムです。SQLite では、ひとつのデータベースファイルに対して同時に実行できる書き込みトランザクションが1つに制限されるのに対し、PostgreSQL では、多版型同時実行制御 (MVCC) やロック制御などの仕組みにより、<span class="masked">データの整合性を維持しながら複数の読み書き処理を並行して実行すること</span> ができます。
:::

### Supabase 登録とプロジェクト作成

Supabase を利用するためには、はじめに「**ユーザ登録**」が必要になります。以下の手順で「ユーザ登録」と「**組織・プロジェクトの作成と設定**」を行なってください。

::: {.balloon .char-01 .face-05 .tone-blue}
**Freeプラン**であれば、<span class="masked">クレジットカードの登録不要</span> で利用可能です。
:::

---

Supabase の公式ホームページ ( [https://supabase.com/](https://supabase.com/) ) にアクセスして「**Start your project**」のボタンを押下してください。

![img](figs/10/supabase_01.png)

Supabase は <span class="masked">ソーシャルログイン機能 (ソーシャル認証)</span> を提供しており、「**GitHubアカウント**」**を使ったサインイン**が可能になっています。この機能を使ってサインインするために「**Continue with GitHub**」ボタンを押下してください。


![img](figs/10/supabase_02.png)

ソーシャルログインにおける **認可スコープ** (＝<span class="masked">Supabase が利用する GitHub アカウントの情報と権限</span>) の確認画面に遷移します。連携する GitHub アカウントと Supabase に許可する内容を確認して、「**Authorize supabase**」ボタンを押下してください。


![img](figs/10/supabase_03.png)

つづいて、**組織** (Organization) を作成する画面に移動します。Supabase では「組織」のなかに「プロジェクト」を作成するという階層構造になっています。

::: {.balloon .char-01 .face-05 .tone-blue}
ここでの「組織」とは「開発メンバーや契約プラン、料金請求などをまとめて管理するための単位」になります。個人開発の場合でも、まず組織を作成する必要があります。
:::

無料で利用できる Free プランでは、自分がオーナーまたは管理者となっている組織全体で、稼働中のプロジェクトを <span class="masked">最大 2 つ</span> まで持つことができます。つまり、今回のブログアプリとは別に、もうひとつのアプリのためのプロジェクトを無料で稼働させることができます。各プロジェクトには、それぞれ専用の PostgreSQL データベースが用意されます。

- [Supabase の料金プランに関する説明](https://supabase.com/docs/guides/platform/billing-faq)

まず、「組織」を新規作成していきます。「**New organization**」を押下してください。

![img](figs/10/supabase_03-1.png)


「**Create a new organization**」という画面に遷移します。**Plan** の項目が「**Free - $0/month**」になっていることを確認して「**Create organization**」のボタンを押下してください。

![img](figs/10/supabase_04.png)

つづいて、以下のような「プロジェクト」の作成画面に移動します。

**Project name** に「Next-Blog-App」を入力し、**Region** (地域) が「Auto」になっていることを確認してください。

また「**Generate a password**」のリンクを押下して、データベース用のパスワードを自動生成してください。

![img](figs/10/supabase_05.png)

パスワードの生成ができたら、下図の ❶「**Copy**」を押下し、安全な場所に控えておいてください。このあとのデータベース接続設定で使用します。

::: {.balloon .char-01 .face-01 .tone-pink}
このパスワードは「データベース接続文字列」として、環境変数の設定ファイル `.env` にも記述するので <span class="masked">普段使いのパスワードを使用すること</span> はお勧めしません。
:::

「**Data access**」の項目では ❷ のように「**Enable RLS on new tables automatically**」にチェックを入れてください。これで、`public` スキーマに作成する新しいテーブルに、行単位のアクセス制御 (Row Level Security、RLS) が自動で有効になります。

設定を確認したら、❸「**Create new project**」を押下してください。

![img](figs/10/supabase_06.png)

プロジェクトの「トップページ」に移動します。

この際、「**Setting up project**」のような表示が出ているときは、しばらく待ってください。セットアップが完了すると、Supabase のデータベース (PostgreSQL) を利用できます。

![img](figs/10/supabase_07.png)

::: prompts
- Supabase (PostgreSQL) における行単位のアクセス制御 (Row Level Security、RLS) とは、どのような仕組みですか。「すべてのユーザが投稿記事を閲覧できるが、記事の編集・削除はその記事を投稿したユーザだけが実行できる」というウェブアプリを例に、RLS の役割やメリット、RLS を利用しない場合との違いについて、ウェブアプリ開発の初心者にも分かるように解説してください。また、RLS を有効にすることと、具体的なアクセス制御ルール (ポリシー) を設定することの違いについても説明してください。
:::


### Prismaのデータベース接続情報の更新

現在、[ORM (O/R Mapper)](lecture08.html#orm) である Prisma は、プロジェクトのルートにある **dev.db** (SQLite データベースファイル) を利用するように設定されています。この設定を変更し、<span class="masked">Supabase 上に構築された PostgreSQL</span> に接続するようにしていきます。

#### PostgreSQL用の Prisma アダプタのインストール

[第08回講義](lecture08.html#prisma-のインストール) では、ORM である Prisma と SQLite3 を接続するアダプタ (橋渡し役) として `@prisma/adapter-better-sqlite3` というライブラリをインストールしました。ここからは、接続先を Supabase (PostgreSQL) に変更するので、それにあわせたアダプタをインストールします。また、Node 側の PostgreSQL ドライバ `pg` もインストールします。

VSCode のコンソールから以下のコマンドを実行してください。

```bash
npm i @prisma/adapter-pg@7.10.1 pg@8.23.1
```

#### schema.prisma の書き換え

つづいて SQLite3 から PostgreSQL への接続切り替えを **prisma/schema.prisma** に反映します。次のように `provider` を `"sqlite"` から `"postgresql"` に変更してください。

```js{.numberLines caption="prisma/schema.prisma（抜粋）" startFrom="13"}
datasource db {
  provider = "postgresql" // 変更
}
```

変更後は、忘れずに保存してください。

#### src/lib/prisma.ts の書き換え

つづいて、Next.js のなかで Prisma Client を初期化する **src/lib/prisma.ts** にも、SQLite3 から PostgreSQL への切り替えを反映していきます。

現在の Prisma クライアントの初期化処理 (シングルトンとして管理) を...

```ts{.numberLines caption="変更前: src/lib/prisma.ts"}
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

次のように変更してください。

```ts{.numberLines caption="変更後: src/lib/prisma.ts"}
import { PrismaClient } from "@/generated/prisma/client";
import { PrismaPg } from "@prisma/adapter-pg"; // 更新

const globalForPrisma = global as unknown as {
  prisma: PrismaClient;
};

const adapter = new PrismaPg({ connectionString: process.env.DATABASE_URL! }); // 変更

export const prisma =
  globalForPrisma.prisma ||
  new PrismaClient({
    adapter,
  });

if (process.env.NODE_ENV !== "production") {
  globalForPrisma.prisma = prisma;
}
```

変更後、忘れずに保存してください。

::: prompts
- シングルトンパターンとは何ですか。Prismaクライアントの初期化は「Next.js では、Prisma クライアントはシングルトンとして管理することが推奨される」と言われたのですが意味不明です。
:::

#### prisma7.config.ts の書き換え

プロジェクトルートの **prisma7.config.ts** にも、SQLite から PostgreSQL への切り替えを反映します。このファイルは、VSCode のターミナルから `npx prisma db push` や `npx prisma db seed` を実行するときに読み込まれる Prisma CLI 用の設定です。

現在の設定を...

```ts{.numberLines caption="変更前: prisma7.config.ts（抜粋）"}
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

次のように変更してください。

```ts{.numberLines caption="変更後: prisma7.config.ts（抜粋）"}
export default defineConfig({
  schema: "prisma/schema.prisma",
  migrations: {
    path: "prisma/migrations",
    seed: "tsx prisma/seed.ts", // 追記
  },
  datasource: {
    url: process.env["DIRECT_URL"],
  },
});
```

変更後、忘れずに保存してください。

#### 環境変数 .env の書き換え

まずは Supabase のウェブページから、**接続情報** (DB接続文字列) を取得します。次のように画面上部の「**<i class="fa-solid fa-plug"></i>Connect**」のボタンを押下してください。

![img](figs/10/supabase_08.png)

「**Connect to your project**」というパネルが開いたら「**ORM**」を選択します。

![img](figs/10/supabase_09.png)

図の順に、❶「Prisma」と ❷「**.env.local**」タブが選ばれていることを確認し、❸のコピーアイコンを押下して `DATABASE_URL` と `DIRECT_URL` をコピーしてください。

![img](figs/10/supabase_10.png)

::: {.balloon .char-01 .face-01 .tone-pink}
ここでコピーした設定は、このプロジェクトで使っている **.env** に記述します。Prisma CLI 用の設定では `dotenv/config` で **.env** を読み込んでいます。
:::

VSCodeで、プロジェクトルートの環境変数の設定ファイル `.env` を開いてください。

現在、コメント部分を除けば、`.env` は以下のような内容になっているはずです。今後、microCMS API は使用しないので、それに関連する設定は「削除」または「コメントアウト」しておいてください。

```sh{.numberLines caption="変更前: .env"}
NEXT_PUBLIC_MICROCMS_API_KEY=xxxxxxxxxxxxxx
NEXT_PUBLIC_MICROCMS_BASE_EP=https://xxxxxxxx.microcms.io/api/v1
DATABASE_URL="file:./dev.db"
```

SQLite 用の `DATABASE_URL` を、Supabase からコピーした 2 行に置き換えてください。接続文字列のパスワード部分には、[プロジェクト作成時に控えたデータベース用のパスワード](figs/10/supabase_06.png) を設定します。プロジェクトを示す文字列やホスト名は、自分の画面からコピーしたものを使用してください。

```sh{.numberLines caption="変更後: .env"}
# Connect to Postgres via the shared transaction-mode pooler (IPv4-only)
DATABASE_URL="postgresql://postgres.XXXX:YYYY@POOLER-HOST:6543/postgres?pgbouncer=true"

# Connect to Postgres via the shared session-mode pooler (used for migrations)
DIRECT_URL="postgresql://postgres.XXXX:YYYY@POOLER-HOST:5432/postgres"
```

`DATABASE_URL` は、アプリの Prisma Client が使う Transaction pooler の接続先 (ポート `6543`) です。`DIRECT_URL` は、`prisma db push` などで Prisma CLI が **prisma7.config.ts** から読み取る Session pooler の接続先 (ポート `5432`) です。**prisma/seed.ts** でデータを書き込む処理は、アプリと同じ Prisma Client を使うので `DATABASE_URL` に接続します。

::: prompts
- Prisma v7 から Supabase 上の PostgreSQL データベースに接続する際に、DATABASE_URL と DIRECT_URL という2種類の接続情報を環境変数として設定する構成があります。なぜ接続情報を使い分ける必要があるのか、解説してください。
:::

::: {.balloon .char-01 .face-05 .tone-blue}
既に [第06回講義](lecture06.html#gitignore) において設定しているハズですが、再度 `.gitignore` のなかに `.env` が含まれていること ( `.env` が GitHub にアップロードされないようになっていること) を再確認しておいてください。
:::

::: {.note .type-caution}
**注意**

Free プランで作成した Supabase のプロジェクトは、過去 7 日間のデータベースの利用が少ないと「**paused**」(停止中) になることがあります。この状態では、ブログアプリから PostgreSQL や Supabase Auth を利用できなくなります。

停止したプロジェクトは、Supabase のダッシュボードから再開できます。完成したブログアプリをしばらく使っていなかったときは、リンクを共有する前にアプリが動くことを確認しておいてください。復元できる期間や案内については、[Supabase の公式ドキュメント](https://supabase.com/docs/guides/platform/free-project-pausing) を参照してください。

**▼▼ paused になってしまったプロジェクト**

![img](figs/10/supabase_28.png)

**▼▼ 解除のための操作**

ダッシュボードで停止中のプロジェクトを開き、復元ボタンを押下します。下図は「**Restore project**」と表示されていたときの画面例です。

![img](figs/10/supabase_29.png)

:::

### データベース接続とテーブル作成 (初期化)

まずは、更新したスキーマに基づいて Prisma Client を生成し直します。VSCode のターミナルから次のコマンドを実行してください。

```bash
npx prisma generate
```

次のような応答が返ってくれば、Prisma Client の生成は完了です。データベースへの接続は、次の `npx prisma db push` で確認します。生成に失敗するときは、設定ファイルの内容と保存状況を確認してください。

```
Loaded Prisma config from prisma7.config.ts.

Prisma schema loaded from prisma\schema.prisma.

✔ Generated Prisma Client (7.10.1) to .\src\generated\prisma in 40ms
```

---

次に、Supabase の PostgreSQL に接続し、Prisma のスキーマ定義に従ってテーブルを作成します。VSCode のターミナルから次のコマンドを実行してください。

```bash
npx prisma db push
```

次のような応答 ( `Your database is now in sync with your Prisma schema` ) が返ってくれば、Supabaseに構築したDBの初期化処理 (つまり、`Post`、`Category`、`PostCategory` という3つのテーブルの作成) が成功したことになります。失敗するときは、ここまでの設定変更を再確認してください。

```
Loaded Prisma config from prisma7.config.ts.

Prisma schema loaded from prisma\schema.prisma.
Datasource "db": PostgreSQL database "postgres", schema "public" at "aws-1-eu-central-1.pooler.supabase.com:5432"

Your database is now in sync with your Prisma schema. Done in 11.62s
```

Supabase の「**Table Editor**」を開き、`public` スキーマに `Category`、`Post`、`PostCategory` の 3 テーブルがあることを確認してください。図のように `Post` を選択すると、`id` や `title` などのカラムも確認できます。

![img](figs/10/supabase_12.png)

ブログアプリからも、 **Supabase のテーブルにレコードが追加できること** を確認してみます。アプリを開発モードで起動して ( `npm run dev` )、実際に記事を投稿してみてください。

![img](figs/10/supabase_13.png)

Supabase の「Table Editor」に戻って `Post` テーブルを開いてください。次のようにレコードが追加されていれば成功🎉です (反映されていないときは画面をリロードしてください)。

![img](figs/10/supabase_14.png)

以上が確認できれば、SQLite から PostgreSQL への切り替えは無事完了したことになります。

::: {.note .type-tips}
**Supabaseの「Schema Visualizer」機能について**

Supabase の「**Schema Visualizer**」という機能を使用して、データベースのスキーマ (＝<span class="masked">構造やテーブル間の関係</span>) を視覚的に確認することができます。実際に確認してみてください (テーブルの位置はマウスドラッグで変えることができます)。この教材で作成した 3 つのテーブルは `public` スキーマにあります。

![img](figs/10/supabase_18.png)

次に、上記の ❸ のドロップダウンリストを `auth` に切り替えてみてください。

先に説明しているように Supabase は「**ユーザ認証機能**」も提供しますが、その認証に使っているテーブル構造が確認できます。認証機能は複数のテーブルで構成されており、ユーザーの基本情報を管理する `users` テーブルや、セッション情報を扱う `sessions` テーブルのほか、多要素認証やパスワードリセットなどの高度なセキュリティ機能をサポートするための補助テーブルが使われています。

![img](figs/10/supabase_19.png)

:::

### テーブルの削除

テーブルに新しくカラムを追加した場合など、`prisma/schema.prisma` を変更したときは、再度 `npx prisma db push` を実行する必要があります。

- 本番環境でマイグレーションを管理する場合は、開発環境で作成・確認したマイグレーションを `npx prisma migrate deploy` で適用します。カラムの削除など、変更の内容によってはデータが失われることがあります。

ここでは、先ほど試しに追加したデータを消し、空の状態からテーブルを作り直します。SQLite を使用していたときは **dev.db** を削除できました。Supabase の PostgreSQL では、下の SQL 文を使って対象のテーブルと、そのなかのレコードを削除できます。通常のスキーマ変更は `npx prisma db push` で反映できます。

```SQL{.numberLines caption="テーブルを削除するためのSQL文"}
DROP TABLE IF EXISTS
  public."Post",
  public."Category",
  public."PostCategory"
CASCADE;
```

**大文字を含むテーブル名**は <span class="masked">ダブルクォーテーションで囲む</span> 必要があります。この SQL 文では、`public.` を付けて対象のスキーマも指定しています。Supabase の「**SQL Editor**」を開き、図のように SQL 文を貼り付けてください。

![img](figs/10/supabase_15.png)

「**Run**」を押下すると (`Ctrl+Enter` でも実行できます)、テーブルの削除を確認するダイアログが表示されます。対象のテーブルを確認して「**Run query**」を押下してください。

![img](figs/10/supabase_16.png)

「Table Editor」の画面に移動し、次のように **テーブルが削除できていること** を確認してください。

![img](figs/10/supabase_17.png)


### テーブル作成とRLS設定

削除したテーブルを再作成します (`npx prisma generate` も忘れずに実行してください)。つづいて、[第08回講義](lecture08.html#dbの初期データの作成)と同様に、**prisma/seed.ts** を使って **初期データを投入** します。このシードスクリプトは既存の投稿やカテゴリを削除してから初期データを作成します。

VSCodeに戻って、ターミナルから以下のコマンドを実行してください。

```bash
npx prisma db push
```

```bash
npx prisma generate
```

```bash
npx prisma db seed
```

Supabase の「Table Editor」で、次のように初期データの投入を含めて問題なく実行できていることを確認してください。

![img](figs/10/supabase_21.png)

プロジェクト作成時に RLS の自動有効化を設定したので、作り直した 3 つのテーブルにも RLS が有効になっています。このアプリでは、バックエンドの Prisma がデータベース用のアカウントで投稿やカテゴリを読み書きします。管理者のログイン状態に応じて操作を許可する処理は、アプリの管理用 API 側で行います。

### ログイン可能なユーザの追加

Supabase の認証機能を使って **メールアドレス (ログインID)** と **パスワード** を使って認証可能なユーザを作成していきます。この処理はウェブアプリ上に「**サインアップ (ユーザ登録)**」のページを実装して、そこから行なうこともできます。しかし、このブログアプリでは <span class="masked">管理者1名だけの認証ができれば問題ない</span> ので、Supabase のサイトから手動でユーザを登録していきます。

左のメニューから「Authentication」を開いて「Users」を選択します。図のように「**Add user**」を押下し、「**Create new user**」を選択してください。

![img](figs/10/supabase_25.png)

「Create a new user」が開いたら、「Email address」と「User Password」を入力し、「Auto confirm user?」にチェックが入っていることを確認して「**Create user**」を押下してください。この方法では確認メールが送信されないため、メールアドレスは `admin@example.com` などの例示用アドレスでも構いません。設定したメールアドレスとパスワードは、このあとブログアプリへのログインに使います。

![img](figs/10/supabase_26.png)

次のように、ユーザが追加されたことを確認してください。

![img](figs/10/supabase_27.png)

::: {.balloon .char-01 .face-05 .tone-blue}

このブログアプリでは、手動で追加した管理者のアカウントでログインします。管理者を追加したら、**新規ユーザの登録を無効** にしておいてください。

1. 「Authentication」の「**Sign In / Providers**」を開きます。
2. 「User Signups」の「**Allow new users to sign up**」をオフにします。
3. 「**Save changes**」を押下します。登録済みの管理者は、引き続きメールアドレスとパスワードでログインできます。

![Authentication で新規ユーザ登録をオフにする手順](figs/10/supabase_31.png)

:::

### フロントエンドで使用するAPIキーの取得

ブログアプリのフロントエンドでは、**SupabaseClient** (`@supabase/supabase-js`) を使ってログインやログアウトを行います。そのために、自分のプロジェクトの URL と **Publishable key** を取得します。


**▼ NEXT_PUBLIC_SUPABASE_URL の取得**

左のメニューの歯車アイコンから「Settings」を開き、「Data API」を選択してください。

![img](figs/10/supabase_20-2.png)

「Data API」の「Overview」にある「**API URL**」をコピーしてください。コピーした URL の末尾の `/rest/v1/` を取り除いたものが、SupabaseClient に渡すプロジェクトの URL です。

![img](figs/10/supabase_20-3.png)


**▼ NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY の取得**

「Settings」の「API Keys」を開き、「**Publishable key**」欄にある `default` のキーをコピーしてください。ブラウザで使うのは `sb_publishable_` で始まるキーです。

![img](figs/10/supabase_20.png)

VSCode に戻り、**.env** に `NEXT_PUBLIC_SUPABASE_URL` と `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` の 2 行を追記してください。

- `NEXT_PUBLIC_SUPABASE_URL` には `/rest/v1/` を含めないように注意してください。

```sh{.numberLines caption=".env (追記する 2 行)"}
NEXT_PUBLIC_SUPABASE_URL=https://ZZZZ.supabase.co
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=sb_publishable_XXXX
```

::: {.balloon .char-01 .face-05 .tone-blue}
Next.js では、`process.env.NEXT_PUBLIC_...` の形で参照した値が、ビルド時にブラウザへ配信される JavaScript に埋め込まれます。埋め込まれた値は **アプリの利用者からも確認できます**。

そのため、Supabase のデータベースの接続文字列 ( `DATABASE_URL` や `DIRECT_URL` ) など、外部に公開してはいけない機密情報を格納する環境変数には、<font color="deeppink"><b>絶対に NEXT_PUBLIC_ を付けない</b></font> ようにしてください。
:::

::: prompts
- Next.js を使ったウェブアプリ開発において、誤って Supabase の Secret key やデータベースの接続文字列を格納する環境変数に NEXT_PUBLIC_ を付けてアプリを公開した場合、どのような問題が発生する可能性がありますか。具体的な被害例を交えて解説してください。
:::


### SupabaseClient のインストール

VSCode のターミナルから次のコマンドを実行して、**SupabaseClient** を使用するために必要なライブラリをインストールしてください。

```bash
npm i @supabase/supabase-js@2.120.1
```

また、プロジェクトに **src/utils/supabase.ts** を新規作成して、以下の内容を記述してください。`createClient` は、**.env** に設定した URL と Publishable key を使って SupabaseClient を生成します。

```ts{.numberLines caption="src/utils/supabase.ts"}
import { createClient } from "@supabase/supabase-js";

export const supabase = createClient(
  process.env.NEXT_PUBLIC_SUPABASE_URL!,
  process.env.NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY!,
);
```

以降は `import { supabase } from "@/utils/supabase"` でこのクライアントを取り込み、`supabase.auth` を通じて <span class="masked">Supabase の認証機能</span> を利用します。

### ログインページの実装

ブログアプリに、IDとパスワードを使った「**ログインページ**」を実装していきます。

プロジェクトに **src/app/login/page.tsx** を新規作成して、[こちら](https://github.com/TakeshiWada1980/Programming3-2026/blob/main/docs/codes/10/code01.tsx) のプログラムを貼り付けて保存してください。

さらに、**src/app/\_components/ValidationAlert.tsx** を新規作成して、以下のプログラムを貼り付けて、保存してください。これは **login/page.tsx** から参照しているコンポーネントで、バリデーションエラーを表示するためのものになります。

```ts{.numberLines caption="src/app/_components/ValidationAlert.tsx (バリデーションエラーを表示するコンポーネント)"}
"use client";
import { FontAwesomeIcon } from "@fortawesome/react-fontawesome";
import { faCircleExclamation } from "@fortawesome/free-solid-svg-icons";

const ValidationAlert = ({ msg }: { msg: string }) => {
  if (msg === "") {
    return null;
  }
  return (
    <div className="flex items-center space-x-1 text-sm font-bold text-rose-400">
      <FontAwesomeIcon icon={faCircleExclamation} className="mr-0.5" />
      <div>{msg}</div>
    </div>
  );
};

export default ValidationAlert;
```

開発モードでアプリを起動して [http://localhost:3000/login](http://localhost:3000/login) にアクセスすると、次のような画面が表示されることを確認してください。

![img](figs/10/app_02.png)

この画面で、誤ったメールアドレスとパスワードを入力して「**ログイン**」を押下すると、次のようになることを確認してください。また、その際、**ブラウザのデベロッパーツール (F12で起動) のコンソールタブの出力も確認** してください。SupabaseClient が (バックグラウンドで) SupabaseAPI にリクエストを送って <span class="masked">400 Bad Request</span> がレスポンスされていることが確認できます。また、認証に失敗時には SupabaseClient から返されるエラーオブジェクトの内容を確認することができます。

![img](figs/10/app_03.png)

**▼ ブラウザのデベロッパーツールのコンソール出力**

![img](figs/10/supabase_30.png)

次に Supabase の[ユーザ管理画面](lecture10.html#ログイン可能なユーザの追加)で設定したメールアドレスとパスワードを入力して「ログイン」のボタンを押下すると <span class="masked">/admin に「リダイレクト (＝ページ移動)」</span> することを確認してください。

### ログイン処理の解説

`src/app/login/page.tsx` の内容について解説していきます。やや長めのプログラムですが、ログイン処理に関する本質的な部分は、次の箇所になります。

まず、**第 07 行目**で **src/utils/supabase.ts** の SupabaseClient をインポートしています。

```ts{.numberLines caption="src/app/login/page.tsx (SupabaseClient のインポート)" startFrom="7"}
import { supabase } from "@/utils/supabase";
```

「ログイン」のボタンが押下されると、**第29行目** の `handleSubmit` 関数がコールされ、UI/UX関連の処理後に、次のコードが実行されます。

```ts{.numberLines caption="src/app/login/page.tsx (ログインボタンの押下処理)" startFrom="34"}
try {
  console.log("ログイン処理を実行します。");
  const { error } = await supabase.auth.signInWithPassword({
    email,
    password,
  });
  if (error) {
    setLoginError(
      `ログインIDまたはパスワードが違います（${error.code}）。`,
    );
    console.error(JSON.stringify(error, null, 2));
    return;
  }
  console.log("ログイン処理に成功しました。");
  router.replace("/admin");
} catch (error) {
  setLoginError("ログイン処理中に予期せぬエラーが発生しました。");
  console.error(JSON.stringify(error, null, 2));
} finally {
  setIsSubmitting(false);
}
```

メールアドレスとパスワードを使ったログイン (サインイン) を試みているのが **第36行目** の `supabase.auth.signInWithPassword` メソッドになります。ログインに成功すると `error` には `null` が格納され、失敗すると以下のような <span class="masked">エラーオブジェクト</span> が格納されます (以下には `error` オブジェクトをJSONに変換したものを掲載しています)。

```json{.numberLines caption="ログインに失敗したときの error の内容 (例)" }
{
  "name": "AuthApiError",
  "message": "Invalid login credentials",
  "status": 400,
  "code": "invalid_credentials"
}
```

error が `null` ではないとき (＝つまり**認証に失敗**したとき) は **第40行目** の if 文が実行され、**第45行目** の `return` により `handleSubmit` 関数を抜けています。一方で、**認証に成功**したときは、**第48行目** の処理によって `/admin` のページに <span class="masked">リダイレクト (＝ページ移動)</span> するようになっています。

この `router.replace(...)` は、以下のように **第08行目** でインポートして、**第17行目** で取得している **useRouterフック** のメソッドになります。useRouter は <span class="masked">ページ遷移を操作するための機能セット</span> を提供するものになります。

```ts{.numberLines caption="src/app/login/page.tsx (useRouter のインポート)" startFrom="8"}
import { useRouter } from "next/navigation";
```

```ts{.numberLines caption="src/app/login/page.tsx (リダイレクトに使用する useRouter フック)" startFrom="17"}
const router = useRouter();
```

---

`supabase.auth.signInWithPassword()` でログインに成功すると、Supabase は **JWT (JSON Web Token) 形式のアクセストークン** を発行します。このアプリでは、アクセストークンなどの <span class="masked">認証情報</span> がブラウザのローカルストレージに `sb-XXXX-auth-token` というキーで保存されます。

- `XXXX` の部分には Supabase の ProjectID が入ります。

::: {.balloon .char-01 .face-05 .tone-blue}
このアクセストークン (以下、トークン) は、**ログイン済みのユーザとして API にアクセスするための認証情報** です。次回の講義では、バックエンドでこのトークンを検証します。
:::

ローカルストレージに保存された情報 (トークンを含む) は、**デベロッパーツール** ( `F12` で起動) を使って、以下のように確認できます。`access_token` が **トークン (JWT)** になります。ログアウトに成功すると、ブラウザのローカルストレージからセッション情報が削除されます。

![開発者ツールの Application からアクセストークンの保存場所を確認する手順](figs/10/app_04.png)

Supabase が発行する JWT は、ヘッダ、ペイロード、署名の 3 部分を `.` でつないだ文字列です。ヘッダとペイロードは <span class="masked">JSON を Base64URL でエンコードしたもの</span> です。署名を検証すると、信頼する発行元が発行したトークンかどうかや、内容が書き換えられていないかを確認できます。

- ハッシュについては、情報2 の **第09回講義の講義資料** を参照してください。

::: {.note .type-senior}
**JWT** (JSON Web Token) については、来年度の「知能情報実験実習2」の[前期のテーマ](https://takeshiwada1980.github.io/Eii2-2026/security02b.html#トークンベース認証-jwt-の概要) のなかで詳しく学びます。
:::

### 演習

トークン (JWT) は、JSON文字列をBASE64URLエンコードしてつくられているので、デコードすれば元のJSON が復元可能です。[JWTの公式ページ](https://jwt.io/)では、そのデコード処理がブラウザ上で実行できるので、以下の手順で試してください。

1. デベロッパーツールから `access_token` を取得して (項目を選んで右クリックから「値をコピー」して)、その内容を以下のサイトに貼り付けてください。ログインしていない状態では `access_token` が存在しないので注意してください。
2. JWTの公式ページ ( [https://jwt.io/](https://jwt.io/) ) にアクセスして、Encoded に値を貼り付けてください。
3. Decoded の PAYLOAD から、復元された JSON の内容を確認してください。
 
![img](figs/10/jwt_01.png)

JWT の「構成」や「署名の検証方法」(書き換えられたトークンをどのように見分けるか) に興味がある学生は、以下のウェブ記事や生成 AI などを利用して学んでください。

- [初学者向け: JWT認証の流れを理解する](https://qiita.com/asagohan2301/items/cef8bcb969fef9064a5c) @ Qiita
- [【JWT】入門](https://qiita.com/knaot0/items/8427918564400968bd2b) @ Qiita

## 認証状態の取得・確認

前のセクションでは、SupabaseClient の `auth.signInWithPassword()` メソッドにメールアドレスとパスワードを与え、ユーザの**認証** (Authentication) ができることを確認しました。また、認証に成功するとブラウザのローカルストレージに認証情報が保存され、失敗すると戻り値の `error` からエラー情報を取得できることを確認しました。

しかし、現状では、ブラウザのアドレスバーに `/admin` を打ち込めば **認証 (Authentication) の有無に関わらず「管理者用ページ」が表示できてしまいます**。ここでは、認証されたユーザだけが「管理者用ページ」を表示できるようにするための <span class="masked">認可 (Authorization)</span> という処理について学んでいきます。

::: {.note .type-tips}
**認証 (Authentication) と認可 (Authorization)**

言葉として非常に似ていますが、ウェブアプリ開発の文脈では、次のように区別されるので注意してください。

- **認証** (Authentication): ユーザが「誰か」また「本人であるか」を確認する仕組みや処理のこと。
    - たとえば <span class="masked">`auth.signInWithPassword({ email: "admin@example.com", password: "****" })`</span> は、メールアドレスとパスワードの組み合わせを使って、ユーザが `admin@example.com` であることを確認します。
- **認可** (Authorization): 認証されたユーザ (あるいは認証されていないユーザ) について、特定のリソースやアクションにアクセスする権限を有するかを確認する仕組みや処理のこと。
    - 例えば、`admin@example.com` として認証されたユーザが <span class="masked">`/admin` や `/admin/posts/new` にアクセスすることが許可されているか</span> を確認して、それに応じた処理をするのが「**認可**」になります。
:::

今回は、認証済みのユーザに `/admin` 以下のページを表示し、未認証のユーザをログインページに移動させます。管理用 API (`/api/admin/*`) での認可処理は、次回の講義で実装します。

### フロントエンドの認可、カスタムフックの定義

**フロントエンド**では、SupabaseClient の `auth.getSession()` メソッドを呼び出し、戻り値の `data.session` からセッションを確認します。ログイン済みなら **セッションオブジェクト** が入り、セッションがなければ `null` になります。ユーザのメールアドレス (ログイン ID) は `session.user.email` で取得できます。

しかし、`src/app/admin/` 配下にある全ての `page.tsx` に `auth.getSession()` 関連のロジックを個別に実装することは <span class="masked">コードの重複を招き、保守性を著しく低下</span> させることになります。そのため、ここでは `useAuth` という「**カスタムフック**」の作成と、`layout.tsx` を用いた「**ルートガード** (詳細は後述)」の実装により、認可処理を一元管理するようにしていきます。

まずは、認証状態を取得する処理を「カスタムフック」として実装します。`useState` や `useEffect` などの React フックは、<span class="masked">React の関数コンポーネントか、カスタムフックのトップレベル</span> で呼び出します。カスタムフックの関数名は、`useAuth` のように `use` に続けて大文字で始まる名前を付けます。

::: prompts
- Next.js + TypeScript でウェブアプリを開発しています。「カスタムフック」と「普通の関数」の違いについて教えてください。保守性と再利用性を考えて処理を分離したいと考えているのですが、どちらで実装するべきですか。
:::

認可処理に使用する `useAuth` というカスタムフックを作成します。`src/app/_hooks/useAuth.ts` というファイルを作成して、以下のプログラムを貼り付けてください。 

```ts{.numberLines caption="src/app/_hooks/useAuth.ts (カスタムフックの定義)" }
import { useState, useEffect } from "react";
import { Session } from "@supabase/supabase-js";
import { supabase } from "@/utils/supabase";

export const useAuth = () => {
  const [isLoading, setIsLoading] = useState(true);
  const [session, setSession] = useState<Session | null>(null);
  const [token, setToken] = useState<string | null>(null);

  useEffect(() => {
    // 初期セッションの取得
    const initAuth = async () => {
      try {
        const {
          data: { session },
        } = await supabase.auth.getSession();
        setSession(session);
        setToken(session?.access_token || null);
        setIsLoading(false);
      } catch (error) {
        console.error(
          `セッションの取得に失敗しました。\n${JSON.stringify(error, null, 2)}`,
        );
        setIsLoading(false);
      }
    };
    initAuth();

    // 認証状態の変更を監視
    const { data: authListener } = supabase.auth.onAuthStateChange(
      async (event, session) => {
        setSession(session);
        setToken(session?.access_token || null);
      },
    );

    // アンマウント時に監視を解除（クリーンアップ）
    return () => authListener?.subscription?.unsubscribe();
  }, []);

  return { isLoading, session, token };
};
```

このカスタムフックは `page.tsx` や `layout.tsx`、その他のカスタムフックのなかで、次のように使用します。

```ts{.numberLines caption="useAuthのインポート" }
import { useAuth } from "@/app/_hooks/useAuth";
```

```ts{.numberLines caption="useAuthの使用例" }
const { isLoading, session, token } = useAuth();
```

まずは、useAuth の「使用方法」から先に確認していきます。このフックは、次の3つの値を返します。

- `isLoading` は、認証状態の確認中は「true」となり、確認完了すると「false」になります。
- `session` には、認証済みユーザと確認されたときに **セッション情報** (Sessionオブジェクト) が格納されます。そうでないときは `null` となります (初期状態、つまり `isLoading` が「true」のときも `null` となることに注意してください)。
- `token` には、認証済みユーザと確認されたとき、**バックエンドの認可処理に使うためのアクセストークン** (JWT 形式の文字列) が格納されます。未認証または初期状態では `null` となります。この `token` は[第07回講義](lecture07.html#apiの利用テスト)で学んだ microCMS の API と同様の方法で利用します。

このあとのルートガードでは、`isLoading` が `true` のあいだは認証状態の確認を待ちます。確認が済んだら `session` が `null` のときは <span class="masked">ログインページにリダイレクト</span> し、セッションがあるときは <span class="masked">管理者用ページの内容を表示</span> します。`token` は、次回の講義で管理用 API にリクエストを送るときに使います。

---

次に useAuth の内部処理 `src/app/_hooks/useAuth.ts` を解説します。

まず、**第06行目** から **第08行目** にかけて、`useState` を利用して 3つの状態 (`isLoading`、`session`、`token`) を定義します。初期状態では `isLoading` は `true`、他は `null` になります。

::: {.note .type-tips}

これら3つの値を `useState` を使って「**状態**」として管理することで、これらの値が更新されたときに、それを参照している「Reactコンポーネント」に <span class="masked">再レンダリングがかかる</span> というメリットがあります。通常の変数として定義すると、この便利な「**更新検知の仕組み**」が機能しないことに注意してください。
:::

つづいて、**第10行目** からの `useEffect` は、大きく2つ役割を持ちます。まず、第1の役割として <span class="masked">認証状態の取得</span> を担います。`useAuth()` がコールされたタイミングで `auth.getSession()` を実行し、その結果に応じて、3つの状態 (`isLoading`、`session`、`token`) を更新します。

第2の役割として、<span class="masked">認証状態の変更監視</span> を設定しています。ログアウトなどで認証状態が変化すると、`onAuthStateChange` に登録した関数が呼び出され、`session` と `token` が更新されます。また、コンポーネントがアンマウントされるときには、監視を解除します。

::: prompts
- Next.js でウェブアプリを開発しています。コンポーネントの「マウント」と「アンマウント」とは何ですか。useEffect との関係を含めて解説してください。
:::

**第41行目**では、3つの状態を単一のオブジェクトとして返却し、この useAuth() を使用するコンポーネントから参照できるようにしています。

### useAuth を利用したヘッダの表示パターンの切り替え

認証状態に応じて、次のようにヘッダの表示パターンの切り替え処理 (未認証のときは「**Login**」、認証済みのときは「**Logout**」と表示する処理) を実装していきます。

![img](figs/10/app_05.png)

![img](figs/10/app_06.png)

このような処理を <span class="masked">出し分け</span> や「条件分岐表示」「動的切り替え」のように表現します。

実装例を以下に示します。Header コンポーネントは各自でカスタマイズしていると思うので、必要な部分だけを書き換えてください。

```ts{.numberLines caption="src/app/_components/Header.tsx" }
"use client";
import { cn } from "cn";
import { FontAwesomeIcon } from "@fortawesome/react-fontawesome";
import { faFish } from "@fortawesome/free-solid-svg-icons";
import Link from "next/link";
import { supabase } from "@/utils/supabase"; // ◀ 追加
import { useAuth } from "@/app/_hooks/useAuth"; // ◀ 追加
import { useRouter } from "next/navigation"; // ◀ 追加

const Header: React.FC = () => {
  // ▼ 追加
  const router = useRouter();
  const { isLoading, session } = useAuth();
  const logout = async () => {
    await supabase.auth.signOut();
    router.replace("/");
  };
  // ▲ 追加

  return (
    <header>
      <div className="bg-slate-800 py-2">
        <div
          className={cn(
            "mx-4 max-w-2xl md:mx-auto",
            "flex flex-wrap items-center justify-between gap-2",
            "text-lg font-bold text-white",
          )}
        >
          <div>
            <Link href="/">
              <FontAwesomeIcon icon={faFish} className="mr-1" />
              Header
            </Link>
          </div>
          <nav aria-label="メインメニュー" className="flex flex-wrap gap-3">
            {/* ▼ 追加 */}
            {!isLoading &&
              (session ? (
                <button onClick={logout}>Logout</button>
              ) : (
                <Link href="/login">Login</Link>
              ))}
            {/* ▲ 追加 */}
            <Link href="/about">About</Link>
          </nav>
        </div>
      </div>
    </header>
  );
};

export default Header;
```

**第07行目** で `useAuth` をインポートして、**第13行目** で `useAuth()` を実行し、その戻り値を[分割代入](lecture02.html#分割代入)しています (このコンポーネントでは `token` を使用しないので、`isLoading` と `session` だけを得ています)。

**第38行目** から **第43行目** で、出し分け (条件分岐表示) をしています。未認証のときは `/login` ページにリンクする「Login」を表示し、認証済みの場合は **第14行目** で定義している「**ログアウト処理**」をコールする「Logout」を表示するようにしています。また、認証状態の確認中は、いずれも表示しないようにしています。

**第14行目** では、ログアウト処理を定義しています。また、ログアウト後はトップページにリダイレクトするようにしています。

### 演習

開発モードでアプリを起動し、ヘッダ部が期待するような動作をすることを確認してください。

- ログインしていない状態では、ヘッダ部に「Login」が表示され、クリックすると `/login` に移動する。
- ログイン済みの状態では、ヘッダ部に「Logout」が表示され、クリックすると「ログアウト処理」と「トップページへの移動処理」が実行される。

## ルートガードの実装

ルートガード (Route Guard) とは **認証状態に基づいて特定のルート (URLパス) に対するアクセスを制御し、権限を持たないユーザを適切なページへリダイレクトする機能** を指します。

このブログアプリでは、`/admin/*` へのアクセスがあったとき、ユーザ認証済みであればコンテンツを表示し、そうでなければ **ログインページにリダイレクト** するようなルートガードを構築します。

ルートガードは共通レイアウトの **src/app/admin/layout.tsx** に設置します。[第06回講義](lecture06.html#next.js-のルーティング)で解説したように、このレイアウトは `/admin` や `/admin/posts/new` など、配下のページに適用されます。ここで制御するのは管理画面の表示です。管理用 API では、リクエストを受け取る側での認可が別途必要です。

```
📂 src/app/
├─ 📄 page.tsx
├─ 📄 layout.tsx
└─ 📂 admin/
    ├─ 📄 page.tsx
    ├─ 📄 layout.tsx  # ここにルートガードを設置
    ├─ 📂 categories/
    └─ 📂 posts/
        ├─ 📄 page.tsx
        ├─ 📂 [id]/
        └─ 📂 new/
            └─ 📄 page.tsx
```

![img](figs/10/fig_01.png)

`src/app/admin/layout.tsx` を作成して、以下のプログラムを貼り付けてください。

```ts{.numberLines caption="src/app/admin/layout.tsx (ルートガード)" }
"use client";

import React from "react";
import { useAuth } from "@/app/_hooks/useAuth";
import { useRouter } from "next/navigation";
import { useEffect } from "react";

interface Props {
  children: React.ReactNode;
}
const AdminLayout = ({ children }: Props) => {
  const router = useRouter();
  const { isLoading, session } = useAuth();

  useEffect(() => {
    // 認証状況の確認中は何もせずに戻る
    if (isLoading) {
      return;
    }
    // 認証確認後、未認証であればログインページにリダイレクト
    if (session === null) {
      router.replace("/login");
    }
  }, [isLoading, router, session]);

  // 認証済みが確認できるまでは何も表示しない
  if (!session) {
    return null;
  }
  return <>{children}</>;
};

export default AdminLayout;
```

開発モードで起動し、未ログインの状態でブラウザのアドレスバーから `/admin`、`/admin/posts`、`/admin/posts/new` などにアクセスしてください。ログインページ (`/login`) に移動することを確認します。

### 演習

再利用性と保守性を高めるために、ルートガードの処理を **src/app/\_hooks/useRouteGuard.ts** の **カスタムフック** に分離し、それを **src/app/admin/layout.tsx** から呼び出すようにしてください。

- `useRouteGuard.ts` の実装例は[こちら<i class="fa-solid fa-person-chalkboard"></i>](https://github.com/TakeshiWada1980/Programming3-2026/blob/main/docs/codes/10/code02.ts)
- `layout.tsx` の実装例は[こちら<i class="fa-solid fa-person-chalkboard"></i>](https://github.com/TakeshiWada1980/Programming3-2026/blob/main/docs/codes/10/code03.tsx)

## 課題2

次の `NN-課題2-氏名.docx` を雛形に、「リポジトリのURL」の他、以下の各ページの「**スクリーンショット**」と「**画面や機能の解説・アピールポイント**」を記載して提出してください。

- [雛形ファイル](https://omunet-my.sharepoint.com/:f:/r/personal/z21707r_omu_ac_jp/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Fz21707r%5Fomu%5Fac%5Fjp%2FDocuments%2F%E4%B8%80%E8%88%AC%E5%85%B1%E6%9C%89%2F2026%2DPG3%2D%E8%AA%B2%E9%A1%8C2&share=cgpw4288gjMmSKNDaHLyaA4cEgUDLdOx6pP2ck4xq%5FEdwALaYQ)

- 注意: ワードファイルの編集には、ウェブ版の Office (Microsoft 365 for the web) ではなく、ローカルアプリ版の Office を使用してください。**ウェブ版を使用すると体裁が大きく崩れます**。また、提出後、Teams のプレビュー画面 (提出物の確認画面) では体裁が乱れることがありますが、ダウンロードして開いたときに体裁が乱れてなければ問題ありません。課題を評価する際は、ファイルをダウンロードしてローカルアプリ版で開いて閲覧します。
- 注意: スクリーンショットは、**PC版** と **スマートフォン版** ( [次のセクション](lecture10.html#スマホ版のスクショの撮影方法) で指定する方法で撮影) の「両方」をつけてください。

|URL|処理|
|---|---|
|/admin/categories|カテゴリの一覧表示、編集ページへのリンク、削除機能 (オプション)|
|/admin/posts|投稿記事の一覧表示、編集ページへのリンク、削除機能 (オプション)|
|/admin/posts/[id]|投稿記事の編集 (削除を含む)|


- **_提出期限_** : **12月27日 (日) 23時**
  - 課題の採点後は、**修正版の再提出や追提出があっても原則として再評価はしません**。
  - 担当教員に事前に相談することなく、提出期限から168時間（＝1週間・7日間）を超過して提出されたもの（再提出を含む）は、未提出と同じ0点評価とします。
- **_提出先_** : Teams
- **_ファイル形式_** : 
  - <font color="deeppink"><b>PDF に変換せずにワードファイルのまま提出してください</b></font> ( `.docx` 形式)。不備は一律で「6点減😭」とします。
  - ファイル名は `NN-課題2-氏名.docx` としてください。`NN` は **ゼロ埋め2桁の出席番号 (本年度のもの)**、氏名はフルネームとして、ハイフンや数字は全て半角文字としてください。姓と名の間には <u>スペースを入れない</u> でください。不備は一律で「2点減😭」とします。
    - 例: `03-課題2-高専太郎.docx`
    - 例: `16-課題2-寝屋川次郎.docx` 
    - Teams の仕様上、<font color="deeppink"><b>課題を再提出するとファイル名の末尾に番号が自動的に付きますが、その番号は気にする必要はありません</b></font> (減点されません)。
- **_採点_** : 「16点」を標準として「20点満点」で評価します。学年末の成績評価の際には「重み」が付けられます。
    - Wordファイル上の体裁の乱れに注意してください。
    - 画面表示やバリデーションなどの UI/UX の工夫、機能の追加、[react-hook-form や zod](https://www.google.com/search?q=zod+react+hook+form) の利用などがあれば、アピールポイントとして、ワードファイル内に記載してください。
- 提出された課題 (ワードファイル) はクラスの学生に共有します。
- 昨年度の制作物は Teams で共有しているので参考にしてください。

### 提出ファイル作成に関する注意事項

[雛形のWordファイル](https://omunet-my.sharepoint.com/:f:/r/personal/z21707r_omu_ac_jp/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Fz21707r%5Fomu%5Fac%5Fjp%2FDocuments%2F%E4%B8%80%E8%88%AC%E5%85%B1%E6%9C%89%2F2026%2DPG3%2D%E8%AA%B2%E9%A1%8C2&share=cgpw4288gjMmSKNDaHLyaA4cEgUDLdOx6pP2ck4xq%5FEdwALaYQ) は、ダウンロードして、必ず **デスクトップアプリ版の Word を使って編集** してください。

![img](figs/10/kadai-01-3.png)

ブラウザ版 (Word for the Web) や Teams 版で閲覧・編集すると、体裁や設定が崩れることがあります（減点対象）。ブラウザで開いてしまった場合は、次の手順でデスクトップアプリで開き直してください。

![img](figs/10/kadai-01-1.png)

Word のオプションから「**画像が自動圧縮されない設定になっていること**」を確認してください。

![img](figs/10/kadai-01-2.png)


### スマホ版のスクショの撮影方法

課題に添付するスマートフォン表示のスクリーンショット (iPhone 16 Plus を想定) は、必ず以下の手順で取得してください。

![img](figs/10/chrome_01.png)

![img](figs/10/chrome_02.png)

名前を「**iPhone 16 Plus**」、画面サイズを「**430x932**」に設定したエミュレートデバイスを追加してください。

![img](figs/10/chrome_03.png)

デバイスから「**iPhone 16 Plus**」を選択して、「**Capture full size screenshot** (**フルサイズのスクリーンショットをキャプチャ**)」を使って画面全体のスクリーンショットを取得してください。

- デバイス表示ツールバーの Zoom (図では `125%`) は、プレビューの表示倍率です。撮影するときは、設定した画面サイズを確認してください。
- 必要に応じて **下部の余白はトリミング** してください。

![img](figs/10/chrome_04.png)
