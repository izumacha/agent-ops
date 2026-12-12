# 開発コマンドと実行条件

```bash
npm run dev          # Next.js dev server (http://localhost:3000)
npm run build        # 本番ビルド（Docker 用 standalone 出力）
npm run typecheck    # tsc --noEmit
npm run lint         # eslint . --max-warnings=0 (ESLint 9 flat config + next/core-web-vitals)
                     # **--max-warnings=0 は外さない** — warning 止まりの規則（未使用 import 等）が
                     # ベンチ・ゲートの判定を 1 行消した変異を落とす唯一の経路になっている
npm run format       # Prettier で整形 (100 col, single quotes, trailing commas)
npm run format:check # Prettier の検査だけ (ゲートが実行する。書式の崩れは lint / typecheck / test では拾えない)
npm run test         # Vitest — tests/**/*.test.ts のユニット・API テスト（DB 不要。契約テストは RUN_PRISMA_CONTRACT 無しではスキップ）
npm run test:contract # prisma アダプタの契約テスト（RUN_PRISMA_CONTRACT=1 と専用 DB の DATABASE_URL が必須。全テーブル TRUNCATE）
npm run gen          # OpenAPI (openapi/openapi.yaml) → src/generated/openapi.d.ts
npm run db:generate  # Prisma クライアントを src/generated/prisma に再生成
npm run db:migrate   # prisma migrate dev
npm run db:deploy    # prisma migrate deploy（CI / コンテナ起動時）
npm run db:seed      # prisma db seed（実行内容は prisma.config.ts の migrations.seed が唯一の定義）
npm run gate:step0   # Step0 の受け入れ基準を一括検査（gen / db:generate / lint / format:check / typecheck / test / OpenAPI / ADR）
npm run gate:step1   # Step1 の受け入れ基準を一括検査（gate:step0 の項目 + テスト 60 件以上 pass / RBAC 3×3 の全パターン pass / npm audit high 0）
npm run gate:step2   # Step2 の受け入れ基準を一括検査（gate:step1 の項目 + 料金計算が料金表の全モデル分 pass + 本番ビルド + ベンチ 2 本）
npm run gate:step3   # Step3 の受け入れ基準を一括検査（gate:step2 の項目 + 不正出力の除外が除外理由の全種類分 pass + ベンチ 3 本）
npm run gate:step4   # Step4 の受け入れ基準を一括検査（gate:step3 の項目 + 発火が RuleKind の全種別分 pass + 改ざん検知が連鎖の壊れ方の全種類分 pass + E2E 1 本 + ベンチ 4 本）
npm run gate:step5   # Step5 の受け入れ基準を一括検査（gate:step4 の項目 + 突合テスト pass + 主要 5 画面の E2E 全 pass + Lighthouse の performance / accessibility が 5 画面すべてで ≧ 90）
npm run gate:step6   # Step6 の受け入れ基準を一括検査（gate:step5 の項目 + テナント越境が全パターン pass + Webhook の冪等性が pass + ロジック層のカバレッジ 4 指標すべて ≧ 80%）
npm run gate:step7   # Step7 の受け入れ基準を一括検査（gate:step6 の項目 + 既知バグ 0 + ベンチ 6 本。**最後の Step**）
npm run test:coverage # ロジック層のカバレッジを測る（判定はせず JSON を出すだけ。合否は gate:step6 が決める）
npm run test:e2e     # 主要 5 画面の E2E（Playwright・chromium のみ。先に npm run build。専用 DB が必須）
npm run lighthouse   # 5 画面の Lighthouse を 3 回ずつ測って中央値を出す（同上。判定はせず JSON を出すだけ）
npm run capture:screenshots # README 用のスクショ 5 枚とデモ動画を撮り直す（同上）
npm run bench:usage  # ベンチ: 1 万件投入で日次集計 ≦ 1 秒（専用 DB が必須。全テーブルを TRUNCATE する）
npm run bench:proxy  # ベンチ: プロキシ経由の追加遅延 ≦ 50ms（先に npm run build。専用 DB が必須）
npm run bench:evaluation # ベンチ: 固定評価セット 100 件を 2 回採点して再現率 ≧ 90%（専用 DB が必須）
npm run bench:guardrail  # ベンチ: 発火から停止まで ≦ 3 秒（専用 DB が必須。全テーブルを TRUNCATE する）
npm run bench:demo-ready # ベンチ: 本番ビルドの起動からデモの筋が通るまで ≦ 5 分（先に npm run build。専用 DB が必須）
npm run bench:concurrency # ベンチ: 同時 100 リクエストでエラー率 < 1%（同上）
npx tsx scripts/issue-user-token.ts --email admin@example.com  # seed 済みユーザーにログイントークンを発行（開発用 CLI）
```

