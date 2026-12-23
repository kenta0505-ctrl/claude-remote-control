<!-- このファイルは scripts/finalize.sh が自動生成します。直接編集しないでください。 -->
<!-- 編集する場合は digests/2026-12-24.md を直してから finalize.sh を再実行してください。 -->

# 2026-12-24（水）Claude まわりの差分

## ① 今日の要点

- **一次情報（8つの取得先）は、今日はほとんど動いていません。** Claude Code が 2.1.357 を出しましたが、**3日連続で「Bug fixes and reliability improvements（不具合修正と安定性の改善）」の一行だけ**です。価格・モデル一覧・モデル廃止一覧・Claude Code のドキュメント索引は、**1バイトも変わっていません。**
- **そのかわり、Web検索の方が今日やっと追いつきました。** 昨日まで「Opus 5.6 は未発表」と言っていた検索結果が、今日は12月21日の公開を正しく伝えるようになりました。そこから、**一次情報では取れなかった2つのこと**が分かります（どちらも遮断ドメインに書かれている話なので **未確認扱い**です。②で書きます）。
- Platform のドキュメントは **1,354 → 1,352ページ**（1追加・3削除）。**削除された3ページのうち2ページは、12月22日に増えたばかりのページでした。寿命2日です。**
- 12月21日のリリースノートが、また書き換えられていました（**5日連続**での過去記事の書き換えです）。

---

## ② ⚠️ 今の使い方が変わるもの

**以下2件は、Web検索から拾ったもので、一次情報では確認できていません。** 書かれている場所（`support.claude.com` と `claude.com`）が、このクラウド環境のネットワーク制限で遮断されているためです（迂回していません）。**原さんの画面で確かめられる話なので、ご自身で見ていただくのが確実です。**

### 1.【未確認】使用量の上限が2倍になる期間が、今まさに走っている

検索結果が Anthropic のヘルプセンターの文面として伝えている内容:

> 2026年12月21日の太平洋時間 11:00 から 2027年1月3日の太平洋時間 16:00 まで、Pro・Max・Ultra・Team・座席制の Enterprise プランで、使用量が2倍まで使えます。新規加入者向けには早めに締め切る可能性があります。

**日本時間に直すと、2026年12月22日（火）4:00 〜 2027年1月4日（日）9:00 です。**つまり **今日はもう3日目**で、残り11日ほどです。

- **対象**：Pro / Max / Ultra / Team / 座席制の Enterprise
- **対象外**：無料プラン、従量制の Enterprise、HIPAA 対応の Enterprise 組織、官公庁・公立学校・公立大学向けの Enterprise
- **どこで効くか**：そのプランの上限が効く場所すべて。**Web版・デスクトップ版・モバイル版の Claude と、Claude Code を含む**と書かれています
- **効かないもの**：API の利用、使用量クレジット、その他のクレジット

原さんが使っているのは iPhoneアプリ・デスクトップアプリ・claude.ai なので、**プランが対象なら、今この期間の中にいる**ことになります。

なお、1件だけ「12月24日までの1回限りの上限リセットもある」と報じている媒体がありましたが、**それを裏づける別の情報源は見つかりませんでした。** 未確認の中でもさらに弱い情報として扱ってください。

### 2.【未確認】Opus 5.6 / Sonnet 5.6 は、すでにアプリ側でも使える

昨日まで「アプリでいつ既定になるか分からない」と書いていた件です。検索結果はこう伝えています:

> 両モデルとも、本日からすべての有料 Claude プランで利用できます。Sonnet 5.6 は無料プランの既定モデルになりました。

**これが本当なら、12月21日の時点でアプリ側にも来ています。**ただし**一次情報では今日も確認できていません**（発表記事そのものが遮断ドメインにあるため）。モデル選択のメニューを見ていただくのが一番確実です。

あわせて、検索結果からはこんな話も出ています（いずれも **未確認**で、出所は報道と Anthropic 自身のテストです）:

