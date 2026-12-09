<!-- このファイルは scripts/finalize.sh が自動生成します。直接編集しないでください。 -->
<!-- 編集する場合は digests/2026-12-10.md を直してから finalize.sh を再実行してください。 -->

# Claude まわりの今日の更新（2026-12-10 JST）

## ① 今日の要点

- **今日は量が多い日です。** Claude Code 2.1.341 が **90件**（うち修正37件）、Platform（API）側が12月9日の **10件**＋12月3日の節への**1件の追記**、Platform のドキュメントが **102ページ増**（減ったページは0）。この連載では一番大きい日です。
- **原さんの使い方に直接当たるものが6つ**あります。auto モードの起動モードの不具合／auto モードが一部の操作を断っていた不具合／**定期タスクが二重に走る・走らない不具合**／保存済みのログイン情報の扱いが変わった／Windows の hook の警告／Stop の後に自分で再開する不具合。
- **npm で公開されている版は 2.1.337 のまま**。実際に出たのに npm に無いのは **2.1.339・2.1.340・2.1.341 の3件**になりました。
- 今日の大きな新機能は **async tools（非同期ツール）**です。「時間のかかる道具を呼んだあと、結果を待たずに Claude が別の作業を続けられる」仕組みで、**Messages API では正式版**、Managed Agents ではベータで出ました。
- 価格表の**金額は1円も変わっていません**（出現回数まで前日と完全一致）。モデル引退予定表も**全行が完全一致**です。変わったのは、どちらも async tools の説明文1行の追加だけです。
- モデル引退予定表・Claude Code のドキュメント索引・npm の**3つは前日とバイト単位で完全一致**でした。

---

## ② ⚠️ 今の使い方が変わるもの

### 1. 「auto モードで起動してしまう」不具合が直りました

> Fixed sessions starting in auto mode when `"defaultMode": "default"` is at the top level of your managed or user settings; they now start in manual mode（CHANGELOG 2.1.341）

- 設定ファイルの一番上の階層に `"defaultMode": "default"` と書いてあるとき、セッションが **auto モードで起動していました**。今日から **manual モード（毎回聞いてくる方）で起動**します。
- 原さんの環境は auto モードです。**それが「自分で選んだ auto」なのか「この不具合で auto になっていた」のかで、今日からの挙動が変わります。** 設定を自分で `auto` にしているなら今まで通りです。
- 確かめ方は、起動したときの画面か `/config` でモードを見ることです。私は原さんの設定ファイルを見ていないので、どちらかは分かりません。

### 2. auto モードが一部の操作を断っていた不具合が直り、「課金される安全確認」の通知が答えを待つようになりました

> Fixed auto mode denying some actions on models such as Sonnet 5.5 and Haiku 5.5; its notice about billed safety checks now waits for your answer（CHANGELOG 2.1.341）

- Sonnet 5.5・Haiku 5.5 などのモデルで、auto モードが**通っていいはずの操作を断っていました**。それが直りました。
- もう1つ、**「この安全確認には料金がかかります」という通知が、答えるまで待つ**ようになりました。これまでは通知が流れてしまっていたようです。
- 原さんは Opus 5 なので、前半（Sonnet 5.5・Haiku 5.5）は直接の対象ではありません。後半の通知は auto モード全体の話です。

### 3. 定期タスクが「二重に走る」「走らない」不具合が直りました

> Fixed scheduled tasks sometimes running in several sessions at once, or not running in a background session that was restarted（CHANGELOG 2.1.341）
> [Claude Code on the web] Fixed recurring scheduled tasks sometimes being skipped when their session couldn't start, and showing as finished while subagents were still working（CHANGELOG 2.1.341）

原さんは定期実行が中心なので、ここが今日いちばん関わるところです。4つの不具合が直りました。

- **同じ定期タスクが複数のセッションで同時に走ってしまう**ことがありました。
- **再起動した裏セッションで定期タスクが走らない**ことがありました。
- **繰り返しの定期タスクが、セッションが起動できなかったときに飛ばされる**ことがありました。
- **サブエージェント（Claude が呼ぶ下請けの Claude）がまだ作業中なのに「終わりました」と表示される**ことがありました。

つまり、これまで「動いていないはずなのに結果が二重に来た」「今朝は来なかった」「終わったと出ているのに中途半端」ということがあったなら、原因がこのあたりだった可能性があります。**直った、という報告です。**

### 4. サンドボックスの中のコマンドが、保存済みのログイン情報を既定で読まなくなりました

> Changed sandboxed commands to no longer read saved SSH, cloud and similar logins by default; allow one with `sandbox.filesystem.allowRead`, or all with `sandbox.credentials.preset` set to `"none"`（CHANGELOG 2.1.341）

- **サンドボックス**＝Claude が実行するコマンドを、外に悪さができないよう囲いの中で動かす仕組みです。
- その囲いの中のコマンドが、**パソコンに保存してある SSH の鍵やクラウドのログイン情報を、既定では読めなくなりました**。
- 必要なものだけ通したいときは `sandbox.filesystem.allowRead`、全部通したいときは `sandbox.credentials.preset` を `"none"` にします。
- **これまで動いていた仕組みが、ログイン情報を読めずに止まる可能性があります。** Claude Desktop の管理者向けの注意も2つ付いています（④に入れずに下に書きます）。
  - Claude Desktop では、ログイン情報を隠す動きが**いったん止められている**（記録送信を切っている場合と、Claude Code 自身の設定でサンドボックスを有効にしている他社の提供元は例外）。
  - これまでの状態を保つには、会社の設定で `sandbox.credentials.preset` を `"none"` にする。ただし `parentSettingsBehavior: "merge"` を付けていないと、**その設定ファイルに何か書くだけでサンドボックス自体がオフになる**。