個別実行: `npx vitest run tests/rbac.test.ts` / `npx vitest run -t 'fail-closed'` / `npx vitest run tests/api/agents.test.ts`。

契約テストをローカルで流すときは専用 DB を切る（開発 DB を指さない）:

```bash
docker compose exec db psql -U postgres -c "CREATE DATABASE agent_ops_contract;"  # 初回のみ
docker compose exec db psql -U postgres -d agent_ops_contract -c "CREATE SCHEMA IF NOT EXISTS app;"  # 初回のみ
DATABASE_URL='postgresql://postgres:postgres@localhost:5432/agent_ops_contract?schema=app' npm run db:deploy
DATABASE_URL='postgresql://postgres:postgres@localhost:5432/agent_ops_contract?schema=app' RUN_PRISMA_CONTRACT=1 npm run test:contract
```

**`?schema=app` は CI と同じにする**（`.github/workflows/ci.yml` の契約ステップ）。既定の `public` だけで流すと、接続文字列の `?schema=` を**アダプタのオプションと `search_path` の両方へ反映する**結線が一度も試されない（この結線を外しても契約テストは緑のまま通る。`?schema=` 付きなら複数件が赤くなる）。手順を片方だけ変えると、同じ DB に対してもう一方の手順で接続したとき `relation "Tenant" does not exist` になる。

**契約テストの DB は共有状態**（`beforeEach` で全テーブルを `TRUNCATE`）。同じ DB へ 2 人が同時に流すと理由の分からない赤が出るので、並行して走らせるときは DB 名を分ける（接尾辞 `_contract` は保つ）。

セットアップ: `cp .env.example .env && docker compose up -d db && npm ci && npm run gen && npm run db:generate && npm run db:migrate && npm run db:seed`。アプリごと Docker で動かすなら `docker compose up --build`（`app` は起動時に `prisma migrate deploy` を実行する）。**クローン後・スキーマ変更後・OpenAPI 変更後は `npm run db:generate` / `npm run gen` を実行してから `typecheck` する**（`src/generated/` は gitignore の生成物）。

**ベンチ 6 本（`bench:usage` / `bench:proxy` / `bench:evaluation` / `bench:guardrail` / `bench:demo-ready` / `bench:concurrency`）と E2E・Lighthouse・撮影、そして `gate:step2` 〜 `gate:step7` は DB を使う。** `DATABASE_URL` は契約テストと同じ**専用 DB（名前が `_contract` で終わる）**を指すこと — ベンチは全テーブルを `TRUNCATE` するので、開発 DB を指していれば 1 件も書かずに落ちる（判定は `scripts/lib/contract-database.mjs` の 1 か所）。ベンチが叩く上流はローカルに立てたスタブなので、**実際の Anthropic / OpenAI は呼ばず課金も発生しない**（画面は上流を呼ばないので、E2E・Lighthouse・撮影も同じく呼ばない）。

**E2E・Lighthouse・スクショの撮影はブラウザ（chromium）を使い、測る相手は本番ビルド**（`.next/standalone/server.js`）。先に `npm run build` が要る。chromium の実行ファイルは `PLAYWRIGHT_CHROMIUM_PATH` で差し替えられる（判定は `e2e/lib/chromium.ts` の 1 か所で、3 つが共有する）。**`.next/static` と `public` は standalone 出力に含まれないので、起動の前に `e2e/lib/app.ts` の `placeStaticAssets()` が置く**（Dockerfile が同じことをしている）。置き忘れると CSS と JS が 404 になり、**見た目は崩れるのに E2E は通り、Lighthouse だけが素の HTML を測って 85〜90 点で揺れる**（実測。原因が「遅い」ことに見えるので、しきい値を疑って基準を緩める向きへ誘導される）。

