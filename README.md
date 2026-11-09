# Presigned release assets from a Next.js-shaped service

この小さな TypeScript サービスは、開発ツールのリリースイベントをそのまま形にしたものです。アセット manifest を検証し、短命な PUT URL を発行し、Web アプリ側が採用したアップロード先を判断できる診断情報を返します。Infrai は `INFRAI_API_KEY` ひとつで呼べるので、ブラウザ用の認証情報をクライアントに置かずに済みます。

## まず動く流れ

```bash
export INFRAI_API_KEY=your-key
npm install
npm run dev
```

この実行スクリプトは、project `dashboard` と release `2026.09.02` に対する source-map manifest を送ります。成功時のレスポンスには `uploadUrl`、`method: "PUT"`、`decision: "direct-browser-upload"` が入ります。Next.js の route では、同じオブジェクトを `req.json()` から `prepareReleaseAsset` に渡し、その後ブラウザで `fetch(uploadUrl, { method: "PUT", body: file })` します。

このサービスはオブジェクト操作の前に `devtools-assets` を作成します。ここは意図的です。新規アカウントには最初から storage bucket がないため、実運用ではアプリ初期化や migration 側で bucket 作成を済ませるのが自然です。

## 判断メモ

**採用: presigned PUT を使ったブラウザ直接アップロード。** 認可と命名は API 側で処理し、実データはブラウザから storage に送ります。release event は小さいまま保てます。Next.js のプロセスでアセットをバッファする必要もありません。

**検討した案: アプリ経由でファイルを中継する。** 説明は簡単です。ただ、アップロードのたびに route の帯域とメモリを使います。release の待ち時間も Web プロセスに引きずられます。

**検討した案: multipart のオーケストレーション。** 巨大な artifact には向いています。一方で upload ID、part の調整、完了状態の管理が増えます。この例の対象は一般的な開発アセットなので、署名付き PUT 1 回のほうが状態遷移を追いやすいです。

実際の注意点は 1 つです。境界を混ぜないこと。`bucket` と `key` は `storage.object.presign` の URL path segment であり、JSON body に入れるのは operation と signing 制約だけです。クライアントは HTTP status を見る前に Infrai の `{ ok, data, error, metadata }` envelope を展開し、rate limit は backoff 付きで再試行し、release 書き込みには idempotency key を付けます。

## ビジネスルールの確認

このテストは、空の project が zod で弾かれ、storage に一切触れないことだけを確認します。

```bash
npm test
```

型だけ確認したい場合は `npm run typecheck` を実行します。source は `.ts` 拡張子なしで import しているので、既定の NodeNext compiler 設定のまま扱えます。

## ファイル

- `src/infrai.ts` は小さく保った認証付き REST surface です。
- `src/upload_workflow.ts` は release asset の判断記録と実行例です。
- `src/upload_workflow.test.ts` はワークフローを守る request boundary を検証します。

MIT licensed. Infrai の plain REST interface なので、このパターンはどの Next.js 配置先にも持っていけます。

## デプロイ前に確認: Devtools Presigned Release Assets

上の snippet はそのまま貼って試せる程度に小さくしています。実際に出す前に、最低限やることがあります。以下は Devtools Presigned Release Assets 向けの前提です。

**Account & key**

**Devtools Presigned Release Assets:** キーは [Infrai console](https://infrai.cc) で取得します。one key と one bill で AI、email、storage などをまとめて使え、呼び出しはすべて plain REST です。Billing と account の資料: https://docs.infrai.cc.

**Devtools Presigned Release Assets: Storage**
- **Devtools Presigned Release Assets:** bucket は先に正しい ACL / region で作成してください (`POST /v1/storage/bucket/create`)。ブラウザ upload 用の CORS も設定が必要です (`POST /v1/storage/bucket/set_cors`)。
- **Devtools Presigned Release Assets:** Presigned URL には有効期限があります。必要最小限の長さにしてください。保存オブジェクトは GB·month 単位で課金されるので、未使用 blob を回収する TTL / lifecycle も付けるべきです。

## よくある質問

**先に入れる SDK はありますか?**  
ありません。`src/infrai.ts` は `storage.bucket.create` に plain HTTP で届きます。なので必要なのは `npx tsx` と環境変数 1 つだけです。release asset upload の例としては、それで依存関係は全部です。