- Opus 5.6 は「AA Intelligence Index」という指標で過去最高の65点を取り、より高価な Fable 5.2 を上回った、という報道がある一方で、**長時間の専門業務を測る2つの独立したテストでは、自分の前の世代に負けている**という報道もあります。評価は割れています
- **Opus 5.6 は、大規模言語モデルの事前学習（pretraining）の研究を手伝わない最初の Claude になった**とされ、これに反発があったと報じられています。Anthropic は批判を認めたうえで、方針は変えないと述べた、とのことです（この件は、昨日までに一次情報の `"frontier_llm"` 拒否区分として確認済みの話と符合します）
- 安全対策を固めるために公開を遅らせた、という報道もあります

---

## ③ 今日の変更（説明つき）

### 1. Claude Code 2.1.357 — 3日連続で、中身が書かれていない

変更履歴の先頭はこれで全文です:

> ## 2.1.357
>
> - Bug fixes and reliability improvements

npm 上の最新版も **2.1.357** で一致しています（「出たのに npm に無い版」は12日連続でゼロ）。

**2.1.355・2.1.356・2.1.357 と3版続けて、何を直したか公開されていません。**変更履歴のファイルで増えたのは **54バイト**だけでした。
12月21日の 2.1.354 が160件という記録的な量だったので、その後始末である可能性はありますが、**そう書かれていないので推測です。**書かれていない、という事実だけをお伝えします。

### 2. 「2日前に増えたページ」が、もう消えていた

Platform のドキュメントが **1,354 → 1,352ページ**になりました。削除3・追加1です。

消えたのは、構造化出力（Claude に決まった形で答えさせる機能）の3ページ:

| 消えたページ | 索引に載っていた期間 | 叩いてみた結果 |
|---|---|---|
| `structured-outputs/later-models` | **12月22日〜12月23日（2日）** | **307** → `structured-outputs` 本体へ転送 |
| `structured-outputs/output-that-never-matches` | **12月22日〜12月23日（2日）** | **307** → `structured-outputs/troubleshooting#schema-enforcement-failed` へ転送 |
| `structured-outputs/combine-with-strict-tool-use` | 12月20日〜12月23日（4日） | **307** → `agents-and-tools/tool-use/strict-tool-use` へ転送 |

いつ索引に入ったかは、**保存してある過去の索引ファイルをさかのぼって照合**して確かめました（推測ではありません）。

**3つとも307、つまり「消えた」のではなく「引っ越し・統合された」**ので、消えたページの台帳には入れていません。
かわりに `structured-outputs/earlier-models` が1ページ増えました（200で開きます）。

**12月22日に増えたばかりのページが、2日後に別のページへ畳まれた**ということです。ドキュメントの整理がまだ落ち着いていない状態に見えます。

### 3. 12月21日のリリースノートが、また書き換えられていた（5日連続）

昨日・一昨日と「過去の記事が日付そのままで書き換えられている」と報告してきましたが、今日も1本ありました。**12月21日（Opus 5.6 公開の日）の記事**です。

変わる前:

> Claude 5.5 より後のモデルでは、構造化出力や厳格なツール呼び出しの応答が、新しい停止理由 `schema_enforcement_failed` で止まることがあります。これは、出力が**一度もあなたのスキーマに合わなかった**という意味です。（中略）『Structured outputs on later models』を見てください。

変わった後:

> **まれに、**Claude 5.5 より後のモデルでは、構造化出力や厳格なツール呼び出しの応答が、新しい停止理由 `schema_enforcement_failed` で止まることがあります。これは、出力が**あなたのスキーマに合わなかった**という意味です。（中略）『Troubleshooting structured outputs』と『Nonstandard keywords』を見てください。

変わった点は3つです:

1. **「まれに（In rare cases）」が足された** — どのくらい起きるのかの見積もりが、公開から3日で下方修正されました
2. 「一度も合わなかった（never matched）」→「合わなかった（didn't match）」に弱められた
3. 参照先が、上の表で消えた `later-models` から、生き残った2ページに差し替えられた

**3番目は、②のページ整理と連動しています。**つまり「ページを畳んだので、そこを指していた記事も直した」という一連の作業です。1番目と2番目は、それとは別の、**内容そのものの手直し**です。

### 4. 一次情報で「変わっていない」ことが確認できたもの

今日は、変わっていないことを確かめたものの方が多いので、そちらも書いておきます。**バイト単位で前日と突き合わせて、完全に同一**だったのは4つです:

