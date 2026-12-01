# ロードマップ

> **開発方針（2026-11-22）**：SUIの現行TypeScript／Python中心実装について、新機能の追加はTEIの実用化まで原則凍結します。現行IssueやAccepted ADRは当時の判断と実装の記録であり、次期SUIへそのまま移す確定要件ではありません。将来構想に照らして**再選定・蒸留**し、[TEI再構築・知見蒸留計画](01_Plans/sui_tei_reconstruction_distillation_plan.md)を再開ロードマップとします。特に**SafeModeは次期SUIで廃止方向**とし、閲覧資格・共有・外部AI送信とレビュー／承認の別管理で代替可能かを検証します。現行実装のSafeModeは、新版が成立するまで維持します。

## 次期SUIの再開に向けて、今進めること

[TEI再構築・知見蒸留計画](01_Plans/sui_tei_reconstruction_distillation_plan.md)に、旧SUIの情報を最新の構想から再選定する具体的な観点と、TEI再開の実証段階E0〜E5を追記しました。

- **構想を選び直す**：旧ADRの採択履歴は残し、Document／Item／Occurrence／Relation／Episode、出典、時間、属性、レビュー・認可の意味を現在の世界観で比較する。SafeModeや二値レビュー状態を次期版の必須条件にはしない。
- **TEIとの接続を狭く実証する**：型付きData、Function Data Context、生成UI、Writerと別Reader再読の能力を確認し、Repositoryリンク→Document→原資料復帰→Markdown Exportの一巡へ進む。TEI StudioのセルフビルドだけでSUI再開を宣言しない。
- **選択と作用を混同しない**：KJ・Constellation・Document Readerの固定対象、問い、Context Pack、最新のSourceとGrantを区別し、AIの提案が別対象へ無断適用されないようにする。
- **複雑さを抑える**：SUIの基本ビューは探索のために使い、分野固有のフォームや機能は必要に応じてTEIで生成する。新たな承認Hostや第二の情報正本は作らない。

