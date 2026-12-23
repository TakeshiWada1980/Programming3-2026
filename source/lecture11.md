---
var:
  header-title: "2026-3I プログラミング3 第11回 講義資料"
  header-date: "2026年12月25日（金）1時限"
---

# 第11回 3I-プログラミング3

## 連絡・概要

- 次回、「**小テスト8**」を実施します。
- [課題2](lecture10.html#課題2) の提出期限は **12月27日 (日) 23時** です。

### Supabase プロジェクトの稼働状況の確認

前回講義で解説したように、Free プランで作成した Supabase のプロジェクトは、過去 7 日間のデータベースの利用が少ないと「**paused**」(停止中) になることがあります。Projects の一覧で、ブログアプリ用のプロジェクトが稼働していることを確認してください。

**▼▼ paused になってしまった Supabase プロジェクトの例**

![img](figs/10/supabase_28.png)

「**Project is paused**」と表示されている場合は、[前回講義の停止・復元手順](lecture10.html#prismaのデータベース接続情報の更新) を参照して、プロジェクトを再開してください。

## バックエンドにおけるアクセス制御

前回講義では、フロントエンド側で **SupabaseClient** (＝`@supabase/supabase-js`) を利用した「**アクセス制御** (ログイン機能・認証)」を実装しました。これにより、未認証のユーザ (＝ログインしていないユーザ) は `/admin` や `/admin/posts/new` などの <span class="masked">管理者用のページにアクセスできない仕組み</span> を構築しました。

管理者用の画面へのアクセスは制限できました。一方、記事やカテゴリを変更する API でも、リクエストを送ったユーザを確認する必要があります。

::: {.balloon .char-01 .face-05 .tone-blue}
つまり、現状、**バックエンド側では「アクセス制御ができていない状態」** (＝<u>ウェブアプリとして大きな問題がある状態</u>) となっています。
:::

今回講義の前半では、この問題を解決すべく **バックエンド側の認証 / 認可の処理を実装** していきます。

### バックエンドの認証戦略

フロントエンドのログインページ (`/login`) では「**ID (=メールアドレス)**」と「**パスワード**」を使った**認証** をしました。つまり「**あなたが、本当にあなたであること**」の確認をしました。

バックエンド (ウェブAPI) においても、同様に、IDとパスワードを使った認証は <span class="masked">可能</span> です。しかし、その場合、ウェブAPIにリクエストを送るたびに、ID・パスワードの添付が必要となります。HTTPS通信により暗号化は確保されますが、**頻繁に認証情報を送信することはセキュリティ上のリスク** となります。また、バックエンドにおいても、<span class="masked">「IDとパスワードが正しい組み合わせであるか？」を頻繁にデータベースに問い合わせること</span> は大きな負荷となります (DBに対する問い合わせは、処理時間上のボトルネックとなります) 。

そこで、ログイン時に発行された <span class="masked">アクセストークン (JWT: JSON Web Token)</span> をウェブ API に送ります。[前回講義](lecture10.html#ログイン処理の解説) で取得したトークンを使うことで、API を呼び出すたびに ID とパスワードを送る必要がなくなります。

JWT には署名があり、発行元や内容が改変されていないことを検証できます。今回は、API で受け取ったトークンを Supabase Auth に渡し、ユーザを確認してから投稿やカテゴリの変更を許可します。

以下、バックエンド (＝ウェブAPI) における「**トークンを使用した認証・認可**」の具体的な方法について解説していきます。

### バックエンドプログラムの変更

記事やカテゴリの追加、編集、削除を行う `/api/admin/` 配下の API で、**ログイン済みのユーザからのリクエストだけを受け付ける**ようにします。前回の手順どおり、Supabase Auth のユーザは、管理者として作成したアカウントに限定しておいてください。

まず、**src/lib/requireAdmin.ts** を作成してください。各 API で使う認証処理をここにまとめます。

```ts{.numberLines caption="src/lib/requireAdmin.ts"}
import { NextResponse } from "next/server";
import { supabase } from "@/utils/supabase";

export const requireAdmin = async (req: Request) => {
  const token = req.headers.get("Authorization");
  if (token) {
    const { data, error } = await supabase.auth.getUser(token);
    if (!error && data.user && !data.user.is_anonymous) return null;
  }

  return NextResponse.json({ error: "ログインが必要です" }, { status: 401 });
};
```

第 05 行目で HTTP ヘッダの `Authorization` からトークンを読み取り、第 07 行目の [`getUser(token)`](https://supabase.com/docs/reference/javascript/auth-getuser) で Supabase Auth に問い合わせます。ユーザを確認できたら `null` を返します。トークンが届いていない場合や、期限切れなどで確認できない場合は **401 Unauthorized** を返します。

`getUser(token)` の `data.user` からは、`id` (UID) や `email` を取得できます。ダッシュボードの **Authentication → Users** で、それぞれに対応する列を確認できます。

![img](figs/11/supabase_01.png)

次に、投稿記事の新規作成 API の先頭に、`requireAdmin` の呼び出しを追加します。`authError` に 401 のレスポンスが入っていたら、そこで処理を終えます。ユーザを確認できた場合は、これまでどおり投稿記事を追加します。

```ts{.numberLines caption="src/app/api/admin/posts/route.ts (抜粋)"}
// 省略
import { requireAdmin } from "@/lib/requireAdmin";
// 省略

export const POST = async (req: NextRequest) => {
  const authError = await requireAdmin(req);
  if (authError) return authError;

  // 以下、投稿記事を追加する処理
  // 省略
};
```

### フロントエンドプログラムの変更

つづいて、ウェブAPIに対するHTTPリクエストのヘッダの <span class="masked">Authorizationフィールド</span> に「**トークン**」を付加するように **フロントエンド側のプログラム** に手を加えていきます。記事の新規作成ページ (`src/app/admin/posts/new/page.tsx`) に対する変更例 (抜粋) を以下に示します。

- 全体コードについては [こちら<i class="fa-solid fa-person-chalkboard"></i>](https://github.com/TakeshiWada1980/Programming3-2026/blob/main/docs/codes/11/code01.tsx) を参照してください。

```ts{.numberLines caption="src/app/admin/posts/new/page.tsx (抜粋・Authorizationフィールドの追加)"}
// 省略
import { useAuth } from "@/app/_hooks/useAuth";
// 省略

const Page: React.FC = () => {
  // 省略
  const { token } = useAuth(); // トークンの取得
  // 省略

  // フォームの送信処理
  const handleSubmit = async (e: React.FormEvent<HTMLFormElement>) => {
    e.preventDefault();
    if (!token) {
      window.alert("予期せぬ動作：トークンが取得できません。");
      return;
    }
    // 省略
    try {
      // 省略
      const res = await fetch(requestUrl, {
        method: "POST",
        cache: "no-store",
        headers: {
          "Content-Type": "application/json",
          Authorization: token, // ◀ 追加
        },
        body: JSON.stringify(requestBody),
      });
      // 省略
    } catch (error) {
      // 省略
    }
    // 省略
  }
  // 省略
};
export default Page;
```

第 02 行目では、[前回講義](lecture10.html#フロントエンドの認可カスタムフックの定義) で作成した `useAuth` をインポートしています。第 07 行目で `token` を取得し、フォーム送信時にトークンがなければアラートを表示して処理を中断します。

`fetch` の `headers` に `Authorization: token` を追加すると、次のような HTTP ヘッダが送信されます。

```
Authorization: eyJhbGciOiJIUzI1....
Content-Type: application/json
```

::: {.note .type-senior}
**Authorization ヘッダについて**

今回のコードは、`Authorization` ヘッダにトークンをそのまま入れています。[RFC 6750](https://openid-foundation-japan.github.io/rfc6750.ja.html) の方式では、次のように `Bearer` を付けて送信します。その場合、API は `Bearer` の後ろのトークンを取り出して `getUser` に渡します。

```
Authorization: Bearer eyJhbGciOiJIUzI1....
```
:::

#### 演習 (<i class="fa-solid fa-stopwatch"></i> 15分) 

認証済みのユーザだけが記事を新規作成できるように、次のファイルを作成・変更してください。

- `src/lib/requireAdmin.ts`
- `src/app/api/admin/posts/route.ts`
- `src/app/admin/posts/new/page.tsx`

ログインして記事を投稿できることを確かめてください。続いて、次のようにテスト用の無効なトークンを送って、**401 Unauthorized** が返り、記事が追加されないことを確認してください。確認したら元に戻してください。

```ts{.numberLines caption="src/app/admin/posts/new/page.tsx (抜粋・不正なトークンでリクエストを送信)"}
const res = await fetch(requestUrl, {
  method: "POST",
  cache: "no-store",
  headers: {
    "Content-Type": "application/json",
    Authorization: "invalid-token", // 動作確認用
  },
  body: JSON.stringify(requestBody),
});
```

#### 演習 (宿題: <i class="fa-solid fa-stopwatch"></i> 70分) 

記事の新規作成と同様に、次の API の先頭でも `requireAdmin` を呼び出してください。また、これらの API を呼び出す画面では、リクエストの `Authorization` ヘッダに `useAuth` で取得したトークンを設定してください。変更後は、ログインした状態で各操作ができることを確認してください。

- **PUT** /api/admin/posts/[id]
- **DELETE** /api/admin/posts/[id]
- **POST** /api/admin/categories
- **PUT** /api/admin/categories/[id]
- **DELETE** /api/admin/categories/[id]

## 画像アップロード機能の実装

ここでは、投稿記事にカバー画像 (CoverImage) を添付するための「**ファイルアップロード機能**」を実装していきます。

投稿記事の「タイトル」や「本文」などの文字列は Supabase の **RDBシステム (PostgreSQL)** に保存するように実装してきました。しかし、RDB は基本的に <span class="masked">「文字列」や「数値」などのデータ管理に特化して設計</span> されたものであり、**「画像」や「PDF」などのバイナリファイルの保存や管理には適していません**。バイナリデータを文字列に変換して保存することは技術的には可能ですが、パフォーマンスやストレージ利用効率の観点から推奨されません。

以上のことから、画像ファイルの保存 (アップロード) については、Supabase が提供する「**ストレージ機能** ( [Supabase Storage](https://supabase.com/docs/guides/storage) )」を利用するように設計と実装をしていきます。

### 準備 (Supabaseの設定)

まずは、Supabase のウェブページ上で、**ストレージ機能を利用するための準備** (＝**保存領域の設定とセキュティ設定**) を行なっていきます。

[Supabase](https://supabase.com/) にアクセスして、ログインして (前回講義では GitHub連携でログインできるように設定しました)、ブログアプリ用に作成したプロジェクト (**Next-Blog-App**) を選択してください。

![img](figs/11/supabase_00.png)

左側のメニューから **Storage → Files** を開き、**Buckets** タブの **New bucket** を選択してください。Supabase Storage のバケット (Bucket) は、ファイルやフォルダをまとめる保存領域です。

![img](figs/11/supabase_02.png)

**Create file bucket** が開いたら、**Bucket name** に `cover-image` を入力し、**Public bucket** をオンにしてください。公開バケットの画像は、URL を知っていればログインせずに表示できます。アップロードや削除などの操作は、RLS ポリシーで許可します。

![img](figs/11/supabase_03.png)

設定できたら **Create** を押下してください。

次に、**Files** 画面の **Policies** タブを開きます。バケット名が `cover-image` であることを確認し、その右側の **New policy** を押下してください。

![img](figs/11/supabase_04.png)

「**Get started quickly** (クイックセットアップ)」を選択してください。

![img](figs/11/supabase_05.png)

つづいて **Give users access to a folder only to authenticated users** を選択し、**Use this template** を押下してください。

![img](figs/11/supabase_06.png)

**Allowed operation** で `SELECT`、`INSERT`、`UPDATE`、`DELETE` がすべて選択された状態にしてください。**Target roles** と **Policy definition** はテンプレートの設定のまま、**Review** を押下してください。

![img](figs/11/supabase_07.png)

各操作のポリシーを作成する SQL が表示されます。例えば、`INSERT` (ファイルの追加) の SQL は次のようになります。ポリシー名の末尾は自動で付けられます。

```sql{caption="INSERTに際して適用するRLSポリシー"}
CREATE POLICY "Give users authenticated access to folder xxxxxxx_1"
ON storage.objects FOR INSERT TO public
WITH CHECK (
  bucket_id = 'cover-image'
  AND (storage.foldername(name))[1] = 'private'
  AND auth.role() = 'authenticated'
);
```

このポリシーは、次の 3 つの条件をすべて満たす場合にアップロードを許可します。

- アップロード先のバケット (bucket_id) が `cover-image` である
- ファイルの保存先の先頭フォルダが `private` である
- リクエストを送ったユーザのロールが `authenticated` (認証済み) である

ざっくりと内容を確認したら「**Save policy**」ボタンを押下してください。

![img](figs/11/supabase_08.png)

`cover-image` の下に 4 つのポリシーが並んでいることを確認してください。**APPLIED TO** には `public` と表示され、ログイン済みかどうかの判定には SQL の `auth.role() = 'authenticated'` が使われます。

![img](figs/11/supabase_09.png)

以上で、Supabase側における利用準備は完了です。

### 確認 (Supabaseの設定)

Supabase のストレージ機能が「**適切に設定できていること**」を確認していきます。手動で画像をアップロードして、その画像を取得する URL が得られることを確認していきます。

まず、[テスト画像 (黄)](figs/11/cover-img-yellow.jpg)をダウンロード (＝右クリックして「**名前を付けてリンク先を保存**」を選択) して、デスクトップなどに `cover-img-yellow.jpg` という名前で保存してください。

次に **Files → Buckets** に戻り、`cover-image` を選択してください。

![img](figs/11/supabase_10-a.png)

**Create folder** を選択して、`private` というフォルダを作成してください。

![img](figs/11/supabase_10-b.png)


作成した `private` フォルダを選択して (<u>ここでしっかりと選択しないと、以降の操作が狂うので注意</u>) 、「**Upload files**」をクリックして、さきほどダウンロードした画像ファイル (`cover-img-yellow.jpg`) をアップロードしてください (ドラッグアンドドロップでもアップロードできます)。

![img](figs/11/supabase_11.png)

アップロードした画像を選択し、**File Preview** にある **Get URL** を押下して URL をコピーしてください。

![img](figs/11/supabase_12.png)

**ウェブブラウザのアドレスバーにURLを貼り付けて画像が取得できること**を確認してください。この際、以下の URL のように「`cover-image` というバケットの `private` フォルダにアップした `cover-img-yellow.jpg`」という階層的な構造のパスになっていることを確認しておいてください。

- `https://XXXX.supabase.co/storage/v1/object/public/cover-image/private/cover-img-yellow.jpg`
    - `XXXX` を自分の Supabase プロジェクトの Project ID に読み替えてください。

### 準備 (フロントエンド開発)

つづいて、ローカルのプロジェクトにおいて、画像をアップロードする準備をしていきます。

VSCode に戻って、画像ファイルの内容からハッシュ値を求めるための `crypto-js` と、その型定義をインストールしてください。

```bash
npm i --save-exact crypto-js@4.2.0
```

```bash
npm i -D --save-exact @types/crypto-js@4.2.2
```

次に、Supabase Storage の画像をアプリで使えるように、プロジェクト直下の **next.config.ts** の `images.remotePatterns` に Supabase 用の設定を追加してください。設定ファイルの役割は [第 07 回講義](lecture07.html#動作確認と画像取得に関する設定変更) で確認できます。

```ts{.numberLines caption="next.config.ts"}
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  cacheComponents: false,
  devIndicators: false,
  turbopack: {
    rules: {
      "*.css": {
        loaders: ["@tailwindcss/turbopack"],
        as: "*.css",
      },
    },
  },
  images: {
    remotePatterns: [
      { protocol: "https", hostname: "placehold.jp" },
      {
        protocol: "https",
        hostname: "avataaars.io",
      },
      { protocol: "https", hostname: "w1980.blob.core.windows.net" },
      { protocol: "https", hostname: "images.microcms-assets.io" },
      {
        protocol: "https",
        hostname: "**.supabase.co",
        pathname: "/storage/v1/object/public/cover-image/**",
      },
    ],
  },
};

export default nextConfig;
```

また、以下のテスト画像をデスクトップなどにダウンロード (リンクを右クリックして「**名前を付けてリンク先を保存**」) しておいてください。**画像の名前は変更せずに、そのまま使用してください**。

- [cover-img-green.jpg](figs/11/cover-img-green.jpg)
- [cover-img-red.jpg](figs/11/cover-img-red.jpg)
- [cover-img-purple.jpg](figs/11/cover-img-purple.jpg)

### 画像アップロードのプロトタイプの実装

画像のアップロード機能は、記事の**新規作成** (`/admin/posts/new`) と**編集** (`/admin/posts/[id]`) の2つのページに実装が必要になります。

しかし、既に、これらのページにはフォームや関連処理が色々と記述されているため、独立した別のページに「画像のアップロード機能」を実装し、<u>そこで「処理の理解」と「動作確認」ができてから</u>、それを各ページに移植していきたいと思います。

まずは `src/app/playground/upload-img/page.tsx` を作成し、画像を Supabase Storage にアップロードする次のコードを貼り付けてください。

```ts{.numberLines caption="src/app/playground/upload-img/page.tsx "}
"use client";
import { useState, ChangeEvent } from "react";
import { useAuth } from "@/app/_hooks/useAuth";
import { supabase } from "@/utils/supabase";
import { cn } from "cn";

const Page: React.FC = () => {
  const bucketName = "cover-image";
  const [coverImageUrl, setCoverImageUrl] = useState<string | undefined>();
  const [coverImageKey, setCoverImageKey] = useState<string | undefined>();
  const { session } = useAuth();

  const handleImageChange = async (e: ChangeEvent<HTMLInputElement>) => {
    setCoverImageKey(undefined); // 画像のキーをリセット
    setCoverImageUrl(undefined); // 画像のURLをリセット

    // 画像が選択されていない場合は戻る
    if (!e.target.files || e.target.files.length === 0) return;

    // 複数ファイルが選択されている場合は最初のファイルを使用する
    const file = e.target.files?.[0];
    // バケット内のパスを指定
    const path = `private/${file.name}`;
    // ファイルが存在する場合は上書きするための設定 → upsert: true
    const { data, error } = await supabase.storage
      .from(bucketName)
      .upload(path, file, { upsert: true });

    if (error || !data) {
      window.alert(`アップロードに失敗 ${error.message}`);
      return;
    }
    // 画像のキー (実質的にバケット内のパス) を取得
    setCoverImageKey(data.path);
    const publicUrlResult = supabase.storage
      .from(bucketName)
      .getPublicUrl(data.path);
    // 画像のURLを取得
    setCoverImageUrl(publicUrlResult.data.publicUrl);
  };

  // ログインしていないとき (＝supabase.storageが使えない状態のとき)
  if (!session) return <div>ログインしていません。</div>;

  return (
    <div>
      <input
        id="imgSelector"
        type="file" // ファイルを選択するinput要素に設定
        accept="image/*" // 画像ファイルのみを選択可能に設定
        onChange={handleImageChange}
        className={cn(
          "file:rounded file:px-2 file:py-1",
          "file:bg-blue-500 file:text-white hover:file:bg-blue-600",
          "file:cursor-pointer",
        )}
      />
      <div className="text-sm break-all">coverImageKey : {coverImageKey}</div>
      <div className="text-sm break-all">coverImageUrl : {coverImageUrl}</div>
    </div>
  );
};

export default Page;
```

開発モード (`npm run dev`) でアプリを立ち上げて `/playground/upload-img` にアクセスして、次のような画面が表示されることを確認してください。**ログインしていないときは、ログインしてからアクセスしてください**。

![img](figs/11/app_01.png)

次に「**ファイルを選択**」ボタンを押下して、ファイル選択ダイアログを表示し、予めダウンロードしておいた [cover-img-green.jpg](figs/11/cover-img-green.jpg) を選択してください。そして、画面上の `coverImageKey` と `coverImageUrl` がどのような値になるか確認してください (更新まで数秒かかる場合があります)。

![img](figs/11/app_02.png)

::: {.balloon .char-01 .face-05 .tone-blue}
ページを再読み込みして、もう一度 **ファイルを選択** から同じ `cover-img-green.jpg` を選んでください。上書きできたことを、画面の表示とデベロッパーツールのコンソールで確認してください。
:::

Supabase の **Storage → Files** で `cover-image` の `private` フォルダを開き、`cover-img-green.jpg` が保存されていることを確認してください。

![img](figs/11/supabase_13.png)

#### 演習

- `ほげほげ.png` や `ぴよぴよ.png` など、**名前に日本語を含む画像ファイル**をアップロードしようとすると、どのようになるか確認してください。
- **第23行目** の `` `private/${file.name}` `` を `` `hoge/${file.name}` `` に変更して (つまり、保存先のフォルダを `private` 以外のものに設定して) cover-img-green.jpg のアップロードを試みるとどのようになるか確認してください。試したあとは、元に戻しておいてください。
- **第27行目** の `upsert: true` を `upsert: false` に変更して cover-img-green.jpg のアップロードを試みるとどのようになるか確認してください。試したあとは、元に戻しておいてください
   - **Upsert** とは <span class="masked">Insert と Update を合体させた造語</span> で、当該ファイルが存在していなければ挿入 (Insert)、存在していれば更新 (Update) という意味になります。


### プログラムの解説

ファイルアップロードは、**第04行目** でインポートした SupabaseClient を使って **第25行目** で実行しています。

```ts{.numberLines caption="src/app/playground/upload-img/page.tsx (抜粋)" startFrom="25"}
const { data, error } = await supabase.storage
  .from(bucketName)
  .upload(path, file, { upsert: true });
```

`from` の引数には「**バケットの名前** (実体は **第08行目** で `"cover-image"` を設定)」を与え、`upload` の各引数には、次の値を与えます。

- **第1引数**: バケット内のパスを与えます。先に設定した INSERT に関する **RLSポリシー** に従って `private/` から開始する必要があります。それにつづく名前には <span class="masked">日本語や特定の記号などを含めること</span> ができません。
   - `ほげほげ.png` のようなファイルを選択してアップロードしようとすると `Invalid key: private/ほげほげ.png` のようなエラーになります。
   - `private/` 以外の位置にアップロードしようとすると `new row violates row-level security policy` のようなエラーとなります。
- **第2引数**: 単体のファイルを与えます。アップロードできるファイルサイズに制限があります([詳細](https://supabase.com/docs/guides/storage/uploads/file-limits))。
- **第3引数**: 各種オプションをオブジェクト形式で指定します。
    - `upsert`: ファイルが存在する場合に上書き更新を許可するかを設定します。

upload メソッドの戻り値は、`data` と `error` になります。アップロードに失敗すると `error` にエラーオブジェクトが格納され、**第29行目** の if文によってアラートを表示して処理を中断します。

```ts{.numberLines caption="src/app/playground/upload-img/page.tsx (抜粋)" startFrom="29"}
if (error || !data) {
  window.alert(`アップロードに失敗 ${error.message}`);
  return;
}
// 画像のキー (実質的にバケット内のパス) を取得
setCoverImageKey(data.path);
const publicUrlResult = supabase.storage
  .from(bucketName)
  .getPublicUrl(data.path);
// 画像のURLを取得
setCoverImageUrl(publicUrlResult.data.publicUrl);
```

アップロードに成功すると、`data.path` に **バケット内のパス** が入ります (第 23 行目で設定した値)。この値を `coverImageKey` として状態 (State) にセットしています。

そして、この値 (`data.path`) を引数に与えて `getPublicUrl` メソッドを実行すると、その画像にアクセスするための URL を得ることができます。この URL については <span class="masked">Supabase の都合で変更になる可能性</span> があるため、`getPublicUrl` を経由して取得するようにしてください。

また、URLが変更になる可能性を考慮し、**データベースにも coverImageUrl ではなく coverImageKey のほうを保存**するように変更してください (あとで)。

<div class="note type-tips">
**補足**

`supabase.storage.from("XXX").getPublicUrl("YYY")` は **ログインしていない状態** でも呼び出すことができます。つまり、`/` や `/posts/[id]` などのログイン不要のページでも使用することができます。  
</div>

### 画像アップロードのプロトタイプの改良1

アップロードしようする画像ファイルの名前に **日本語や特定記号が含まれているとアップロードできない問題 (処理が失敗する問題)** を解決していきます。

ここでは、画像ファイルの内容から計算したハッシュ値を、保存するときのファイル名に使います。同じ内容のファイルは元の名前が違っても同じハッシュ値になるので、同じキーに保存できます。

**(プロンプト例)**

> ファイルのハッシュ値とは何ですか。また、クラウドストレージにアップする際、日本語を含むファイルネームは適さないので、ハッシュ値を計算して、それをファイルネームとして使用すると説明されました。噛み砕いて解説してください。

ファイルネームをハッシュ値に置き換えてアップロードするように改良したプログラムを以下に示します。

```ts{.numberLines caption="src/app/playground/upload-img/page.tsx (改良1)"}
"use client";
import { useState, ChangeEvent } from "react";
import { useAuth } from "@/app/_hooks/useAuth";
import { supabase } from "@/utils/supabase";
import { cn } from "cn";
import CryptoJS from "crypto-js"; // ◀ 追加

// ファイルのMD5ハッシュ値を計算する関数
const calculateMD5Hash = async (file: File): Promise<string> => {
  const buffer = await file.arrayBuffer();
  const wordArray = CryptoJS.lib.WordArray.create(buffer);
  return CryptoJS.MD5(wordArray).toString();
};

const Page: React.FC = () => {
  const bucketName = "cover-image";
  const [coverImageUrl, setCoverImageUrl] = useState<string | undefined>();
  const [coverImageKey, setCoverImageKey] = useState<string | undefined>();
  const { session } = useAuth();

  const handleImageChange = async (e: ChangeEvent<HTMLInputElement>) => {
    setCoverImageKey(undefined); // 画像のキーをリセット
    setCoverImageUrl(undefined); // 画像のURLをリセット

    // 画像が選択されていない場合は戻る
    if (!e.target.files || e.target.files.length === 0) return;

    // 複数ファイルが選択されている場合は最初のファイルを使用する
    const file = e.target.files?.[0];
    // ファイルのハッシュ値を計算
    const fileHash = await calculateMD5Hash(file); // ◀ 追加
    // バケット内のパスを指定
    const path = `private/${fileHash}`; // ◀ 変更
    // ファイルが存在する場合は上書きするための設定 → upsert: true
    const { data, error } = await supabase.storage
      .from(bucketName)
      .upload(path, file, { upsert: true });

    if (error || !data) {
      window.alert(`アップロードに失敗 ${error.message}`);
      return;
    }
    // 画像のキー (実質的にバケット内のパス) を取得
    setCoverImageKey(data.path);
    const publicUrlResult = supabase.storage
      .from(bucketName)
      .getPublicUrl(data.path);
    // 画像のURLを取得
    setCoverImageUrl(publicUrlResult.data.publicUrl);
  };

  // ログインしていないとき (＝supabase.storageが使えない状態のとき)
  if (!session) return <div>ログインしていません。</div>;

  return (
    <div>
      <input
        id="imgSelector"
        type="file" // ファイルを選択するinput要素に設定
        accept="image/*" // 画像ファイルのみを選択可能に設定
        onChange={handleImageChange}
        className={cn(
          "file:rounded file:px-2 file:py-1",
          "file:bg-blue-500 file:text-white hover:file:bg-blue-600",
          "file:cursor-pointer",
        )}
      />
      <div className="text-sm break-all">coverImageKey : {coverImageKey}</div>
      <div className="text-sm break-all">coverImageUrl : {coverImageUrl}</div>
    </div>
  );
};

export default Page;
```

**第06行目** で、ハッシュ値を計算するためのライブラリをインポートしています。このライブラリは[準備 (フロントエンド開発)](lecture11.html#準備-フロントエンド開発)のセクションでインストールしました。

**第09行目** から **第13行目** で、ファイルを引数に受け取り、戻り値としてハッシュ値 (文字列) を返す関数 `calculateMD5Hash` を定義しています。内容は理解する必要はありません (割り切ってブラックボックスとして使いましょう)。なお、ここでは `page.tsx` のなかに関数を定義していますが、実際には `src/app/_utils/calculateMD5Hash.ts` などに分離することが望ましいです。

**第31行目** で、上記の関数をコールしてハッシュ値を変数 `fileHash` に格納しています。そして、そのハッシュ値を使って **第33行目** でバケット内のパスを設定しています。

改良後のプログラムを実行して、<span class="masked">ファイルネームに日本語を含む画像でもエラーにならずアップロードできること</span> を確認してください (Supabaseのサイトでも、問題なくアップロードされていることを確認してください)。また、同じファイルであれば <span class="masked">同じハッシュ値になること</span> を確認してください。

![img](figs/11/app_03.png)

なお、ファイルアップロードの際に、**MIMEタイプ** (＝ファイルの種類を示す識別子) が適切に設定されるため、ファイルネームから「**拡張子**」が失われても問題なく機能します。

![img](figs/11/supabase_14.png)

**(プロンプト例)**

> MIMEタイプとは何ですか。拡張子との違いを教えてください。

以上で、画像をアップロードして公開 URL を取得するプロトタイプができました。宿題では、これを投稿記事の新規作成ページ (`/admin/posts/new`) と編集ページ (`/admin/posts/[id]`) に組み込みます。

<div class="note type-senior">
**ファイルセレクタの外観設定**

`<input type="file"/>` の外観 (スタイル) を詳細に設定したいときは...

1. `<input type="file" ...>` に `hidden` 属性を与えて「**非表示**」にする。
2. 新たにボタン要素 `<button>` を追加し、外観をカスタマイズする。
3. このボタンが押下されたときに <u>プログラムを使って非表示になっているinput要素に対してクリックイベント</u> を発生させる。

という方法をとります。詳しくは [こちら](https://takeshiwada1980.github.io/Programming3-2024/lecture11.html#画像アップロードのプロトタイプの改良3) を参照してください。
</div>


## 宿題

投稿記事の「新規作成ページ」と「編集ページ」に画像アップロード機能を組み込み、次の点に注意しながらブログアプリを完成させてください。

- 新規作成・編集フォームで画像を選べるようにし、投稿時に `cover-image` バケットへアップロードしてください。アップロードで取得した `coverImageKey` を API に送ります。編集時に新しい画像を選ばなければ、今の画像を使います。
- **prisma/schema.prisma** の `Post` モデルで、画像のフィールドを `coverImageKey String @map("coverImageURL")` に変更してください。`@map` で既存の列に対応づけるので、投稿を残したまま変更できます。
    - `npx prisma generate --config prisma7.config.ts` を実行し、VSCode を再読み込みしてください。API のリクエストやレスポンス、関連する型、`prisma/seed.ts` でも、新しいフィールド名を使ってください。
- 投稿記事の詳細画面 (`/posts/[id]`) では、`coverImageKey` に保存されたキーから `supabase.storage.from("cover-image").getPublicUrl(coverImageKey)` で URL を取得して、画像を表示してください。既存の記事に保存されている画像 URL はそのまま表示に使えます。
- 画像付きで新規投稿し、編集で画像を差し替えたときに詳細画面へ反映されることを確認してください。`npm run lint` と `npm run build` も実行してください。

なお、**_課題3_** (最終課題) は **オリジナルのウェブアプリ** (＝このブログアプリを土台に独自要素を追加したもので可) を考案・開発・デプロイしてもらう内容となります。なお、就活用のポートフォリオでは、実装技術に加えて、**課題発見能力** (<span class="masked">開発の着想や動機</span>) や**課題解決能力** (<span class="masked">独創性やユニークな着眼点</span>) なども評価されます。単純に既成品をクローンしただけのアプリでは、あまり評価されないそうです...。 

## 次回講義

次回の講義では、完成したブログアプリを Vercel というクラウドプラットフォームにデプロイする方法について紹介します (このブログアプリは、バックエンド処理を必要とするので GitHubPages にはデプロイできません)。