- **価格表** — 金額も表の行も、1つも動いていません
- **モデル一覧** — Opus 5.6 / Sonnet 5.6 の行はそのまま
- **モデル廃止一覧** — 引退日も移行先も、2日連続で変化なし
- **Claude Code のドキュメント索引** — 238ページ（全リンク249）で、2日連続で1バイトも変化なし

---

## ④ 一行で流すもの

今日は項目が少ないので、丸めずに全部書けます。

### A. Claude Code（1件）

1. 2.1.357 — 「不具合修正と安定性の改善」。内訳の記載なし（3版連続）

### B. Platform リリースノートの書き換え（3件・すべて12月21日の記事1本の中）

2. 「Claude 5.5 より後のモデルでは…止まることがある」に **「まれに（In rare cases）」が追加**された
3. 「出力が一度もスキーマに合わなかった（never matched）」が「合わなかった（didn't match）」に弱められた
4. 参照先が `structured-outputs/later-models` から、`structured-outputs/troubleshooting` と `structured-outputs/schema-rules#schema-keywords` の2本に差し替えられた

### C. ドキュメントの増減（5件）

5. Platform のドキュメントが 1,354 → **1,352ページ**（1追加・3削除）
6. `structured-outputs/later-models` が索引から削除（**12月22日に追加されたばかり。寿命2日**）。URLは **307** で `structured-outputs` 本体へ転送
7. `structured-outputs/output-that-never-matches` が索引から削除（**同じく寿命2日**）。URLは **307** で `structured-outputs/troubleshooting#schema-enforcement-failed` へ転送
8. `structured-outputs/combine-with-strict-tool-use` が索引から削除（12月20日追加、寿命4日）。URLは **307** で `agents-and-tools/tool-use/strict-tool-use` へ転送
9. `structured-outputs/earlier-models` が1ページ追加（200）

### D. 変化がなかったもの（4件・バイト単位で照合済み）

10. 価格表 — 完全に同一
11. モデル一覧 — 完全に同一
12. モデル廃止一覧 — 完全に同一（2日連続）
13. Claude Code のドキュメント索引 — 完全に同一（2日連続）

### E.【未確認】Web検索から（7件）

ここから下は一次情報では確認できていません。出所は報道と、遮断ドメインのヘルプセンター・変更履歴です。

14. 使用量2倍の期間：**2026年12月21日 11:00 PT 〜 2027年1月3日 16:00 PT**（日本時間 12月22日 4:00 〜 1月4日 9:00）
15. 対象：Pro / Max / Ultra / Team / 座席制 Enterprise。対象外：無料プラン、従量制 Enterprise、HIPAA 対応 Enterprise、官公庁・公立学校・公立大学向け Enterprise
16. 適用範囲：そのプランの上限が効く場所すべて（Web・デスクトップ・モバイルの Claude、および Claude Code）。**API・使用量クレジット・その他のクレジットは対象外**
17. 「新規加入者向けには早めに締め切る可能性がある」と書かれている
18. Opus 5.6 / Sonnet 5.6 は12月21日からすべての有料プランで利用可能、**Sonnet 5.6 が無料プランの既定モデル**になった
19. Opus 5.6 は「AA Intelligence Index」で65点と報じられる一方、長時間の専門業務を測る独立した2つのテストでは前世代に劣る、という報道もある（評価は割れている）
20. Opus 5.6 は大規模言語モデルの事前学習研究を手伝わない最初の Claude とされ、反発が報じられた。Anthropic は批判を認めつつ方針は変えないと述べた、とのこと

### F.【未確認・さらに弱い】裏づけが1件しかないもの（1件）

21. 「12月24日までの1回限りの上限リセットがある」と報じた媒体が1件あったが、**他に裏づける情報源が見つからなかった**

---

## ⑤ 📊 定点観測

