# December 17 Sakana Code engineering review

- **Upstream:** [SakanaAI/SakanaCode](https://github.com/SakanaAI/SakanaCode)
- **Pinned revision:** [`c43d8eedd82b9f3644869eb8658899b59e82ba4f`](https://github.com/SakanaAI/SakanaCode/commit/c43d8eedd82b9f3644869eb8658899b59e82ba4f), version 0.2.1
- **Date:** 2026-12-17 (JST)
- **Coverage:** Partial, static code and documentation review with selected upstream issue checks; no dynamic reproduction.
- **Source:** [Official launch announcement](https://sakana.ai/sakana-code-release/).
- **Scope:** CLI and public Rust core; private GUI and Fugu Max v2 server internals are not assessed. This is an additional single-repository review, not an update to the historical 71-repository inventory.

## Code-supported findings

The five findings below identify specific documentation or state-contract inconsistencies. All are **Code-supported**, not Reproduced. A07 is an existing upstream issue and is not claimed as a new discovery.

| Finding ID | Original ID | Report |
|---|---|---|
| `SAK-CODE-001` | `A01` | [Headless stdout can contain intermediate and interrupted responses](reports/sakanacode-headless-stdout.md) |
| `SAK-CODE-002` | `A02` | [An interrupted manual compaction can report normal completion](reports/sakanacode-compaction-cancel.md) |
| `SAK-CODE-003` | `A03` | [A failed headless run can save intermediate text as its final answer](reports/sakanacode-output-on-failure.md) |
| `SAK-CODE-004` | `A07` | [A completed empty-output tool event can retain in_progress status](reports/sakanacode-empty-tool-status.md) |
| `SAK-CODE-005` | `A08` | [AGENTS.md loader example names an obsolete configuration section](reports/sakanacode-middleware-config-doc.md) |

## Engineering observations (not counted as additional defects)

The original assessment also examined robustness and strictness: durable recovery, audit trail persistence, concurrent tool operations, preservation of original intent under compaction, lifecycle guarantees under engine replacement, task completion versus turn completion, submission acceptance, and benchmark design. These are code-supported design and evaluation observations; they are not counted as violations of a declared contract merely because a stronger guarantee would be useful.

The private full assessment contains 17 entries: 5 concrete contract inconsistencies, 11 design/guarantee/evaluation observations, and 1 scope limitation. In accordance with [publication rules](METHODOLOGY.md), security-sensitive details are not included here (A12–A14); the unexamined Fugu server internals (A17) are recorded only as a scope limitation, not a finding. No claim of comparison superiority over Codex is made without a comparable audit.

## Japanese source assessment (public excerpt)

This preserves the non-sensitive sections of the original Japanese review. Evidence and scope labels above govern publication. The judgment concerns a requirements-driven autonomous execution system under the engineering criteria in this assessment, not a claim that all uses of Sakana Code fail. 

## 監査基準

公開された仕様への違反（不適合）と、明文保証がなくても用途成立に重要な工学的要求の不足（設計不足）と、実装非公開による検証不能を分離する。
比較性能・拡張性・利用可能性と、要求適合性・堅牢性・厳密性は独立に評価する。
重大度は発生可能性を数値化せず、異常時の影響・誤判定・証跡喪失・制御不能性で評価する。

### 仕様正本として扱った資料
- [公式発表（2026-12-15）](https://sakana.ai/sakana-code-release/)
- [docs/USER_GUIDE_JA.md:195-207](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/docs/USER_GUIDE_JA.md#L195-L207)：権限モード
- [docs/USER_GUIDE_JA.md:214-260](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/docs/USER_GUIDE_JA.md#L214-L260)：自動化・標準出力・ファイル保存
- [docs/USER_GUIDE_JA.md:295-327](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/docs/USER_GUIDE_JA.md#L295-L327)：設定仕様
- [core/README.md:67-86](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/core/README.md#L67-L86)：コアのライフサイクル・終端イベント契約
- [core/src/protocol.rs:272-274](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/core/src/protocol.rs#L272-L274)：開始・終了イベントの一意性
- [protocol/README.md:1-37](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/protocol/README.md#L1-L37)：プラグインのワイヤプロトコル
- [AGENTS.md:1-36](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/AGENTS.md#L1-L36)：公開プロジェクトの開発要求
- なお、公開範囲に統合要求仕様書・要求と検証項目のトレーサビリティ表は確認できなかった。ARCHITECTURE.md はルート・docs・core で取得不能だったが、非公開・別名の資料の不存在までは断定しない。


### 公開対象の指摘

| ID | 判定 | 重大度 | 指摘 |
|---|---|---|---|
| A01 | 仕様不適合 | 高 | 標準出力に中間モデル応答も混在 |
| A02 | 仕様不適合 | 高 | 手動コンパクションの中断が正常完了扱い |
| A03 | 仕様不適合 | 高 | 失敗・中断時の途中回答が最終回答用ファイルに残り得る |
| A04 | 設計不足 | 高 | 再開時に履歴の喪失・乖離を許容 |
| A05 | 設計不足 | 高 | 証跡保存失敗・出力失敗が正常完了と独立 |
| A06 | 設計不足 | 高 | 競合防止をLLMの指示遵守に依存 |
| A07 | 仕様不適合 | 高 | 完了イベントの状態が実行中になる条件（公開Issue #19と一致） |
| A08 | 仕様不適合 | 中 | AGENTS.mdローダーの設定例と現行パーサーが乖離 |
| A09 | 設計不足 | 高 | コンパクションで原要求・主体・資料の権威が変質 |
| A10 | 仕様保証不足 | 高 | Wasmエンジン交換時に終端一意性をコアが強制しない |
| A11 | 設計不足 | 高 | ターン完了に要求達成の証拠が不要、ターン内ループの有限性が未保証 |
| A15 | API堅牢性不足 | 中 | 送信失敗でも投入IDを返し、受理確認を提供しない |
| A16 | 評価設計上の問題 | 中 | スコア・コストの集計母集団不一致、隔離条件の不統一 |


## 個別指摘と根拠

### A01 標準出力契約
仕様：ヘッドレスのstdoutに最終回答だけを出す（[docs/USER_GUIDE_JA.md:228](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/docs/USER_GUIDE_JA.md#L228)）。
実装：[core/src/session.rs:1309-1319](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/core/src/session.rs#L1309-L1319) がモデル呼び出しごとにAgentMessageを発行し、[cli/src/headless/drain.rs:196-219](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/cli/src/headless/drain.rs#L196-L219) は非空の応答ごとにstdoutへ書く。[cli/src/headless/drain.rs:275-288](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/cli/src/headless/drain.rs#L275-L288) は中断時の部分応答も出す。
再現条件：最終回答前に表示用テキストを伴うツール呼出しがあり、その後に最終回答がある。または中断が生じる。
影響：パイプの下流が中間・部分出力を最終結果と誤認し得る。CLI内部コメントには各ステップを出力する設計が明示されており、公開ガイドとの直接的乖離。
是正：最終結果のみのモードとストリーム表示モードを分離。最終成功状態を受けてから出力を確定する。


### A02 中断した圧縮の正常完了扱い
仕様：ターンの完了・中断・失敗は異なる終端イベント（[core/src/protocol.rs:272-274](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/core/src/protocol.rs#L272-L274)）。UI操作で中断を明示（[docs/USER_GUIDE_JA.md:187-190](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/docs/USER_GUIDE_JA.md#L187-L190)）。
実装：[core/src/engine/common_tasks.rs:206-215](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/core/src/engine/common_tasks.rs#L206-L215) でキャンセル後に Ok(false) を返す。[core/src/engine/common_tasks.rs:262-269](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/core/src/engine/common_tasks.rs#L262-L269) が Ok(_) を一律 TurnComplete にする。HTTPクライアントはキャンセルを正常な空応答として扱う経路がある（[core/src/client/http.rs:202-210](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/core/src/client/http.rs#L202-L210)、[core/src/client/retryable.rs:88-101](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/core/src/client/retryable.rs#L88-L101)）。
再現条件：手動圧縮中にキャンセルが発生し、圧縮処理がキャンセル検査へ達する。
影響：実際は圧縮の未実施・中断なのに完了イベント。フロントエンドの状態管理・自動化を誤らせる。
是正：NoWork / Compacted / Aborted / Failed を型で分離し、終端に対応させる。通常ターンとは別に手動コンパクション中断テストを追加。


### A03 最終回答ファイルと実行結果の非整合
仕様：-o は最終回答テキストを保存（[docs/USER_GUIDE_JA.md:235-239](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/docs/USER_GUIDE_JA.md#L235-L239)）。実装コメントはファイルの存在を意味ある成功シグナルとして扱う意図を示す。
実装：[cli/src/headless/drain.rs:200-219](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/cli/src/headless/drain.rs#L200-L219) で各非空応答が last_message に入る。エラー・中断で変数を破棄しない（同 [cli/src/headless/drain.rs:268-318](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/cli/src/headless/drain.rs#L268-L318)）。[cli/src/headless.rs:185-209](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/cli/src/headless.rs#L185-L209) は exit_code によらず last_message があれば書く。
再現条件：中間応答後のツール実行・モデル再呼出しでエラーまたは中断。-o を指定。
影響：失敗コードと、最終回答として命名されたファイルが同時に存在する。出口コードを正しく確認するクライアントは回避できるが、仕様記述の意味は成立しない。
是正：成功時のみ原子的に確定し、失敗時に保存するなら partial artifact と明示し別契約にする。


### A04 セッション復元の堅牢性
仕様：永続セッションの再開（[docs/USER_GUIDE_JA.md:138-149](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/docs/USER_GUIDE_JA.md#L138-L149)）。
実装：[core/src/transcript.rs:307-341](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/core/src/transcript.rs#L307-L341) の書込み・同期はboolで失敗を表す。[core/src/session.rs:273-294](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/core/src/session.rs#L273-L294) は書込み結果を無視してメモリ履歴を更新する。[core/src/transcript.rs:518-527](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/core/src/transcript.rs#L518-L527) は一行のJSON解析失敗で全体を失敗とし、[core/src/session.rs:205-230](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/core/src/session.rs#L205-L230) は破損・読込み失敗時に警告を出して同じIDで新規状態を開始する。ロック取得が非競合エラーなら無ロックで続ける（[core/src/transcript.rs:280-299](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/core/src/transcript.rs#L280-L299)）。
再現条件：記録中のストレージ障害、または既存ログの途中・末尾に不完全なレコードが存在する。
影響：復元できた履歴と、実際に処理した履歴に相違が生じる。再開と新規開始の意味を安全な状態として区別できない。施工作業では既実行の処理が不明な状態から再開するリスクがある。
是正：ログの永続化を必須条件とする監査モード、状態の明示、破損レコード隔離・検証・明示的復旧。なおコンパクションの永続化失敗では履歴を保持する対策がある（[core/src/engine/common_tasks.rs:234-241](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/core/src/engine/common_tasks.rs#L234-L241)）。


### A05 証跡の書込みと成功判定が独立
仕様：機械可読JSONLイベントと実行記録（[docs/USER_GUIDE_JA.md:230-239](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/docs/USER_GUIDE_JA.md#L230-L239)）。
実装：[cli/src/headless/event_log.rs:17-36](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/cli/src/headless/event_log.rs#L17-L36) はログの作成・書込み失敗を結果に伝搬しない。[cli/src/headless/drain.rs:189-194](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/cli/src/headless/drain.rs#L189-L194) はstdoutへのJSONL書込み・flushの結果を捨てる。[core/src/session.rs:774-809](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/core/src/session.rs#L774-L809) はターン完了を通知し、同期は後のTurnEndGuardの破棄で行うが結果を扱わない（[core/src/session.rs:1606-1621](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/core/src/session.rs#L1606-L1621)）。
影響：証跡の欠落と処理成功が同時に成立する。ログがないことを実行なしと判定できない。CI・監査システムには致命的な区別の欠如。
是正：実行成功と記録成功の別々の状態を機械可読で通知し、監査必須モードでは正常終端前に証跡を確定する。


### A06 並列実行の競合制御
目的：多段階ツール実行の安全な構成・作業制御。
実装：[core/src/engine/builtin.rs:136-149](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/core/src/engine/builtin.rs#L136-L149) は競合するツール呼出しの可能性を明記し、システムプロンプトで対処すべきとコメントする。そのバッチをjoin_allで実行する。
再現条件：同一ファイル等の共有資源に依存・競合する複数操作を同じモデル応答が要求する。
影響：順序制約、読み書き整合性、操作前提がハーネスのバッチ制御で保証されない。個々のツールの局所的なパスチェック・編集アンカーはこの問題を一般解決しない。
是正：資源ごとの競合分類、依存DAG、実行前提・バージョン検証、競合時の直列化または拒否。これはモデルの性能ではなくランタイム設計の問題。


### A07 完了イベントに実行中ステータス
仕様：CLIのitem.started/item.completedは処理状態を示す。
実装：[cli/src/headless/schema.rs:25-43](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/cli/src/headless/schema.rs#L25-L43) はexit_codeなし・出力空なら実行中と判定し、[cli/src/headless/drain.rs:156-169](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/cli/src/headless/drain.rs#L156-L169) ではToolCallEndにも同じ関数を使う。
再現条件：出力空・exit_codeなしのツールが完了。
影響：外側のitem.completedと内側のin_progressが矛盾。機械可読の厳密性不適合。
既知：公開 [Issue #19](https://github.com/SakanaAI/SakanaCode/issues/19) と一致。監査コミットも同じ判定式であることを確認した。
是正：イベントの生成段階・状態を明示してスキーマへ渡す。空出力と状態は独立。


### A08 設定文書の不整合
仕様：[std_modules/agents_md_loader/README.md:31-42](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/std_modules/agents_md_loader/README.md#L31-L42) はプロジェクトのミドルウェア有効化設定を runtime.middleware と記述。
実装：[core/src/project_config.rs:364-397](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/core/src/project_config.rs#L364-L397) は runtime.middleware_activation のみを読む。存在しない対象セクションはデフォルトに戻る。
影響：設定例に従っても意図した明示指定が適用されない。既定有効であることは設定例の正しさを意味しない。
是正：全ての例を現行パーサーに合わせ、公式設定例の契約テストを追加する。


### A09 意味・主体の保全
目的：長時間の自律施工で原要求を保持し、再開しても制約が有効であること。
実装：[core/src/engine/common_tasks.rs:19-91](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/core/src/engine/common_tasks.rs#L19-L91) で直近ユーザー文だけを20,000近似トークンまで保持し、上限超過の単一文を切り詰める。過去の履歴はモデル要約となり、[core/src/engine/common_tasks.rs:222-232](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/core/src/engine/common_tasks.rs#L222-L232) でその要約を user ロールへ組み込む。定数は [core/src/constants.rs:114-134](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/core/src/constants.rs#L114-L134)。
影響：原要求の全文・主体・関係・効力は保証されない。モデルが生成した要約をユーザー入力と同じロールにすることは、権威・出所を構造的に区別していないことを意味する。原ログが残ることと、判断時に原要求が保持されることは別。
是正：原要求の不変ID・責任主体・制約・受入条件を別の正本として保持。要約は補助情報とする。旧仕様の有効性・競合・変更履歴を検証してから再開。


### A10 プラグイン交換に対する終端の一意性
仕様：全ターンに一つの開始イベントと一つの終端イベント（[core/README.md:74-77](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/core/README.md#L74-L77)、[core/src/protocol.rs:272-274](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/core/src/protocol.rs#L272-L274)）。
実装：Wasmゲストには完了・中断通知のインターフェースがある（[core/wit/engine/engine.wit:31-45](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/core/wit/engine/engine.wit#L31-L45)）。ホストは通知を直接セッション終端へ渡す（[core/src/engine/wasm_engine.rs:235-249](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/core/src/engine/wasm_engine.rs#L235-L249)）。[core/src/engine/wasm_engine.rs:477-524](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/core/src/engine/wasm_engine.rs#L477-L524) はゲスト呼出しが正常復帰しただけでは終端未通知を補わず、ゲストエラー時は失敗を通知する。[core/src/session.rs:1606-1621](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/core/src/session.rs#L1606-L1621) はpanicに対する補足はあるが、通常復帰時の終端一意性検証を行わない。
再現条件：交換用エンジンが開始後の終端通知を省略して正常復帰する、または同じ終端通知を重複させる等。標準同梱プラグインでの実際の発生は未検証。
影響：コアの公開不変条件を任意のエンジン交換後にも成立させる強制機構を確認できない。拡張性を提供する製品では、交換部品との機能契約・状態遷移をホストが制御する必要がある。
是正：ホスト所有の終端状態機械を導入し、失敗を含めて高々1回・少なくとも1回を保証する。WIT検査は構文型であり、ライフサイクル意味論の検証ではない。


### A11 目的達成とターン終了の混同・停止条件
目的：自律施工で要求達成を判定し、未達・停止・失敗を正しく区別する。
実装：[core/src/engine/builtin.rs:94-161](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/core/src/engine/builtin.rs#L94-L161) の既定ループは、モデル応答にツール呼出しがなく、メールボックスが閉じれば終了し、キャンセル・失敗がなければ完了する。要求別の受入基準を判定する必須工程・ループ反復数上限・ターン全体の進捗検査は当該ループに存在しない。ツール失敗はモデルへの結果として渡る。上位の自動継続制御や個別HTTPのタイムアウトはターン内ループの有限性の証明ではない。
影響：TurnCompleteは会話ターンの完了にすぎず、施工要求の完了とは独立。モデルが処理を止めるだけでターンが正常終了し得る。未進捗でもツールを返し続ける限り、当該ループの構造から有限停止は保証されない。
是正：目的・要求・受入検査を機械可読に独立管理し、要求未達・検査不能・予算超過も別状態へ。公開 [Issue #15](https://github.com/SakanaAI/SakanaCode/issues/15) でも持続的な目標管理機構が機能要望として挙がっている。追加Wasmで実現可能であることは現在の既定実装の保証ではない。


### A15 投入と受理の区別がない
仕様目的：複数のフロントエンドから投入し、IDで実行状態を追跡できること。
実装：[core/src/session/client.rs:50-60](https://github.com/SakanaAI/SakanaCode/blob/c43d8eedd82b9f3644869eb8658899b59e82ba4f/core/src/session/client.rs#L50-L60) は送信先が閉じて送信失敗しても結果を捨て、発行IDを返す。
影響：IDの発行は実行要求が受理された事実を表さない。受理失敗の明示的な戻り値がない。APIユーザーはチャネル閉鎖やイベント欠落を別途補足する必要がある。
是正：Result<SubmissionId, SendError> または明示受理イベント・拒否理由、タイムアウト契約。


### A16 ベンチマーク評価設計
公式発表のハーネス比較は、5種のベンチマークの非加重平均を解決率とし、コストは参考用の第6ベンチマークも含めた全試行で集計している。第6のSWE-PolyBench Verifiedでは一部条件にネットワーク隔離がなく、解答修正を外部から取得した事例があり、解決率の平均から除外したと公式が説明している。
- [公式発表の Harness comparison details / Notes](https://sakana.ai/sakana-code-release/) 
- 75.4%という平均そのものの計算誤りではない。隔離問題を開示し、参考スコアを除外した点も考慮する。
- しかし横軸（費用）と縦軸（解決率）の母集団が異なるため、同一タスク集合上の費用対性能という厳密な評価として不足。
- 外部モデルの比較値は各公開評価の設定から取得。統一された条件・実行ログ・分散・失敗原因の内訳がなければ、差がハーネスの設計優位のみから生じたとは確定できない。
- 目的達成、制約保持、状態復旧、権限、停止、ログの品質は別途評価が必要。
是正：同じ対象集合・制約・ネットワーク条件でコストと成功率を対応付け、試行の全ログ、タスク別結果、中央値・分散、故障試験を公開する。


## 公開範囲と検証条件

- 静的照合のみ。ローカルcloneはTLS証明書検証エラー、Rust/Cargo未導入のため動的試験は未実施。
- A12–A14のセキュリティ関連の詳細は既存公開規則に従い非掲載。A17は非公開部分を検証できないという監査範囲の制約であり不具合ではない。
- A01・A02・A03・A07・A08を公開仕様・状態契約に対するCode-supportedの指摘として個別記録した。他の公開記述は工学的設計・評価所見であり、追加不具合件数には算入しない。
