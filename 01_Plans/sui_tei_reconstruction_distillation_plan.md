# SUI再構築・知見蒸留計画：旧判断を候補へ戻し、TEIで選び直す

- 状態：**再開方針と将来構想の整理／新SUIの物理設計とリポジトリ構成は未決**
- 整理日：2026-11-22
- 調査時の旧SUI基点：`main` `b5f6295828e7d313d59958215066d03c8a063900`。Issueやコードの状態は再開時に再確認する。
- 将来像：[Document探索](sui_document_exploration_future_vision.md)、[ライフログ・任意属性](sui_lifelog_extensible_information_vision.md)、[個人・組織・社会の連邦型情報空間](sui_federated_knowledge_future_vision.md)、[Git RepositoryとTEI意味モデルの探索](sui_repository_source_exploration_vision.md)
- TEI側の既存計画：[SUI→TEI移行 M0〜M6](https://github.com/hat47x/tei-platform/blob/main/plan/design/SUI_TEI_MIGRATION_TASKS_2026-11.md)
- 既存の進捗・経緯：[ROADMAP](../ROADMAP.md)、[AGENTS.md](../AGENTS.md)

## 1. 開発の前提

旧SUIではTypeScript／ReactとPythonなどの個別コーディングを重ねてきた。今後はTEIによるモデル・DSL・Operator・Generatorを用いた再構築を志向し、**TEIが実用化されるまで、旧方式でのSUIの新機能開発を原則凍結する**。既存情報の読取、保守、重大な不具合修正、既存実証の確認は禁止しない。

凍結期間の主作業は、最新の構想を育てながら、Issue・ADR・設計・PR・コード・テストから有用な考えや失敗例を**選び直すこと**である。古いIssueの消化数や実装行数を進捗指標としない。将来構想がTEI実用化後の再開ロードマップとなる。

## 2. Acceptedを絶対視せず、再構築では候補へ戻す

従来のADRの`Accepted`は、当時の対象・条件の下で採択された**歴史的事実**である。次期SUIの契約や設計の確定を意味しない。既存の正本、CVI、安全設定、同時編集方式、所有・認可方式も、**将来の世界観へ合わせて再検討可能な候補**へ戻す。

ただし、旧SUIのコードを動かす限り、現行の機密保護や権限を「新構想では不要だから」と先に削除することはしない。新設計の選択自由と、旧アプリが現に守っている利用者の期待を分ける。

再審査の判断ラベル：

| 区分 | 意味 |
| --- | --- |
| `adopt` | 新SUIの価値と証拠から改めて採用 |
| `reinterpret` | 元の課題を残し、設計・意味・実現方式を見直す |
| `reject` | 新SUIには不要・不適切と判断 |
| `defer` | TEI能力・実利用・運用形態の確認まで判断を保留 |
| `legacy-only` | 旧SUIの実装・保守にのみ残す |

最初の分類は検討案であり、Ownerの最終判断ではない。旧ADRの状態や履歴を書き換えて過去を消さず、採否と理由をこの再開計画・新構想側に残す。見直す条件と反例を併記する。

## 3. SafeModeの再考：既定の遮蔽よりも適切なアクセス制御

**新SUIではSafeModeの廃止を第一候補として評価する。** 未レビューの本文を一律に隠す独立したSafeMode層が、情報への正当なアクセスを妨げ、複雑性を増している可能性があるためである。

次期設計の第一候補は、**正当に権限を持つ主体が、その権限の範囲でDocument本文を閲覧できる**という単純な原則である。次の四つを混同しない：

1. **閲覧・利用資格**：誰が本文、検索結果、出典、類似候補、AI Context Packを読めるか（現在のAuthZと用途・出力先に基づく）。
2. **レビューの事実**：誰がどのRevision・範囲を確認したか。未レビューでも権限者による私的閲覧を妨げない。
3. **内容の妥当性・承認**：正式に採用・組織承認されたか。閲覧可能というだけで内容が正しいことにはならない。
4. **外部提供・公開**：他者への共有、外部AI送信、公開Webへの配布など、閲覧とは別の行為の権限。

例えば、記録者がAI草稿を私的に読むことは自然であり、未レビューという理由だけで本文が表示されない必要はない。一方、社外公開や別モデルへの送信は別途その行為に対する権限を確認する。レビュー履歴から「吟味の兆候」を分析してもよいが、人による明示的なレビューや承認の代用にはしない。

SafeModeを廃止するために、SafeModeと同じ機能を別名で再実装してはならない。**必要な最小のアクセス制御だけで運用できるか**を実証し、もしレビュー状態を前提にした共有制限が実際に必要なら、個別の公開・配布ルールとして採否を判断する。

見直しに必要な反例：
- 権限者は未レビューの原文を閲覧できるが、権限のない利用者は検索の星・線・件数からも存在を推測できない。
- 同じ人が本文を読めても、別Harnessへ自動送信する資格は得ない。
- AIの編集履歴を観測しても`human_reviewed`や承認者が自動で捏造されない。
- 組織の異動・兼務・権限失効後に検索・索引キャッシュ・派生文書が以前の許可を引きずらない。
- 権限判定が不明な状態では勝手に公開しない。
- 個人ローカルDesktopではOS権限を尊重する。サーバ側の組織共有ではIdP/AuthZと連携する。

現行旧SUIのADR-0041／ADR-0068／ADR-0098のSafeModeやCVIは、旧版の事故を防ぐ**保守上の条件**として引き続き扱う。新SUIでの採用は本節の再評価結果に従う。

## 4. 将来構想から導く製品地図

| 利用体験 | 新SUIで必要な能力の候補 | 既存TEIで確立したとみなさないもの |
| --- | --- | --- |
| どこからでも記録 | Inbox、外部URL、Markdown、Reader/Writer | 無制限の外部Connectorや永続Store |
| 情報の内側へ進む | Document、アウトライン、参照元への復帰、独立Document生成 | 旧DocumentV1と等しい構造・型 |
| 思考を編み直す | Item/Occurrence、Tree、マインドマップ、KJの島・Relation、逆ドリルダウン | 旧KJ実装のCanvas依存UI |
| 時間と意味を重ねる | Timeline、Episode、任意属性、Provenance、AIセッションDocument | 旧Card.metaへの自由属性追加 |
| 類似文書を結ぶ | URL、索引、検索・Constellation、類似・派生・Fork、Reference | 検索スコアを文書の同一性へ自動昇格 |
| リポジトリを巡る | Git Repositoryの粗いリンク→commit／file／TEIモデル要素→キャンバス→改修案 | Git main／TEI Model Revision／Build Artifact／実配備を同一視しない |
| 文書を独立させる | Snapshot／Revisionの束縛、Markdown標準Export、SHO/TEIでOffice/PDF生成 | SUIを全組織共通の承認ワークフロー・Office編集環境にしない |
| 組織や社会へ広げる | 現在のAuthZ、所有と作成、レビュー・承認、公開リンク | 旧SafeMode・旧テナント階層の必須継承 |
| TEIによって育てる | Field、Form、Query、Graph、生成UI、Plugin、外部Host | SUI固有の手書きHostや第二の正本 |

TEIのGo単一バイナリ、`*.tei.md`を中心とした設計、既存Hostへの成果物配置、可搬なMarkdownの方向へ適合させる。ただし、TEIの構成がSUIの利用価値を不必要に制限する場合は、TEI側へ必要な能力を提案する。TEI生成器がまだ実装されていないものを「再開可能」と誤認しない。

## 5. 最初に吸い上げる既存情報群

以下は旧SUIの原典を照合した**初期の候補選定**であり、全Issue・ADRを網羅した審査ではない。

| 領域 | 原典 | 蒸留する問い・反例 | 初期評価 |
| --- | --- | --- | --- |
| KJの価値・Product | [ADR-0089](adr/ADR-0089-product-value-canon.md)、[#3400](https://github.com/hat47x/sui-sensemaking/issues/3400) | 未整理からの意味形成を、ライフログ・外部知識まで広げるか | `reinterpret` |
| 異種データ | [#3401](https://github.com/hat47x/sui-sensemaking/issues/3401) | Source、関係、時間、外部効果を分離する必要があるか | `reinterpret` |
| Rawと元文 | [#3438](https://github.com/hat47x/sui-sensemaking/issues/3438)、[#3441](https://github.com/hat47x/sui-sensemaking/issues/3441) | 同名別Source、同Source別箇所、版・失効、別Reader再読 | `adopt`候補 |
| 意味成果物 | [ADR-0084](adr/ADR-0084-sensemaking-lifecycle-and-authority-boundary.md)〜[ADR-0086](adr/ADR-0086-sensemaking-artifact-identity-provenance-authority-events.md) | Evidence／仮説／判断／レビューと所有・開示が別か | `reinterpret` |
| 判断の経緯 | [ADR-0099](adr/ADR-0099-card-critique-revision-history.md)、[ADR-0100](adr/ADR-0100-structure-decision-history.md) | 旧理由を消さず再訪する。履歴100件上限は必須か | `reinterpret` |
| Outliner・KJ | [複合UI計画](hybrid_outline_canvas_layout_plan.md)、[#3391](https://github.com/hat47x/sui-sensemaking/issues/3391)、[#3430](https://github.com/hat47x/sui-sensemaking/issues/3430)、[#3431](https://github.com/hat47x/sui-sensemaking/issues/3431) | Tree／島／Linkの区別、Markdown投影の限界 | `reinterpret` |
| AI・製品横断 | [ADR-0111](adr/ADR-0111-meaning-preserving-external-cognition-interface.md)、[ADR-0117](adr/ADR-0117-cross-product-handoff-context-envelope.md) | SessionをDocument扱い、送信・保存・意味受理の資格を再設計 | `reinterpret` |
| 所有と認可 | [ADR-0073](adr/ADR-0073-document-ownership-and-lifecycle-model.md)、[ADR-0076](adr/ADR-0076-collaboration-concurrency-model.md)、[#3422](https://github.com/hat47x/sui-sensemaking/issues/3422)、[#3423](https://github.com/hat47x/sui-sensemaking/issues/3423) | 作成者／所有者、許可、競合、unknown Adapter拒否 | `reinterpret` |
| SafeMode・review | [ADR-0041](adr/ADR-0041-core-value-invariants-single-guard.md)、[ADR-0068](adr/ADR-0068-safemode-enforcement-at-api-boundary.md)、[ADR-0098](adr/ADR-0098-human-authored-review-attestation-and-safemode-island-titles.md) | 未レビュー一律非表示は必要か。権限者への全文表示で十分か | **SafeModeは`reject`方向、AuthZを改めて設計** |
| 提出とレビュー | [ADR-0117](adr/ADR-0117-cross-product-handoff-context-envelope.md)、[ADR-0099](adr/ADR-0099-card-critique-revision-history.md)、[ADR-0100](adr/ADR-0100-structure-decision-history.md) | レビューを知的活動として残す。正式承認は外部制度に委ね、提出SnapshotとArtifact byteを同定できるか | `reinterpret` |
| リポジトリ参照 | [TEI移行パケット](https://github.com/hat47x/tei-platform/blob/main/plan/design/SUI_TEI_MIGRATION_IMPLEMENTATION_PACKET_2026-11.md)、[SUI #3401](https://github.com/hat47x/sui-sensemaking/issues/3401)、[TEI #2497](https://github.com/hat47x/tei-platform/issues/2497) | Repository単位→File→モデルIDへ潜る。TEIの読取専用参照と次期SUIのモデル探索を混同しない | `reinterpret` |
| TEIパイロット | [ADR-0116](adr/ADR-0116-tei-sensemaking-reference-source-and-disclosure.md)、[M0〜M6](https://github.com/hat47x/tei-platform/blob/main/plan/design/SUI_TEI_MIGRATION_TASKS_2026-11.md) | read-only Consumerから新SUIの生成能力へ、何を移すか | `reinterpret` |

新構想から生まれたInbox、Episode、World予約、任意Field、Constellation、組織階層、柔らかな文書統合は、旧実装に存在しないからといって候補から外さない。過去の選択だけで未来を制限しない。

## 6. 蒸留工程：過去のADRを写し取るのではなく選び直す

| 段階 | 作業 | 残すもの |
| --- | --- | --- |
| **D0 原典の確認** | Issue・ADR・PR・Source・Testの当時の対象版と、実装・試験の有無を確認 | URL、SHA、主張の根拠上限 |
| **D1 価値の再発見** | 解こうとした問題と利用者の仕事を元の実装方法から分ける | 新しい価値の記述 |
| **D2 世界観から反証** | 時間・意味・まとまり・任意属性・文書独立性・組織に照らして別解を探す | 不要な複雑さ・見逃した案 |
| **D3 再選定** | `adopt`／`reinterpret`／`reject`／`defer`／`legacy-only`に整理 | 採否の理由、覆す条件 |
| **D4 TEI Fit/Gap** | DSL・Operator・Generator・UI・Reader/Writer・Hostとの接続 | TEIの不足能力と再利用できる部分 |
| **D5 独立Expected** | 正例・反例を小さな受入シナリオへ落とす | 再開後に検証する条件 |
| **D6 次期実装の受理** | TEIの実生成と保存・再読・外部接続で評価 | 新SUIとして選び直した採用記録 |

蒸留の優先順：①一次価値とDocument探索、②Raw・保存・原資料への復帰、③Review・AIセッションと認可（SafeMode再評価を含む）、④Tree・KJ・Graph・時間、⑤Inbox・任意属性・Index・組織、⑥TEI生成のFit/Gap。

古いIssueの状態を一斉に書き換えない。新しく採用した考えは将来構想書と本計画へ追記する。過去の当事者の判断や実測が残ることは、**新しい判断に固執する理由ではなく、よりよく問い直すための材料**である。

## 7. リポジトリ構成の二案

| 観点 | **A：現行sui-sensemaking内で作り替える** | **B：新リポジトリ＋旧SUIをレガシーとして維持** |
| --- | --- | --- |
| Git履歴・Issue・PR | 原典と新構想を同じ場所で参照しやすい | 旧RepoのURL・SHAを保ち、新Repoが必要分を参照 |
| 新設計の独立性 | 旧コード・CI・Accepted判断に引きずられやすい | TEI生成元・新規約を最初から組織しやすい |
| 作業効率 | Repo運営は軽いが古い構造の整理が必要 | Repo運営は増えるが新コードを旧実装から分離 |
| 等価性・移行 | 旧実装をその場で比較しやすい | 参照SHAと必要なFixtureのみ持ち込む |
| 将来の撤退 | 旧・新が同居し境界を明示する必要あり | 旧Repoを保存し、選択的に移植・切戻し可能 |

**暫定的にはBを優先候補**とする。これは旧実装と旧ADRの前提を一括継承せず、新構想をTEI生成中心に置きやすいためである。ただし、**今すぐ新Repoを作る・移植するという決定ではない**。まずTEIの最小縦断実証により、生成元の配置、Reader・Writer、開発者体験、Git履歴の扱いを比較する。Aも合理的な代案として残す。

Aの場合は旧コードを一斉移動させず、生成領域を独立させたうえで整理する。Bの場合は旧Repoを原典として保持し、全Issue・全ADR・全コードの一括コピーを避ける。どちらの場合も、原資料の独立性、移行時の権限、旧データの持出し、切戻しを確認する。

## 8. TEI実用化後の再開ゲート

1. **G0 構想と蒸留**：今できる仕事。長期構想と旧資産の再選定を続ける。旧方式での新機能実装を目的化しない。
2. **G1 TEI能力**：`*.tei.md`からモデル、基本UI、Reader/Writer、生成物を作り、別Processで動作する。TEI Studio Desktopのセルフビルドが進んでいる。旧TEIパイロットのread-only成功をSUI再実装の完了と混同しない。
3. **G2 SUI最小体験**：外部Markdown／Harnessの限定SnapshotをInboxへ入れ、Documentを開く。文章から独立Documentへドリルダウンし、元へ戻り、Markdownへ出力できる。AI OFFでも成立。
4. **G3 意味形成**：Itemの複数OccurrenceとKJ島、保留・異論、複数文書の再構成が、TEI生成UIで動く。T2実利用で価値を検証する。Repositoryの粗い参照から一つのTEIモデル要素へ潜り、改修案のDocumentへ戻れることを[RS0–RS3](sui_repository_source_exploration_vision.md)の一部として確認する。
5. **G4 拡張**：任意Field、Episode、Live Collection、検索・Constellation、セッション分析、組織・社会向け公開を、必要な順に採否判断する。TEIへ改修案を渡す経路や正式文書のExport／外部承認参照は[RS4・RS5](sui_repository_source_exploration_vision.md)の限定実証から始め、完成したEditor／Approval HostをSUIに作らない。

**再開を宣言する条件**は、TEIの基本シナリオで「生成→保存→別Reader再読→画面操作→Markdown書出し」が独立して成立し、日常の設計変更を手書きコードで継ぎ足さずに進められること。加えて、次期SUIがどの権限・公開・レビュー契約を採用するかを、既存ADRのStatusから独立に決めること。

TEIの現行M0〜M6は限定的な移行作業であり、新SUIが完成した根拠にはならない。TEI側の担当Issueを無断で書き換えない。

## 9. 次期SUIで選び直す共通の情報構造（2026-11-23追補）

旧SUIのCard・Island・DocumentV1を汎用的な永続モデルへそのまま拡大しない。まず、「何を記録しているか」「どの場所に表示しているか」「どこから取得したか」「いつの状態か」を、利用者に説明できる形で分ける。新しい共通Schemaや第二の正本を先に作るという意味ではない。

| 観点 | 必要な識別・意味 | 次期SUIで守ること |
| --- | --- | --- |
| **外部Source** | Repository、文書、Harness Session、URL、TEIモデル、実行結果のLocator | URLの登録と本文の取得を混同しない。取得不能でも参照を残せる |
| **情報本体** | Document／Item／Episode、任意Fieldとその定義版 | 本文・観測・仮説・AI生成を混ぜず、型を後付けできる |
| **表示と関係** | Occurrence、Tree、KJの島、Relation、Constellationの候補 | 一つのItemを複数箇所へ置いても本体を複製せず、表示上の距離を意味関係にしない |
| **取得した時点** | Source Revision、Snapshot、取得範囲、完全性、Anchor、現在のアクセス資格 | 一致する本文でも出典・版・取得資格が異なれば区別する |
| **作業中の文脈** | 現在の選択、固定した対象集合、問い、役割、除外項目、送出時点のContext Pack | Focusの移動でAIの対象を変えない。固定対象も現在性とGrantは再確認する |
| **作用と成果** | 提案、編集、正式な保存、生成物、外部受領、レビュー記録、承認への参照 | プレビュー・書き込み成功・意味受理・配備・正式承認を同一視しない |

「Event」「Task」「Action」も、出来事の記録、検討する課題、これから実行する処理を表す**役割候補**として扱う。SUIでEventを記録したことから、TEIの業務Operationが実行されたという意味は生じない。必要ならItem／Document／Relationと属性でまず表し、利用価値が確認できた後に専門型を採否判断する。

### 見えている対象と、作業を依頼する対象を分ける

TEIの[固定対象・文脈棚構想](https://github.com/hat47x/tei-platform/blob/main/plan/design/GUI_CUI_PINNED_CONTEXT_WORKBENCH_2026-11.md)から、SUIにも取り入れたいのは「PinというUIの形」そのものではなく、**問いと対象を保持したまま別のビューやHarnessへ進めること**である。

例えばConstellation上でRepository Aの要件、Repository Bの同じ名前のモデル、過去の自分のメモを選び、「相違を調べる」という問いとともに固定する。画面を移動しても選んだ参照を保持するが、Sourceが更新されたり開示資格が失効したりした場合は、現在の資料として無断再束縛しない。

動的な検索結果を固定したつもりで、後から増えた非公開資料をAIへ送ることも認めない。AI送出時には**その時点で実際に解決・開示された対象集合**をContext Packへ固定する。SourceのRevision、取得の不完全さ、引用・除外箇所を見せ、結果の適用時に保存先を再確認する。

この動きはSUIのInbox、ライフログ、Document Reader、KJキャンバス、Constellationで共通になる。アプリごとに第二のSession管理基盤を作らず、GUI・CLI・MCP／Harnessが同じ意味の参照操作を利用できるかをTEI側と照合する。

## 10. TEIの型・Context・生成UIへつなぐ境界

TEIではX-TEA由来のDataとFunctionの間にContextが入り、対象・用途に応じてUIを構成する。次期SUIでも、この考え方を生かす。

- SUIの基本ビューはInbox、Document Reader、アウトライン／マインドマップ、KJキャンバス、検索／Constellation等の**探索用Projection**。これらのためだけに業務画面の固定的な機能タイプを増やさない。
- SUIが後から付けたFieldを、必要に応じてTEIの型付きData、Context、表示・入力・集計の機能へ結び付ける。**SUIの自由なタグ・観測値をそのままTEIの受理済み業務意味へ昇格させない**。
- TEIの標準データ構造から生成できる一覧、表、フォーム等は宣言的なUIとGeneratorを利用する。AIは利用者の目的とモデルを基にUI定義や操作候補を生成できるが、生成案の見た目を実保存・業務実行の証拠としない。
- Markdown、Graphviz、表、括弧なしClojure風記法などの表層表現は、保存元の表現を尊重し、標準データ・意味候補への変換と逆投影の損失を明示する。特定構文をSUI共通の必須言語にはしない。
- SUIの思考キャンバスからTEIへ渡すのは、対象となるSource／Model ID、観測版、変更意図と候補、根拠・未解決事項である。TEIの正式Writer、Shared Acceptance、Targetの生成・実配備はそれぞれのOwnerが行う。

参照するTEIの原典は、[Everything is Dataの表層構文と標準データの境界](https://github.com/hat47x/tei-platform/blob/main/plan/design/EVERYTHING_DATA_SYNTAX_NORMAL_FORM_EQUIVALENCE_2026-11.md)、[Semantic ContextとActionの提示／実行の分離](https://github.com/hat47x/tei-platform/blob/main/plan/design/SEMANTIC_CONTEXT_ACTION_AFFORDANCE_2026-11.md)、[複数Contextの編集・保存境界](https://github.com/hat47x/tei-platform/blob/main/plan/design/FUNCTION_CONTEXT_EDIT_SESSION_SAVE_BOUNDARY_2026-11.md)。いずれも本文の設計候補や限定試験を、次期SUIの正式ABI採用と読み替えない。

## 11. TEI実用化の判定をSUIの再開ゲートへ接続する

G1で必要なのは、TEIのPoCが動くという説明だけではない。SUIを構築する上で最小限の**定義→生成→実際の保存→別経路からの再読→画面上の利用→再生成**を、手書きのTypeScript／Pythonの追加なしで行えることである。

| 証拠段階 | 実証すること | その段階では主張しないこと |
| --- | --- | --- |
| **E0** | TEIのモデル／`*.tei.md`が解析・検証できる | UIが生成された、実保存できた |
| **E1** | 生成したUIで一つの属性やDocumentが表示できる | Writerが正式保存した |
| **E2** | 権限付きWriterが一つの値を保存し、別Reader・別Processで再読できる | 外部の業務意味が受理された |
| **E3** | SUIの一件のInbox登録→Document→原資料復帰→Markdown ExportをTEI生成物で完走する | KJ／Constellation全体が完成した |
| **E4** | TreeとKJの配置、Pinnedな対象、Context Pack、AI OFFの操作が同一モデル上で成立する | 生成UIの価値が実利用で証明された |
| **E5** | 実務での調査・改修作業が旧方式や既存ツールに対して有効と確認できる | 全分野への一般化、正式承認制度の内蔵 |

G2以降は「旧SUIの全機能を移植したか」ではなく、E3のような一つの**小さく実用的な情報の往復**から判定する。TEI Studio Desktopのセルフビルドは依然として重要な前提であるが、その進捗だけでSUI再開を宣言しない。TEIなしで生成物を実行・再ビルド・通常保守できるという独立性も、別の検収項目として残す。

最初のSUI題材は、公開できる小規模なTEI Repositoryと二つの独立したメモを対象とする。粗いRepositoryリンク、固定した特定コミット、Documentの一節、TEI Data/Function／Contextの読み取り投影を確認したうえで、KJ上で「改修の問い」を作る。実変更や承認まで一度に完成させることは要求しない。

## 12. 蒸留を実際の再開計画に変えるための記録単位

旧SUIのADRやIssueを追加の巨大な管理台帳へコピーしない。検討した原典を、新構想の該当箇所にリンクし、**課題／当時の解／新しい見方／選び直した結論／否定する反例／実装ゲート**だけを残す。

| 原典にある解 | 新SUIでの読み直し | 最初に反証すること |
| --- | --- | --- |
| SafeModeの未レビュー遮蔽（ADR-0041／0068／0098） | 旧製品の保護策。次期版ではAuthZと外部提供権限を基本にし、レビューは文書の履歴へ | 正当な権限者が未レビュー本文を読める一方、権限外には索引・件数からも漏れない |
| `human_reviewed`二値状態（ADR-0098） | 個人AIレビュー、本人による確認、組織承認の違いを表す履歴／Relation | AIレビューを受けただけで本人確認済みや正式承認にならない |
| DocumentV1のカード・島・Edge（ADR-0058） | 次期のItem／Occurrence／Relation／Episodeモデルへの観測材料 | 同名別ID、同一Item多配置、Tree／KJ／Graphが衝突しない |
| TEI向けread-only参照（ADR-0116／TEI M0〜M6） | 外部Source ReaderとDisclosureの先例。次期SUI自体のWriter契約ではない | 成功した参照をSourceの正式編集・意味受理とみなさない |
| 既存Handoff票（ADR-0117） | 一時的な参照と送受領範囲を束ねる先例。共有の永続Session型ではない | 受渡しができても相手の保存、最新版照合、外部Effectを自動認定しない |
| Tree／KJ複合UI計画（HC-01〜17） | 独立したProjection間で同じ情報へ戻る操作を重視。UIはTEI生成経路から比較 | KJ座標・親子・意味Relationを自動同期させない |

この表は次期SUIの最終採択ではなく、第6節のD0〜D6で最初に検証する仮説である。旧原典に含まれる具体的な版・反例は残し、過去のAcceptedを自動的な採否理由にしない。

## 13. 直近のTEI研究から蒸留する設計原則（2026-11-29）

11月26〜29日のTEIのLANSA／X-TEA／Rmenu比較、既存Java／C#への導入、Studio、標準データ構造、SmartDBの検討から、次期SUIに関係する論点を以下へ絞る。**各比較で得た設計候補を、既に製品として動く契約とみなさない。** TEI側のOwnerと採用状況、独立した実行証拠を確認して進める。

| TEI側で深まった観点 | SUIへ取り入れる意味 | 今は採用しない前提 |
| --- | --- | --- |
| **Everything is Data／構造と表現の分離**（[TEI #2619](https://github.com/hat47x/tei-platform/issues/2619)、[#2497](https://github.com/hat47x/tei-platform/issues/2497)） | Document、Item、Occurrence、Relation、時間、Field等を意味を持つ構造として扱い、Markdown／表／Tree／Graph／Canvasを目的別の表現とする。原文・配置・順序の損失を明示する | すべてを一つの万能Graph正本へ収納する、表現型間の完全可逆を保証する |
| **型付きData／Domain Type／Context**（[TEI #2619](https://github.com/hat47x/tei-platform/issues/2619)） | 任意属性に利用者が必要な型・単位・値域・適用対象を後付けする。専門的な意味が必要な場合はTEIのドメイン型・型付き関係へ写像する | 自由なタグ・個人的な評価をTEIの受理済み業務意味へ自動昇格する |
| **意図的な密結合と拡張の連続性**（[TEI #4191](https://github.com/hat47x/tei-platform/issues/4191)） | ふだんの記録は短い標準操作で済ませる。専門処理は標準Recipe→Query／Derived Dataset→Native SQL→個別Operator／既存コードへ必要に応じ拡張する | すべてをSUI内のプラグインで独自実装する、全要件へ冗長な抽象層を強制する |
| **案件ごとの構成選択とプリセット**（[TEI #2619](https://github.com/hat47x/tei-platform/issues/2619)） | SUIのプロジェクトごとに、ローカル文書、Git、外部データ、SmartDB、既存Host等の接続方式を選ぶ。生成AIは制約と証拠から変更案を提示できる | 「唯一の最適アーキテクチャ」をAIが自動決定したとみなす、プリセットを固定構造にする |
| **意味IDと多言語表示の分離**（[TEI #1551](https://github.com/hat47x/tei-platform/issues/1551)） | SUI標準概念のローカル言語表示、ユーザー定義の項目名、生成アプリ側のリソースを区別する | 表示言語の変更でSource ID、Field ID、業務意味や利用者の原記録を書き換える |
| **実Source編集と生成UIの接続**（[TEI #4583](https://github.com/hat47x/tei-platform/issues/4583)） | Readerで対象・版・参照元を解決した後に、生成UIから変更候補を作り、正式Writerの保存・再読・再生成を一巡させる | Go/TSの一部生成・Windows Referenceの成功だけで、製品版SUIの再構築準備完了とする |

### 13.1 普段の軽い記録と、特殊な処理を同じ製品体験へつなぐ

SUIは、何かを思いついたときにInboxへ一行保存できることから始める。タグ、URL、File、Harness Session、Repositoryは、まず独立した外部Sourceへの**軽い参照**で十分な場合が多い。利用者が「どのデータベースProviderで保存するか」を選ばなければ日記を書けない設計にはしない。

必要になったときにだけ、次の段階へ進む。

1. **SUI標準**：Markdown、URL、自由な記録、タグ、リンク、閲覧、簡単なField、Export。
2. **宣言的な拡張**：属性の型・尺度・条件・一覧・入力フォーム・検索のTEI生成。構造を意味ある単位で接続し、単純なプリミティブ値の機械的な一致を正しいMappingとはしない。
3. **分野固有の処理**：Data Provider、SmartDB、Query／Derived Dataset、必要なNative SQL、独自Operatorや既存Java/C#処理を、型付きの境界で利用。実行・トランザクション・結果はSUIではなくProvider／Host側で確認する。
4. **別製品で完結する仕事**：編集・組版はSHO、業務アプリケーションや特殊処理はTEI、長期の外部ストレージや統合データサービスは必要になればKON等へ委譲する。SUIが重複するHost・DB・文書編集機能を持たない。

ここでいうSmartDBはTEI側が検討するモデル駆動のData操作能力であり、SUIの記録を無条件に移し替える中央データベースの名称ではない。既存SQLや専門コードを許すのは、標準Recipeで表現しきれない要求を失わないためであって、SUIの探索画面から無制限にSQLを実行させるためではない。

Rmenu／LANSA／X-TEAの比較は、標準処理による定義の簡潔さと、複雑な検索・保存フック・個別処理を同時に成立させるための材料とする。Rmenuの実コードに見られる手書きSQLやフックの件数だけでは、TEIがその振る舞いを置換できる根拠にならない。受理対象の粒度、Queryの集合・時点、保存前後の副作用、実DB Receiptを別々に比較する。

### 13.2 構成をAIが提案しても、導入・変更を自動的に保証しない

プリセットは入口として用意するが、実際の案件では既存Document、ローカルファイル、Git、既存DB／API、認証基盤、Java／C#プロジェクトの制約が異なる。TEIの生成AIは、要件・既存資産・変更可能範囲・運用制約に応じて、標準構成から必要な部分だけを差し替える**候補**を提示する。

提案時には、少なくとも「採用理由、必要なCapability／Provider、元データの正本、運用負担、移行手数、未検証の条件」を説明できるようにする。AIが適切な構成を選べるかどうかは、簡易なMarkdown中心のSUIと、外部SQL・既存コードを含む複雑なSUIの同一操作を比較して判断する。SUIで新しい万能設定エンジンを構築しない。

多言語表示も同様に、標準概念の翻訳・案件ごとの論理名・生成した業務アプリの言語リソースを分けて扱う。検索用の別言語ラベルやAIの翻訳候補が元の内容や意味IDを置き換えたことにはしない。

## 14. 再開を決める二つの小さな比較と、リポジトリ構成の判定

前掲のG1〜G4とE0〜E5の証拠段階は維持する。そのうえで、**旧SUIを保管して新Repoを設ける案（B）を優先候補にしながら、案Aと最小の実作業で比較する**。現時点で新Repoを作ること自体は決定しない。

| 比較 | 案A：既存SUI Repo内で再構成 | 案B：新RepoでTEI生成版を構築 |
| --- | --- | --- |
| Sourceと来歴 | 旧Issue／ADR／Sourceと同じRepoから参照する | 旧RepoのURL・commitを原典として保持し、必要な要件だけ選んで持ち込む |
| TEI定義 | 旧コードと混在しない新しい領域へ配置 | TEIの定義、テスト、生成先を最初から別の構成で配置 |
| 逆参照 | 旧実装との差分を同じGit履歴で追える | 旧版の特定版・Fixtureへ明示的な相互リンクを持つ |
| 独立性 | 旧CI／依存／SafeMode由来の制約を回避できるか検証 | 旧コード・ADRを自動継承せずに成立するか検証 |
| 最終判断 | 生成・更新・Export・再読・一件の変更を手作業なしに完走しやすいか | 同じ操作で、知見移行・保守・再現の負担を減らせるか |

**比較する小さな同一作業**：公開Git Repositoryを一件リンクし、TEIの型付き要素と個人メモを同じ問いの下で参照する。一つのFieldを追加し、TEIで生成した画面から保存し、別Readerで再読し、Markdownへ書き出す。版移動とProvider取得不能を一度ずつ起こし、元Sourceへ戻れるかを確かめる。

A／Bの選択基準は、変更した定義の数、手書きコードの追加量、旧Assetの取り込み手数、Sourceへの復帰率、再生成の再現性、保存の正確さ、AI OFFでの操作、利用者が発見した関係の価値である。比較が可能になるまでは、両案を並行実装しない。**先に必要なのは、TEIで一つの実際の保存と再読が成立すること**である。

TEI側では[#4583](https://github.com/hat47x/tei-platform/issues/4583)のWindows Desktop／Source編集・再生成、[#4191](https://github.com/hat47x/tei-platform/issues/4191)の既存資産を残す導入方式、[#2619](https://github.com/hat47x/tei-platform/issues/2619)の構造・表現・Recipe統合を参照する。これらのIssueにある現在の実証範囲を随時確認し、SUI側で二重に実装計画を管理しない。

### 14.1 蒸留結果の残し方

[既存Issue #3401](https://github.com/hat47x/sui-sensemaking/issues/3401)は、異種情報と時間・関係・判断を扱う長期構想の入口として継続利用する。本書と上位将来構想を設計・検証条件の参照先とし、同じ内容のIssueや第二の横断バックログを増やさない。

古いIssueやADRごとの結論は、当時の対象、証拠、解決しようとした問題を区別する。**次期SUIの採否は、実利用とTEIの実証から新たに決める**。SafeModeの一律遮蔽は廃止方向、レビューは個人のAIレビューも含む情報活動、組織承認は外部制度、Exportは基本能力という方針は維持する。

## 15. 2026年11月30日の横断照合：Repository・TEI・SHOを一つの作業に結ぶ

直近のTEI・SHO各レーンの更新を、次期SUIの再開計画に関係する**実証の境界**で読み直す。以下は2026-11-30時点で参照できたIssue・PR・mainと、各レーンの報告を照合したもの。前節までの長期構想を撤回するものではなく、実証済み範囲だけを次の設計候補の根拠にする。

| 直近の原典 | 実証・確認できた範囲 | 次期SUIへ蒸留すること | 未証明の範囲 |
| --- | --- | --- | --- |
| [TEI #4583](https://github.com/hat47x/tei-platform/issues/4583)、[PR #6201](https://github.com/hat47x/tei-platform/pull/6201) | Sourceを再読する条件付きInspector、原byteが同じでもSource位置やSnapshotが変わるケースの拒否が実装・試験された | Repository／TEIモデル要素のPinと「現在の編集対象」を分け、Source位置・版・取得世代を再照合する | 製品Wailsの正式Writer、Grant、Shared Acceptance、Stage1→Stage2実再入の全経路 |
| [SHO PR #54](https://github.com/hat47x/sho-composer/pull/54)、[SHO #19](https://github.com/hat47x/sho-composer/issues/19) | Linux上の実VS Code Extension Hostで、文書選択のbasis、dirty／複数選択／旧診断拒否、Undo、SHO明示保存と独立再読の限定実証が進展。実TEI Readerとの一セル編集候補も限定試験 | SUIの探索からSHOの原文編集へ渡す際、選択・文書版・原byte・局所編集・元Sourceの帰属を明示する | TEI正式Source受理、未保存原文との自動同期、Windows実Host、IME、人間レビューの実施 |
| [TEI #4359](https://github.com/hat47x/tei-platform/issues/4359)、[TEI main](https://github.com/hat47x/tei-platform) | DSL拡充は正式採用前の設計だが、Queryの列追加、型付き規則の入力照合、暦日列の読取り等の限定変更が進んだ | SUIの属性やTimelineを専門的なQueryへ展開するとき、入力の型・対応する列・欠測・対象粒度・実Rowsetを明示する | 新DSLの全面採用、一般化した生成UI、任意Providerの書込み・実Commit |
| [TEI #6105](https://github.com/hat47x/tei-platform/issues/6105) | tools利用・成熟度の棚卸し計画と、依存関係索引の限定的な試作が進んだ | SUIのGit Repository情報源では「ファイルがある」「参照が観測できた」「実際に利用された」「業務上意味がある」を別の関係・証拠として扱う | 依存の全範囲、未利用判定、CI・外部Consumer・実効果の完全追跡 |
| [TEI #2619](https://github.com/hat47x/tei-platform/issues/2619)、LANSA／Rmenuの設計様式研究 | Data／Function／Context、Query／Provider、意味Roleと表示・生成方式の分離が設計として深まった | 記録のFieldや関係を、必要な場合にだけ意味のある型・UI・Operatorへ映す。自由記述を強制的に業務モデル化しない | X-TEA／LANSA／Rmenuの複雑な実業務処理を、全件TEIで再現できたという同値性 |

### 15.1 同じ対象を「Source・意味・表示・編集」の四層で扱う

SUIのCanvasで一つのTEIモデル要素を選んだとしても、次の四つは同じ情報とは限らない。

1. **Source層**：Git Repository URL、Branch、Commit、実Source file／raw byte／位置、Source Indexの取得版・範囲と資格。
2. **意味層**：TEIのStable Subject／Model Revision／Data・Function・Context・Relation。意味IDが同じであっても実Sourceの現在性を保証しない。
3. **表示層**：SUIのOccurrence、Constellation上の位置、Inspectorで見える候補、言語表示、選択・Pin。表示の変更だけではSourceや意味の正本を変更しない。
4. **編集層**：SHOのローカル文書編集とTEIの型付き変更Intent、Preview、明示的な受理、正式Writer、別Readerによる確認。提案が届いたことは保存や実効果ではない。

**情報の持続的な接続は、これらを無理に一つのIDや巨大なSnapshotへ畳み込むことではない。** 必要な場所で安定識別子、Source位置、Revision、出典、表示元、取得範囲、相互の対応根拠を保持し、未確認の対応は未確認と示せることにある。

特に、TEI #4583で原byteが変わらなくてもSourceの場所が変わる例が確認されている。旧Inspectorの応答が同じに見えることと、現在の編集対象が同一であることを混同しない。SUIの検索・類似性、SHOの選択範囲、TEIの正式なSource変更は、それぞれ異なる現在性確認を要する。

### 15.2 リポジトリ全体の索引は、利用関係の証拠まで段階化する

[Repositoryを情報源とする構想](sui_repository_source_exploration_vision.md)では、Repository全体のリンクから入れることを維持する。必要になった部分だけ以下の関係を表示・探索する。

| 関係の候補 | SUIでの意味 | 注意点 |
| --- | --- | --- |
| `contains` | Repository／Directory／File／Sectionの内包 | この関係だけでは全文を取得したことにならない |
| `imports`・`invokes` | 静的に観測できた依存や呼出し | 動的呼出し・未解析言語・外部呼出しはunknownのまま |
| `test-selects`・`path-triggers` | テスト・CIが参照する候補 | 設定上の参照は実行成功・必要なテストの実施証拠ではない |
| `embeds`・`documents` | 生成・埋込み・文書化による参照 | 原資料の全文や最新性の保証ではない |
| `historical-pin`・`external-consumer` | 固定版または外部利用との関係 | 現在の稼働・現在の権限・実配備と同一ではない |
| `similar-to`・`possibly-derived-from` | 文書の類似や派生の候補 | 独立した原典を自動統合・同一視しない |

関係名は探索用の**暫定語彙**であり、TEI側の依存台帳をSUIの新しいCanonical Ontologyとして採用するものではない。索引を作っても、元リポジトリの編集・削除・集約に対する権限は増えない。

TEI #6105が示す「参照未検出は未使用の証拠ではない」という原則は、SUIのライフログや既存文書にも当てはまる。関連リンクが見つからないことと、当該情報に価値がないことは同じではない。

**新しい実装候補との対応**：[TEI PR #6364](https://github.com/hat47x/tei-platform/pull/6364)（2026-11-30時点で未マージ）は、Ruleの宣言済み直接Readを型付きで抽出し、既存Source IndexのRule定義位置に結び付ける方向へ進んでいる。ただし、Ruleの入力個々のSource Span、Query／Native SQL内部の隠れた依存、実DB Read、Grant、完全な影響閉包までは確認していない。次期SUIでは**宣言された直接依存／解析した部分依存／未解析領域／実Read証拠**を区別し、未解析を「依存なし」に変換しない。

再開時の最小比較では、(1)一RuleのAttribute参照とLiteralを別々に表示する、(2)Ruleの定義位置へ戻るが入力Spanは推測しない、(3)SQLの`EXISTS`や返却列以外への依存をunknownとして残す、(4)Source改訂後に旧依存候補の再資格化を求める、という負例を確認する。解析器や依存台帳はTEI／Source Provider側の責務とし、SUIは取得範囲と出典を伴う探索用Projectionに徹する。

### 15.3 個人のメモからシステム改修までを、一つの最小作業で検証する

既存のRS0〜RS5、G0〜G4、E0〜E5は維持し、別の進捗台帳は作らない。次の一連の操作を同じSource・同じ問いの下で実施できたかを、段階別に判定する。

| 確認点 | 利用者の操作 | 合格するための独立した観測 |
| --- | --- | --- |
| **接続** | 一件のGit RepositoryをInboxへ貼り付け、メモを保存 | URLと元ファイルの参照、Scope、未取得／取得済みが別Readerでも分かる |
| **探索** | 要件・型付きData・Ruleの直接Read・関連テストの一部へ潜り、KJ・Constellationで並べる | 明示Relation／宣言済み直接Read／Git由来の依存／推測候補と未解析領域が混ざらず表示され、RuleのSource定義位置へ戻れる |
| **着想** | メモから一つの改修案を作り、AI／人のレビューをリンクする | 元メモとSession・候補と受理結果、PinしたSource版が追跡できる |
| **編集候補** | 対象文書の一箇所をSHOまたはTEIの編集画面で変更候補にする | 実文書選択・Source位置・版・byteと、提案内容の対応を照合する。旧版は拒否 |
| **正式保存** | 権限のあるWriterで特定版へ一件反映する | 受理操作と実Writer結果、別Readerでの再読。編集画面の可視差だけでは合格しない |
| **成果物** | 特定版をMarkdownへExportし、外部の文書管理先と関連付ける | Exportした実byte・対象Revision・公開範囲・受領結果を区別し、正式承認は外部で行う |

初回の成功は「すべてのSourceで同じことができる」ではない。一つの小さなRepositoryと一つの対象を、利用者が理解できる操作で、別Processにまたがって再現できることから始める。

**新たな再開判断**：TEIの型付きQueryが一件読めたこと、SHOがローカル文書を編集できたこと、Sourceの旧Snapshotを拒否できたことは、それぞれ意味のある成果だが、**三つを別セッションから並べて新SUIの正式な保存経路が通ったとは認定しない**。同一の実行試行でWriter／Reader／Exportの対応を確かめたときに初めて、その段階の受入とする。

### 15.4 旧ADR／Issueからの蒸留を継続する

次期SUIの基準は「現行Issueを閉じた数」ではなく、情報を失わず、根拠へ戻れ、必要な機能をTEIで再構築でき、利用者が実際に新しい関係を見つけられることに置く。

- 旧ADRの`Accepted`は当時の判断の記録として残し、新SUIでは価値・反例・設計負担を比較して再選定する。
- SafeModeの一律遮蔽は廃止方向を維持。代わりに**閲覧資格、外部AI送信、公開**を用途ごとに判定し、レビュー・正式承認は別の情報とする。
- SHA一致は出典・位置・意味・公開権限の一致ではなく、単なるContent一致にとどまり得る。
- 情報のコピーや別Repoでの独立した改修を許し、同一性や派生が未確定なら候補を残す。独立した文書を無理に統合しない。
- SUIのTypeScript/Python中心の機能追加凍結は維持。SHOやTEI側で部分実証が進んでも、SUIの旧方式の新機能開発を再開しない。

### 15.5 最小の越境受入票：情報を渡しただけで完了扱いしない

[SHO PR #54](https://github.com/hat47x/sho-composer/pull/54)の現行コミット`3dda32a2dcd8502d17fe57183ff9a04699cb8cd9`には、実TEI CLI・実SHO CLIを同一試行で呼ぶ合成テストを含む9本のWorkflowがあり、2026-11-30時点でいずれもsuccessを確認できた。これは**実プロセス同士の限定的な受渡しと検査が進んだ**という証拠であって、SUIから正式TEI Writerまでつながったこと、実Windows上のTEI Studio Writer、人が意味を受理したことを証明しない。

次期SUIの試験では、別々のログを後から寄せ集めるのではなく、一件の問いから始まる同一試行の中で**何を観測し、何を渡し、何が本当に反映されたか**を記録する。以下は**検証用の記録項目**であり、新しい共通Envelope／保存Schema／横断正本の採用ではない。

| 検証境界 | 受渡しと記録の最小条件 | 必ず区別する結果 |
| --- | --- | --- |
| **SUIでの選択** | Source URL、許可されたScope、取得状態、固定Ref／観測Revision、選択したItem・モデル要素、問い | Canvas上の表示とSource正本。Pinと外部送信許可 |
| **SUI→Harness／SHO** | 明示的に選んだ引用・元資料へ戻る位置、対象版、開示可能な範囲、生成候補 | 送出と相手側の実受領。AIの推測と原文 |
| **SHO編集候補** | Editor URI／document version、selection range、原文byte・候補Patch、dirty／closed／stale | 実エディタ選択と保存対象。元文が未保存なら自動保存しない |
| **SHO→TEI** | TEI意味ID、Source位置／元byte／Snapshot、変更意図、期待する差分、Providerが実際に受けた入力 | Preview候補と正式Writerの実受理。選択位置とWriter Grant |
| **TEI保存と検証** | 現在Grant、正式Accept／Operation ID、適用結果、別Processからの再読、Source Revision | 結果不明と失敗／成功、生成・保存と業務的意味受理 |
| **SUIへの帰還・Export** | 新しい版のSource Locator、出力byte・形式・生成器版・選択範囲、外部保管先への参照 | Export成功と外部の実受領・正式承認 |

不可欠な負例は、**同じ原byteの別Source位置**、別のDocumentへの選択切替、Source改訂後の旧候補、AIへ送出した後のGrant失効、非公開情報を含むExport、TEI Writerが`unsupported`を返す場合である。どこで停止したのかを明らかにし、異なる資格の成功を自動補完しない。

### 15.6 自己記述・表示項目と、実際の応答を突き合わせる

[TEI PR #6357](https://github.com/hat47x/tei-platform/pull/6357)では、CLIの型宣言だけを読んで応答を想像すると、wrapperの項目や省略される項目を見落とすという問題に対して、**実際にCLIを動かし、返ってきたJSONキーと自己記述を双方向に比較する検査**を追加した。これはSUIの外部SourceやTEI連携の表示項目にも直接関わる。

次期SUIで受け取った`Document`や`Data`のフィールド、型、属性候補を表示する際、形式上のSchemaがあることだけで実データの網羅性を保証しない。**実際のProvider応答に存在する値、宣言上の必須・省略可能、現在の取得範囲、未知・未取得・欠測**を区別し、表示上の空欄を自動的にゼロ・空文字・未使用として扱わない。

最初の代表Fixtureでは、属性名を一つ追加した場合に、(a)型・自己記述にある、(b)実際の結果に存在する、(c)実Writer／別Readerが一致する、(d)Exportに必要な値が残る、の四つを分けて確認する。四条件の全PASSを、外部Sourceすべての完全対応へ一般化しない。

## 16. 二つの価値を独立に検証し、TEIへの依存を必要な地点だけに置く（2026-11-30追補）

[Issue #3401](https://github.com/hat47x/sui-sensemaking/issues/3401)が扱う高度な情報統合は、旧SUIで重視してきた意味形成とは並立する利用価値である。さらに、利用者が根拠を確かめ、異論や別解を維持し、AIに判断を委ね切らないことは両者を横断する**判断の自律性**に当たる。これらを、旧[ADR-0089](adr/ADR-0089-product-value-canon.md)の当時の一つの価値順序へ無条件に従属させない。

| 価値の軸 | 小さな利用体験 | TEI実用化前に蒸留できること | 次期SUIとして判定すること |
| --- | --- | --- | --- |
| **SUI-V：意味形成** | 文書・記憶・問いから、予期していなかった関係を見つけ、異論を残す | 旧KJ・Treeの負例、原文復帰、複数解釈、少数意見、AI OFFの観測条件 | 実利用で意味の発見・説明・再訪が既存の手作業より改善するか |
| **SUI-I：情報統合** | Git Repositoryや既存文書を丸ごとリンクし、要件・Source・時間・関係へ段階的に潜る | Source種別、可動／固定参照、同定候補、部分取得・未知、アクセス権、Source失効のFixture | 複数Sourceから必要な情報をより少ない手間で発見し、出典へ正しく戻れるか |
| **横断：判断の自律性** | AI候補を採否・保留し、異なる説明を比較し、提出版を固定して外部へ渡す | Reviewと正式承認の分離、Export損失、現行Grant、未採用案と理由の保持 | 意思決定の根拠・異論・未確認事項を人が検査できるか |

### 16.1 一列の実装ゲートと、価値の独立した証拠を混同しない

前掲G0〜G4／E0〜E5は**TEI生成版として正式な保存・再読を成立させるための技術的な順序**であり、SUI-VとSUI-Iの研究を一律に直列化する趣旨ではない。

- **読み取りだけで測れる価値**：Repositoryへのリンク、外部文書の検索、原文への復帰、類似性候補、同一Itemの複数配置などは、正式Writerの実証を待たずに、旧Source・独立したFixture・人手の比較で価値仮説を評価できる。
- **保存を伴う能力の受入**：新SUIに「保存できる」「再開できる」と主張するには、TEI生成UIまたは正式Writer→別Readerによる一件の実往復が必要。検索結果を表示できただけでは合格にしない。
- **外部Effectを伴う能力の受入**：TEIへのモデル変更、既存業務システムへの書込み・公開、SHOの正式編集、配備は、それぞれのProvider／Hostでの実受領・適用を別途検収する。読み取り価値の初期成功をその代わりに使わない。
- **実利用価値の受入**：作業完了数や索引件数ではなく、元資料へ戻って判断を改められたか、新しい関係を発見できたか、少ない手間で比較できたかを観察する。合成AI役割演技や単なるCI PASSを実利用T2に昇格しない。

同じ題材を**対照A：既存ツールと手動リンク／メモ、候補B：Source参照・検索の一部、候補C：TEI生成のビューと保存を伴う次期SUI**で比較する。Bの探索価値にCの実装が不要なら、Cを機能完成の前提にしない。Cが必要な用途では技術ゲートを省略しない。研究の並行性と製品実装の受理順序を分ける。

比較時には、同じ「この変更はどこへ影響するか」という問いを扱い、**元資料に戻って確認できた参照数、未確認の依存を正しく残せたか、不要な探索や誤った断定がどれだけあったか、異論・別解を残せたか**を観察する。単純な表示件数・星の数・索引の要素数は価値の代用品にしない。被験者・利用場面・試行回数を記録し、合成Fixtureによる検査を実利用価値の証拠と混同しない。

### 16.2 型付きモデルでも失われる意味を、SUIの負例に取り込む

TEIの[三要素モデル自己記述の調査 #6113](https://github.com/hat47x/tei-platform/issues/6113)では、実CLIによる調査で、既存の型・バリデーション・派生表の間に次のような差異が見つかった。これらは**調査時点の未解決事項**であり、その全てが現行mainで修正済みという主張ではない。TEI [PR #6357](https://github.com/hat47x/tei-platform/pull/6357)の実応答キー照合が加わっても、入力の意味保持やGraphの同一性が自動で保証されるわけではない。

| 観測された問題 | SUIで起こり得る失敗 | 将来の独立Expected |
| --- | --- | --- |
| 未知の入力項目が無警告で落ち、異なる入力が同じfingerprintとなり得る | SUIの任意Field・Source位置・Presenceが失われたのに「同一の内容」と表示される | 受け付けない値は拒否か明示Loss。未記載と未知・部分取得を同一視しない |
| Relation IDが派生表へ残らない | 同名二ノード＋平行有向辺を表示から元のRelationへ戻せない | Relation ID・向き・多重性・出典の復帰、同じ値の平行辺の区別 |
| \`unusedData\`と依存解析で「使用」の範囲が異なる | Repository上で依存先のDataを「使われていない」と断定する | 参照未検出／静的参照／実行観測／意味上の必要性を別々に表示 |
| 値域やschemaVersionの未検証 | 語彙外の型・未知の版を既知の正式モデルとして受け入れる | 未知版や未認識Roleは明示的にunknown／unsupported、黙った正式受理なし |
| Functionのない人手の業務活動を「不足」と扱う | 個人のレビュー・手動判断・外部承認をFunction漏れと誤診する | 人手活動・観測・判断は業務Functionの自動実行と独立して正当に表せる |

これらの負例は、TEIのモデルをSUIへ**読取Projectionとして**表示する際の比較条件であり、SUIが独自の三要素Parser・Validation Engineを作る理由ではない。正式な修正と語彙受理はTEI側のOwnerで行い、SUIでは不明・Loss・未対応を正確に見せる。

検証の実行自体についても、[TEI PR #6360](https://github.com/hat47x/tei-platform/pull/6360)が示した「テスト名の接頭辞に一致する試験が無くても、テストコマンドが正常終了する場合がある」という負例を採録する。SUIの将来のCIでは、**指定した試験が対象パッケージで実際に選択されたこと**、実行結果、SKIPの有無、独立Expectedを別々に確認する。緑色のWorkflowや0件のエラーだけから、当該SUI機能を検証したと主張しない。

### 16.3 旧実装の凍結と、将来生成物の独立性

現在のTypeScript／Python中心の旧SUIは、そのまま歴史・対照・負例のSourceとして保持する。最小縦断の題材には小規模な公開可能Repositoryと二つのメモを使い、**古いSUIの全機能を移すことを再開条件にしない**。

次期SUIをTEIで再構築する目的は、単にコードを自動出力することではない。SUIの利用者にとって、生成物が通常のアプリケーションとして動き、保存データを取り出せ、開発者にとって、TEIなしでも外部Hostの通常手段で生成済み成果物を動かし、ビルド・保守できることが望ましい。TEI Studioのセルフビルドと**生成アプリ自身の独立運用**は別の確認事項である。

ただし、既存のTEI生成物にTEI内部パッケージやビルド時の外部工程の依存が残る場合、その依存を可視化し、独立性が成立したと主張しない。Repo案A／Bの比較では、旧実装の継承量だけでなく、**生成された成果物がどこまで独立しているか、Source→生成器→実Artifact→実行時の依存をどこまで再現できるか**も評価に含める。

## 17. 外部Providerの能力と、編集可能な情報の境界を蒸留する（2026-11-30追補）

SUIの情報統合では、Repository、Markdown、Web、DB、AIセッションのどれも、**接続しただけでは同じ種類の読取・操作が保証されない**。TEIの[SmartDB一般化 #2622](https://github.com/hat47x/tei-platform/issues/2622)、[View変更の型付き逆写像 #2500](https://github.com/hat47x/tei-platform/issues/2500)、[標準CRUD三経路の実PostgreSQL参照試験 PR #6257](https://github.com/hat47x/tei-platform/pull/6257)の成果を、次期SUIの探索と変更案の境界へ取り込む。

### 17.1 接続の可否ではなく、操作ごとの適合を説明する

接続先ごとに「何が読めるか」「どの範囲を取得できたか」「どの操作を実行できるか」が異なる。以下は**SUIでの説明に使う暫定的な適合分類**であり、新しいTEI共通enum、SUIの実行許可、Ownerの意味受理ではない。

| 判定候補 | 利用者に説明すること | 根拠と制限 |
| --- | --- | --- |
| **Native** | このProviderに対応する既存の実現方式がある | 当該Operation／Provider／版の実能力が観測された範囲。実行時のGrantは別 |
| **Equivalent** | 別の実現方式でも、指定した意味と結果を満たすと確かめた範囲で利用できる | 値だけでなくNULL、精度、粒度、順序、取得範囲、更新・障害特性も用途に応じ確認 |
| **Unsupported** | 指定した操作をこの接続先では扱えない | 欠けた能力と対象Operationを示す。別機能の成功で補わない |
| **Unknown** | この接続先で実行できるか、現時点では確認できない | Source失効、部分取得、未実測Provider、曖昧なBinding、非公開の実現方式などを区別 |

この適合分類に加えて**実際のReadの完全性**（full／partial／unfetched／unknown等）を別軸で保持する。例えばSQLによる順位計算を実行できても、母集合が部分取得なら、SUIの検索・関連グラフに「全件を見た」とは表示しない。閲覧資格・外部AI送信許可・更新権限も、適合分類とは独立に確認する。

通常利用者には「閲覧できる」「この条件では一部のみ」「更新先を確認できない」等を自然な言葉で示し、DB製品、方言、SQL全文、秘密のData Sourceを常に見せる必要はない。詳細なProvider診断は権限のある利用者が参照できればよい。

### 17.2 Viewの変更と、情報本体の変更を同一視しない

SUIでは一つのItemを複数のOccurrenceとして配置できる。同じことはTEIのFunction Context／Query由来の表にも起こる。**表示された一行・一つの星が、更新可能な一件の業務実体に必ず対応するわけではない。**

[TEI #2500](https://github.com/hat47x/tei-platform/issues/2500)のView変更→型付きAction候補という研究から、次の判断を取り入れる。

| 画面での操作 | SUIでの第一候補 | Writerへ渡すための追加条件 |
| --- | --- | --- |
| メモを別の島やTreeへ配置 | Occurrence／表示構造の変更 | 元のItemを勝手に複製・業務更新しない |
| 単一の型付きFieldを編集 | 当該Fieldの変更意図 | 安定したSubject／Key、原版、型・単位、更新可能な属性、現在のGrant |
| JOIN結果の複数行から一つを編集 | 対象候補を確定するまで保留 | JOINの行増幅と実体数を区別し、正しい対象Identityへ解決 |
| 集計やChartの数値を変更 | 原則はread-only、ドリルダウン、または明示Actionの候補 | 集計値から元の明細への逆写像が一意に決まることを推測しない |
| Relationのlink／unlink／reparent | 関係Occurrence・Edgeへの変更意図 | 関係ID、多重度、方向、作用先のOwner。unlinkをEntity削除にしない |

**Viewを編集できることは、元の情報を保存できるという意味ではない。** View→変更意図の逆対応が曖昧・部分的・不可能なら、曖昧な候補またはread-onlyとして扱う。UI生成やAIの補完で対象を一つに決めた場合も、それを正式なWriter Grantへ昇格させない。

特に、親Hの子集合D1が2件、独立集合D2が3件あるとき、単純なJOINが6行を表示しても「業務上の実体が6件ある」とは限らない。この負例はSUIの複数Occurrence・多重有向辺・重複文書探索にも通じる。編集前に元のSubject／Relationへ戻れることを受入条件にする。

### 17.3 TEI三経路の実DB検証から、保証できない範囲を持ち帰る

[TEI PR #6257](https://github.com/hat47x/tei-platform/pull/6257)は2026-11-30にmainへ統合された。**参照実装のHost側Adapter**を用い、標準CRUD、SQL順位計算＋標準更新、手書き処理の三経路を、同じ操作契約の下でPostgreSQL 17.12の使い捨てDBで検証し、6試験PASS・SKIPなしを報告した。結果は書込み側の応答ではなく**別接続**で再読取した。これを「TEI製品Runtime・生成画面・全Providerが正式対応した」と読み替えない。

| 未対応・未観測 | SUIの計画へ引き継ぐ理由 |
| --- | --- |
| 更新可能な属性の範囲（U1） | 自由なField編集を、全業務項目の更新権限と誤認しない |
| 関係の全件性（U2） | SQLのwindow／JOINと部分的な結果から、全Sourceの関係を確定しない |
| 他DBの方言・実現方式（U3） | PostgreSQLでの一致を第二DBでの同値へ無条件に一般化しない |
| 同時更新・切断等（U4） | 異なるSnapshot・競合条件を黙って成功にしない |
| 外部作用の応答喪失（U5） | タイムアウト後の作用の有無を勝手に決めない |
| 再送結果の意味・受理（U6） | `replayed`等の表記だけで業務的な実効果を確定しない |
| 実運用の認可（U7） | 合成Grantによる試験を実利用の公開・書込資格と混同しない |
| 生成画面（U8） | 実DB参照試験をSUIの生成UI完成としない |

再構築時の優先順位は、まず**Read-onlyでSourceと取得範囲を正しく説明すること**。その後、明示Key付き単一Fieldの変更候補をTEIの既存Operationへ渡し、正当なWriter、別Readerによる実観測、Markdown Exportまでを同一試行で追う。JOIN／集計／複数DBの編集と外部Effectは、適合が確認された範囲だけを段階的に拡げる。

### 17.4 最初の負例と撤退条件

- **Provider差**：同じData・Queryの期待結果を、PostgreSQLと第二DBで比較する。第二DBが未実測ならEquivalentではなくUnknownにとどめる。
- **部分取得**：ランキング結果が返っても未取得行・対象外Scopeがあれば、全件の意味関係・変更影響を確定しない。
- **同名行とJOIN増幅**：表示Row番号や同名Aliasではなく、Sourceに帰属したSubject／RelationのIdentityで戻る。多対多の関係解除を実体削除としない。
- **編集不可のView**：集計値を直接編集しても、根拠のない明細への変更を生成しない。明示的な割当Actionがなければread-only。
- **不完全な書込適合**：保存先Alias不明、Grant失効、更新列未許可、結果応答喪失では、Unknown／Unsupported／Conflict等を原因に応じて区別する。
- **権限別の診断**：閲覧資格のない人へSQL全文、隠れたSource、索引件数・候補の存在を漏らさない。

これらは既存[RS0〜RS5](sui_repository_source_exploration_vision.md)、G0〜G4、E0〜E5の**補強条件**とする。新たなSUI用DB Provider、逆写像Engine、Operation Runtime、承認ワークフローは設けない。情報統合（SUI-I）の価値は読み取りだけでも独立評価できる一方、「元のデータを書き換えた」という製品主張は正式Writer・独立観測を要する。

## 18. 同じ意味を異なる表示で扱うための同一性と検証（2026-12-01追補）

12月1日までのTEIの[標準ノード／表・図投影 #6091](https://github.com/hat47x/tei-platform/issues/6091)、[三要素モデルのCrossReferences調査 PR #6473](https://github.com/hat47x/tei-platform/pull/6473)、[Rule直接Read PR #6364](https://github.com/hat47x/tei-platform/pull/6364)、[型付きView変更候補 #2500](https://github.com/hat47x/tei-platform/issues/2500)を照合した。TEI側で進む共通構造の探索は、SUIのTree、KJ、Constellation、Tableの横断にも関係する。しかし、**TEIで投影できること、SUIの複数ビューに置けること、外部の正本を更新できることを一つの操作にしない**。

### 18.1 何の同一性を保つのか

| 区別する対象 | 何を同じとみなすか | 同じとみなさないもの |
| --- | --- | --- |
| **Source** | Repository／File／Section／RuleのLocator、観測したSource版、取得範囲 | 同じ本文・同じdigestだけで異なる出典や現在権限を同一視しない |
| **意味Subject／Relation** | TEIで識別されたSubject、Rule、Data、関係定義と各Edgeのidentity | 表示名・同じラベル・同じ始終点だけでは一意にならない |
| **投影の入力と被覆** | どの宣言・Referenceから、どのConsumerの関係表やGraphが生成されたか | 「宣言がある」「使用判定に現れる」「Projectionが読んだ」を同一視しない |
| **表示上のOccurrence** | 同じItem／Subject／Relationを、どのCanvas・Tree・Tableのどこへ置いたか | 表示を複製しただけで意味Subjectや元Edgeを増やさない |
| **変更候補／実Effect** | 選んだ元対象のID、元版、意図した差分、正式Operationの結果 | 表示上の座標・行番号・SelectionだけからWriter対象を確定しない |

SUIのItemは多くの場所で表示され得るが、個々の表示Occurrenceは別の配置・解釈を持つ。同様にTEIでは、Relationの定義と、**同じ始終点・ラベルを持つ二つのEdge出現**を分ける必要がある。これらの語は現時点で共通の永続SchemaやID発行規約を確定するものではない。最初は既存TEI Reader／crossviewの実IDとSUIの元Item・Occurrenceの対応可能範囲を測る。

### 18.2 「宣言はあるが表示に出ない」を欠落として明示する

[TEI PR #6473](https://github.com/hat47x/tei-platform/pull/6473)は2026-11-30にmainへ統合され、三要素モデルの宣言済み`crossReferences`が4種類のProjectionの**入力に使われていない**現状を、独立Expectedとともに記録した。Function Operations等から導出される表示には出ない参照でも、`unusedData`では使用済みと数えられる場合がある。このPRは現状の検査・文書化であり、Projectionの動作を改めてはいない。

したがって次期SUIでは、次の区別を維持する。

- **Declared**：Source／型付き意味モデルにその関係が宣言されている。
- **Projected**：このViewがその宣言を実際に入力として読取り、関係を表示した。
- **Observed**：別の実Read・実行記録・検査で、その対象や利用を観測した。
- **Unknown／Omitted**：このConsumerで扱えない、範囲外、未取得、あるいは投影時に落ちた。存在しない関係と決めつけない。

上記は**出典・投影状態の説明語**であり、別のRelation型を四つ登録する提案ではない。Declaredの参照がProjectedに無い場合は、Canvas側で独自に補った線をTEIの正式なProjection結果と偽らない。必要なら原定義へ戻す。逆にProjectionに線が見えないことを未使用・未定義・無関係と断定しない。

[TEI PR #6364](https://github.com/hat47x/tei-platform/pull/6364)は前回の未マージ状態から**2026-11-30にmain統合済み**となった。Ruleの宣言済み直接ReadとSource Index上のRule定義位置へつなぐ読取Projectionは前進したが、Query／Native SQL内部の推移的依存、各入力の厳密Span、実DB Read、Writer Grant、変更影響全体の保証ではない。この境界は[Repository探索構想](sui_repository_source_exploration_vision.md)の負例に引き続き適用する。

### 18.3 SUI／TEI共通の小さな正負Fixture（検証案・NOT RUN）

**二つのSource**に同じ表示名のNode `A`／`B` があり、一つのSourceでは同じ始点・終点・Relation型の**異なるEdge `E1`／`E2`**を持つ。E1は属性`note="first"`、E2は`note="second"`とする。さらに宣言済み相互参照`R3`を置くが、対象の三要素Projectionには出ないというケースを含める。

| 検証 | 利用者が行うこと | 独立Expectedと拒否する誤り |
| --- | --- | --- |
| **CV-01 読み取り** | Repositoryから関係を検索し、Table／Graph／Constellationへ展開 | 同名別Sourceを自動合一しない。E1・E2のID・向き・属性を保持し、片方を消さない |
| **CV-02 ビュー切替** | TableでE1を選び、Graphへ切り替え、別Canvasにも配置 | E1という元Edgeの参照と、各ViewのOccurrenceを区別する。E2の選択へ化けない |
| **CV-03 投影欠落** | 宣言R3とProjectionを比較 | R3を「投影に使われていない」と示す。関係なし／使用されていないという確定判定をしない |
| **CV-04 変更候補** | E1の属性だけを変える案を作る | 元Edge ID・Source版・選択時点を固定。E2の属性変更や業務Entity削除へ勝手に変換しない |
| **CV-05 版の変化** | 提案作成後に元Sourceを変更する | 古い候補を現在の正式Writer対象へ無音で再束縛しない。必要な現在性照合を要求する |
| **CV-06 正式保存と再読** | 将来、TEI側の認可済みOperationでE1を変更して再読する | 実Writerと独立Readerから**E1のみ**の意図した変更、E2不変を確認。表示だけの試験でPASSにしない |
| **CV-07 原資料への帰還** | SUIの結論候補からE1/E2/R3の元定義へ戻る | 出典位置・版と取得状態に戻れる。Projection欠落・権限失効を隠さない |

[TEI #6091](https://github.com/hat47x/tei-platform/issues/6091)では、平行辺の片方をTableで編集しGraphで再読した場合の**取り違えをどう合否判定するか**が、12月1日時点の仕様課題として残る。本節のCV-01〜07はSUI側の将来の比較Fixture候補であり、TEI側の正式なRQ-011検収、CI、既存Ownerの採択を代行しない。特にCV-06は現在のSUIの実装・テストではなく、将来の正式Writer接続後のGateである。

### 18.4 UIや生成器の拡張を、意味の受理から切り離す

TEI [PR #6476](https://github.com/hat47x/tei-platform/pull/6476)は、生成方式の選択、入力版の固定、出力先一式の切替、検収を扱う**設計文書**をmainへ統合した。これは、次期SUIのKJ・Tree・Table等をTEI生成UIへ展開する際にも、生成先の方式・入力・Artifactを区別する材料になる。

SUIでは表示の種類を増やしただけで新しいCanonical意味型・Sourceの正本・独立Builderを増やさない。生成UIが一式で切り替わったことと、元Documentの保存、新しいMeaningの受理、外部の正式Effectは別に判断する。まずSUI-V／SUI-Iに有効な**表示の往復と原Sourceへの復帰**を検証し、意味保存や実更新が必要な部分だけをTEIの既存検収ゲートへつなぐ。

## 19. 検索・関連候補の再評価は「結果」だけでなく「選ばれ方」を扱う（2026-12-01追補）

直近の[TEI #2493／GE-33〜50](https://github.com/hat47x/tei-platform/issues/2493#issuecomment-7306136965)、[変更影響評価 #2582](https://github.com/hat47x/tei-platform/issues/2582)、[SQL依存 #2387](https://github.com/hat47x/tei-platform/issues/2387)、[Source編集の読取Preview PR #6477](https://github.com/hat47x/tei-platform/pull/6477)と、SUIのRepository探索・KJ・Constellation・動的Collectionを照合した。意味が同じでも**選択した結果が同じとは限らない**。既存のG0〜G4、E0〜E5、RS0〜RS5およびII-01〜12とCV-01〜07を補強するものであり、新たな進捗台帳や反応的な実行Hostを追加するものではない。

### 19.1 何が変わると再確認が必要になるか

例えば、Repositoryの設計要素から「業務ルールに関係する上位5件」を表示する。表示された5件に一切変更がなくても、検索対象外だった候補が追加・修正されれば、5位までの顔ぶれ・順位が変わり得る。同じ問題は、KJの関連提案、Constellationの近傍探索、Graph経路、時系列フィルター、B2C検索結果のFacetなどに存在する。

| 区別するもの | 保存・観測する根拠 | してはいけない推論 |
| --- | --- | --- |
| **選択結果** | 表示された対象ID、Edge出現ID、順位・得点、参照元Sourceと版 | 結果に入った対象だけが依存集合のすべてである |
| **選択条件** | 問い、Query／Predicate、Sort、Top-N、対象範囲、時間窓、関係の向き・深さ | Query名が同じなら同一の評価条件である |
| **候補集合と取得範囲** | Producerが宣言し実際に取得したScope、部分取得・未取得、境界、index世代、必要な非出力依存 | カーソル終端まで読めたので、元RelationやRepository全体を完全に見た |
| **依存の根拠** | 明示Relation、Rule直接Read、解析できたQuery、Opaque SQL、推測候補、実Readの区別 | Providerが「不要」と明示していない部分は依存しない |
| **再利用の資格** | Source／Model／Query／Binding版、変更通知の被覆・連続性、取得時点、現在Read Grant | Contentや結果が同じ／変更通知が届いていないので、引き続き利用できる |
| **編集・効果** | Pinした対象、元Source／Span、Context、Writerの現行Grant、Receipt、別Readerの結果 | 再表示・再評価に成功したので編集案を再利用・実行してよい |

**変わらない結果**と**変わらない根拠**は別である。検索結果が同じでも、根拠のSource・抽出条件・未解析Predicate・対象集合の版が変われば、AIへ再送したり変更候補へ使ったりする前に適切な再資格化が必要になる。

### 19.2 TEIの変更影響判定をSUIへどう利用するか

TEIの既存`AssessChangeImpact`は、供給されたDerivedIRと明示Context Bindingに基づき、概ね`retain`（限定的に保持）／`recheck`（再評価）／`unknown`（判定できない）を返す。2026-12-01の[GE-41〜50の隔離Goモジュールの10ケース](https://github.com/hat47x/tei-platform/issues/2493#issuecomment-7306136965)は、この振る舞いと境界を観測した。ただし、**実TEIのAnalyzer→Provider→SUIまでを実行した結果ではない**。

- **候補追加・競合順位・短い別経路**：既存結果が有効でも、より良い候補や同順位の先順位が加われば`recheck`が必要。結果の一覧だけの依存では不足する。
- **無関係な表示Contextの変更**：依存宣言と取得範囲が正しい条件下では`retain`でき、全Sourceを再解析する必要はない。
- **Opaque・未結線・部分的な解析**：QueryやNative SQLの非出力Predicate、未接続の下位依存、部分Loweringがある場合は`unknown`として残す。AI推論で閉包を補完して確定しない。
- **誤ったProducer宣言**：GE-48では、本来は全候補集合へ依存するのに選択済み集合だけへBindingすると、既存判定器が**誤ったretain**を返した。入力宣言の正確さを検査しない限り、判定器のPASSが正しさの保証にはならない。
- **部分取得かつ通知なし**：GE-50の`retain`は既存の限定資格を保っただけで、取得が全件になったことでもSourceが最新であることでもない。

SUIが新しい依存解析器・Reactive Runtimeを持つのではなく、TEIの標準Query／Data Providerが説明できる依存・取得範囲・Evidenceを利用する。Repositoryの一般的なGitリンク、検索用索引、AI類似性などTEIの正式IRに対応しない情報源は、**確認できた範囲を示すread-only Source参照**から始める。TEIの判断を利用するときも、Actorの現在Grant、外部AIへの開示許可、Contentの取得・Writer／Artifactの資格を別に確認する。

### 19.3 固定した問い・対象・結果を区別する

SUIで「この件について考えたい」とPinする操作は、**問いと参照意図を保持すること**である。次の三つは別に扱う。

1. **個別の対象を固定**：特定のModel ID／Edge ID／Documentの節。後からSourceが変わればstaleやambiguousになり得る。
2. **条件を固定**：「この業務ルールに関係する上位5件」「この期間に追加された関係」など。実行時の**結果集合は再評価**が必要になり得る。
3. **結果のSnapshotを固定**：比較・AIへ渡す・Exportに使った、ある時点の具体的なSource参照・集合。以後の更新で別のSnapshotへ黙って置き換えない。

固定したContext PackをAIに渡す場合は、対象の列挙・出典・取得範囲・開示対象を送出時点で確定する。ただし、後日同じ問いを再実行すると同じ集合になるとは保証しない。旧結果の保存と現在の検索結果は同時に残せることが望ましい。SUIの仮説・KJ上の配置や利用者の未採用案まで、元Source変更のたび自動消去・無条件再生成しない。

### 19.4 編集Sourceと生成物の現在性は別

[TEI Studio PR #6477](https://github.com/hat47x/tei-platform/pull/6477)は、実Workspaceの一LoadからSource Index、Model Revision、原byte、変更対象セルを結ぶ**読取Preview**の候補（2026-12-01時点で未マージ）。対象のSourceが移動した場合や同じ意味の原文が編集された場合、旧Snapshotを拒否する負例を持つ。正式Wails Bridge、SHO連携、Host Grant、Shared Acceptance、独立Writerによる保存は別の資格である。

次期SUIでも、Repositoryの表示やAIの提案が同じ意味を指していても、現在の編集対象Source、Source位置、原文版、Writer Grantを勝手に再束縛しない。また、[TEIの生成方式固定・検収 PR #6476](https://github.com/hat47x/tei-platform/pull/6476)の設計を踏まえ、**Model Revision／生成方式・Plugin Lock／Artifact Revision／実配備**を別々の再利用判断とする。NotebookやCanvasの再評価が必要でも、生成物の全再ビルドを自動的に要求するものではない。反対に表示が変わらなくても、正式なSource改訂に伴う生成・検収を省略してよいとは限らない。

### 19.5 既存ケースを使った最短の確認

新しいCASE IDや本番に直結する更新機構は作らず、既存RS・II・CVの負例へ次を割り付ける。

| 既存の対象 | 追加する変異 | 独立Expected |
| --- | --- | --- |
| **RS1／II-04** Sourceと検索 | 取得後にBranch、Source位置、Indexの世代が変わる | 古いPinと新Source、旧結果Snapshotと最新検索を分ける。不可知はそのまま |
| **RS2／II-08** 部分取得 | Source Indexの一部が未取得、SQLのPredicateがOpaque | 不明な関係を「無し」としない。結果・候補母集団の被覆を示す |
| **RS3／CV-01〜03** Table／Graph／KJ | 非表示だった候補を追加し順位を変更。別のCanvasでは同じEdgeを参照 | 選択済みEdgeのIDと表示位置を保ちつつ、関連候補の再評価が必要と分かる |
| **RS4／CV-04〜06** 編集案 | Source改訂後に古い一セルPatchを再適用しようとする | Source／元byte／Model Revision／現Grantを再確認。旧案の無断適用なし |
| **RS5／II-11** Export | 最新検索に新候補が増えた後、以前提出したSnapshotを確認 | 提出済みArtifactと最新検索・最新版Exportを混同せず、実byte／提出先を追える |

先行して実施可能なのは、**二資料＋一Repositoryを用いたread-only比較**である。既存ツールによる手作業・SUI限定Source参照・TEI型付きProjection候補を同じ問いで比較し、見落とした候補、誤った「影響なし」、再調査の手数、元資料への復帰を記録する。実Writer／生成物の再利用／Provider間の完全同値性は、従来のE2以降の受入に残す。

## 20. 「見つかった」と「存在しない・最良である」の保証を分ける（2026-12-01追補）

[SUIの高度な情報統合構想 #3401](https://github.com/hat47x/sui-sensemaking/issues/3401)と、その最初の製品実証である[Raw→Card→別Process再読→原文復帰 #3441](https://github.com/hat47x/sui-sensemaking/issues/3441)を改めて確認した。12月1日の[TEI #2493／GE-33〜40](https://github.com/hat47x/tei-platform/issues/2493#issuecomment-7306029108)では、経路の存在・最適性・現在の利用資格が異なることが小規模なグラフで検証された。これはSUIのRepository検索、関連候補、類似文書、時系列探索にも共通する。

### 20.1 問いの種類に必要な証拠を合わせる

SUIは曖昧な関係から考える環境であるため、「一件でも見つかればよい問い」と「見落としが許されない問い」を同じ検索成功状態へ押し込まない。

| 利用者の問い | 表示できる主張 | 主張を強くするための追加根拠 |
| --- | --- | --- |
| 「関係する資料はあるか」 | **少なくとも一件の候補が見つかった** | その候補のSource・Scope・観測版と、元資料への復帰 |
| 「関連資料はこれで全部か」 | **取得できた範囲にはこれらがある** | 対象母集合、権限・除外範囲、取得・索引の完全性。未確認なら不存在を保証しない |
| 「最も関係が深いのはどれか」 | **この条件・候補集合での順位候補** | Predicate、重み・Tie-break、Top-N、全候補の被覆、再計算した時点 |
| 「改修後も同じ結論でよいか」 | **旧Snapshot時点の判断・候補** | 依存宣言、候補母集団と更新差分の完全性、現在のSource・Query・Grant |
| 「この関連に基づいて修正してよいか」 | **特定対象の変更案を作った** | 意味対象ID、原文版、Writerの現行Grant、正式受理と独立再読。検索・ランキングの成功だけでは不可 |

この表は**UIで説明する主張の段階**であり、新しい汎用Claim Storeや正式証明エンジンの仕様ではない。Sourceが部分取得・非公開・未解析であれば「候補を発見した」価値は残せるが、「存在しない」「全件」「最良」という断言は保留する。複数文書の要約でも、転載や同一Sourceを異なる独立裏付けとして水増ししない。

### 20.2 TEIの経路研究からSUIへ持ち帰る負例

GE-33〜40の公開できる合成グラフでは、旧最短経路が存在し続けても、**経路外の費用減少や近道追加で最良経路は変わり得る**。同じ費用の先順位候補が加われば、最小費用値は変わらなくても選択結果が変わる。既存経路上の辺削除なら、以前の到達性の証拠も失効する。8件の独立Expectedと4件の差分完全性に関するToy Predicateは一致したが、実TEI Query／Provider／ゲームエンジンを動かした試験ではない。

SUIへの対応は次のように限定する。

- **既存候補は不変＋競合候補が新規追加**：関連検索のTop-Nや業務改修の影響先一覧を再評価する。以前選ばれた要素・KJの注記は履歴として残す。
- **同順位の候補が増える**：スコアが同じであっても、元Sourceの版・Tie-break条件によって表示順が変わる可能性を残す。
- **Pathの一部が消える**：元の関係への到達や引用の根拠を失ったことを示し、別のEdgeを同じIDとして埋め合わせない。
- **未閲覧領域がある**：経路や関係を一件見つけられても、最短・全件・不存在を保証しない。「カーソル終端まで読んだ」と「対象Relation全体の全件性」も別。
- **無関係に見える変更**：依存を証明できないなら保守的に再確認する。全Viewの無条件再生成とはせず、根拠に応じて再評価する。

TEIで使われる`retain/recheck/unknown`は、正しいIR／Bindingを前提にした**再評価判断**であり、SUIで見つけた候補の真偽を保証する判定ではない。前節の誤ったProducer宣言の負例GE-48もそのまま引き継ぐ。

### 20.3 最初の実証順序は変更しない

SUIの[Issue #3401 §7.4](https://github.com/hat47x/sui-sensemaking/issues/3401)に明記されている順序を維持する。**最初の製品P0は #3441** の「許可されたRaw原文の選択→Card化→保存→別Process再読→現在のSource位置へ復帰」である。これは継続してOPENであり、TEIの合成試験成功を足し合わせてR2完了とはしない。旧TypeScript／Python版で新機能の開発を再開する指示でもない。

その後、同じ問い・同じSource取得可能範囲を使い、**A：従来の資料照合、B：Reader＋手動KJ、C：必要なTable／Timeline／関連候補を加えた限定View**を比較する。問いは「一件を発見する」と「全候補を確定する」を分け、未取得・別版・転載・時刻の取り違えを事前に置く。既存のIB-01〜06／II-01〜08／CV-01〜07を使い、重複するケースIDを増やさない。

観測するのは、根拠に戻れた割合、誤同定・過大な完全性主張、必要な保留、誤った「影響なし」、新しく発見した関係、作業手数である。A/B/Cの結果を、実行前に記録したExpectedと個別に照合する。**SUI-Vの意味形成とSUI-Iの情報統合は別々に評価**し、CIやSynthetic FixtureのPASSを実利用T2の価値証明に置き換えない。

### 20.4 表示・判断履歴・外部作用の境界

利用者が「現時点で最も関係する」と判断して付けたメモは、過去の判断として保持する。その後のSource変更で関連候補が変わった場合、**当時の判断と現在の候補を並べて比較**できることを優先し、当時の判断を最新のAI解釈で黙って上書きしない。Snapshot、取得時点・元Scope、Sourceの現在資格、未閲覧範囲が分かれば、利用者が判断を改めることもできる。

一方、変更・承認・公開・外部送出は別の作用である。文書の版を固定したExportは外部DMSの正式承認と同じではない。SUIで選んだKJ Cardや関連候補をTEIのAccepted Meaningや正式な更新Operationに自動昇格しない。**読取の発見価値と、変更の正式受入は独立したゲートを維持する。**

## 21. 判断に必要な依存を型別に扱い、再評価と外部作用を切り離す（2026-12-02追補）

[TEIの横断設計研究 #3791・第75段階](https://github.com/hat47x/tei-platform/issues/3791#issuecomment-7320232612)、[変更影響評価 #2582](https://github.com/hat47x/tei-platform/issues/2582)、[Rule直接Readの実Inspector接続 PR #6482](https://github.com/hat47x/tei-platform/pull/6482)、[モデル指紋の契約明示 PR #6541](https://github.com/hat47x/tei-platform/pull/6541)を照合した。前節まではSource・候補集合・版の依存を中心に扱ったが、**ある情報を判断に使えることと、その情報に基づいて処理を実行できることは異なる**。この差をSUIの表示・レビュー・改修案で説明できるようにする。

### 21.1 「依存がある」の内訳を、作用別に説明する

| 依存の意味 | SUIで見る例 | 再確認する内容 | 勝手に行わないこと |
| --- | --- | --- | --- |
| **読取り** | 原文の引用、Repositoryの宣言済みRelation、検索結果 | Source・Scope・取得時点・被覆・現在のRead資格 | 取得成功を全件性・現在性へ昇格 |
| **計算** | 関連候補の順位、導出した集計や比較 | 入力集合と規則・演算版、粒度、再計算の必要性 | 計算候補の更新を業務上の再確定とみなす |
| **確定** | 外部Operationの結果、SHO／TEIの正式反映 | Operation ID・対象・結果照会・Receipt・確定範囲 | ACK喪失や値の一致だけで確定・未確定を断定 |
| **資源** | Providerの利用可能性、同時編集、実行枠 | 対象資源・競合・利用可能性 | 資源の待機解除を意味受理や実行成功とみなす |
| **資格** | 閲覧、外部AI送出、Writer、公開、外部承認 | 利用者・目的・対象・Grant・現在版・受理Authority | 過去の許可・同じFingerprintを現在の資格へ流用 |

ここでの五分類は**SUIでの影響説明のための設計候補**であり、TEI共通の新しい型やSUIの永続Schemaではない。TEI #3791の有限模型は、辺の種類を一種類へ潰した場合に誤ったready判定や過剰な再検査が起こることを観測した。ただし、**実Provider／製品UI／Owner受理までの結果ではない**。模型のreadyはその局所条件が満たされたことだけを示す。

これまでの`retain/recheck/unknown`はQuery・Result等の**再評価要否**を表す。SUIではその結果を、Readの再取得、導出値の再計算、Operationの結果照会、資源待機、資格の再確認のうち**何をすべきか**に読み分ける。確定記録を再計算結果で上書きしたり、値が変わらないことを理由に現在Grantを省略したりしない。

### 21.2 過去の判断と、現在その判断を利用できる資格を分ける

例えば利用者が先週の資料を根拠に「この設計が最も近い」とCardへ書いた後、当該Sourceが改訂され、外部AIへの開示資格も失効したとする。そのCardの**過去の判断と引用した版**は消さない。一方、新しいAIセッションへ渡すContext Packや現行の設計変更候補には、Sourceの再取得、順位の再計算、開示資格の再確認を要求できる。何も再計算していない時点では、古い判断を無言で「現在も妥当」と表示しない。

外部Writerの応答が失われた場合は別の問題である。TEIの[第72〜74段階の有限・SQLite模型](https://github.com/hat47x/tei-platform/issues/3791#issuecomment-7320112842)は、**要求後の値の一致、ACK、確定記録、現在値、現在開示資格が独立**であることを示した。SUIは「変更を依頼した」「結果を確認できない」「確定記録を照会した」を履歴として区別する。実Providerが同一ID再送の重複抑止を保証しない限り、SUIが判断履歴を表示しただけで自動再送・補償しない。

### 21.3 Model Fingerprintは現在のSource資格やDisclosureを代表しない

TEI [PR #6541](https://github.com/hat47x/tei-platform/pull/6541)は、`ThreeElementModel.ModelFingerprint`が**自身の値・Diagnostics・モデル各階層のAuthorityLimitsを指紋計算から除く**ことを公開文書と実装検査で明示した。構造が変われば指紋が動くが、診断結果やAuthorityLimitsだけが変わっても指紋は同じであり得る。これは**指紋が構造について何を識別するか**の契約であって、Source位置・取得版・現在Grant・外部への公開可能性を証明しない。

また、[TEI PR #6482](https://github.com/hat47x/tei-platform/pull/6482)は一回のWorkspace LoadにRuleの直接Read、Model Revision、Source Indexの定義位置を束縛する内部Inspectorへ前進した（main統合済み）。ただし、`dependencyScope=declared-direct-only`、`transitiveStatus=unknown`の範囲であり、CLI／Studio表示、Native SQLの推移依存、実DBやWriterへ到達したとは主張できない。[Source一セルPreview PR #6477](https://github.com/hat47x/tei-platform/pull/6477)もmain統合済みだが、正式Wails Bridge・Shared Acceptance・独立Writerまでの受理を意味しない。

SUIからTEI要素へ戻る際は、**意味対象の参照、同じLoadのSource位置と原文、構造Fingerprint、Model Revision、現在の開示・編集資格**を必要な操作に応じて分けて扱う。Fingerprintが一致することのみを根拠にSourceの旧Pin・編集候補・公開権限を再利用しない。

### 21.4 実装を増やす前に、既存の負例で確かめる

新しい試験体系や管理台帳は設けず、既存のR2（#3441）、RS、IB、II、CV、E0〜E5に次の観測を割り付ける。

| 該当する既存ゲート | 変更を与えるもの | 独立Expected |
| --- | --- | --- |
| **R2／RS1** | Raw Sourceの版変更と、Cardに残した旧判断 | Cardと旧引用は保持。現在のSourceへ戻れなければstale／unresolvedと分かる |
| **RS2／II-08** | 部分取得のまま集計条件だけが更新 | 取得範囲を完全化せず、必要な導出だけ再計算・再取得候補にする |
| **RS3／CV-01〜03** | 一つのRelationの構造不変、別の候補集合を変更 | 元Edge／OccurrenceのIDを保持し、関連候補の再評価のみ区別する |
| **RS4／CV-04〜06／E2以降** | Model Fingerprintが同じままAuthorityLimitsやSource位置を変更 | 古いGrant・Source Spanを現行のWriter資格としない。正式Writerの実受理は別検証 |
| **RS5／II-11** | Export済みSnapshotの後にSourceの公開資格が失効 | 過去の提出版と現在の閲覧・再配布資格を区別し、権限外へSource存在を漏らさない |
| **E2以降** | 外部OperationのACKだけ喪失 | 結果不明を維持し、正式結果照会／同一ID再送保証の確認なしに再Submitしない |

第一段階はあくまで**R2：原文選択→Card→保存→別Process再読→原文復帰**である。再評価・Writer・外部EffectをR2の実装必須項目へ追加しない。まずread-onlyの比較で何が表示され、何が未確認かを検証し、正式変更が必要になった段階だけTEIのOwner・実Providerへ戻す。

### 21.5 仕様の文章と検査の対応も、変化に耐えるようにする

[TEI PR #6549](https://github.com/hat47x/tei-platform/pull/6549)は、文書中の「ガード29本」という**数を明記した主張**が、別セッションで「ガードが維持されている」という**数を含まない主張**へ変更された結果、旧文言を期待するCIだけが落ちた事例を記録した。仕様の意味・実装・検査を別々に照合し、正当な文面修正を直ちに機能退行とみなさない一方、検査対象が消えたときは空振りPASSにしない。

SUIの設計原則を検査へ固定する際も、**主張そのもの・その根拠・確認する現象**を区別する。日本語の表現や節の移動に依存する文字列一致だけで「元Sourceへ戻れる」「未取得と不存在を分ける」「AI OFFで操作できる」等の意味的な受入を代替しない。数を明示するなら実測との一致を検査し、数がないなら保証したい対象の存在・実機能を検査する。文面が変わった場合は、旧検査を盲目的にPASSへ変えるのではなく、対応する受入条件を人が見直す。

## 22. 結語

SUIの長期構想は、旧SUIを完成させるための追加要件表ではない。**将来のTEI生成版SUIを新たに設計するための出発点**である。

既存のIssue・ADRは優れた知見も古い仮定も混在する。すべてを再評価対象に戻し、現在の世界観に必要なものを選び直す。特にSafeModeは、新しいAuthZとレビュー履歴の区別によって不要となる可能性が高く、廃止方向を中心に比較する。

現行コードと歴史は残し、新しい構想には自由を残す。新SUIを旧方式の制約から切り離しつつ、事実・失敗・反例から学べる再開計画とする。