| 項目 | 今日 | 前日 |
|---|---|---|
| Claude Code 変更履歴の先頭 | **2.1.357** | 2.1.356 |
| npm 上の最新版 | **2.1.357** | 2.1.356 |
| 「出たのに npm に無い版」 | 0件（12日連続） | 0件 |
| 今日出た版の項目数 | **1件**（1行のみ・3版連続） | 2件 |
| Platform ドキュメント（英語） | **1,352ページ** | 1,354ページ |
| Claude Code ドキュメント（英語） | 238ページ（2日連続で無変更） | 238ページ |
| Opus 系の最上位 | Opus 5.6（$4 / $20） | Opus 5.6（$4 / $20） |
| Sonnet 系の最上位 | Sonnet 5.6（$2 / $10） | Sonnet 5.6（$2 / $10） |
| 知識の区切り（Opus / Sonnet） | 2026年10月 | 2026年10月 |
| Code Mode の累計言及 | 91件（15日連続で変化なし） | 91件 |
| 「regression in 2.1.NNN」の総数 | 60件（3日連続で変化なし） | 60件 |
| npm の `engines.node` | >=18.0.0 | >=18.0.0 |

### 期限の表（JST 2026-12-24 時点）

| 期限 | 何が起きるか | 出典 |
|---|---|---|
| **2027-01-04 09:00（JST）** | **【未確認】使用量2倍の期間が終わる**（1月3日 16:00 PT） | Web検索経由のヘルプセンター |
| 2027-01-04 | DSA / Diffie-Hellman しか使えないサーバーが繋がらなくなる | Claude Code 変更履歴 |
| 2027-01-05 | プロキシや独自CAの裏の `/v1/messages/` のパスが変わる | Claude Code 変更履歴 |
| 2027-01-06 | ネイティブインストールはそのバージョンに留め置かれる | Claude Code 変更履歴 |
| 2027-01-08 | Opus 4.1 が Bedrock で引退 | Claude Code 変更履歴 |
| 2027-01-22 | Opus 4.5 が Claude API で引退 | Platform リリースノート / モデル廃止一覧 |
| 日付未定 | Claude API が TLS 1.3 を必須にする | Platform リリースノート |

一次情報の5つの日付はすべて今日も生きています（全ソースを横断して数え直しました）。
**今日、表の一番上に未確認の行が1つ増えました。**日付がほぼ同じ（1月4日）なのは偶然です。

### 追いかけている未解決のこと

- **アプリでの Opus 5.6** — 検索では「12月21日から全有料プランで利用可能」とされましたが、**一次情報では今日も確認できていません**（3日目）。遮断ドメインの話なので、この先も一次情報では確認できない見込みです。**原さんのモデル選択メニューを見るのが一番早い**という状態です。
- **使用量2倍の期間** — 同じく一次情報では確認できていません。日本時間 **1月4日 9:00 まで**とされています。
- **「12月17日に Claude Desktop が4つの設定を受け付けなくなる」件** — 期限から7日が過ぎました。実施とも延期とも、一次情報に今日も何もありません。名前が分かっているのは `chatTabEnabled` の1つだけのままです。
- **2.1.355 / 2.1.356 / 2.1.357 で何が直ったか** — 3版とも公開されていません。
- **Haiku 4.5** は「2026年10月15日以降に引退」と書かれてから **70日**が過ぎましたが、今日も Active のままです。
- **Ultra プラン**の開始日は、今日も一次情報に記録がありません（60日目）。**ただし今日、使用量2倍の対象プラン一覧に Ultra の名前が出てきました**（未確認・Web検索経由）。開始日そのものは、やはり分かりません。
- **数日で向きが変わった変更** — 今日の版には内訳がないため、新しく名指しされた後退はゼロ。全体の「regression in 2.1.NNN」は **60件のまま**です。
  **ただしドキュメント側で、今日3件ありました**：12月22日に増えたページ2本が2日で畳まれ、12月20日のページ1本が4日で畳まれました（いずれも307で転送）。
- **消えたページの台帳** — 今日は**追加なし**（3件の削除はすべて307の転送だったため）。既知のものは、12/15 の `plugins/installation_settings/set`（`update` に置き換え）、12/21 の `api/organization/api_keys/delete` とそのベータ版（どちらも **404**）、Claude Code の `communications-kit`（**307** で support.claude.com へ移動）。

---

## ⑥ 🔗 出典