**2026-11-29の横断整理**：TEIの[Everything is Data #2619](https://github.com/hat47x/tei-platform/issues/2619)、[既存資産との共存 #4191](https://github.com/hat47x/tei-platform/issues/4191)、[多言語表示 #1551](https://github.com/hat47x/tei-platform/issues/1551)、[Desktopセルフビルド #4583](https://github.com/hat47x/tei-platform/issues/4583)の最新の設計・証拠を確認し、[再構築計画の第13〜14節](01_Plans/sui_tei_reconstruction_distillation_plan.md)へ、標準記録からTEIの型付き機能・Query・Native SQL・個別Operatorまでの拡張、AIによる案件別構成の提案、既存Repo内再構成と新Repo移植の比較条件を統合しました。

再開時には「一件のRepositoryリンク→TEIのモデル要素の参照→Fieldを一つ追加→生成UIから正式保存→別Readerで再読→Markdown Export」の**同一作業**で、定義変更と実装・保守の負担を比較します。先行して新Repoや汎用DB、承認Hostを設置するのではなく、TEIで一つの実保存・再読が成立するところを最初の技術的な判定点とします。

**2026-11-30の再照合**：[TEI Studio #4583](https://github.com/hat47x/tei-platform/issues/4583)のSource現在性検証、[SHO PR #54](https://github.com/hat47x/sho-composer/pull/54)の外部Editorと局所編集、[TEI DSL #4359](https://github.com/hat47x/tei-platform/issues/4359)の限定的な型付きQuery／暦日処理、[ソース管理 #6105](https://github.com/hat47x/tei-platform/issues/6105)の依存関係索引を確認しました。[再構築計画第15節](01_Plans/sui_tei_reconstruction_distillation_plan.md)へ、Source・意味・表示・編集の独立性、Repo依存関係の根拠、SUI→SHO／TEIの限定編集案、正式保存／別Reader／Exportの一試行での確認を追加しています。

**検証を混同しない**：Sourceが同一byteでも移動したなら編集資格は再確認する。SHOで局所編集できたことはTEIの正式保存ではなく、TEIで型付きQueryが一件読めたことはSUIの全機能生成ではありません。TEI実用化後の再開条件は、これらが**一つの利用経路として実際につながること**です。SUI #3401を継続入口とし、独立した新バックログは作りません。

**2026-11-30の追加蒸留**：SHO [PR #54](https://github.com/hat47x/sho-composer/pull/54)の同一コミットで9本のWorkflow成功を確認し、[TEI PR #6357](https://github.com/hat47x/tei-platform/pull/6357)が実CLI応答と型の自己記述を突き合わせる検査を導入したことを踏まえて、[再構築計画§15.5〜15.6](01_Plans/sui_tei_reconstruction_distillation_plan.md)に**一件の問い→Source選択→SHO/TEI編集候補→正式Writer→別Reader→Export**の最小受渡し条件を追加しました。SHO側の9本成功はSUIの一貫した保存経路の成功ではありません。

ライフログの時間モデルについては[将来構想§4](01_Plans/sui_lifelog_extensible_information_vision.md)で、[TEI PR #6353](https://github.com/hat47x/tei-platform/pull/6353)の暦日Queryの限定進展を踏まえ、**暦日・日時・期間・曖昧な記憶**を分離しました。保存元の時間精度と値の欠落を維持するための要件であり、時系列機能の実装完了を意味しません。

**2026-11-30追補：価値と技術ゲートの区別。** [再構築計画第16節](01_Plans/sui_tei_reconstruction_distillation_plan.md)で、SUIの**意味形成（SUI-V）**、**異種情報統合（SUI-I）**、両者を横断する**判断の自律性**を独立に評価する方針を整理しました。読み取りだけで調査できる価値は、TEIのWriter完成を待たずに小さなFixtureと対照手作業で比較します。一方、生成版SUIの実保存・再読・外部Effectを受理する条件は緩めません。

また、[TEI #6113](https://github.com/hat47x/tei-platform/issues/6113)で見つかった未知入力の脱落・Relation ID欠落・「未使用」の定義差を、[Repository探索構想](01_Plans/sui_repository_source_exploration_vision.md)の負例へ反映しました。[TEI PR #6360](https://github.com/hat47x/tei-platform/pull/6360)が示す、テスト名の不一致でも実行コマンドが成功扱いになる問題も、次期SUIの検証では**対象試験が実際に選択・実行された証拠を残す**条件として扱います。

**2026-11-30追加照合（Ruleの直接依存）**：[TEI PR #6364](https://github.com/hat47x/tei-platform/pull/6364)は、Ruleの宣言済み直接ReadとSource Indexの定義位置を結び付ける限定的な候補です。未マージかつQuery／Native SQL内部の依存や実DB Readの完全性は未検証です。[Repository探索構想](01_Plans/sui_repository_source_exploration_vision.md)と[再構築計画第15〜16節](01_Plans/sui_tei_reconstruction_distillation_plan.md)で、**分かった依存・未解析の依存・実行証拠を区別する**受入条件を追加しました。読み取り価値は既存ツールとの対照比較で評価し、SUI側に第二の依存解析Engineは作りません。

**2026-11-30のSmartDB／View適合の蒸留**：[TEI #2622](https://github.com/hat47x/tei-platform/issues/2622)、[View変更の逆写像 #2500](https://github.com/hat47x/tei-platform/issues/2500)、[PostgreSQL三経路検証 PR #6257](https://github.com/hat47x/tei-platform/pull/6257)を[再構築計画第17節](01_Plans/sui_tei_reconstruction_distillation_plan.md)と[Repository探索構想第11節](01_Plans/sui_repository_source_exploration_vision.md)へ反映しました。外部Sourceの接続／取得の完全性／Provider能力／閲覧資格／更新可否を別々に扱い、Native／Equivalent／Unsupported／Unknownの判定候補は**実行許可と混同しません**。一つのView行・KJ上のOccurrence・集計値から、元のSubjectやRelationへ自動で書き戻さないことも受入条件にしています。

TEIの参照実装では標準CRUD・Native SQL・手書き処理について実PostgreSQLで6件の検証が成功しました。ただし、製品Runtime、生成画面、関係の全件性、別DBでの同等性、正式な認可まで成立したわけではありません。次期SUIの価値研究は読取・原資料復帰から始め、更新の試験は一意な対象に対する正式Writer・別Reader再読を独立に検証します。

**2026-12-01：表・図・キャンバスの同一性と投影の欠落**：TEI [PR #6364](https://github.com/hat47x/tei-platform/pull/6364)のRule直接Read投影がmainへ統合された一方、[PR #6473](https://github.com/hat47x/tei-platform/pull/6473)では宣言`crossReferences`が一部のProjectionに反映されない現状が確認されました。また[TEI #6091](https://github.com/hat47x/tei-platform/issues/6091)では平行Edgeを表と図の往復で取り違えない合否条件が検討されています。[再構築計画第18節](01_Plans/sui_tei_reconstruction_distillation_plan.md)に**Source／意味Subject・Relation／投影入力・被覆／表示Occurrence／変更候補**の区別と、CV-01〜07の正負Fixtureを追記しました。

[Repository探索構想第12節](01_Plans/sui_repository_source_exploration_vision.md)でも、元Edge ID・向き・属性とCanvasでの別配置を混同せず、宣言されていても表示に出ない関係を「不存在」と扱わない方針を明記しました。まずread-onlyで元資料への復帰を検証し、実Writer・独立再読はTEI側の後続ゲートで別に確認します。なお、TEI [PR #6476](https://github.com/hat47x/tei-platform/pull/6476)の生成方式・出力先切替は設計文書の前進であり、SUIの生成UIや正式Writerの完成を意味しません。

**2026-12-01追補：探索結果の再評価とPinの意味**：[TEIの変更影響研究 GE-33〜50](https://github.com/hat47x/tei-platform/issues/2493#issuecomment-7306136965)と[StudioのSource一セルPreview PR #6477](https://github.com/hat47x/tei-platform/pull/6477)を照合し、[再構築計画第19節](01_Plans/sui_tei_reconstruction_distillation_plan.md)、[Repository探索構想第13節](01_Plans/sui_repository_source_exploration_vision.md)へ、**固定した対象・検索条件・結果Snapshotの独立性**と変更後の再資格化を追記しました。候補の追加や順位変更は、表示済みの対象が不変でも検索結果を失効させ得ます。Providerが宣言した依存が誤っていれば`retain`判定も誤り得るため、部分取得・Opaque依存・Source Revision・現在Grantを区別します。

まずRS1〜RS3／II-04・08のread-only Fixtureとして、元資料への復帰、見落とした候補、変更後の再確認の手数を対照比較します。生成物の全面再ビルド、編集候補の正式保存、SUI→TEI正式Writerの完成は、この研究の成果としては主張しません。実Writer・別Reader再読は従来のE2以降のゲートを維持します。

**2026-12-01：発見・不存在・最良候補の証拠を区別**：[TEIの経路・変更影響検証 GE-33〜50](https://github.com/hat47x/tei-platform/issues/2493#issuecomment-7306029108)を踏まえ、[再構築計画第20節](01_Plans/sui_tei_reconstruction_distillation_plan.md)と[Repository探索構想第14節](01_Plans/sui_repository_source_exploration_vision.md)に、「一件見つかった」「全件である」「ほかに存在しない」「最も関連する」「変更後も同じ結論」という**異なる主張に必要な根拠**を追記しました。候補外の追加・費用変更・同順位候補・部分取得によって既存結果の保証が変わることを、SUIのSource探索・Top-N・Constellationへ適用します。

ただし、製品P0は引き続き[Issue #3441](https://github.com/hat47x/sui-sensemaking/issues/3441)のRaw原文→KJ Card→保存→別Process再読→現在Source復帰です。その後の価値比較は[Issue #3401](https://github.com/hat47x/sui-sensemaking/issues/3401)で定義したA：手動照合、B：Reader＋KJ、C：必要なTable／Timelineを追加した限定Viewを用い、既存IB／II／CVの負例で行います。読み取り価値の研究と、正式なWriter／Effectの受入を混同しません。

**2026-12-02追補：依存の種類、指紋、現在資格、判断履歴**：[TEIの横断設計 #3791](https://github.com/hat47x/tei-platform/issues/3791#issuecomment-7320232612)を踏まえて、[再構築計画第21節](01_Plans/sui_tei_reconstruction_distillation_plan.md)に**読取り／計算／確定／資源／資格**の依存を区別し、Source再取得、導出結果の再計算、確定照会、待機、Grant再評価を別々に判断する条件を追加しました。同じ結果が再表示されても、過去のReceiptや現在の公開・編集資格が保証されたことにはしません。

[TEI PR #6541](https://github.com/hat47x/tei-platform/pull/6541)では、モデル構造の指紋がDiagnostics・AuthorityLimits等を含まない契約が明示されました。[PR #6477](https://github.com/hat47x/tei-platform/pull/6477)の一セルSource Previewと[PR #6482](https://github.com/hat47x/tei-platform/pull/6482)のRule直接Read Inspectorはmain統合済みですが、正式Studio WriterやSource／AuthZの完全検証ではありません。[Repository探索構想第15節](01_Plans/sui_repository_source_exploration_vision.md)にも、旧Pin・判断履歴を保持しながら、現行Sourceと資格を確認する条件を反映しました。

また[TEI PR #6549](https://github.com/hat47x/tei-platform/pull/6549)の文書・CIの不一致事例に基づき、日本語の仕様表現の修正と意味的な受入条件の変更を区別します。文面だけを固定した検査ではなく、原資料復帰・未取得の開示・対象試験の実行を確かめる方針です。**P0は引き続きSUI #3441のRaw→Card→保存→別Process再読→原文復帰であり、追加のWriter・再計算・資源制御をP0へ押し込みません。**

**旧版の保守Issueと以下の実装記録は、次期版の着手順とは異なります。** 旧方式による新機能実装は原則凍結し、再開後の採否は上記の縦断検証と実利用に従って決めます。

旧SUIが受理した価値の定義と、当時の証拠の状態は、[ADR-0089](01_Plans/adr/ADR-0089-product-value-canon.md) に記録されています。

SUI Sensemakingは、まとまりきらない定性の資料や観察を、早すぎる分類、要約、合意でつぶさず、出典、異論、保留、来歴を残したまま構造化し、あとから根拠に戻れる、共有できる理解へ育てる道具です。1人の開発者が、生成AIを使って開発しています。

## 上位課題

外部のAI、TEI、TAI、MCPクライアントがSUIの意味形成へ関与するとき、出典、異論、保留、人間の判断権を失わず、接続の方向と権限を一箇所で説明できるようにします。読み取り投影、handoff、提案ingest、送信の四類型と、接続ごとに書く5点の宣言は、[`ADR-0111`](01_Plans/adr/ADR-0111-meaning-preserving-external-cognition-interface.md) が正本です。

## 旧SUIの中核原則（稼働中の実装・保守に適用）

- 意味を急いで閉じない（曖昧さの保持）。
- 人間が決める。AIの出力は提案だけを出し（proposal-only）、`human_reviewed` は人間だけが設定する。
- SafeModeを既定にする。
- オフラインや自前のホストを選べる。`SUI_LLM_PROVIDER=none` でも、主要な価値が成り立つ。
- 出典、異論、保留、判断の履歴に戻れる。

## 現在地

次の機能は、実装済みです。KJ法のキャンバス、島、関係、保留、SafeModeでの共有と書き出し、インポートの堅牢化、外部のAIとの提案のやり取り、LLMの入力の中間表現（`AI-IR-PROJECTION` が完了）。カードと島の違和感メモは、現在値と改訂履歴を分けて保持し、以前の見立てへ戻せます（`ADR-0099`）。島の作成・カードの追加/除外・保留状態の変更は、現在の構造とは別の履歴として残り、後から理由を追記できます（`ADR-0100`）。

外部のAIエージェントへの読み取り専用の接続も実装済みです。`03_Implement/mcp` のMCPサーバーは、`get_context_projection` で文書の文脈の投影を、`get_proposal_status` でAI提案の状態を返します。書き込みのツールはありません。エージェントは、テナントに結び付いた資格情報（`ADR-0093`）か、OAuthのトークン交換（`ADR-0094`）で認証します。投影は、カードと島の単位ごとのdigestを持ち、単位で版を照合できます（`ADR-0103`）。TEIのepistemic reference artifactは、読み取り専用のAPIで渡せます（`ADR-0101`、`ADR-0102`）。接続手順は [`mcp_agent_connection.md`](04_Documentation/mcp_agent_connection.md) にあります。

## 旧実装で未完だった作業（参照用。TEI再構築時に再選定）

1. **`check-narrative` の規模への対応**: 現在は全量を送る。DeepSeek（`deepseek-flash`）で、300カード・30島の全量を合成データで測った（2026-10-09）。入力はプロバイダ報告値で約10万トークン（20回ずつの評価は、物語が全カードに触れる形で約4.7万トークン）、APIが報告する文脈長は1,048,576トークンで、全量は収まる。1回は約3〜8秒、約0.03ドル（ピーク時の上限見積もり）だった。ただし、島を1つだけ物語から欠いた入力では、思考モードの影響が大きい。`scripts/evaluate_check_narrative_omission.py` で20回ずつ測ると、DeepSeek（`deepseek-flash`）は思考モード `enabled` で20回中20回検出し（Wilson下限0.84）、欠かさない対照20回のうち誤検出は2回だった。無料枠の OpenRouter の `nvidia/nemotron-3-super-120b-a12b:free` は、`enabled` で20回中11回（下限0.34、誤検出0）、`disabled` で0回だった。無料モデルは最終判断の基準（下限0.8）を満たさず、最終判断には使わない。分割は要らないと判断し、最終判断のタスクは既定で思考モード有効にした（`SUI_DEEPSEEK_THINKING_TASK_MAP` でタスク別に上書きできる。管理者がタスクの種類ごとに個別設定する仕組みは今後の課題）。ローカルのOllama（qwen3.5:4b、GPUなし）は、他の処理と競合するCPUで約1万トークンの入力に15分以上かかり、全量の検証には使えなかった。
2. **価値の検証**: T3のパイロット（2026-10-02）では、H1は絞り込み（narrow）、H3は修正（modify）、H4は絞り込み（narrow）になった（`ADR-0089` の5節、`provisional`）。次は、T2（自分の実務での利用）で確かめる。
3. **初回の体験**: 完了。`保留` と `未決` は実務上の違いがないため統合した（`00_Prompt/domain.md` DOM-CORE-01）。統合後も教程を実画面で通し、サンプル、島、保留と違和感メモ、保存、再読み込み、共有前チェックが動くことを確認した（2026-10-10）。
4. **認知支援のT2での確認**: `ADR-0090` に従い、まず、プロバイダを使わない決定論的な候補を、Maintainer自身の、SUI以外の実務の資料で確認する。候補を見せる前と後で、「新たに注意した材料」「構造の見直し」「保留と異論の維持」「ノイズや誘導」を分けて観察する。T2で認知の増分が再現しなければ、製品の候補に昇格させない。下位の方式では埋まらない欠落が残るときにだけ、軽量な統計の方式と疎な方式を、次に検討する。
   - 実行の補助: バックエンドのルートで、`python scripts/review_cognitive_candidate_t2.py --document <DocumentV1.json> --phase baseline` を先に実行する。出力された3つの問いへの事前判断をローカルのメモへ保存し、同じ出力の `Baseline receipt` を控える。そのあと、文書を変更せずに `--phase candidates --baseline-receipt <receipt> --baseline-observation <note-file>` を実行する。候補フェーズは製品APIと同じ決定論ロジック、`focusPairs`、hold除外、複雑性上限を使い、候補集合そのものに `Candidate receipt` を付ける。候補を確認した後は、出力された6軸のJSON雛形へ「注意移動」「構造再考」「保留・異論維持」「ノイズ・探索の狭まり」「候補なしでも到達した可能性」「複雑性予算」をそれぞれ独立に記録し、`--phase outcome --baseline-receipt <receipt> --baseline-observation <note-file> --candidate-receipt <candidate-receipt> --post-observation <json-file>` で検証する。baselineと事後観察の本文は出力へ再掲せず、SHA-256とbyte数だけを残す。`Source SHA-256`、`Attention sourceDigest`、`Attention methodId` がbaseline・candidates・outcomeの3段階で一致することを確認し、評価対象が同じファイル・同じ構造断面・同じ候補生成方式であることを確かめる。このreceiptとメモの必須化は操作順の取り違えを防ぐための手順上のゲートであり、記録時刻そのものを暗号学的に証明するものではない。IRが切り詰められた場合、有効候補が製品の複雑性予算を超えて候補集合全体が抑制された場合、または同じカードが複数の視覚島へ属して共有IRでは損失なく投影できない場合は、候補の有無や認知増分を評価せず、そのT2実行自体を無効として扱う。横断的な所属を一方の島へ勝手に縮約しない。複数の方法核・観点・分類への所属は `DocumentV1.affiliations` で包含と分離して可逆に表現し、attention支援では既存の人間グルーピングとして扱う。T2 baselineもAffiliationを現在の人間構造として各島の下に明示し、Affiliation済みカードを未所属扱いしない。

5. **文化的体系を参照した認知支援の段階計画**: SUIの一次価値への寄与から、①根拠へ戻って理解を見直す、②異論・保留を残して別の構造を比べる、③理解の差を次の観察と再開へ引き継ぐ、の順で[計画案](01_Plans/cognitive_cultural_validation_plan.md)へ取り込む。利用場面、最小範囲、受入条件を具体化済み。第2計画では四句分別・ジャイナの条件付け・易の仮の反転を選択可能な操作として試す。実務の有用性は未確認であり、通常の方法と同等の問いを比較に含め、同じ摩擦と認知増分がT2で再現した範囲から実装へ進める。体系にもとづく深掘りは[発想資料](02_Architecture/cognitive_cultural_ideation.html#depth-cases)で継続する。
   - 追加した計画範囲: [表札の射程と残余](01_Plans/cognitive_cultural_validation_plan.md#product-label-scope)、[発言の根拠と解釈](01_Plans/cognitive_cultural_validation_plan.md#product-statement-basis)、[文脈から補った条件の比較](01_Plans/cognitive_cultural_validation_plan.md#product-inherited-context)、[不明点を残した停止・再開](01_Plans/cognitive_cultural_validation_plan.md#product-inquiry-stop)の順で具体化した。原文・元カードへの回帰と異論の非破壊を先行させ、既存の表札・根拠・比較・引継ぎを使う最小差分から試す。発想資料の深掘り例を4件から8件へ増やし、文化的な由来と対象側で確認すべき範囲を分けた。
   - 次は[表札から元カードへ戻る実務試行](01_Plans/cognitive_cultural_validation_plan.md#first-practical-trial)を行い、[残った不足から実装範囲を絞る](01_Plans/cognitive_cultural_validation_plan.md#next-implementation-scope)。既存の違和感メモ・構造の判断履歴へ接続し、履歴の上限とSafeModeでの共有範囲を区別する。第2計画では[華厳由来の全体と部分の比較](01_Plans/cognitive_cultural_validation_plan.md#product-whole-part)を深め、同じカードの役割の変化と原文に残る違いを比べる。実務試行は未実施であり、新しい製品機能の採用は確定していない。

6. **外部agent連携の判断**: 主要な未決は決着した。段階2の提案ingestは必要性が観測されるまで作らない（`ADR-0108`）。境界だけを先に宣言し、認可・未レビュー・監査・undoの条件を固定した（`ADR-0112`）。TEI epistemic projectionのtransportはSUI所有のローカルadapterとする（`ADR-0101`）。TEIの確認状態はSUIの`human_reviewed`へ写さず、intentのoutboxをhandoff境界とする（`ADR-0110`）。残るのは、outboxをTEIへ送る必要が生じたときの送信ADRと、実利用者による操作検証である。操作検証は、#3346 のclose時に外部協力者の確保を完了条件から外し、`ADR-0089` の証拠階層のT2/T3の範囲で記録すると組み替えた（`ADR-0110` §2）。

機能の追加より、価値と認知の増分の確認を優先します。実際に使って、同じ摩擦が再現したものから、実装に昇格させます。

## 実施順：原資料から情報統合へ（提案・未採用）

[段階的な受入計画](01_Plans/information_integration_stage_gates_2026-11.md)に、Hybrid Tree/KJ・異種情報統合・TEI/SHO等の横断検討から、**今着手する最小の製品縦断と後段の依存順**を整理した。一次価値・安全・外部接続の正本は引き続きADR-0089/0041/0111。計画を文書化しただけで製品機能を実装・承認したとは扱わない。

| 順序 | 内容・停止線 | 管理先 |
| --- | --- | --- |
| **IG0→IG1（最優先）** | AI OFFの3 Card KJを維持し、Raw Readerで人が選んだ原文範囲をCard化→保存→別Process/Browserから**同じSourceの同じ位置へ再到達**。Root/Scope/Revision/Grantを独立再検査。R0/R1は限定Draft試験で、R2製品縦断は未実証 | [R0/R1 #3438](https://github.com/hat47x/sui-sensemaking/issues/3438)、[R2 #3441](https://github.com/hat47x/sui-sensemaking/issues/3441) |
| **IG2（R2の後）** | 2つの独立Raw資料でCard間の関係候補・矛盾・保留を残し、個別Sourceへ復帰。同文別出典・別Root・改版・SafeMode・409/ACK不明を検査 | [情報統合 #3401](https://github.com/hat47x/sui-sensemaking/issues/3401)のIB-01〜06 |
| **IG3以降（需要で選択）** | 構造化CSV/時系列、Tree/複数Canvasの独立Occurrence、表示横断、SHO文章化・TEI型付き投影へ段階拡張。Graphの向き/多重性・Loss/未解決・Source scope・読取/書込資格を別検証。PERT/Task同期や中央Query/Storeは必須にしない | [情報統合 #3401](https://github.com/hat47x/sui-sensemaking/issues/3401)、[Hybrid計画](01_Plans/hybrid_outline_canvas_layout_plan.md)、[SUI→SHO #3391](https://github.com/hat47x/sui-sensemaking/issues/3391) |


**IG4の表示横断・大規模化は後段で検証**：鳥瞰・選択範囲Fit・詳細・別Canvasへの往復は、表示だけでなくItem/Display Occurrenceの同一性、現在のSource/Disclosure、画面の一時Selectionと未保存編集の非干渉を確認する。画面に描画されないItemを不存在とせず、LODとAI Contextの取得完備性を混同しない。30〜50件の実UI往復から1,000/10,000件の負荷計測へ進み、性能値は環境・Baselineと一緒に記録する。[段階的受入計画 §11](01_Plans/information_integration_stage_gates_2026-11.md)で既存HC/SI-XC・#3401・#3399へ接続。**IG1/R2の新しい完了条件にはしない**。

**IG1実装上の先行確認**：[R2 #3441の実コードFit/Gap追補](https://github.com/hat47x/sui-sensemaking/issues/3441#issuecomment-6869227748)を参照。現行`CardMeta`の未知属性は保存時に消え、文字列`source`/`sources`は検証済みRaw Bindingではない。単一TenantのDocument PUTは`If-Match`を省くとLWWになる。既存入口/権限/保存先をOwnerが確認してから、**許可済みRaw→人手選択→Card→明示If-Match Save→別Process GET→現在Sourceへの再Read**を一本で検証する。実Hostの認可が無ければ正式Raw Reader APIを公開せず停止。これは[受入計画 §6.1](01_Plans/information_integration_stage_gates_2026-11.md)への導線であり、新Schemaの採用を意味しない。

**R2原文選択の実装ReferenceとF1.5入口**：[Draft #3443](https://github.com/hat47x/sui-sensemaking/pull/3443)で、UTF-16選択→元Raw byte範囲・BOM/EOL/重複文・単一DOM Range・同一SnapshotからのRaw/選択SHA-256照合を実装。[exact HEAD CI #43549516493](https://github.com/hat47x/sui-sensemaking/actions/runs/43549516493)では**Vitest 11件・代表Chromium E2E 11件（新2件）・型検査/build・Backend契約ジョブ成功**。さらに明示的に選択されたローカルFileのbyteをFile APIから読む**1 MiB以下の一時プレビュー（`unqualified-local-file-preview`）**と、DOM選択・内容Checkpointへ至る試験を追加。最新HEAD `be8f210b`の[CI #43553871864](https://github.com/hat47x/sui-sensemaking/actions/runs/43553871864)は確認時queued（新Vitest 13件・代表E2E 12件のPASS未判定）。**ファイル選択・内容hashだけでは現在Host Root/Scope/Grantや継続Revisionを確認できない。SUI製品Readerへの組込み、Card Source Binding、Document CAS Save→別Process GET→同Source再Readは未接続**。[受入計画 §6.4](01_Plans/information_integration_stage_gates_2026-11.md)と[担当#3441](https://github.com/hat47x/sui-sensemaking/issues/3441)へ接続し、IG1完成扱いにしない。

**R2のOwner判断はSource再読取の責任から決める**：永続するCard Source Bindingの方式を選ぶ前に、**保存後も同じ元Rawを読める既存Host/Provider、Source identityと改版・履歴、現在Root/Scope/Grant、Document閲覧者への出典欄の開示条件**を一つのOwner判断票へ記録する。Browserの`File`入力、R1限定CLI、既存Document `ContentObjectReference`はいずれもそれだけではProduct Raw Reader/Grantにならない。A=Card型付き欄を優先試験候補としつつ、Doc可×Source拒否の参照メタデータ非開示が成立しないなら保留。Bは同じDoc内の漏洩を解決せず、Cは実Providerと二段Commit/Recoveryの根拠がある場合のみ再比較。[受入計画§6.2.4](01_Plans/information_integration_stage_gates_2026-11.md)と[R2担当#3441](https://github.com/hat47x/sui-sensemaking/issues/3441)に、決定項目とSource読取→明示CAS保存→Writer終了→別Process GET→現在の元Rawへ復帰する最小縦断を接続。**Owner未採用・Source実E2E NOT RUN**。新Host/中央Registryを先行導入しない。

**R2出典保存方式の採用前ガード**：現行DocumentV1のBackend `CardMeta`は未知の`sourceBinding`を黙って落とし、Frontend厳密Importは拒否・緩い読込は再構成時に消す。**A=Card直下の省略可能な型付きSource選択欄を優先試験候補**（Owner未採用）、B=Document Mapは孤児・複製整合、C=Provider独立保存は二段Commit/Recoveryを比較条件とする。[Draft #3444](https://github.com/hat47x/sui-sensemaking/pull/3444)では予約欄をBackend `PUT`で**HTTP 422拒否**し、Frontend緩いImportでも拒否。旧`meta.source`を維持し、エラーにRaw/Locator/IDを反射しない。既存Cardの本文/`held`/異論/ETag不変もHTTP負例に追加。[exact HEAD `e776c198`のCI #43559145376](https://github.com/hat47x/sui-sensemaking/actions/runs/43559145376)は**Backend 322件PASS（新8件）**、Frontend Import `validate.test.ts` **22件PASS**、型検査/build・代表E2E成功。**これは採用前の欠落防止であり、Source保存/Grant/実Readの資格ではない**。[計画§6.2.1](01_Plans/information_integration_stage_gates_2026-11.md)と[担当#3441](https://github.com/hat47x/sui-sensemaking/issues/3441)でOwner Gateを維持。

**R2出典の送信前・閲覧境界**：[独立Draft #3444](https://github.com/hat47x/sui-sensemaking/pull/3444)で、未採用の予約Source Binding欄を**通常`putDocument`の通信前にも明示拒否**（BackendのHTTP 422・Frontendの緩いImport拒否と同一の限定キー集合）。テストで非公開Locatorを含む候補を保存しようとしても**追加fetchが0件**であることと、旧`meta.source`自由記述が保存可能なことを対照にする。Agent文書投影は許可リストのため、仮の出典項目が漏れない単体試験を追加。ただし**Document閲覧権限≠元Source閲覧Grant**であり、Guest/Memberへ通常Document payloadが返る経路にSource属性の現在Grant別投影はまだない。A=Card型付き欄を正式採用するには、Source参照・hash・存在数の非開示をDocument GET/Export/Agent実HTTPで証明する。安全に扱えなければC=既存Providerの別Grant保護を再評価、B=Doc別Mapへの単純置換は不可。最新HEAD `6f864be6`の[CI #43571702321](https://github.com/hat47x/sui-sensemaking/actions/runs/43571702321)は**completed/success**。Backend **323件**、Frontend **1,943件**の単体/契約テストがPASS、`client.test.ts`63件・`validate.test.ts`22件、代表E2E/型検査/build、native Action/MCP/agentの各Workflow成功。**正式なSource保存/現在Grant/別Process再取得はNOT RUN**。[受入計画§6.2.2](01_Plans/information_integration_stage_gates_2026-11.md)と[担当#3441](https://github.com/hat47x/sui-sensemaking/issues/3441)に接続。

**R2 Document/Source権限差分の実証停止線**：Documentの読取許可だけでは現在のSource Root/Scope/Grantは確認できない。A=Card型付き欄のOwner採用前に、**Doc可／Source拒否・失効・不明**でCard本文/Hold/異論が保持され、出典Locator・ID・digest・参照数を漏らさない実HTTP試験を必須にする。Doc不可／Source可、Agent Doc可／Source不可、別Root同byte・A→B→Aも独立条件。現状は**Source Provider未実装につき製品差分試験NOT RUN**。一方、[Draft #3444](https://github.com/hat47x/sui-sensemaking/pull/3444)では**Document Revisionの整合性検査と未採用Source欄の契約拒否を二段に分離**。DB投影だけの改変はRevision不一致の**HTTP 503**、Revision/保存Blobも整合するが未採用Source欄を含む文書は**HTTP 422**、正常GETは200とする。それぞれ非公開Locatorを応答へ反射せず、**拒否GETの`view`監査は0件、正常GETのみ1件**を独立Expectedに固定。最初の誤った422期待は[CI #43572911307](https://github.com/hat47x/sui-sensemaking/actions/runs/43572911307)で失敗し、Revision検査を弱めず修正した。[修正HEAD `a572dd89`のCI #43579792062](https://github.com/hat47x/sui-sensemaking/actions/runs/43579792062)は**completed/success**。Backend契約**325件PASS**（新規の独立GET負例含む）、Frontend単体・代表E2EおよびNative Action/MCP/Agent関連Workflowもsuccess。これはDocumentのRevision保全・監査であり、**現在Source認可ではない**。[計画§6.2.3](01_Plans/information_integration_stage_gates_2026-11.md)、[担当#3441](https://github.com/hat47x/sui-sensemaking/issues/3441)、共同編集[#3399](https://github.com/hat47x/sui-sensemaking/issues/3399)へ接続。

**R2確認中の選択A→B→A**：原文の確認を開始してSHA-256計算中に、現在DOMの選択が範囲A→別範囲B→同じ範囲Aへ戻った場合、**開始・終了offsetだけの比較では途中の選択変更を見落とす**。選択変更がDOMの`selectionchange`として観測された時点でその確認Attemptを無効化し、利用者が再確認する。これはSource自身のA→B→A改版履歴を検証する機能ではない。[Draft #3443](https://github.com/hat47x/sui-sensemaking/pull/3443)にWebCrypto遅延と再選択のChromium負例を追加。[初回CI #43586459921](https://github.com/hat47x/sui-sensemaking/actions/runs/43586459921)はBOMなしFixtureにBOM付きoffsetを期待したため失敗。Fixtureと期待値を揃え、[修正HEAD `5517d22d`のCI #43586649025](https://github.com/hat47x/sui-sensemaking/actions/runs/43586649025)で**代表Chromium 16件PASS**、Frontend単体**1,954件PASS**、Backend契約ジョブsuccess。[計画§6.4.1](01_Plans/information_integration_stage_gates_2026-11.md)へ反映。現在のSource Root/Grant・正式Source Binding・別Process原文復帰は**NOT RUN**。

**R2実Canvas Cardの選択非干渉**：SUI Canvas Cardは通常時`userSelect:none`であり、DOMテキスト選択ではなく**SUIの`aria-pressed`がCard選択を示す**。原文プレビューの破棄によって既存Cardの選択・本文・枚数が変わらないことを、実StartPanel＋本物の3枚のCanvas Cardの対照E2Eで確認。[初回HEAD CI #43587483171](https://github.com/hat47x/sui-sensemaking/actions/runs/43587483171)は誤ったDOM Range Fixtureで失敗。製品の選択操作に修正し、[HEAD `4fea9cfd` CI #43587789865](https://github.com/hat47x/sui-sensemaking/actions/runs/43587789865)は**Chromium代表17件PASS**、Frontend単体**1,954件PASS**、Backend契約ジョブsuccess。**本Card編集のDirty Buffer、共同Undo・複数Canvasは未実証**。[実装Draft #3443](https://github.com/hat47x/sui-sensemaking/pull/3443)、[計画§6.4.1](01_Plans/information_integration_stage_gates_2026-11.md)、[R2 #3441](https://github.com/hat47x/sui-sensemaking/issues/3441)に対応。

**R2一時プレビューのSelection非干渉**：ブラウザの`window.getSelection()`は全作業面で共有されるため、一時Rawプレビューを破棄しても**別のCard/Editor/作業領域の文字選択を解除しない**。選択Rangeがプレビュー自身の単一Text nodeを指す場合だけ解除する。[Draft #3443](https://github.com/hat47x/sui-sensemaking/pull/3443)に実Chromeの外側選択保持／内側選択解除を対照するE2Eを追加。[exact HEAD `6146cb1d`のCI #43584875014](https://github.com/hat47x/sui-sensemaking/actions/runs/43584875014)は**completed/success**、遅延File読込/破棄と外側Selectionの非干渉を含む代表E2E **15件PASS**、Frontend単体・Backend契約ジョブも成功。TEI Studioの[選択とPinned Intentの区別 #4515](https://github.com/hat47x/tei-platform/issues/4515)と整合させつつ、永続Pin・Source認可・Card保存へは昇格させない。[計画§6.4.1](01_Plans/information_integration_stage_gates_2026-11.md)／[担当#3441](https://github.com/hat47x/sui-sensemaking/issues/3441)へ接続。

**R2非同期File読込の遅着と破棄**：同名の原文A/Bを続けて選んだとき、Aの`File.arrayBuffer()`がBより遅く完了してもB表示を維持する。さらに未完了のC読込中に「一時データを破棄」したら、遅着したCを画面へ復活させない。[実装Draft #3443](https://github.com/hat47x/sui-sensemaking/pull/3443)にブラウザの実File APIの解決順を制御したStartPanelのChromium負例を追加。既存の`requestId`世代照合を検証する試験で、新しいSource Host/Grant/Schemaや永続Pinは作らない。[exact HEAD `ee6afd7e`のCI #43584490767](https://github.com/hat47x/sui-sensemaking/actions/runs/43584490767)は**completed/success**。非同期のFile選択・破棄を含むChromium代表E2E **14件PASS**、Frontend単体 **1,954件PASS**、Backend契約ジョブもsuccess。[計画§6.4.1](01_Plans/information_integration_stage_gates_2026-11.md)・[R2 #3441](https://github.com/hat47x/sui-sensemaking/issues/3441)に接続。**出典保存→別Process再読取はNOT RUN**。

**R2一時選択の鮮度とPinの非同一性**：[Draft #3443](https://github.com/hat47x/sui-sensemaking/pull/3443)の原文プレビューに、選択を変えた際の古いbyte位置の破棄と、非同期SHA完了後の現在DOM Range再照合を追加。実Chromiumに後方同文`[38,57)`→前方同文へ再選択時は旧位置非表示→再確認`[11,30)`→同名別ファイルへ変更すると位置破棄、の負例を追加。[新HEAD `3b27d865` CI #43583154802](https://github.com/hat47x/sui-sensemaking/actions/runs/43583154802)は**completed/success**。代表Chromium **13件PASS（同文再選択→旧byte位置破棄・同名別ファイル交換を含む）**、Frontend単体 **1,954件PASS**、Backend契約ジョブsuccess。**これは一時Focus/Selectionであり持続Pin・正式Source Reader/Grantではない**。[TEI Subject Pin #4515](https://github.com/hat47x/tei-platform/issues/4515)の「Intentと現在資格を分離」を将来の参照条件に取り込み、[TAI Activity #271](https://github.com/hat47x/tai-pleroma/issues/271)のSession/Operation/Consumerの違いも保持する。実装順は従来のR2→IG4/IG5を維持し、[計画§6.4.1](01_Plans/information_integration_stage_gates_2026-11.md)／[R2 #3441](https://github.com/hat47x/sui-sensemaking/issues/3441)へ接続。

**R2 F1.5の実画面入口**：[実装Draft #3443](https://github.com/hat47x/sui-sensemaking/pull/3443)で、SUIの作業開始パネル（StartPanel）に折りたたみ式の「原文の一時確認」を追加。利用者がFileを選択し、元byteのまま表示→DOMで範囲選択→SHA-256の内容Checkpoint採取を行い、閉じるとRaw/選択stateを破棄する。既存Document JSONの読込とは別で、Card・Document更新やAI送信は行わない。日本語/英語の説明・実画面Chromium試験・compact状態の回帰を追加。[exact HEAD `6eed48ba` のCI #43557030239](https://github.com/hat47x/sui-sensemaking/actions/runs/43557030239)は**completed/success**：実SUI StartPanelプレビュー操作を含む代表Chromium E2E **13件PASS**、Raw/Checkpoint 11件・File API 2件・StartPanel 5件の各単体Suite、Frontend型検査/build、Backend契約も成功。**本UIは一時プレビューであり、持続的Source ID/現在Host Root/Grant/Revision/Doc CAS Save/別Process Source再取得の正式実装ではない**。[計画§6.4](01_Plans/information_integration_stage_gates_2026-11.md)・[R2 #3441](https://github.com/hat47x/sui-sensemaking/issues/3441)へ接続。正式R2の合格とは分離する。

**R2 Browser選択のbyte忠実性**：Browser DOM/UTF-16の選択位置を、Readerが扱う元Raw UTF-8 byte範囲へ**Sourceに紐付く位置対応**で変換し、同文の別Occurrence、BOM、CRLF/LF/CR、絵文字、DOM装飾と境界を検証する。文字数やsubstring検索だけによる再位置決めは禁止。[実装担当 #3441追補](https://github.com/hat47x/sui-sensemaking/issues/3441#issuecomment-6869843018)、[受入計画 §6.4](01_Plans/information_integration_stage_gates_2026-11.md)に元Rawの固定byte Expectedを整理済み。正式Source Reader/Frontend/UI E2E合格は未実施。これはIG1の実装契約であり、PDF/音声/汎用文字位置Engineを先行導入しない。

**R2の保存候補と外部Skill資格**：F0では[受入計画 §6.2〜6.3](01_Plans/information_integration_stage_gates_2026-11.md)により「Cardに任意・型付きSource選択を保持」「Document内のCard ID対応」「既存Providerの独立記録」の3案を比較し、**過去の選択事実と現在のHost Grantを分離**する。採用はOwnerと同一CardのSave/別Process GET/現在Source再Readの実証が前提。Raw改版・Card解釈改版・Canvas配置改版では依存する部分だけ再資格化する。IG5の外部Harness/Skillは[§8.1](01_Plans/information_integration_stage_gates_2026-11.md)に従いInstruction／Subject-Information／Capability-Authorityの3閉包を別評価するが、IG1 AI OFFの追加依存にはしない。R2の具体的判断票は[#3441コメント](https://github.com/hat47x/sui-sensemaking/issues/3441#issuecomment-6869447106)。

**後段の横断受入**：IG4では選択のWindow/epochと現在のSource/Document Revision・Disclosureを照合し、遅延応答の誤反映、同一Itemの別Canvas表示の相互汚染、非単射Projectionの自動逆Patchを拒否する。IG3では部分取得の集計・NOT EXISTS/Top-N等を現在の確定事実へ昇格しない。検査は[段階的受入計画 §7](01_Plans/information_integration_stage_gates_2026-11.md)とTEI [#2582](https://github.com/hat47x/tei-platform/issues/2582)・[#4351](https://github.com/hat47x/tei-platform/issues/4351)の既存参照基準を使う。**SUIに新Runtime/Schemaを追加する計画ではない。**

**Handoffの現在地**：[merged #3433](https://github.com/hat47x/sui-sensemaking/pull/3433)でStructure Draft／損失付きOutline候補とSHO Runnerとの限定往復を確認済み。ただし正式SHO Writer、実Harness/Agent接続、全Sourceへ戻れること、外部Effectを主張しない。IG5では[計画 §8](01_Plans/information_integration_stage_gates_2026-11.md)に従いProducer、Transport、Consumer、Writer、Owner受理を別々に観測する。外部開示経路の既存認可・SafeMode課題は[計画 §9](01_Plans/information_integration_stage_gates_2026-11.md)から参照し、IG1ローカルAI OFFの前提には増やさない。

**Desktop/Web作業面への展開**：SUIは[ADR-0076](01_Plans/adr/ADR-0076-collaboration-concurrency-model.md)のサーバ権威・Document CAS/保存時同期を維持し、TEI StudioのDesktop（独立Workspace/Git）・Web（共有サーバ）構想から、**Source参照の可搬性と権限再照合**だけを後段の圧力ケースとして利用する。SUI Document ETag、Raw Source revision、外部Git/TEI Model revisionは異なる正本であり、同じbyte/同じbranch/同じ画面でも自動的な書戻し・意味受理を許さない。二Clientの競合/Undoは[#3399](https://github.com/hat47x/sui-sensemaking/issues/3399)、連携移動の境界は[受入計画 §10](01_Plans/information_integration_stage_gates_2026-11.md)へ接続。**新Desktop/CRDT/WebSocket/中央Workspace基盤をIG1の前提にしない。**

**統合時の非干渉**：同一ItemのA/B Canvas表示で座標・島・Tree・意味Edgeは独立。Reader/KJ/Tree等の表示選択は現在Scope/版/Disclosureで再解決し、Projectionが同一でも元Sourceや逆Writeの同一性を推測しない。AI提案のApplyはreadSet/writeSetと現在Revisionを照合し、他者のHold・異論・Reviewを上書きしない。SUI→SHO Draft、TEI Canonical候補、Agent Proposal、正式Meaning受理、実Effectはそれぞれ別の受入段階。

## 検討候補：アウトライン／マインドマップとKJキャンバスの連携

[計画案](01_Plans/hybrid_outline_canvas_layout_plan.md)と[設計案](02_Architecture/hybrid-tree-canvas-layout-design.html)に、独立したアウトライン／マインドマップUIとKJキャンバスの連携、Tree由来の薄い背景枝、マインドマップからの初期配置、島を保つ粘性付き整形、人的アノテーション、変化量制御、Undo/Redo、指定版からの部分復元を整理した。**構想段階であり、採用・実装・T2の利用価値検証は未了**。

初期の確認対象は、同じノードの親子関係・位置・島を別々に保ち、人手で形成した島や保留を自動レイアウトで損なわないこと。KJキャンバス単独の自由探索も維持する。標準データ構造やSEIとの将来連携は候補とし、既存DocumentV1の契約変更は独立判断に残す。

## 将来構想：文書の内側を巡り、洞察を育てる

[基本構想書](01_Plans/sui_document_exploration_future_vision.md)に、カーラ・チャクラの多層性・循環・時間・相互照応から着想を得た長期的な操作体系を整理しました。宗教的な意匠ではなく、「潜る・巡る・重ねる・編む・還る」を情報探索の原則とします。**構想の採録であり、機能の実装・価値検証・DocumentV1契約変更を意味しません**。

- **先に試す**：Markdown本文やアウトラインから独立したDocumentへドリルダウンし、相対URLで元の場所へ戻る。リンク先をアウトラインで連続表示し、既定のフラット化形式を連続Markdown文章にする。Markdownリスト・改行置換・YAML/JSONは代替形式。
- **次に試す**：ノード・文章範囲・複数ItemをPinし、Context Packとして既存Harnessへ渡す。調査Documentを枝分かれさせ、結果は候補として確認してから取り込む。
- **広げて試す**：アウトライン／マインドマップとKJキャンバスの往復、文書横断KJ、逆ドリルダウン、星図、Semantic Zoom、根拠・矛盾・未探索のLens、Trail・Landmark・Journey・Temporal Navigation。
- **先行する必須の実証**：現行DocumentV1の保存・別Process再読、Rawへの復帰、同文別Item／同Item別Occurrence、循環リンク停止、AI OFF、古いRevisionの無断適用禁止。既存[#3438](https://github.com/hat47x/sui-sensemaking/issues/3438)、[#3400](https://github.com/hat47x/sui-sensemaking/issues/3400)と[複合UI計画](01_Plans/hybrid_outline_canvas_layout_plan.md)へ接続し、別の大規模な実装バックログは先に起こしません。

Documentは基本単位とし、Worldという名称はさらに上位の概念に予約します。既存SafeMode・SaaS認可・人間の受理・開示制限は維持します。将来のローカルDesktop閲覧ではOS権限を尊重する方針ですが、現行サーバ版の認可を緩和しません。採用と優先順位の更新は[ADR-0089](01_Plans/adr/ADR-0089-product-value-canon.md)の実務価値検証に基づいて判断します。

## 将来構想：ライフログと生成AIセッションを、成長する情報基盤へ

[拡張可能なライフログ構想](01_Plans/sui_lifelog_extensible_information_vision.md)を[Document探索の基本構想](01_Plans/sui_document_exploration_future_vision.md)の発展として採録しました。生活記録、任意のツールからのメモ、AIハーネスのセッションや判断経緯を、**時間の連なり・意味のつながり・情報のまとまり・後から追加できる属性**で扱う方向です。特定分野の入力項目やSUI独自の新Storeを初期条件にしません。

- **受入と記録**：外部ツール／AI Harness／TEI／SHO／SUIからUniversal Inboxへ参照・Snapshot・抽出・派生文書を受け取り、Quick CaptureはAI分析前に保存完了を確認する。原資料・実bytes取得・Readerの資格を区別する。
- **時間と関係**：occurred／recorded／interpretedの時刻、複数DocumentにまたがるEpisode、Journey、検索・Constellationの距離の根拠、非公開セッションの検索結果への不漏えいを設計候補とする。
- **任意属性**：Item／Document等に後からフィールドを付け、型・単位・尺度・欠測理由・版を保持する。現行`Card.meta`は未知のキーを許容しないので流用せず、既存DocumentV1との最小Fit/Gapを先に確かめる。
- **TEIによる機能拡張**：必要な時点でフィールド・フォーム・集計・検証をTEIのDSL／Plugin／外部Hostで生成する。SUIの記録保存と外部実行・意味受理は独立して扱う。
- **順序と停止線**：既存[#3438](https://github.com/hat47x/sui-sensemaking/issues/3438)のR0/R1を先行し、次は一件保存・再読・相対リンクへの復帰、二属性の後付け、模擬セッションの限定取り込み、三記録からのEpisode／新Document生成を小さく実証する。T2の価値検証まで既定機能への昇格はしない。

本節は**長期的な方向を記録したもの**であり、現行SaaS認可、SafeMode、`human_reviewed`、既存DocumentV1のスキーマ、現在のIssue優先度を変更しません。健康・精神状態に関わる任意属性は自己記録を想定し、医学的な診断・妥当性を無条件に主張しません。

## 将来構想：Gitリポジトリを一つの情報源として扱う

[Repository as Information Source](01_Plans/sui_repository_source_exploration_vision.md)を長期構想に採録しました。特定のGit Repositoryを丸ごとInboxへリンクし、必要に応じてcommit／Directory／File／Markdown節／TEIのモデル要素へ潜ります。**Repository全体の登録から、実際に読めたモデル構造の探索までを段階的に扱い、全ファイルの一括複製を前提にしません。**

- **TEIとの循環**：要件・Data・Function・Rule・UIの明示的な構造を、SUIのアウトライン／KJ／Constellationへ読取専用で投影。改修案を独立Documentとして記録し、選択した案だけをTEIへ引き渡す。Gitのmain、TEI Model Revision、Build Artifact、実配備を別々に確認する。
- **文書の境界**：SUIは自由な思考空間を保ち、組織が定めるOffice／PDF／Git文書を外部正本としてリンクする。SUIの基本ExportはMarkdown／相対URLと必要な構造化データ。SHO・TEI等が完成品を生成できる。提出版はSnapshotとArtifact byteを固定する。
- **ReviewとApproval**：個人のAIレビューや反証は通常の情報活動として扱う。正式な押印・決裁・承認フローをSUIのビルトインにせず、TEI／既存DMS等の外部業務制度へ委譲する。Lockも必要な組織の拡張とし、SUIの全Documentに必須としない。
- **検証**：RS0〜RS5（粗い登録→固定Revisionの再読→TEIモデル探索→キャンバスで改修案→TEIへの引渡し→版指定Export）を、[再構築ゲート](01_Plans/sui_tei_reconstruction_distillation_plan.md)と整合させて段階化する。TEI側の既存M0〜M6は逆方向の意味付きRepository探索を実証したものではない。

**現行TypeScript／Pythonで新実装を始める計画ではありません。** TEI実用化前には外部Sourceの代表Fixture、独立Expected、旧Issue／ADRの再選定を進め、実装・採否は再開ゲートに従います。

## 検討候補：OKFの出典・確認・鮮度をSUIの自由な意味探索へ取り込む

[OKF連携の製品要件 #3392](https://github.com/hat47x/sui-sensemaking/issues/3392)と[Hybrid Tree/KJ計画案](01_Plans/hybrid_outline_canvas_layout_plan.md)で、Card/Island/Tree/Edgeの出典、生成/確認履歴、再検討と、SHO/SEIへのLoss付きMarkdown投影を検証する。OKFをSUI DocumentV1やReviewの正本へ置き換えない。可視の知識から非公開Cardの存在を推定せず、AI/OFF・OKF Pluginなしでも手動KJ/Outlineを維持する。

**現在は調査と受入候補のみ**。最初に既存Card出典手掛かりを使う5 Cardの固定Fixtureと独立Expectedを用意し、Review/Sourceの観測範囲を確認する。Hybrid永続化、実Exporter、SHO/SEIの実受領、実利用によるT2の価値確認は未実施。全件検証や実認可に進む前にOwner判断を要する。

## 検討候補：TEI（*.tei.md＋Plugin）への移行

SUIは最終的に、TEIの`.tei.md`（Canonical定義）とPluginによる設計〜実装へ移行します。2026-11-11に、その第一段階として「許可されたSUIデータの一部を、TEIから型付きで参照するread-only経路」を実装しました（PR #3429、`ADR-0116`、`api.md` §2.18）。この経路はDocument/Card/Island/Tree/Canvas/Relation/Revision/Reviewの対応と損失を実コードで確定させましたが、**移行そのものは未決定で、第二のデータ正本は作っていません**。

SUI側で今後必要なタスクは、TEI側の[移行タスク分解](https://github.com/hat47x/tei-platform/blob/main/plan/design/SUI_TEI_MIGRATION_TASKS_2026-11.md)（`hat47x/tei-platform` の `plan/design/SUI_TEI_MIGRATION_TASKS_2026-11.md`）にM0〜M6として整理済みです。

2026-11-12時点の現在地:

| 段階 | 状態 | 根拠 |
| --- | --- | --- |
| M0 read-only参照 | 統合済み | PR #3429（main `5be212ca`） |
| M1 producer契約 | TAI側で実装済み（optional） | TAI PR #626（`source.status`・`disclosure.scope` をschemaで受理。consumerは無変更） |
| M2 Canonical定義 | TEI側で限定実装済み | TEI PR #4346・#4394（`reference/sui-adoption/workspace-m2`） |
| M6 scope conformance | TEI側で実装済み（限定） | TEI PR #4447（14経路の行列・checker）。SUI側は PR #3434 で参照routeの境界を追加済み |
| M3・M4・M5 | 未着手 | 下記の残作業 |

SUI側の残作業は次のとおりです。

1. ~~**artifact生成側（producer）との契約**~~: TAI側で optional として受理済み（TAI PR #626）。SUIは引き続き、未宣言を `unknown` として扱い `active` へ読み替えません。producer が実際に宣言を埋める運用は未実装です。
2. **本文・題名の公開判断（#3369）**: 参照経路は本文を返しません。この境界は維持します（オーナー判断の代行でも「出さない」で確定）。業務面へ出す場合の設計は M4 として未着手です。
3. **Tree/ForestとCanvas geometry**: 閲覧状態と polygon・placard を Canonical へ入れない判断を維持しました（代行判断）。第二の Consumer が現れた場合に再検討します。
4. **版の同一視**: `documentDigest`（内容指紋）と保存revisionを混同しない方針を維持。両者を別欄で持つ契約の載せ方は未確定です。
5. **review attribution**: Data としては持たず、監査・Source 側に委ねる判断を維持（代行判断）。
6. **性能**: 合成1,000カードで、参照経路は DocumentV1 方式より遅く（127ms対39ms）、payload は大きい（903KB対350KB）。用途は識別・関係・状態の伝達に限定し、速度を理由に既存経路を置き換えません。
7. ~~**越境試験のギャップ**~~: 4経路（一覧・`export-audit`・監査読み取り・import権限非継承）は既に固定済みでした。残る `cache`（browser 保存の切り替え時破棄）が TEI 側の行列で `uncovered` として可視化されています。

**撤退条件**: 参照経路が第二の正本として使われ始めた場合（artifactを保存・編集する経路が生まれた場合）、または本文が不用意に載り始めた場合、経路をread-onlyのまま閉じ、判断をIssueへ戻します。意味契約やデータ正本の変更は、正式なOwner判断まで確定させません（代行判断は設計文書 §7.1 に根拠と覆す条件つきで記録しています）。

## 将来の候補（約束ではありません）

位置づけと段階は [`ADR-0091`](01_Plans/adr/ADR-0091-positioning-for-the-agent-era.md) に従います。生成AIが普及した社会で、AIの要約の隣に置く「判断と異論の記録層」を目指し、既存の質的分析ツールからの移行（REFI-QDA）と来歴の受け渡し（W3C PROV）は、実際に必要な場面が確認されてから取り組みます。

- 大規模な質的統合（似たカードの統合、島の階層化、全体の俯瞰と詳細の行き来）。
- AIや認知器による認知の支援（`ADR-0090`）。決定論的な構造の方式、軽量な統計や疎な方式、意味（semantic）を扱う方式の順で検討する。T3は、探索の段階の暫定的な証拠（provisional Evidence）として扱い、T2で、同じ認知上の欠落と増分が再現されたときに、製品の候補に昇格させる。旧SUIで必要なSafeModeの保護は現行運用中に維持する一方、次期SUIでは一律遮蔽を廃止する方向で認可を再設計する。EvidenceとProvenanceは、具体的な保存・表示方式を再選定しながら維持する。
- 文化的体系を併用した認知支援。[発想資料](02_Architecture/cognitive_cultural_ideation.html)に、23体系・実践を参照した150案を整理した。別解生成、推論と根拠への往復、理解の差分と記憶、異論別の応答、価値と規則の衝突、探索の進行調整の6方向を深めた。位置の反転と経路比較は資料内の仮設定で動かせる。まず手作業で、問いが変えた原文の読み・関係・保留・次の確認を具体的に見る。通常の方法や体系を使わない同等の問いと比べ、認知増分が残る範囲から既存の候補層への接続を検討する。研究候補の参照、発想案、操作例を、採用済みの仕様や価値実証とは扱わない。
- 定額制やオフラインのAIとの協働（外部のAIに文脈を書き出し、結果を、構造化した提案として受け取る）。