### 5. Windows で、バックスラッシュを2重にする hook があったら削除してください

> Windows: Changed Bash to refuse most commands whose backslashes a `PreToolUse` hook doubled. Remove such a hook: since 2.1.340 it isn't needed, and it can make `rm` delete the wrong files（CHANGELOG 2.1.341）

- **hook**＝Claude が何かする前後に、自動で走らせる自分用の処理です。`PreToolUse` は「道具を使う前」に走るものです。
- Windows でパスの区切り（`\`）を2つに増やす hook を書いている人がいて、**2.1.340 からはもう不要**になりました。
- 今日から、そういう hook が通したコマンドは**ほとんど拒否されます**。そして理由がはっきり書かれています。**`rm`（削除）が違うファイルを消す可能性がある**から、というものです。
- 原さんは Windows を使っていないはずですが、**「消すコマンドが別のものを消す」という話なので間引かずに書きました。**

### 6. Stop の後に Claude が自分で再開する不具合が、さらに2か所で直りました

> Fixed cloud sessions sometimes leaving a message unanswered, ignoring Stop, or bringing back a message that a rewind had removed（CHANGELOG 2.1.341）
> Remote Control: Fixed the connection ending after one refused request, and Claude starting again by itself after you press Stop all tasks（CHANGELOG 2.1.341）

- 昨日 2.1.340 で「Stop を押した直後に動き出す」不具合が直った、とお伝えしました。今日はその続きで、**クラウドセッション**と **Remote Control** でも同じ系統が直っています。
- クラウドセッション側は、**Stop を無視する**ほかに「メッセージに答えないまま終わる」「巻き戻しで消したメッセージが戻ってくる」も一緒に直りました。
- Remote Control 側は、**1回リクエストが断られると接続自体が切れてしまう**不具合も直りました。

### 期限の数え直し（JST 2026-12-10 基準）

| 期限 | 何が起きるか | 残り | 出典の強さ |
|---|---|---|---|
| **2026-12-14** | **単体版 Claude Design（claude.ai/design）の終了。** チャットとコメントは移らない可能性 | **4日** | **日付は一次情報（CHANGELOG 2.1.302）。移行の中身は未確認** |
| **2026-12-17** | **Claude Desktop が4つの設定を受け付けなくなる**（名前が出たのは `chatTabEnabled`） | **7日** | 一次情報（CHANGELOG 2.1.340） |
| 2027-01-22 | Opus 4.5 の API 引退 | **43日** | 一次情報 |

**昨日の「12月9日の項目」について、追加の情報があります**

昨日、検索結果が食い違ったことをお伝えしました（12月7日は「月次まとめの『使った時間』が既定オン」、12月9日は「Team・Enterprise 向け Projects（ベータ）が既定オン」）。**今日もう一度検索したら、12月7日の内容と一致しました**。今日の検索は「**月次まとめ（monthly recap）の機能**が、対象の Team 組織では12月9日に既定でオンになる（オーナーが外さない限り）」と言っています。

- つまり **3回のうち2回が「月次まとめ」で一致**し、昨日の「Projects」が外れていた可能性が高いです。
- ただし**一次情報では今日も確認できません**。取得済みのソースを全文検索しても該当の記述はありません。**未確認のままです。**
- なお昨日の digest にも「どちらが正しいか私には確かめられません」と書いていて、断定はしていません。

---

## ③ 今日の変更（説明つき）

### (1) async tools（非同期ツール）— 「時間のかかる道具」を待たずに進めるようになりました

今日いちばん大きい変更です。Messages API では**正式版**、Managed Agents では**ベータ**として出ました。

> We've launched async tools on the Messages API. Your application can now answer a slow tool call right away with a `tool_result` block whose `status` is `"running"`. Claude keeps working, and you send the tool's result when it's ready.（Platform リリースノート 2026年12月9日）

今日その場でドキュメントも読みました（HTTP 200・10,439バイト）。冒頭の例がそのまま説明になっています。

> あなたのコーディング用エージェントが長いテストを走らせ、その直後に利用者が簡単な質問をします。テストが終わるまで Claude は答えることも別の作業をすることもできず、利用者は何分もぐるぐる回る印をながめることになります。

- **何が変わるか**: これまでは、時間のかかる道具（テスト・ビルド・別のシステムの処理など）を呼ぶと、**その結果が返るまで会話全体が止まっていました**。同時に呼んだ速い道具の結果すら受け取れませんでした。
- **これから**: 呼んだ側が「**いま走っています**（`status` が `"running"`）」とすぐ返せば、**Claude は別の作業を続け、利用者の次の質問にも答えられます**。結果ができたら後から送ります。
- Claude が「結果が来るまで他にすることがない」と判断したときに呼ぶための、**待つための道具**も新しく用意されました。
- 対象は**数分かかる自前の道具**です。数秒で返るものはふつうの返し方のほうが簡単、とドキュメント自身が書いています（後から送ると、やりとりが1往復増えるため）。
- **危ない操作（デプロイ・支払いなど）をする道具を扱うなら、作る前に「非同期ツールの出力を安全に扱う」のページを読むこと**、とも書かれています。
- Managed Agents 側は、セッションを作るときに `async_tools` を `{"type": "enabled"}` にすると使えます。**クライアント側のツールの答え方が変わる**ので、先にドキュメントを読むように、と書かれています。
- モデルが対応しているかは、Models API の `capabilities.async_tools.supported` で分かります。**モデル一覧のページにこの説明が追記されました**（対応していないモデルに新しい待つための道具を渡すと 400 エラー。対応していても、HIPAA 対応を有効にした組織など別の理由で断られることがある）。
- **料金の注記も追加されました**: Managed Agents の実行時間（runtime）は、**非同期ツールを使うセッションでは、ツールの呼び出しが答えを待っている間も、他の作業が続いていれば `running` のまま**になります。
- これは API を自分で組む人向けの機能です。**原さんが使っている iOS アプリ・デスクトップアプリ・claude.ai からは、直接触るところはありません。**

### (2) 自前サーバーのエージェントに「危険検知」が付きました

ドキュメントが6ページ（＋メール設定1ページ）まとめて増えた新しい機能です。今日その場で読みました（HTTP 200・6,872バイト）。

書き出しがそのまま趣旨です。

> エージェントが問い合わせを読み、そこに「顧客一覧を外のアドレスに送れ」と書かれていました。あなたの権限ポリシーはそのツール呼び出しを許しているので、何もエージェントを止めません。

- **何をするか**: 自前サーバーで動かしている Managed Agents のセッションを **Claude が毎日点検して、危ない動きがあればメールで知らせ、悪さをしたエージェントを自動で一時停止**できます。
- 見ている種類は、**データの持ち出し・ログイン情報の悪用・プロンプトインジェクション（指示の差し込み）・サンドボックスからの脱出**などです。
- 判定の仕方は、**記録に残ったエージェントの行動と、そのエージェントの設定（指示文・許したツール・つないだ MCP サーバー）を比べる**やり方です。
- 危険度は2段階で説明されています。**高**＝実際に危ないことをした・やる方法を見つけた・やろうとした。**中**＝やろうとしたが止められた（これも見るように、と書かれています）。
- これは自前でサーバーを立てて運用する人向けです。原さんの使い方には関わりません。

### (3) エージェントを「一時停止」できるようになりました（自前サーバー）

> You can now pause an agent in self-hosted Claude Managed Agents. One request interrupts the agent's running sessions and refuses new work until you unpause the agent. Some work can continue during a pause.（Platform リリースノート 2026年12月9日）

- **1回のリクエストで、動いているセッションを止め、解除するまで新しい仕事を断る**仕組みです。
- ただし「**一部の作業は一時停止中も続くことがある**」と書かれています。完全に全部止まるわけではない、という注意です。
- 関連して「データベースを復元しても一時停止を保つ」ページと「サンドボックスを止める」ページも増えています。
- (2) の危険検知が「危ないエージェントを自動で止める」と言っているのは、この仕組みです。

### (4) IP の許可リストを Admin API から読み書きできるようになりました（ベータ）

> You can now read and replace the IP allowlist of your Claude Console or Claude Enterprise (claude.ai) organization with the Admin API.（Platform リリースノート 2026年12月9日）

- **IP 許可リスト**＝「この回線からしか使わせない」と決めるための一覧です。
- これまで画面でしか触れなかったものが、**プログラムから読めて、まるごと差し替えられる**ようになりました（部分的な追加・削除ではなく「置き換え」です）。
- ベータで、必要な認証情報・ベータ用のヘッダー・上限が専用ページに載っています（今日その場で確認・HTTP 200・22,117バイト）。
- 会社契約の管理者向けの話です。

### (5) 会社が制限しているコネクタのツールは、毎回確認するようになりました

> Changed claude.ai connectors that your organization limits: tools without a setting of their own now ask before every use（CHANGELOG 2.1.341）

- **コネクタ**＝Claude を外のサービスにつなぐ仕組みです。原さんの Square・Gmail・Google ドライブ・Google カレンダーもこれです。
- 会社（組織）がコネクタに制限をかけている場合、**そのコネクタの中で個別の設定を持っていないツールは、使うたびに確認が出る**ようになりました。
- **対象は「組織が制限をかけているコネクタ」です。** 原さんが個人の契約でつないでいるものは、組織の制限がかかっていなければ対象外のはずです。ただし原さんの契約形態を私は知らないので、断定はできません。
- もし今日から Square や Gmail の読み取りで確認が増えたら、これが原因の候補です。

### (6) まとめ直し（compaction）が速くなり、画像が落ちる不具合が直りました

3つまとめて書きます。会話が長くなったときの挙動の話です。

> Improved compaction speed: `/compact`, auto-compact and `/rewind` now write the summary directly, without a draft first（CHANGELOG 2.1.341）
> Fixed images sometimes being dropped from the conversation（CHANGELOG 2.1.341）
> Fixed compaction failing in conversations with many large images, and some turns that read many large files ending with "Autocompact is thrashing"（CHANGELOG 2.1.341）

- **compaction（まとめ直し）**＝会話が長くなったとき、それまでの内容を要約して先に進めるための処理です。
- `/compact`・自動のまとめ直し・`/rewind`（巻き戻し）が、**下書きを作らず直接要約を書く**ようになって速くなりました。
- **会話から画像が落ちることがある**不具合が直りました。
- **大きな画像が多い会話でまとめ直しが失敗する**不具合と、**大きなファイルを大量に読んだときに "Autocompact is thrashing"（まとめ直しが空回りしています）で終わってしまう**不具合も直りました。
- 原さんは写真（納品書・メーターなど）を渡す使い方があるので、1つ目と2つ目は関わる可能性があります。

---

## ④ 一行で流すもの（全80件）

### Claude Code 2.1.341 — 設定・起動まわり（8件）

1. `customHeadersHelper` を追加。モデルへのリクエストに HTTP ヘッダーを足すコマンドを指定する設定で、短命のトークンが必要な gateway 向け
2. `DISABLE_TELEMETRY` や `DO_NOT_TRACK` を設定しているとき、また VS Code のエディタ側の記録送信を切っているとき、claude.ai アカウントのプラグインとスキルが同期されない不具合を修正
3. Claude Code が他のプログラムによる `settings.json` の編集を取り消してしまう不具合と、打ち間違えた許可ルールを警告する前に消してしまう不具合を修正
4. サーバー側の設定に有効なものが何も無いとき、MDM と `managed-settings.json` のルールが（`cleanupPeriodDays` 以外）無視されていた不具合を修正。これらは起動を止められるようになった（`sandbox.failIfUnavailable`）
5. macOS の管理用プロファイルの設定が `Settings` キーの下にあると無視されていた不具合を修正。そこに書いた `cleanupPeriodDays` で古い会話が消えるようになった
6. デモモード（`IS_DEMO`）と裏セッションも、フォルダを信頼するか確認するようになった。省くには `~/.claude.json` の `projects["<パス>"].hasTrustDialogAccepted` を `true` にする（Windows のパスは `/` を使う）
7. 信頼していない別のリポジトリの worktree（作業用の複製）を使うとき、Claude が確認するようになった
8. `claude -p` が、別のアカウントや別の API キーのセッションを続ける前に止まるようになった（順次展開）。`--allow-account-switch` か `CLAUDE_CODE_DISABLE_ACCOUNT_DIALOG=1` で続けられる

### Claude Code 2.1.341 — 落ちる・固まる・メモリ（8件）

9. デスクトップアプリ・VS Code・`claude -p` で、1回のやりとりの中で Claude が大きなファイルを何度も編集すると、メモリが1ギガバイト以上増える不具合を修正
10. npm や git が応答しないとき、`claude doctor`・`claude update`・`/status`・プラグインの導入が最大10分間止まってしまう不具合を修正
11. とても大きな差分を開いたとき、MCP サーバーが数千個ある別のエージェントの設定を取り込んだとき、`FileChanged` hook が見ているファイルを数千個変更したときに固まる不具合を修正
12. `claude attach` を強制終了するとターミナルが使えなくなる不具合と、別のプログラムが終わった後にキーボードが効かなくなる不具合を修正。Enter を押せば戻るようになった
13. 全画面モードで、選んだ文字がコピーされないことがある不具合と、一番下までスクロールしても新しい出力に付いていかない不具合を修正
14. とても長いリストで項目が抜ける不具合、リストの中の表がただの文字として出る不具合、ヒンディー語・ベンガル語などの文字がウィンドウの右端で切れる不具合を修正
15. macOS で、Claude の `pkill` がデスクトップアプリの他のセッションを終わらせてしまうことがある不具合を修正
16. デスクトップアプリで巻き戻しやメッセージの編集をした後、Claude が worktree（作業用の複製）の外で作業してしまう不具合を修正

### Claude Code 2.1.341 — セッション・サブエージェント・裏実行（7件）

17. 裏セッションが再起動の後、最初の指示やツールの呼び出しを繰り返してしまうことがある不具合を修正
18. macOS で、Mac からログアウトすると裏セッションがサインインとネットワークを失う不具合を修正。次に `claude agents` を開いたときに再起動するようになった
19. `claude -p` で、再開したセッションから前のメッセージが抜けることがある不具合と、変わっていないファイルへの編集を断る不具合を修正
20. `/compact` などの組み込みコマンドが失敗したとき、`claude -p` がエラーではなく空行を表示する不具合を修正
21. セッションを裏に回した後、終わったサブエージェントにこちらのメッセージが届かない不具合を修正
22. エージェント一覧の画面が、更新の後に新しいセッション用の `/model`・`/effort`・`/fast` の選択を忘れてしまう不具合を修正
23. Claude in Chrome が別のセッションのブラウザに切り替わってしまう不具合と、接続が応答しなくなったときに「ブラウザがつながっていない」と言ってしまう不具合を修正

### Claude Code 2.1.341 — モデル・権限・接続（8件）

24. 複数のセッションが同時に使った後、遠くの MCP サーバーがもう一度サインインを求めてくる不具合と、サーバーの質問への答えが失われることがある不具合を修正
25. デスクトップアプリや IDE で計画を承認した後、「常に許可」のルールをもう一度聞かれる不具合を修正
26. `/model` と `/fast` が、fast モードがオンでないのにオンと言うことがある不具合を修正
27. 2.1.340 以降、認証情報ファイルに自前のトークン発行先を書いていると Vertex のリクエストが断られる不具合を修正。それでも断られる場合は環境変数 `CLAUDE_CODE_GOOGLE_CREDENTIAL_HOSTS` にそのホストを設定する
28. AWS のプロファイルがロールを引き受ける設定のとき、プロキシが必要なネットワークでデスクトップアプリの Bedrock リクエストが失敗する不具合を修正
29. `claude --teleport` がセッションのリンクを受け付けない不具合と、`/teleport` が必要ないのにサインインを求める不具合を修正
30. クラウドセッションで `/code-review` がリポジトリの REVIEW.md に従わない不具合を修正
31. MCP のサインインがローカルのポートを選ぶ方法を変更。提供元が1つのポートしか受け付けないなら `--callback-port` で指定する

### Claude Code 2.1.341 — 表示・入力（2件）

32. 速く入力したときや音声入力のときに、「down」「escape」などの単語がメニューや質問でキー操作として扱われてしまう不具合を修正
33. Xcode・Swift・Android Gradle のテストが失敗したとき、出力を別のコマンドに渡していると失敗として記録されない不具合を修正

### Claude Code 2.1.341 — Remote Control（4件）

34. 再接続の後にセッションの題名が変わってしまう不具合と、新しい名前が VS Code や Claude のアプリに届かない不具合を修正
35. 安全装置が会話を別のモデルに切り替えたとき、スマホと Web でそれが知らされない不具合を修正
36. claude.ai/code のセッションの Changes（変更）画面に「Compare against」を追加。push したコミットを GitHub の別のブランチと比べられる
37. claude.ai/code で新しいセッションの開始場所を選ぶとき、**まずパソコンを選び、次にそのフォルダを選ぶ**形に変わった

### Claude Code 2.1.341 — Windows（3件）

38. Windows: アプリを終了した後も Claude が実行したコマンドが続いてしまう不具合と、巻き戻した後の裏のコマンドの不具合を修正
39. Windows: VS Code で信頼したフォルダをターミナルでもう一度聞かれる不具合（逆方向も）を修正
40. Windows: Bash コマンドがショートカット（`.lnk`）とシステムファイルに書き込む・移動する・削除する前に確認するようになった

### Claude Code 2.1.341 — 改善（8件）

41. プラグインが多いときの読み込みが速くなった（特に Windows）
42. エージェント一覧の画面を開いている間、終わったエージェントは1時間ではなく**最大4時間**使える状態で残るようになった
43. 計画の承認で、「Yes」が選ばれている状態で入力を始めると、その言葉が Claude への意見として渡るようになった
44. Linux と WSL で、サンドボックスが起動できない理由を Claude Code が言うようになった
45. クラウドセッションで、ネットワークの設定がサイトを遮ったことを Claude が見分けられるようになった。他のサイトを試しに行くことが減る
46. 会社の設定で auto モードをオフにすると、**動いているセッションにも効く**ようになった（次に auto モードに入った少し後）
47. 「You should know」プラグインの通知の頻度が下がった
48. ダイアログのキーの案内が小文字になった（`enter to confirm` など）。古い文字列を探しているスクリプトがあれば直す必要がある

### Claude Code 2.1.341 — 動きが変わったもの（2件）

49. auto モードが Claude に「**自分が起動したプログラムだけを止めろ**」と伝えるようになった（他を止めてほしいと頼んだ場合は別）
50. Gateway: Claude Desktop が廃止した `desktop` の設定が書かれているとき、起動しないのではなく**警告を出して起動する**ようになった

### Claude Code 2.1.341 — セルフホスト実行役（8件）

51. `--health-host 127.0.0.1`、指揮役の `/readyz` ページ、断られたモデルリクエストとセッションの解放のされ方の計測値を追加
52. 実行できない hook と読めないホスト設定について、起動時の警告を追加
53. Anthropic の API から待つよう言われたとき、ツール一覧がとても長いとき、git の取得が失敗した・残っていたときにセッションが起動しない不具合を修正
54. 開けるファイルの数が上限に達すると全セッションが終わってしまう不具合と、内部エラーの後にセッションが動いたまま残る不具合を修正
55. サーバーやプロキシがセッションを断ったときに worktree（作業用の複製）が消される不具合と、セッションが別の会話を拾ってしまう不具合を修正
56. セッション後の hook が起動したプログラムが動いている間、実行役が終了しない不具合と、hook が終わりなく出力するとき時間制限と終了指示を無視する不具合を修正
57. セッションを始めるときの git コマンドを変更。`git` のラッパーを使っているなら `symbolic-ref`・`for-each-ref`・`version`・`refs/worktree/` への取得など、新しいものを許す必要がある
58. ツール一覧がとても長いセッションの起動方法を変更。ラッパースクリプトは `--session-args-file`・`--sdk-url`・`CLAUDE_CONFIG_DIR` を渡し、この版以降である必要がある

### Claude Code 2.1.341 — クラウドセッション（3件）

59. クラウドセッションが再起動した後、サブエージェントが自動で再開されるようになった。許可の確認にはこれまで通り答えられる
60. `/goal` で目標を設定した後、作業中の表示と Stop ボタンが消えてしまう不具合を修正
61. 自前の環境でセッションが起動できないときのエラーが分かりやすくなった。「リポジトリの準備ができなかった」「ブランチかタグが見つからなかった」と言えるようになった

### Claude Code 2.1.341 — Claude Tag（Slack）・Code Review（2件）

62. [Claude Tag] 管理設定で github.com のリポジトリに**読み取り専用**の段階を追加。Slack から Claude がリポジトリを読めるが、push もコメントもできない
63. [Code Review] URL のパスの ID のような、山かっこで囲んだ仮の名前が GitHub のレビューコメントから抜けることがある不具合を修正

### Platform（API）側（6件）

64. Managed Agents の自前ツール（custom tools）に権限ポリシーを追加。`auto` はサーバーが毎回判定、`always_ask` は自分で毎回承認。アプリ側では許された呼び出しだけ実行する。**ポリシーのない自前ツールは API の応答に `always_allow` と出るようになったので、次の `ant apply` の前に `ant` を更新すること**
65. Compliance Access Key（`read:compliance_org_data` の権限付き）で、組織のコネクタとコネクタ申請を Admin API の Connectors API から読めるようになった（Claude Enterprise 向けベータ）。Enterprise の Admin API キーがした承認・却下・ブロックは Activity Feed に記録される
66. Compliance API の Activity Feed が、メンバーがチャットやプロジェクトにアップロードしたファイルの **Microsoft Purview の秘密度ラベル（MIP ラベル）**を出すようになった。ファイル情報とチャットメッセージの取得先からも、チャット内のファイルのラベルが返る（Claude Enterprise 向けベータ）
67. Security posture（セキュリティの状態）が Claude Enterprise 向けにベータを終了
68. 自前サーバーの Managed Agents に workload authorization grants をベータ追加（エージェント身分の一部）。サーバーがエージェントごとに OAuth のアクセストークンを取れるようになり、自分でトークンを用意しなくてよくなる。エージェントは認可サーバーが守る MCP サーバーを呼べる
69. （**12月9日ではなく12月3日の節への追記**）Compliance API のリモートセッション一覧で、指定した時刻以降に動きがあったセッションだけを返せるようになった（`order_by=updated_at` と `updated_at.gte` または `updated_at.gt`）

### 増えた Platform ドキュメント（102ページ・減ったページは0）

ページが多いので、**1ページも省かずに**まとめて並べます。

70. **async tools（Messages API 側）7ページ** — `agents-and-tools/tool-use/` の下に: `async-tools` / `async-tool-loop`（やりとりの流れ）/ `make-tool-calls-async`（どの呼び出しを非同期にできるか）/ `manage-async-tool-calls`（走っている呼び出しの扱い）/ `async-tool-errors`（エラー）/ `async-tools-with-other-features`（他の機能との組み合わせ）/ `handle-async-tool-output-safely`（出力の安全な扱い）
71. **async tools（Managed Agents 側）8ページ** — `managed-agents/` の下に: `async-tools` / `async-tools-tutorial`（手順）/ `async-tools-run`（実行と**料金・予算**）/ `async-tools-manage`（管理）/ `async-tools-rules`（決まり）/ `async-tools-features`（他の機能との関係）/ `async-tools-errors`（エラー）/ `async-tools-safety`（安全）
72. **Bedrock のベータ API 44ページ** — `api/beta/bedrock/` の下に、目次1ページと: `sessions` 18ページ（作成・取得・一覧・更新・保管・削除、イベントの送信・一覧・ストリーム、スレッドの取得・一覧・保管とそのイベント）/ `memory_stores` 17ページ（記憶の保管場所の作成・取得・一覧・更新・保管・削除、記憶そのものの作成・取得・一覧・更新・削除、記憶の版の取得・一覧・**伏せ字化（redact）**）/ `agents` 8ページ（作成・取得・一覧・更新・保管、版の一覧）
73. **コネクタ申請の API 17ページ** — `api/beta/organization/` の下に: `connector_requests` 7ページ（一覧・取得・**承認**・**却下**、申請者の一覧）/ `connectors` 5ページ（一覧・取得、RBAC ロールの一覧）/ `connector_request_blocks` 5ページ（一覧・取得・設定・削除＝**申請のブロック**）
74. **Claude Tag（Slack）の束（bundle）の API 6ページ** — `api/beta/organization/claude_tag/bundles/` の下に: `plugins` 3ページ（取得・更新）/ `repositories` 3ページ（取得・更新）
75. **IP 許可リストの API 3ページ** — `api/beta/organization/ip_allowlist/`（目次・取得・更新）。説明ページは次の76番
76. **`manage-claude/ip-allowlist-api`** — ③(4) の説明ページ（今日その場で確認・HTTP 200・22,117バイト）
77. **危険検知（risk detection）6ページ** — `managed-agents/self-hosted/risk-detection` と、その下に `setup`（導入）/ `settings-and-limits`（設定と上限）/ `pricing`（**料金**）/ `investigate-a-flagged-agent`（印が付いたエージェントの調べ方）/ `troubleshooting`（困ったとき）
78. **一時停止とサンドボックスの停止 3ページ** — `managed-agents/self-hosted/` の下に: `pause-an-agent`（③(3)・今日その場で確認・HTTP 200・23,026バイト）/ `keep-a-pause-through-a-database-restore`（データベースを復元しても一時停止を保つ）/ `stop-a-sandbox`（サンドボックスを止める）
79. **自前サーバーの workload authorization grants とメール 4ページ** — `managed-agents/self-hosted/` の下に: `workload-authorization-grants` / `accept-workload-authorization-grants`（受け入れる側の手順）/ `accept-workload-authorization-grants-keycloak`（Keycloak という認証ソフトでの手順）/ `email`（危険検知の通知に使うメールサーバーの設定）
80. **その他3ページ** — `manage-claude/compliance-security-posture/roles`（役割）/ `manage-claude/compliance-security-posture/refused-saves`（断られた保存）/ `manage-claude/user-profiles/check-eligibility`（対象かどうかの確認）
    - ※ 80番の最後のページは、昨日増えた `eligibility_lists`（対象者一覧）の続きです。昨日「何のための一覧かページに書かれていない」と書いた件に、説明ページが追加された形です。**中身はまだ読んでいません。**

### 件数の内訳

2.1.341 は全90件。VS Code 拡張の13件を除いて**77件**です。そのうち**②と③で本文として説明したのが14件**（auto モードの起動モード／auto モードの拒否と課金通知／定期タスク2件／サンドボックスのログイン3件／Windows の hook／Stop 後の再開2件／コネクタの毎回確認／まとめ直しの速度・画像・大きなファイル3件）で、**残り63件を上に全部書いています**。

**63 + 14 = 77。VS Code 拡張の13件以外は1件も落としていません。**

④ の80件の内訳は、この **63件** ＋ **Platform の残り6件** ＋ **新ページのまとめ11件（102ページぶん）** です。新ページの内訳は **7 + 8 + 44 + 17 + 6 + 3 + 1 + 6 + 3 + 4 + 3 = 102** で、**1ページも省いていません**。Platform 側は、③(1)(3)(4) で説明した4件（async tools の2件・一時停止・IP 許可リスト）と ④64〜69 の6件で、**12月9日の10件と12月3日への追記1件、合わせて11件すべてを扱っています**。

---

## ⑤ 📊 定点観測

| 項目 | 今日 | 前日 |
|---|---|---|
| Claude Code CHANGELOG の最新版 | **2.1.341** | 2.1.340 |
| npm で公開されている版 | **2.1.337**（4日連続で据え置き） | 2.1.337 |
| 実際に出たのに npm に無い版 | **2.1.339・2.1.340・2.1.341 の3件** | 2件 |
| Platform ドキュメント（英語ページ） | **1,107** | 1,005 |
| Platform ドキュメント（索引の全リンク） | **1,113** | 1,011 |
| Claude Code ドキュメント | 205ページ（索引の全リンク216） | 同じ |
| 価格表 | **金額は変化なし**（出現回数も完全一致）。async tools の注記1行が追加 | — |
| モデル引退予定表 | **変化なし**（表の全行が完全一致・ファイルもバイト単位で同じ） | — |
| モデル一覧 | async tools の説明2行が追加。モデルの行自体は変化なし | — |

### 価格（原さんの環境に関係するところだけ）

| モデル | 入力 | 出力 | キャッシュ読み |
|---|---|---|---|
| **Claude Opus 5**（原さんの環境） | $5 / MTok | $25 / MTok | $0.50 / MTok |
| Claude Opus 5.5 | $4 / MTok | $20 / MTok | $0.20 / MTok |

### 日付が決まっていないもの

- **auto モードの「組み込みの安全確認」の終了** → 2.1.339 から警告が出ていますが、**2.1.341 にも日付は書かれていません**（全文検索で確認）。なお今日、auto モードの「**課金される安全確認の通知**」の挙動が変わりました（②の2）
- Sonnet 4.5 の Amazon Bedrock 上での停止日 → **未発表**
- 会社配布プラグインの自動更新が既定になる「2026-11-30 以降のリリース」→ **2.1.341 でも切り替わっていません**（`extraKnownMarketplaces` が 2.1.341 の中に0件）
- Claude Haiku 4.5 は「2026-10-15 より早くは引退しない」日を過ぎて **56日**。引退予定表では今日も **Active**
- Ultra プランの**開始日**は今日も記録されず **46日**

### 数日で向きが変わった変更（累計。今日1件追加）

1. セルフホスト実行役の終了コード 1 → 0（321/322）→ 1（323）
2. セッション間メッセージ上限 10 → 20（11/10）→ 100,000（11/13）
3. `max_tokens` の自動やり直し 追加（326）→ 削除（329）→ 復活（330）
4. Code Mode の「Agent stalled」: 332 で修正 → 333 で再発 → 334 で再修正
5. セッションが無言で答えなくなる不具合: 335 で発生 → 336 で修正
6. `--allowedTools` / `--tools` の一覧で起動が止まる不具合: 333 で発生 → 337 で修正
7. 利用上限時のクラウドセッションの繰り返し拒否要求: 337 で修正 → 339 で取り消し → **340 で「停止後の再開」のほうを修正 → 341 でクラウドと Remote Control でも修正**
8. プラグインが更新で切れる不具合: 339 で発生 → 340 で修正
9. **Vertex のリクエストが断られる不具合: 340 で発生 → 341 で修正**（今日追加。自前のトークン発行先を認証情報ファイルに書いている場合）

### Code Mode 関連の累計修正件数

**91件（前日と同じ）。2.1.341 に Code Mode の項目は0件**でした。数え方は昨日訂正したものと同じ（CHANGELOG の箇条書き行のうち "Code Mode" を含むもの）です。

---

## ⑥ 🔗 出典

**一次情報（今朝 8/8 すべて HTTP 200 で取得成功）**

- Claude Code CHANGELOG — https://code.claude.com/docs/en/changelog.md （1,597,728バイト・+12,085）
- Claude Code ドキュメント索引 — https://code.claude.com/docs/en/llms.txt （53,423バイト・変化なし）
- Platform リリースノート — https://platform.claude.com/docs/en/release-notes/api.md （166,472バイト・+4,671）
- Platform ドキュメント索引 — https://platform.claude.com/docs/en/llms.txt （126,946バイト・+12,812）
- モデル一覧 — https://platform.claude.com/docs/en/about-claude/models/overview.md （20,353バイト・+736）
- モデル引退予定 — https://platform.claude.com/docs/en/about-claude/model-deprecations.md （14,471バイト・変化なし）
- 価格 — https://platform.claude.com/docs/en/about-claude/pricing.md （41,781バイト・+244）
- npm 公開版 — https://registry.npmjs.org/@anthropic-ai/claude-code/latest （変化なし）

**今日その場で確かめたこと**

- モデル引退予定・Claude Code ドキュメント索引・npm の**3つは、前日とバイト単位で完全一致**
- 価格は金額（`$` の付いた数字）の**出現回数まで前日と完全一致**。変わったのは async tools の注記1行だけ。引退予定表は**全行が空白を除いて完全一致**
- Platform ドキュメント索引の URL を並べて比較し、**増えたのは102ページ、減ったページは0**であることを確認
- 2.1.341 に `extraKnownMarketplaces` が**0件**、`Code Mode` が**0件**であることを確認
- 増えたページのうち4ページを直接取得（async-tools 10,439バイト／risk-detection 6,872バイト／pause-an-agent 23,026バイト／ip-allowlist-api 22,117バイト、いずれも HTTP 200）

**今日の検索（二次情報・未確認）**

- Cowork まわりの12月の更新を検索しましたが、**今日もそれらしい項目は見つかりませんでした**。検索結果自身が「公式のリリースノート（support.claude.com）を直接確認してください」と書いており、その support.claude.com はこの環境からは開けません。
- その検索で、**12月9日に対象の Team 組織で既定オンになるのは「月次まとめ（monthly recap）の機能」**という記述が出ました。**12月7日の検索と一致し、昨日の「Projects（ベータ）」とは食い違っています。** 3回のうち2回が「月次まとめ」です。一次情報では確認できません。

参考にした検索結果のページ: [Claude リリースノート（support.claude.com）](https://support.claude.com/en/articles/12138966-release-notes)、[Cowork の変更履歴](https://claude.com/docs/docs/cowork/changelog)、[Claude Cowork and chat are now one Claude](https://claude.com/changelog?page=8)、[VentureBeat](https://venturebeat.com/technology/anthropic-launches-cowork-a-claude-desktop-agent-that-works-in-your-files-no)、[momenticmarketing](https://momenticmarketing.com/ai-updates/claude-cowork-2026-01)、[tech-insider](https://tech-insider.org/au/claude-cowork-web-mobile-launch-2026/)（いずれもこの環境からは開けず、検索結果の要約だけを見ています）

**未確認のまま持ち越しているもの（出典つき）**

| 項目 | 出典 | なぜ未確認か |
|---|---|---|
| **auto モードの「組み込みの安全確認」が終わる日付** | CHANGELOG 2.1.339 | 2.1.341 にも日付が書かれていない |
| **原さんの環境が auto モードなのは設定か、②1の不具合によるものか** | **CHANGELOG 2.1.341（今日追加）** | 原さんの設定ファイルを見ていない |
| 12月17日に受け付けられなくなる残り3つの設定 | CHANGELOG 2.1.340 | 4つのうち `chatTabEnabled` しか名前が出ていない |
| `eligibility_lists`（対象者一覧）が何のための一覧か | 新ページ4つ（12月9日）＋説明ページ1つ（**今日追加**） | 今日増えた `check-eligibility` をまだ読んでいない |
| 過去に二重に数えられた利用量がどうなるのか | CHANGELOG 2.1.339 | 書かれていない |
| 12月9日に Team 契約で「月次まとめ」が既定オンになったか | 12月7日・12月9日・12月10日の検索（**2対1で「月次まとめ」**） | 一次情報に該当の記述が0件 |
| 単体版 Claude Design の移行の中身 | 第三者のブログ複数。告知ページは `claude.com` で読めない | 検索結果自身が「公式の移行ガイドを確認してください」と書いている |
| Claude Desktop のリリースチャンネルが出た日付 | 検索結果が11月17日と11月24日で食い違う | 日付が載るページが読めない |
| zstd のセキュリティ問題の中身 | CHANGELOG 2.1.325 | 記述が一行のみ。CVE 番号も詳細もない |
| 自前の環境の実行役が設定を Anthropic に通知する目的 | CHANGELOG 2.1.337 | 何のために送るのか書かれていない |
| Console の旧 URL がまだ生きているか | 12月4日の差分 | 確認していません |
| 「アカウントの作成日」を基準にする説明が外された理由 | 12月3日・4日の差分 | 理由が書かれていない |
| Claude Code の Slack のページが目次から外れた理由 | 12月3日の差分 | ページ自体は HTTP 200 で生きている |
| Fable 5.2 のリリースノートから段落が消えた理由 | 12月3日の差分 | 理由が書かれていない |
| Claude Sonnet 4 が Bedrock で止まったのか | 12月3日のラベル変更 | 告知文がない |
| Sonnet 4.5 が Amazon Bedrock で止まる日 | 引退予定表の注記 | 日付が書かれていない |
| Cowork と Chat の統合（2026-09-16 発表） | 複数の報道で経緯は一致 | 発表ページが読めない |
| 「Claude Design は4月に登場し、Docs と Slides の隣に並ぶ」 | 12月6日の検索結果1件 | 一次情報が読めない |
| チャットと Cowork で記憶が共通になった（2026-08-25） | 11月30日の検索結果1件 | 一次情報が読めない |

**読めなかったもの**

このクラウド環境からは `www.anthropic.com` / `www.claude.com` / `claude.com` / `support.claude.com` / `status.anthropic.com` が開けません。今日の Platform リリースノートの中にあった `support.claude.com` の記事（Centralized Management の案内など）も読めていません。

---

気になるものがあれば、そのまま聞いてください。

---

過去のダイジェスト一覧は [INDEX.md](INDEX.md) を参照してください。