**取得済みの8ソース（バイト単位で前日と照合した）**
- Claude Code 変更履歴（`code.claude.com`）— 2.1.357 はここから。増分54バイト
- Claude Code ドキュメント索引（`code.claude.com`）— **前日と完全に同一**
- Platform リリースノート（`platform.claude.com`）— 12月21日の記事1本の書き換え
- Platform ドキュメント索引（`platform.claude.com`）
- モデル一覧（`platform.claude.com`）— **前日と完全に同一**
- モデル廃止一覧（`platform.claude.com`）— **前日と完全に同一**
- 価格表（`platform.claude.com`）— **前日と完全に同一**
- npm の `@anthropic-ai/claude-code` 最新版

**今日その場で取りに行ったページ（HTTPステータス付き）**
- `build-with-claude/structured-outputs/later-models`（**307** → `structured-outputs`）
- `build-with-claude/structured-outputs/output-that-never-matches`（**307** → `structured-outputs/troubleshooting#schema-enforcement-failed`）
- `build-with-claude/structured-outputs/combine-with-strict-tool-use`（**307** → `agents-and-tools/tool-use/strict-tool-use`）
- `build-with-claude/structured-outputs/earlier-models`（200）
- `build-with-claude/structured-outputs/troubleshooting`（200）

**保存してある過去の索引ファイルとの照合**
- 上の3ページが索引にいつ入ったかは、リポジトリに保存してある過去の索引ファイルを6世代さかのぼって突き合わせて確かめました（「2日」「4日」はこの照合の結果で、推測ではありません）

**Web検索（すべて未確認。②とE・Fの内容）**
- 検索は**今日やっと一次情報に追いつきました。**昨日まで「Opus 5.6 は未発表」と言っていたのが、12月21日の公開を正しく伝えるようになっています。
- 使用量2倍の件：[support.claude.com の該当記事](https://support.claude.com/en/articles/19096155)（**このドメインは遮断されているため、私は開いていません。検索結果が引用した文面を引いています**）、[Notebookcheck](https://www.notebookcheck.net/Anthropic-plays-Santa-with-2x-Claude-usage-and-a-limit-reset-but-there-is-a-catch.1485445.0.html)、[TechRadar](https://www.techradar.com/ai-platforms-assistants/claude/claude-has-temporarily-doubled-usage-limits-for-everyone-but-there-is-a-catch)、[Tom's Guide](https://www.tomsguide.com/au/ai/a-small-thank-you-to-users-claude-extends-usage-limits-for-every-user-but-theres-a-slight-catch)
- モデル公開の件：[Anthropic の発表記事](https://www.anthropic.com/news/claude-opus-5-6) と [claude.com の変更履歴](https://claude.com/changelog/claude-opus-5-6-and-sonnet-5-6)（**どちらも遮断ドメインで、私は開いていません**）、[TechCrunch](https://techcrunch.com/2026/12/21/anthropic-releases-new-sonnet-and-opus-models-with-enhanced-3d-skills/)、[SiliconANGLE](https://siliconangle.com/2026/12/21/anthropic-ships-claude-opus-5-6-and-sonnet-5-6-amid-backlash-over-its-pretraining-block/)、[Constellation Research](https://www.constellationr.com/insights/news/anthropic-launches-claude-opus-56-claude-sonnet-56)、[The New Stack](https://thenewstack.io/anthropic-opus-sonnet-5-6/)、[9to5Mac](https://9to5mac.com/2026/12/21/claude-opus-5-6-sonnet-5-6/)、[Neowin](https://www.neowin.net/news/anthropic-launches-claude-opus-56-and-sonnet-56-raises-holiday-usage-limits/)
- 検索結果自身の但し書きもそのまま伝えておきます：「結果のほとんどは二次的な報道で、唯一の一次情報（Anthropic の変更履歴）はほとんど詳細を返さなかった」「数字の多くは Anthropic 自身のテストによるもの」「第三者による独立した評価は結果に含まれていない」

**取りに行っていないもの**
- `www.anthropic.com` / `www.claude.com` / `claude.com` / `support.claude.com` / `status.anthropic.com` は、このクラウド環境のネットワーク制限で遮断されています（迂回していません）。**②の2件はまさにここに書かれている話なので、一次情報としては確認できません。**

---

過去のダイジェスト一覧は [INDEX.md](INDEX.md) を参照してください。