CI（`.github/workflows/ci.yml`）は `gate` ジョブ（ジョブ名＝ステータスチェック名は Step が進んでも変えず、実装済みの最新 Step のゲートを回す。どの Step かはステップ名で示す。Step2 からはベンチのため PostgreSQL サービスコンテナを持つ）、PostgreSQL サービスコンテナで `db:deploy` → `db:seed`（2 回流して冪等性確認）→ 専用 DB での契約テスト → `build` を行う `migrate-and-build` ジョブ、**`docker compose up` から 5 分以内にデモの筋が通ることを確かめる** `docker-smoke` ジョブ（Step7 の受け入れ基準①そのもの。`scripts/demo-probe.mjs`）の 3 本。**どのジョブも `name:` を変えない** — リポジトリの必須ステータスチェックはジョブ名で登録されているので、改名すると「必須チェックが存在しない」状態になり **CI が全部緑でも PR がマージできなくなる**（実測: `docker-smoke` を内容に合わせて改名したら `405 Repository rule violations` で止まった）。中身が変わったことはステップ名とコメントで示す（`gate` ジョブが Step ごとに中身だけを入れ替えているのと同じ規約で、適用はゲートジョブに限らない）。§14 の「PR 前に通すローカル検証」は `npm run gate:step7` と `npm run build`（ゲートは常に実装済みの最新 Step のものを回す。`docs/roadmap.md` ゲート運用ルール 2）。

**major 更新を意図的に保留している依存が 3 つある（`.github/dependabot.yml`）。**

- **`@types/node`（npm）と `node` ベースイメージ（docker）**: 型と出荷先のランタイムがずれても lint も typecheck もテストも通る（**CI の緑が判断材料にならない fail-open**）ので、「ランタイムを上げる判断」の側で一緒に上げる。解除条件は上流ではなく人の判断なので期限切れの検査は持たず、**保留そのものの消失・重複・効きすぎ**を `tests/dependabot-runtime-hold-guard.test.ts` が見る（解除の運用で消える eslint / typescript のガードとは別ファイルにしてある）。
- **`eslint` の 9 → 10**: `eslint-config-next` が引き込む `eslint-plugin-react` / `eslint-plugin-import` / `eslint-plugin-jsx-a11y` が peer で `^9` までに制限しており、10 では削除済み API を呼ぶため `npm run lint` が必ず落ちる。
- **`typescript` の 5 → 7**: lint の経路に載る `typescript-eslint` / `@typescript-eslint/*` が peer で `typescript >=4.8.4 <6.1.0` を、型生成の `openapi-typescript` が `^5.x` を宣言しているため、**`npm ci` が ERESOLVE で落ちる**（実測: Dependabot の PR #2 は gate / migrate-and-build / docker-smoke の 3 ジョブすべてがインストールの時点で失敗した）。

**どの `ignore` も消さず、`package.json` の版を手で上げない。** `eslint` / `typescript` の解除条件（上流が揃って次の major を許すこと）は `tests/dependabot-eslint-guard.test.ts` / `tests/dependabot-typescript-guard.test.ts` が **`package-lock.json` の解決済み `peerDependencies` から導いて**判定する（`package.json` の major を見る形では、保留が効いている限り値が動かないので解除条件が永久に発火しない）。**見張る依存も、判定に使う版も手書きしない** — typescript 側は「必須 peer で typescript を縛っている依存」と「解決済み版の次の major」をどちらもロックファイルから導く（0 件しか読めなければ fail-closed で落とす）。**候補の版を直書きすると保留の範囲より判定が狭くなる**: `ignore` はすべての major を止めるのに、判定だけが `7.0.0` を見ていると、6.x の保留理由（`openapi-typescript` の `^5.x` 1 件だけ）が消えても緑のままで 6.x が永久に抑止される。落ちたら**そのまま削除してよいとは限らない** — `ignore` はすべての major を止めているので、次の major だけが通るようになった状態で消すとさらに上の major が入って同じ ERESOLVE が戻る。失敗文言が上の major の状況まで出すので、「削除する」か「`versions` で範囲を絞る」かを見て決める。

`npm audit` の high 0 はゲートの一部。Prisma 7.10 の CLI が固定する推移依存（`deepmerge-ts` / `mysql2`）の high は `package.json` の `overrides` で解決版へ差し替えている（この API は PostgreSQL しか使わず、`mysql2` は実行時に到達しない）。**`source-map-js` も同じ扱い**で、`next` → `postcss` と `prisma` → `@prisma/config` → `c12` → `magicast` の 2 経路から high の版が入る（どちらもビルド時のソースマップ処理で、実行時の経路には乗らない）。**Step6 で入った問題ではない** — `git stash` で差分を外しても同じ勧告が出ることを確かめてから `overrides` を足した。**上流 (`@prisma/config` / `prisma`) はこれらを完全一致でピンしているので、`overrides` はそのピンを跨いで major を上げている**（現状 `prisma generate` / `migrate deploy` は動作を確認済み）。Prisma を上げて上流が解決版を取り込んだら `overrides` を外す。外す前に Prisma を大きく上げるときは、`overrides` を外した状態で `npm audit` と `prisma migrate deploy` の両方を確かめる。
