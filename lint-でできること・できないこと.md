lint-gate(`lint-gate check`)で機械的に拒否できるものと、できないもの(別の手段が要るもの)の一覧。何がどの順で動くかは [docs/lint-architecture.md](https://github.com/Katsu0424/lint-gate/blob/main/docs/lint-architecture.md)、導入手順は [README](https://github.com/Katsu0424/lint-gate#readme)。

## 早見表

「実装」列は main ブランチのファイルへのリンク(行番号はファイルが変わるとずれるので、ずれていたらルール名や関数名で探す)。

| やりたいこと | できる? | 方法・備考 | 実装 |
| --- | --- | --- | --- |
| 長すぎる・複雑すぎる関数やファイルを止める | ○ | `complexity` 10 / 認知的複雑度 15 / 関数 80 行 / ファイル 400 行 / 引数 4 / 文 30 / ネスト 4 / コールバック入れ子 4。テストファイル(`test/` `tests/` `*.test.ts(x)` `*.spec.ts(x)`)は行数系 3 つを緩める | [.oxlintrc.json の上限ルール](https://github.com/Katsu0424/lint-gate/blob/main/.oxlintrc.json#L9-L29) / [cognitive-complexity.js](https://github.com/Katsu0424/lint-gate/blob/main/src/oxlint-rules/cognitive-complexity.js) / [テストの緩和(overrides)](https://github.com/Katsu0424/lint-gate/blob/main/.oxlintrc.json#L122-L138) |
| `@ts-ignore` で型検査を黙らせるのを止める | ○ | `typescript/ban-ts-comment`(`@ts-check` は許可) | [.oxlintrc.json の ban-ts-comment](https://github.com/Katsu0424/lint-gate/blob/main/.oxlintrc.json#L30-L38) |
| await 忘れ・Promise の放置を見つける | ○ | `no-floating-promises` / `no-misused-promises` / `await-thenable`(型情報ルール。利用側の `tsconfig.json` が要る) | [.oxlintrc.json の型情報ルール](https://github.com/Katsu0424/lint-gate/blob/main/.oxlintrc.json#L48-L50) / 実体は同梱 oxlint-tsgolint([resolveTools](https://github.com/Katsu0424/lint-gate/blob/main/src/check.js#L24-L36) で解決) |
| 同じ関数のコピペ・全分岐が同一の分岐・要素の上書き・常に同じ値を返す関数 | ○ | 自作ルール `lint-gate/*`(sonarjs 相当) | [oxlint-plugin.mjs](https://github.com/Katsu0424/lint-gate/blob/main/oxlint-plugin.mjs) → [no-identical-functions.js](https://github.com/Katsu0424/lint-gate/blob/main/src/oxlint-rules/no-identical-functions.js) / [no-all-duplicated-branches.js](https://github.com/Katsu0424/lint-gate/blob/main/src/oxlint-rules/no-all-duplicated-branches.js) / [no-element-overwrite.js](https://github.com/Katsu0424/lint-gate/blob/main/src/oxlint-rules/no-element-overwrite.js) / [no-invariant-returns.js](https://github.com/Katsu0424/lint-gate/blob/main/src/oxlint-rules/no-invariant-returns.js) |
| 空の catch / 空ブロック | ○ | `no-empty`(`allowEmptyCatch: false`) | [.oxlintrc.json の no-empty](https://github.com/Katsu0424/lint-gate/blob/main/.oxlintrc.json#L39-L44) |
| `it.only` / `it.skip` / assertion の無いテスト | ○ | `vitest/no-focused-tests` / `no-disabled-tests` / `expect-expect` | [.oxlintrc.json の vitest ルール](https://github.com/Katsu0424/lint-gate/blob/main/.oxlintrc.json#L51-L54) |
| domain 層が I/O や外側の層を import するのを止める | ○ | `src/domain/**/*.ts` の `no-restricted-imports`。パスが違えば利用側の `overrides` で付け替える | [.oxlintrc.json の overrides](https://github.com/Katsu0424/lint-gate/blob/main/.oxlintrc.json#L102-L121) |
| 整形を揃える | ○ | oxfmt(検査は `lint-gate check`、書き込みは `lint-gate fmt`) | [.oxfmtrc.json](https://github.com/Katsu0424/lint-gate/blob/main/.oxfmtrc.json) / [oxfmtArgs](https://github.com/Katsu0424/lint-gate/blob/main/src/check.js#L52-L54) / [runFmt](https://github.com/Katsu0424/lint-gate/blob/main/src/check.js#L104-L107) |
| 抑制コメントの直書きを止める | ○ | suppressions 段。例外は allowlist(ファイル単位・理由付き)のみで、行単位の例外は無い | [DIRECTIVE_RE](https://github.com/Katsu0424/lint-gate/blob/main/src/check-suppressions.js#L11-L12) / [loadAllowlist](https://github.com/Katsu0424/lint-gate/blob/main/src/check-suppressions.js#L29-L37) |
| テストに観点(正常系 / 異常系 …)を宣言させる | ○ | test-perspectives 段。宣言ブロックと `[観点]` タグの有無を見る | [PERSPECTIVES / BASE_REQUIRED](https://github.com/Katsu0424/lint-gate/blob/main/src/check-test-perspectives.js#L20-L21) / [perspectiveError](https://github.com/Katsu0424/lint-gate/blob/main/src/check-test-perspectives.js#L72-L84) |
| Claude Code に保護ブランチ上で編集させない・force push させない | ○ | guard(PreToolUse hook) | [runGuard](https://github.com/Katsu0424/lint-gate/blob/main/src/guard.js#L10-L19) / 既定値は [config.js](https://github.com/Katsu0424/lint-gate/blob/main/src/config.js#L18-L25) |
| 保存時にエディタで同じルールを効かせる | ○(条件付き) | `.oxlintrc.json` を置けば oxc 拡張が読む。自作ルール(jsPlugins)がエディタで動くかは拡張側の対応次第 | [jsPlugins の宣言](https://github.com/Katsu0424/lint-gate/blob/main/.oxlintrc.json#L3) |
| 型エラー(`tsc` 相当)を見つける | × | lint ではなく `tsc --noEmit` を別に回す(oxlint の `--type-check` は experimental で未採用) | — |
| CSS の `!important` などスタイルの規約 | × | oxlint は CSS 未対応。`hook.extraChecks` で正規表現検査するか、Biome を CSS 専用に残す | 接続口は [runExtraChecks](https://github.com/Katsu0424/lint-gate/blob/main/src/hook.js#L27-L38) |
| 循環 import・自己 import・重複 import・存在しない名前の import | ○ | `import/no-cycle` / `no-self-import` / `no-duplicates` / `named` / `export`(`import/default` は Vite の `?url` 等を誤検知するため off) | [.oxlintrc.json の import ルール](https://github.com/Katsu0424/lint-gate/blob/main/.oxlintrc.json#L55-L60) |
| 未解決 import(存在しないモジュール) | × | oxlint に相当ルールが無い。`tsc --noEmit`(TS2307)で拾う | — |
| switch / union の網羅漏れ | ○ | `typescript/switch-exhaustiveness-check`(型情報) | [.oxlintrc.json の型の網羅・エラーの型](https://github.com/Katsu0424/lint-gate/blob/main/.oxlintrc.json#L61-L63) |
| `throw "文字列"` や `reject(非 Error)` | ○ | `typescript/only-throw-error` / `prefer-promise-reject-errors`(型情報) | [.oxlintrc.json の型の網羅・エラーの型](https://github.com/Katsu0424/lint-gate/blob/main/.oxlintrc.json#L61-L63) |
| `any` の直書き | ○ | `typescript/no-explicit-any`(`unknown` に置き換える) | [.oxlintrc.json の no-explicit-any](https://github.com/Katsu0424/lint-gate/blob/main/.oxlintrc.json#L64) |
| Promise・エラー・spread・引数再代入の衛生 | ○ | `promise/no-return-in-finally` / `no-multiple-resolved` / `unicorn/no-useless-promise-resolve-reject` / `error-message` / `throw-new-error` / `prefer-node-protocol` / `oxc/no-accumulating-spread` / `no-param-reassign` | [.oxlintrc.json の衛生ルール](https://github.com/Katsu0424/lint-gate/blob/main/.oxlintrc.json#L65-L72) |
| 型を誤解した死に分岐(常に真 / 偽の条件、不要な `?.`) | ○ | `typescript/no-unnecessary-condition`(型情報) | [.oxlintrc.json の型の誤解・古い API](https://github.com/Katsu0424/lint-gate/blob/main/.oxlintrc.json#L73-L78) |
| 古い(@deprecated)API の利用 | ○ | `typescript/no-deprecated`(型情報)。学習データが古い AI が書きがち | [.oxlintrc.json の型の誤解・古い API](https://github.com/Katsu0424/lint-gate/blob/main/.oxlintrc.json#L73-L78) |
| try の中で `return promise` して reject が catch を素通りする | ○ | `typescript/return-await`(in-try-catch、型情報) | [.oxlintrc.json の型の誤解・古い API](https://github.com/Katsu0424/lint-gate/blob/main/.oxlintrc.json#L73-L78) |
| await の無い async 関数(テストで await 忘れを黙って通す) | ○ | `typescript/require-await`(型情報) | [.oxlintrc.json の型の誤解・古い API](https://github.com/Katsu0424/lint-gate/blob/main/.oxlintrc.json#L73-L78) |
| catch で終わらない `.then()` チェーン | ○ | `promise/catch-or-return` | [.oxlintrc.json の型の誤解・古い API](https://github.com/Katsu0424/lint-gate/blob/main/.oxlintrc.json#L73-L78) |
| 外側と同名の変数宣言(shadow) | ○ | `no-shadow` | [.oxlintrc.json の型の誤解・古い API](https://github.com/Katsu0424/lint-gate/blob/main/.oxlintrc.json#L73-L78) |
| `==`・`var`・再代入の無い `let`・`'${x}'` の書き間違い・`map` の return 忘れ・`parseInt` の radix・ループ内クロージャ・`\|\|` と `??` の取り違え | ○ | `eqeqeq`(`== null` は許可)/ `no-var` / `prefer-const` / `no-template-curly-in-string` / `array-callback-return` / `radix` / `no-loop-func` / `typescript/prefer-nullish-coalescing` | [.oxlintrc.json の基本ルール](https://github.com/Katsu0424/lint-gate/blob/main/.oxlintrc.json#L79-L93) |
| テストタイトルの重複 | ○ | `vitest/no-identical-title` | [.oxlintrc.json の基本ルール](https://github.com/Katsu0424/lint-gate/blob/main/.oxlintrc.json#L79-L93) |
| `!`(非 null 断定)で strict null を黙らせる | ○(ソースのみ) | `typescript/no-non-null-assertion`。テストファイル(`test/` `tests/` `*.test.ts(x)` `*.spec.ts(x)`)は off | [.oxlintrc.json の no-non-null-assertion](https://github.com/Katsu0424/lint-gate/blob/main/.oxlintrc.json#L94) / [テストの override](https://github.com/Katsu0424/lint-gate/blob/main/.oxlintrc.json#L122-L138) |
| 未使用の export・dead code | × | `no-unused-vars` はファイル内のみ。プロジェクト横断は knip 等が要る | — |
| lint 違反の自動修正 | △ | `lint-gate check` は `--fix` を通さない。整形だけ `lint-gate fmt`。ルール違反は分割で直す(上限は緩めない) | [oxlintArgs](https://github.com/Katsu0424/lint-gate/blob/main/src/check.js#L43-L50) / [runFmt](https://github.com/Katsu0424/lint-gate/blob/main/src/check.js#L104-L107) |
| 命名規約・import 順 | × | プリセットに無い(oxfmt の `sortImports` も未設定) | — |
| 秘密情報の混入・依存の脆弱性 | × | 対象外。`.env` の編集は guard が止めるが中身は見ない | `.env` の保護は [protectedFiles の既定](https://github.com/Katsu0424/lint-gate/blob/main/src/config.js#L19) |
| hook で編集のたびに全ルールを回す | × | hook は差分検査(suppressions / test-perspectives / `extraChecks`)だけ。oxlint / oxfmt は `lint-gate check` と CI が担う | [runHook](https://github.com/Katsu0424/lint-gate/blob/main/src/hook.js#L13-L25) / 全量は [runCheck](https://github.com/Katsu0424/lint-gate/blob/main/src/check.js#L114-L135) |
| 例外の握りつぶし(`catch (e) { log(e); }` のような実質無視) | × | 空ブロックしか検出しない | [.oxlintrc.json の no-empty](https://github.com/Katsu0424/lint-gate/blob/main/.oxlintrc.json#L39-L44) |

## できること(拒否するもの)

`lint-gate check` は次の 4 段を順に実行し、最初に失敗した段で止まる。

### 1. oxlint(型情報ルール込み)

| 分類 | ルール |
| --- | --- |
| サイズ・複雑度 | `complexity` 10 / `lint-gate/cognitive-complexity` 15 / `max-depth` 4 / `max-lines` 400 / `max-lines-per-function` 80 / `max-nested-callbacks` 4 / `max-params` 4 / `max-statements` 30(`test/` と `*.test.ts` では行数系 3 つを off) |
| 型検査のバイパス | `typescript/ban-ts-comment`(`@ts-ignore` / `@ts-nocheck` / `@ts-expect-error`) |
| 放置された Promise(型情報) | `typescript/no-floating-promises` / `no-misused-promises` / `await-thenable` |
| 例外の握りつぶし・重複分岐 | `no-empty` / `no-dupe-else-if` / `no-duplicate-case` / `no-constant-binary-expression` / `lint-gate/no-identical-functions` / `no-all-duplicated-branches` / `no-element-overwrite` / `no-invariant-returns` |
| 型の誤解・古い API(型情報) | `typescript/no-unnecessary-condition` / `no-deprecated` / `return-await`(in-try-catch)/ `require-await` / `prefer-nullish-coalescing` |
| 比較・宣言・ループの基本 | `eqeqeq`(`== null` は許可)/ `prefer-const` / `no-var` / `no-shadow` / `no-loop-func` / `radix` / `no-template-curly-in-string` / `array-callback-return` |
| Promise チェーン | `promise/catch-or-return` |
| 非 null 断定 | `typescript/no-non-null-assertion`(ソースのみ。テストファイルは off) |
| テストの形骸化 | `vitest/expect-expect` / `no-focused-tests` / `no-disabled-tests` / `no-identical-title` |
| import の衛生 | `import/no-cycle` / `no-self-import` / `no-duplicates` / `named` / `export`(未解決 import は oxlint に無く `tsc` の領域。`import/default` は Vite の `?url` 等を誤検知するため off) |
| 型の網羅とエラーの型(型情報) | `typescript/switch-exhaustiveness-check` / `only-throw-error` / `prefer-promise-reject-errors` |
| `any` の直書き | `typescript/no-explicit-any` |
| Promise・エラー・spread・引数の衛生 | `promise/no-return-in-finally` / `no-multiple-resolved` / `unicorn/no-useless-promise-resolve-reject` / `error-message` / `throw-new-error` / `prefer-node-protocol` / `oxc/no-accumulating-spread` / `no-param-reassign` |
| レイヤ境界 | `src/domain/**/*.ts` での `node:*` と adapter / usecase / cli への import(`no-restricted-imports`) |
| correctness カテゴリ | oxlint 既定の correctness ルール一式(`import` / `promise` プラグイン分を含む)を error で有効化。`vitest/require-to-throw-message` と `import/default` は雑音・誤検知なので off |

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
- **未解決 import と未使用 export は見ない。** 循環・自己・重複 import は `import/*` で拒否するが、存在しないモジュールの import は `tsc`(TS2307)、未使用 export は knip 等の領域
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
