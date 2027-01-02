# オープンソース活動履歴

- 2026-12-23 [release-scope](https://github.com/lsszz2100/release-scope) 初公開。Gitステージ検査CLI、4言語の文書、6件のテスト合格。

[v0.1.0 リリース](https://github.com/lsszz2100/release-scope/releases/tag/v0.1.0)、README の図と JSON 例、GitHub トピックを追加。Product Hunt と Reddit の原稿を準備。投稿は未実施。

- 2026-12-23 · [AutoLog](https://github.com/lsszz2100/autolog/commit/d4156b6bfc8cdab033d3784c9cd0cb110cda681b) — `3) 준비물` 形式の小見出しの判定と採番を修正しました。Python テスト5件が合格。Windows 画面は未検証です。

- 2026-12-23 · [release-scope v0.2.0](https://github.com/lsszz2100/release-scope/releases/tag/v0.2.0) — 個人情報の検査（ID 番号、カード番号、携帯電話番号、ホームフォルダーのパス）と pipx でのインストールを追加しました。単体テスト12件に合格。

- 2026-12-23 · [release-scope v0.2.1](https://github.com/lsszz2100/release-scope/releases/tag/v0.2.1) — 全角数字で停止する問題と、日本語などに隣接する番号の見逃しを修正しました。単体テスト15件に合格。

- 2026-12-23 · [skilltrigger v0.1.0](https://github.com/lsszz2100/skilltrigger/releases/tag/v0.1.0) — Agent Skill の発火評価ツール。ラベル付きクエリを Claude Code で実行し、Skill ツール呼び出しを判定してクエリごとに PASS/FAIL を出します。依存なし。テスト38件合格、Python 3.9–3.13 の CI 成功、例の weekly-report スキルの demo 実行 12/12 合格。プロフィールのショーケース（lsszz2100/lsszz2100）を12月の公開作と現在のスター数に更新しました。

- 2026-12-24 · [Release Scope ](https://github.com/lsszz2100/release-scope/commit/b80077009f05b979005c261055d61a83d5b41d22) · 空行の後の認証情報の行番号を修正しました。 テスト16件合格 (LF, CRLF).

- 2026-12-24 · [release-scope](https://github.com/lsszz2100/release-scope/commit/c82e3bb1b594b15ca6f6746f8fb19dc871e3e952) — ランダム入力テストで、電話番号の直後のカード番号を見逃す問題を発見し修正しました。非常に長い行の検査速度も改善しました。テスト20件合格。

- 2026-12-24 · [skillweight v0.1.0](https://github.com/lsszz2100/skillweight/releases/tag/v0.1.0) — エージェントスキルのコンテキスト重量チェッカー: SKILL.md のフロントマターを Agent Skills 仕様に照らして検証し、起動メタデータと本文のトークンを予算と比べ、重なる説明 (単語集合の Jaccard) と欠落した参照を示します。依存関係なし、テスト 73 件合格、例のスキル 3 件。英語・韓国語・日本語・中国語のドキュメント。GitHub トピック追加、Product Hunt・Reddit・Hacker News のローンチ草案を準備 (未投稿)。

- 2026-12-24 · [VibeHacking](https://github.com/lsszz2100/VibeHacking/commit/077d9daf0def1836ad5ddf6600933c7ec5859837) — ウォーゲームの630問で分類が「undefined」と表示される問題を修正し、READMEに直接プレイできるリンクを追加しました。ブラウザで確認済みです。

- 2026-12-25 · [Release Scope](https://github.com/lsszz2100/release-scope/commit/cd624aa2034c4ef8b7eced8f05bc6530d39c3050) — 各ルールで前回の一致位置から改行を数えるようにしました。全21件のテストに合格しました。

- 2026-12-25 · [nunchi-agent](https://github.com/lsszz2100/nunchi-agent/commit/583daf55605d3be212ba1b995e4b1942f6e2f6f6) — 手ラベル21行の正解セット評価器（nunchi.evaluate、python -m nunchi.run eval）を追加し、テスト8件を追加（計36件）、Python 3.11–3.13 の CI と CI バッジ、README.ja.md・README.zh.md を加えました。保存記録のスコアは決定 21/21、資格 7/8（ev-007 の1件はレビュアーラベルとの不一致）、遮断ゲート 12/12、モデル呼び出し0回の沈黙 12/12、引用 16/16 です。

- 2026-12-26 · [Release Scope](https://github.com/lsszz2100/release-scope/commit/5e35c14628011795d2634c36352ae6c2b998de1d) — シェルの `export` に続く引用符付きの認証情報の代入を検出。テスト22件に合格。

- 2026-12-26 · [kshorts-studio](https://github.com/lsszz2100/kshorts-studio/commit/b6ed4b4c1447fd9e19ee19cf004b6d71e10b4a57) — プロジェクトライブラリに予約・公開済みの状態フィルター、長さフィルター（30秒未満・30〜60秒・60秒以上）、状態別の件数と合計時間の要約、表示中の一覧の CSV 書き出し（UTF-8、数式インジェクション対策）を追加しました。テスト 36 件を追加（計 462 件すべて合格）。GitHub Actions CI（[ci.yml](https://github.com/lsszz2100/kshorts-studio/commit/9eb9d52b5a0b9172cb1ecfa6b611a20c682be746)）を Node 20・22 で追加して両ジョブが成功し、CI バッジと日本語・中国語の README 全文を整えました。

- 2026-12-27 · [Release Scope](https://github.com/lsszz2100/release-scope/commit/a4fdd4b4c8e4b1662033976c3719a1d36abcc260) — UTF-8 BOM 直後の認証情報を見逃す問題を修正しました。全23件のテストに合格しました。

- 2026-12-27 · [skillweight v0.2.0](https://github.com/lsszz2100/skillweight/releases/tag/v0.2.0) ([コミット](https://github.com/lsszz2100/skillweight/commit/5a77fefcc6bc87f1427f549cf3521de60fb25e4a)) — ベースラインスナップショットと増加ゲートを追加しました。`--save-baseline FILE` でスキャンを記録し、`--baseline FILE` が `Baseline` ブロック（起動メタデータと本文トークンの前後値、追加・削除されたスキル、スキルごとの変化、新しく発生・解消した指摘。`--json` では `baseline` オブジェクト）を追加し、`--max-growth N` は起動メタデータが N トークンを超えて増えると終了コード 1 で失敗します。存在しない・形式の違うベースラインは終了コード 2 です。テスト 23 件を追加して計 96 件が Python 3.9–3.13 で合格し、README と韓国語・日本語・中国語のドキュメントを更新しました。

- 2026-12-27 · [grok-builders-kit v0.4.0](https://github.com/lsszz2100/grok-builders-kit) ([コミット](https://github.com/lsszz2100/grok-builders-kit/commit/9427cc34a8eee2773cb32ce74b45867643de9a61)) — 画像理解を追加しました。`grok-kit ask --image PATH|URL --image-detail low|high|auto` と `Grok.ask(images=...)` がローカルファイルを base64 データ URL（JPEG・PNG・WebP・ICO、25 MiB まで）にして `input_text` の前に入れ、MCP ツール `grok_ask` も同じ引数を受け付けます。既定の base URL を `https://api.grok.com/v1`（2026-12-17 からの Grok API の新しいホーム、`api.x.ai` も `--base-url` で引き続き利用可）に移し、`XAI_API_KEY` が空なら `GROK_API_KEY` を読みます。テスト 30 件を追加して計 145 件と ruff が合格、Python 3.9–3.13 の CI 成功、4 言語の README・アーキテクチャ文書・`examples/07_vision.py` を更新しました。

- 2026-12-28 · [nunchi-agent](https://github.com/lsszz2100/nunchi-agent/commit/72a58a65bdaac3adbe418c4ce11fd85b64cb69c7) — 締切カレンダーのエクスポート：`GET /export.ics` はダッシュボードの判定・検索・締切・並び替えフィルターをそのまま適用し、これから迎える締切ごとに終日 iCalendar 予定を 1 件ずつ生成します。沈黙処理の記録と過ぎた締切は除き、検出した締切延長を反映し、前日リマインダー付き。個別記録は `/d/<run_key>/calendar.ics`。RFC 5545 のエスケープと 75 オクテット折り返しに対応。テスト 10 件追加（計 67 件）、Python 3.11–3.13 の CI 成功、4 言語の README を更新。

- 2026-12-28 · [skilltrigger v0.3.0](https://github.com/lsszz2100/skilltrigger/releases/tag/v0.3.0) ([コミット](https://github.com/lsszz2100/skilltrigger/commit/196b9ddbef1241b8428ad42852be9a13927f3b30)) — `--jobs N` で実際のエージェントへのクエリを最大 N 件並行実行しつつ、レポート順はクエリファイルのまま（demo エージェントは不変、JSON に `jobs` を記録、表の見出しに `Jobs: N` を表示）。バリアテストを含むテスト 7 件追加（計 59 件）、Python 3.9–3.13 の CI 成功、4 言語の README・文書と CHANGELOG・ACTIVITY を更新。

- 2026-12-28 · [Release Scope](https://github.com/lsszz2100/release-scope/commit/435afd6e868a6da6ec395d104cd4de55c8eff9bf) — CR・CRLF・LF 混在時の認証情報の検出漏れと行番号のずれを修正。全24件のテストに合格。

- 2026-12-29 · [Skillweight v0.3.0](https://github.com/lsszz2100/skillweight/releases/tag/v0.3.0) ([コミット](https://github.com/lsszz2100/skillweight/commit/6d45f0e59a615ad3579059967102c5b25b730a2d)) — オンデマンドで読む参照ファイルのトークン重量（`Refs` 列、JSON の `reference_tokens`）、本文重複 `W055`・未参照ファイル `W056` の警告、`--ignore GLOB` を追加。テスト 108 件、Python 3.9–3.13 の CI。

- 2026-12-29 · [Release Scope v0.3.0](https://github.com/lsszz2100/release-scope/releases/tag/v0.3.0) ([コミット](https://github.com/lsszz2100/release-scope/commit/c9d4f2fd7d74bb58b6de03dda27c670826c64a65)) — コミット範囲（PR）を末尾コミットのツリーから検査する `--range A..B`、`HEAD` の追跡ファイル全体を検査する `--all`、コミット前フック `--install-hook`・`--uninstall-hook`、サブディレクトリからのリポジトリ相対パスを追加。テスト 34 件。
- 2026-12-30 · [skilltrigger v0.4.0](https://github.com/lsszz2100/skilltrigger/releases/tag/v0.4.0) ([コミット](https://github.com/lsszz2100/skilltrigger/commit/652b4f26177750902eea6b59726327ccc6637cb3)) — CI 出力：`--md FILE` は GitHub 向け Markdown レポート（要約、クエリ別の表、発火しなかった・誤って発火したクエリ、`--compare` 時は基準との差分、`-` なら表の代わりに stdout）を、`--badge FILE` は 5 段階の色帯を持つ shields.io エンドポイント JSON バッジを書きます。テスト 12 件追加（計 71 件）、Python 3.9–3.13 の CI 合格、4 言語の README・文書と CHANGELOG・ACTIVITY を更新。

- 2026-12-30 · [research-brief-kit v0.2.0](https://github.com/lsszz2100/research-brief-kit/releases/tag/v0.2.0) ([コミット](https://github.com/lsszz2100/research-brief-kit/commit/46d753a34383f21a2c0b146a2c9f8a98b99c286f)) — 抽出より先に動く出典フィルタ：`--max-per-domain N` はホストごとに最大 N 件、`--exclude-domain LIST` はサブドメインごと除外し、残った出典は [1] から振り直します。`--diff PREV.json` は前回のマニフェストと比べて増えた・消えた出典の節とマニフェストの `diff` オブジェクトを加えます。テスト 19 件追加（計 38 件）、Python 3.11–3.12 の CI 合格、4 言語の README を更新。

- 2026-12-31 · [skillweight v0.4.0](https://github.com/lsszz2100/skillweight/releases/tag/v0.4.0) ([コミット](https://github.com/lsszz2100/skillweight/commit/6bde68f27642c89a1bfec0dd1fe0e5674360eef3)) — `--sarif FILE` が GitHub コードスキャン用の SARIF 2.1.0 ログを書き出します：指摘ごとに結果 1 件（`ruleId`、レベル、メッセージ、作業ディレクトリの下ならそこからの相対 `SKILL.md` パス）、ルール一覧は走査で見つかったコードのみ。`--sarif -` はテキストレポートの代わりに標準出力（`--json` とは併用不可）、`W060` 予算警告のような走査全体の指摘は場所なしで報告。新規テスト 9 件（計 117 件）；Python 3.9–3.13 の CI 合格；README・4 言語ドキュメント・CHANGELOG 更新。

- 2026-12-31 · [nunchi-agent](https://github.com/lsszz2100/nunchi-agent/commit/b96cccca06e7a590073f9040d506e1bf060f60c2) — JSON エクスポート：`GET /export.json` がダッシュボードのフィルター・並び順の結果を構造化 JSON で返します（`exported_at`、`count`、`total`、適用した `filters`、記録ごとの判定と韓国語ラベル、資格、公告名、主催・主管・ポータル・URL、延長検出を反映した締切、`days_left`、`next_action`、`approval_status`、検証済み・全引用数、`llm_calls`、`reason`）。**JSON 내보내기** リンクは現在のフィルターを保ちます。新規テスト 8 件（計 75 件）；Python 3.11–3.13 の CI 合格；4 言語 README 更新。

- 2026-12-31 · [Release Scope](https://github.com/lsszz2100/release-scope/blob/main/tests/test_release_scope.py) — テスト用の一時リポジトリで Git のグローバル設定を分離し、フックで失敗した9件が通りました。 31件成功、3件スキップ.

- 2027-01-01 · [Release Scope](https://github.com/lsszz2100/release-scope/commit/914160c2622426f0fdabec4bdd58c1e3f29bf546) — HEAD の全追跡パスを変更パスと表示する誤りを修正しました。 unittest ✅ 31 · ⏭ 3 (Hypothesis)

- 2027-01-01 · [skilltrigger v0.5.0](https://github.com/lsszz2100/skilltrigger/releases/tag/v0.5.0) — `--suggest` が説明の診断を加えます。発火しなかったクエリには説明に出てこないクエリの単語とすでに共有する単語、誤発火したクエリには説明と共有する単語、2 件以上のクエリで繰り返された単語を示します。同じ内容が `--md` の節と JSON レポートの `suggestions` オブジェクトに入ります（コミット 6bc451e）。テスト 84 件合格（新規 13 件）、Python 3.9–3.13 の CI 合格、4 言語の README・CHANGELOG・ACTIVITY を更新。

- 2027-01-02 · [Release Scope](https://github.com/lsszz2100/release-scope/commit/3fbd3fe0b72377916f49f97353b09e459473f0e3) — サブディレクトリから実行しても、既定の検査はリポジトリ全体のステージ済みファイルを対象にします。パスはルートからの相対表記です。 unittest ✅ 32 · ⏭ 3 (Hypothesis)

- 2027-01-02 · [Claude-architect-Certification · 練習クイズ](https://github.com/lsszz2100/Claude-architect-Certification/commit/ded2f7726ac841d06957ace53b677f3b4e03382a) — Ch.26 の Markdown 原本から作った 50 問のインタラクティブクイズ Web アプリ：`docs/quiz.html`（単一ファイル・オフライン）— 練習モード（即時採点・解説・復習チャプターリンク）、試験モード（1 問 2 分タイマー・見直しフラグ・問題パレット・一括採点・時間切れ自動提出）、ドメイン・問題数・シャッフル設定、合格ライン 720 点に対するドメイン別正答率の結果画面、間違いノートと再開（localStorage）。`tools/build_quiz.py` が解析・検証して `docs/quiz.html` と `docs/quiz-data.json` を生成（`--check` で最新性を検査）、テスト 21 件通過、README（韓・英）・TOC・Ch.26 ページにリンク。公開 URL https://lsszz2100.github.io/Claude-architect-Certification/quiz.html
