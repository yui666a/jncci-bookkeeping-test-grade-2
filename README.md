# 日商簿記2級 教材

日商簿記2級（2027年2月のネット試験）に向けた学習教材と、その制作環境。

学習者は3級合格済み・会計が専門ではない社会人。教材はHTML1枚で1単元とし、
ブラウザで直接開いて使う。

## 構成

| 場所 | 内容 |
|---|---|
| `index.html` | 公開サイトのトップページ |
| `progress.html` | 学習の記録。集計とエクスポート |
| `review.html` | 復習ドリル。一度でも間違えた設問を単元をまたいで再出題する |
| `practice.html` | 横断演習。選んだ単元のドリルを順番またはランダムに出題する |
| `進捗ログ.md` | 学習記録の書き出し先 |
| `学習カリキュラム.md` | 11週間の学習計画。週次の論点配分 |
| `教材制作ルール.md` | 教材の出力形式・執筆方針・品質ゲート |
| `出題範囲_最新確認メモ.md` | 出題範囲の確認結果 |
| `assets/` | 共通のスタイルとスクリプト（全フェーズで共有）。`drills.json` と `units.js` は生成物 |
| `phase0/`〜`phase3/` | 単元教材（HTML1枚／単元） |
| `reference/` | 出題区分表・勘定科目表の原本と構造化データ |
| `tools/` | 検証スクリプト |
| `ios/` | 教材を同梱する iOS アプリ（WKWebView）。`ios/README.md` |
| `docs/design/` `docs/adr/` | 設計文書と決定記録 |
| `.claude/agents/` | 教材制作と検証のサブエージェント |
| `.claude/skills/` | 学習記録の転記手順 |

## 教材を開く

公開版は GitHub Pages にある。

<https://yui666a.github.io/jncci-bookkeeping-test-grade-2/>

手元で見るときは、HTMLをブラウザで直接開けば単元ページは動く。ただし復習ドリル（`review.html`）と横断演習（`practice.html`）は
`assets/drills.json` を読むため配信が要る（`python3 -m http.server`）。学習記録はブラウザの
`localStorage` に開き方（`file://`・`http://localhost`・公開版）ごとに別々に残るので、
最初から同じ開き方で通す。

```
open index.html            # トップページ
open phase0/index.html     # Phase 0 の目次
```

外部CDN・外部フォントを参照しないため、オフラインで動く。
共通アセットは `assets/`（`style.css`・`yomi.js`・`app.js`）だけで、全フェーズが共有する。
ドリルは `BokiJournal` / `BokiQuiz` / `BokiNum` / `BokiFill` の4種類。
ドリルの正誤・学習時間・メモは、教材を使うだけで自動的に記録される。

一度でも間違えた設問は `review.html` に集まり、3回続けて正解するまで
出続ける。設問は単元HTMLの `mount()` 引数の中にあり外から読めないため、
`assets/drills.json` に写して配る。設問を変えたら再生成する（ゲート12）。

## 公開

`main` への push で GitHub Actions が `npm run check` を通し、成功した
場合だけ Pages へ配信する。配信元はリポジトリのルート（`.github/workflows/pages.yml`）。

## 検証

```
npm install         # 初回のみ。Playwright を入れる
npx playwright install chromium

npm run build:drills   # 設問を変えたときだけ。assets/drills.json を再生成
npm run check       # 機械的な品質ゲート（全ページ）
npm run check phase0/01_3kyu-review.html   # 単一ページ
npm run coverage    # 出題区分表に対する論点カバレッジ
npm test            # 計算式パーサと学習記録の単体テスト
```

`npm run check` は指摘があれば終了コード1を返す。

| # | 検査 |
|---|---|
| 0 | ドリルが実際に mount されたか（アセット読込の失敗を検出） |
| 1 | 静的な仕訳表とドリル設問、両方の貸借一致 |
| 2 | 正解科目のプール整合と、科目名が原本に実在するか |
| 3 | 数値ドリルの解答を計算式から再計算 |
| 4 | 選択式の解答が範囲内で、解説の言及と整合するか |
| 5 | 目次のアンカーと見出しidの対応 |
| 6 | JSエラー、id重複、data-key重複、リンク切れ、外部参照、420px幅の横スクロール |
| 7 | カバー論点メタの存在と、IDが区分表に実在するか |
| 9 | 進捗記録の配線（1問解いて採点し、記録が増えるか） |
| 10 | 選択式の数値検算（`invariant` の等式が成り立つか） |

失敗は `ファイル:該当id 期待値 実際値` の形式で出る。

### 設計

HTMLの解析に正規表現を使わない。Playwright で `file://` を開き、DOMとJS
ランタイムから読む。`Boki*.mount()` に渡された設定オブジェクト（正解科目・
金額・answerインデックス）には、この方法でしか到達できない。

計算式の評価に `eval` と `new Function` を使わない。四則演算と括弧だけを
受け付ける再帰下降パーサを `tools/lib.mjs` に置いている。

## 教材を作る

判断が要る検査はサブエージェントに投げる。

| エージェント | 役割 |
|---|---|
| `boki-author` | 単元HTMLの初稿 |
| `boki-drill` | ドリル問題の量産 |
| `boki-reviewer` | 敵対的検証（品質ゲート8） |
| `boki-coverage` | カバレッジ検証（品質ゲート7） |

```
単元を作る
  ├─ boki-author（本文）
  └─ boki-drill（問題）        ← 並列
        ↓
  npm run check               ← ゲート1〜6・9〜14、機械
        ↓
  ├─ boki-coverage
  └─ boki-reviewer             ← 並列
        ↓
  指摘の採否を判断 → 修正 → npm run check 再走
```

機械的検査を先に通してからサブエージェントを呼ぶ。貸借不一致のような機械が
見つけられる欠陥を残したままLLMに読ませるのは、コストの無駄であり、かつ
本質的な指摘が些末な指摘に埋もれる。

`boki-reviewer` には執筆時の意図や修正履歴を渡さない。作成時の文脈から
切り離すことが敵対的検証の前提である。指摘の採否は人間が決める。

## 一次情報

級の境界と勘定科目は、記憶やテキストの目次ではなく `reference/` の
構造化データを根拠とする。

| ファイル | 内容 |
|---|---|
| `syllabus.yml` | 出題区分表の全論点368件（商業簿記212／工業簿記156） |
| `accounts.yml` | 標準・許容勘定科目282件。2級で使えるのは grade 2 と 3 の和集合 |
| `SOURCES.md` | 原本の取得元URL・取得日・改定日 |

適用されるのは **2022年度版**（2021年12月10日最終改定・2022年4月1日施行）。
2027年4月1日から改定版が施行されるが、2027年3月31日までの試験には適用されない。

`reference/*.yml` はPDFから生成したもので、**手で編集しない。**
直すときは `tools/parse-syllabus.py` / `tools/parse-accounts.py` を直して
再生成する。再生成には `pdftotext`（poppler）が要る。

勘定科目表は製造業の科目を含まない。工業簿記の科目はこの表で照合できない。
