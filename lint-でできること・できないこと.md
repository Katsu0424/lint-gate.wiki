lint-gate(`lint-gate check`)で機械的に拒否できるものと、できないもの(別の手段が要るもの)の一覧。何がどの順で動くかは [docs/lint-architecture.md](https://github.com/Katsu0424/lint-gate/blob/main/docs/lint-architecture.md)、導入手順は [README](https://github.com/Katsu0424/lint-gate#readme)。

## 早見表

| やりたいこと | できる? | 方法・備考 |
| --- | --- | --- |
| 長すぎる・複雑すぎる関数やファイルを止める | ○ | `complexity` 10 / 認知的複雑度 15 / 関数 80 行 / ファイル 400 行 / 引数 4 / 文 30 / ネスト 4 / コールバック入れ子 4。テストファイルは行数系 3 つを緩める |
| `@ts-ignore` で型検査を黙らせるのを止める | ○ | `typescript/ban-ts-comment`(`@ts-check` は許可) |
| await 忘れ・Promise の放置を見つける | ○ | `no-floating-promises` / `no-misused-promises` / `await-thenable`(型情報ルール。利用側の `tsconfig.json` が要る) |
| 同じ関数のコピペ・全分岐が同一の分岐・要素の上書き・常に同じ値を返す関数 | ○ | 自作ルール `lint-gate/*`(sonarjs 相当) |
| 空の catch / 空ブロック | ○ | `no-empty`(`allowEmptyCatch: false`) |
| `it.only` / `it.skip` / assertion の無いテスト | ○ | `vitest/no-focused-tests` / `no-disabled-tests` / `expect-expect` |
| domain 層が I/O や外側の層を import するのを止める | ○ | `src/domain/**/*.ts` の `no-restricted-imports`。パスが違えば利用側の `overrides` で付け替える |
| 整形を揃える | ○ | oxfmt(検査は `lint-gate check`、書き込みは `lint-gate fmt`) |
| 抑制コメントの直書きを止める | ○ | suppressions 段。例外は allowlist(ファイル単位・理由付き)のみで、行単位の例外は無い |
| テストに観点(正常系 / 異常系 …)を宣言させる | ○ | test-perspectives 段。宣言ブロックと `[観点]` タグの有無を見る |
| Claude Code に保護ブランチ上で編集させない・force push させない | ○ | guard(PreToolUse hook) |
| 保存時にエディタで同じルールを効かせる | ○(条件付き) | `.oxlintrc.json` を置けば oxc 拡張が読む。自作ルール(jsPlugins)がエディタで動くかは拡張側の対応次第 |
| 型エラー(`tsc` 相当)を見つける | × | lint ではなく `tsc --noEmit` を別に回す(oxlint の `--type-check` は experimental で未採用) |
| CSS の `!important` などスタイルの規約 | × | oxlint は CSS 未対応。`hook.extraChecks` で正規表現検査するか、Biome を CSS 専用に残す |
| 未解決 import・循環 import | × | import プラグインは未有効(利用側の `overrides` で `import/no-cycle` 等を足せるが未検証) |
| 未使用の export・dead code | × | `no-unused-vars` はファイル内のみ。プロジェクト横断は knip 等が要る |
| lint 違反の自動修正 | △ | `lint-gate check` は `--fix` を通さない。整形だけ `lint-gate fmt`。ルール違反は分割で直す(上限は緩めない) |
| 命名規約・import 順 | × | プリセットに無い(oxfmt の `sortImports` も未設定) |
| 秘密情報の混入・依存の脆弱性 | × | 対象外。`.env` の編集は guard が止めるが中身は見ない |
| hook で編集のたびに全ルールを回す | × | hook は差分検査(suppressions / test-perspectives / `extraChecks`)だけ。oxlint / oxfmt は `lint-gate check` と CI が担う |
| 例外の握りつぶし(`catch (e) { log(e); }` のような実質無視) | × | 空ブロックしか検出しない |

## できること(拒否するもの)

`lint-gate check` は次の 4 段を順に実行し、最初に失敗した段で止まる。

### 1. oxlint(型情報ルール込み)

| 分類 | ルール |
| --- | --- |
| サイズ・複雑度 | `complexity` 10 / `lint-gate/cognitive-complexity` 15 / `max-depth` 4 / `max-lines` 400 / `max-lines-per-function` 80 / `max-nested-callbacks` 4 / `max-params` 4 / `max-statements` 30(`test/` と `*.test.ts` では行数系 3 つを off) |
| 型検査のバイパス | `typescript/ban-ts-comment`(`@ts-ignore` / `@ts-nocheck` / `@ts-expect-error`) |
| 放置された Promise(型情報) | `typescript/no-floating-promises` / `no-misused-promises` / `await-thenable` |
| 例外の握りつぶし・重複分岐 | `no-empty` / `no-dupe-else-if` / `no-duplicate-case` / `no-constant-binary-expression` / `lint-gate/no-identical-functions` / `no-all-duplicated-branches` / `no-element-overwrite` / `no-invariant-returns` |
| テストの形骸化 | `vitest/expect-expect` / `no-focused-tests` / `no-disabled-tests` |
| レイヤ境界 | `src/domain/**/*.ts` での `node:*` と adapter / usecase / cli への import(`no-restricted-imports`) |
| correctness カテゴリ | oxlint 既定の correctness ルール一式を error で有効化(`vitest/require-to-throw-message` のみ off) |

自作ルール `lint-gate/*` は Biome の認知的複雑度と sonarjs の実装から算出仕様を抽出したもので、635 ファイルで同値性を確認済み。

- `cognitive-complexity`(閾値 15) — 報告単位は関数ごと。入れ子関数の中身は親に加算しない
- `no-identical-functions` — 本体 3 行以上で構造が一致する関数の後出を報告
- `no-all-duplicated-branches` — else で終わる if チェーン / default を含む switch / 三項の全分岐が同一
- `no-element-overwrite` — `x[i] = v` / `x.set(k, v)` / `x.add(k)` の同一キーへの連続書込
- `no-invariant-returns` — 全 return が同じ値

### 2. oxfmt

printWidth 100 / セミコロンあり / ダブルクォート / スペース 2 で整形差分を検査する。JS / TS だけでなく JSON / Markdown / YAML も対象で、`package.json` のキーも並べ替える。

### 3. suppressions

`oxlint-disable` / `eslint-disable`(`-next-line` / `-line` / `enable` 含む)/ `biome-ignore` / `@ts-ignore` / `@ts-nocheck` / `@ts-expect-error` がコメント先頭に書かれていたら拒否する。例外は `suppressions-allowlist.json`(既定)に `{ "path", "reason" }` で登録したファイルだけ。

### 4. test-perspectives

テストファイル先頭の `test-perspectives` ブロックを必須にし、`yes` の観点は `[観点名]` タグ付きテストの存在、`n/a` は理由の記載を求める。`test/domain/` 配下(設定で変更可)は全 5 観点の宣言が必須。

### Claude Code hook / guard

- `lint-gate hook`(PostToolUse) — 編集されたファイルがテストなら test-perspectives、ソースなら suppressions、`hook.extraChecks` にマッチすればそのコマンドを実行し、違反があれば差し戻す
- `lint-gate guard`(PreToolUse) — 保護ブランチ上の編集、規約外ブランチでの編集、保護ファイル(既定 `.env`)の編集、禁止コマンド(既定 force push とリポジトリ削除)をブロック

## できないこと・限界

- **型検査そのものはしない。** `--type-aware` は「型情報を使う lint ルール」を動かすだけで、型エラーは `tsc --noEmit` を別に回す必要がある
- **JS / TS 以外は見ない。** CSS / HTML / Vue / Svelte などの規約は対象外(oxfmt の整形は Markdown / JSON / YAML にも効く)
- **import の解析はしない。** 未解決 import、循環 import、未使用 export はプリセットの範囲外
- **自作ルールは近似。** 認知的複雑度は sonarjs の癖(三項の分岐が関数式だと以降が過大)を再現しない。`no-invariant-returns` は code path とスコープ解析が近似なので、誤検知が出たらこのルールだけ off にしてよい
- **抑制検出は正規表現。** コメント先頭のディレクティブだけを見る。文字列中の言及は拾わず、`/* eslint-disable */` の中身の意味も見ない
- **テスト観点は形式チェック。** 宣言とタグの有無を見るだけで、テストの中身の妥当性は判定しない(`expect-expect` が「assertion が 1 つ以上」を見る程度)
- **hook は差分・ファイル種別ベース。** oxlint / oxfmt は hook では走らない。全量の検査は `lint-gate check` と CI
- **guard はコマンド文字列の正規表現マッチ。** スクリプト経由や変数展開はすり抜ける。git 外や detached HEAD ではブランチ判定をスキップする
- **同梱バージョンは固定**(oxlint 1.80.0 / oxlint-tsgolint 7.0.2001 / oxfmt 0.65.0)。利用側で版を選べない(oxlint / oxfmt を自分で入れて直接呼ぶ構成なら選べる)
- **oxlint の JS プラグイン API は alpha、oxfmt は 0.x。** 更新で挙動が変わりうる(固定値テストで検知する)
- **oxfmt の除外はプリセット側でできない。** `ignorePatterns` は設定ファイルのディレクトリに rooted なので、利用側の `.oxfmtrc.json` か `.prettierignore` で書く
- **oxlint の `extends` は相対パスのみ、`ignorePatterns` は extends 先から伝播しない**
- **Windows と monorepo(パッケージごとの tsconfig)は未検証**

## 迷ったときの判断

- 上限に当たった → 緩めず分割する
- どうしても例外が要る → allowlist(ファイル単位・理由付き)か、利用側 `.oxlintrc.json` の `overrides`(ルール単位)。インラインの抑制コメントは使えない
- lint で拾えないもの → `hook.extraChecks`(正規表現のスクリプト)か別ツール(`tsc` / knip / secretlint など)を lint script に `&&` で足す
