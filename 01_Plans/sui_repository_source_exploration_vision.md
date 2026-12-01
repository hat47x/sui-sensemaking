# SUI将来構想：リポジトリを情報源とする探索とシステム改修

- 状態：**将来構想として採録／TEI再構築後の検証候補。実装済みではない**
- 整理日：2026-11-22
- 上位構想：[Documentを巡り洞察を育てる](sui_document_exploration_future_vision.md)、[個人・組織・社会をつなぐ情報ネットワーク](sui_federated_knowledge_future_vision.md)
- 再開計画：[TEI再構築と旧Issue・ADRの知見蒸留](sui_tei_reconstruction_distillation_plan.md)
- TEI側の既存資料：[SUI→TEI移行実装パケット M1〜M6](https://github.com/hat47x/tei-platform/blob/main/plan/design/SUI_TEI_MIGRATION_IMPLEMENTATION_PACKET_2026-11.md)、[SUI参照のCanonical定義](https://github.com/hat47x/tei-platform/blob/main/reference/sui-reference/README.md)
- 旧SUIの参照原典：[Issue #3401](https://github.com/hat47x/sui-sensemaking/issues/3401)、[ADR-0111](adr/ADR-0111-meaning-preserving-external-cognition-interface.md)、[ADR-0117](adr/ADR-0117-cross-product-handoff-context-envelope.md)

## 1. 核心：情報を移さず、リポジトリごと思考の対象にする

SUIでは、**Gitリポジトリ全体を一件の外部情報源としてリンクする**。利用者は、必要なときだけディレクトリ、ファイル、節、設計要素、変更履歴へ潜り、複数の情報をキャンバス上へ取り出す。最初から全内容を複製・形式変換する必要はない。

リポジトリはDocument一件へ強制変換しない。多数のDocument、設計要素、生成物、履歴を持つ**外部Sourceのまとまり**である。Documentのリンク、ItemのID、Occurrenceの配置、Relationの種類をそれぞれ区別する。さらに上位の「World」は引き続き予約語とし、RepositoryをWorldの確定実装とみなさない。

一般的なGitリポジトリでも、URL、ファイル、Markdown、コミット、Issue、PR、キーワードを検索できるようにする。TEIで構築されたリポジトリでは、宣言された要件・データ・処理・ルール・画面・生成関係などを、**ファイルの文字列以上の意味を持つ対象**として扱える可能性がある。

SUIが担うのは、検索、関係の発見、比較、思考の記録、変更候補の形成である。モデルの正式変更、コード生成、ビルド、デプロイ、業務上の受理はTEIと該当するHost／Ownerの責務に残す。

## 2. 粗い登録から細部へ潜る段階的な参照

| 粒度 | 例 | 初期の扱い |
| --- | --- | --- |
| Repository | Git URLまたは許可されたローカルRoot | 一件のSourceリンク。表示名・概要は任意 |
| Revision / Branch | commit SHA、tag、branch ref | 可動参照と固定参照を区別 |
| Directory / File | 要件群、設計書、`*.tei.md`、コード | 参照と、必要に応じた本文検索 |
| Section / Range | Markdown見出し、行／byte範囲 | 元の同じ位置へ戻れる範囲でAnchorを保持 |
| Model Element | 要件ID、Data、Function、Rule、UI、Query、Node／Relation | TEI Reader等から識別子・意味・依存関係を得られた場合のみ |
| Build / Deployment | 生成物、Build/Evidence、実配備Revision | 設計Revisionとの対応を実際のReceipt／資格で確認 |

最初はRepository単位のリンク登録だけでよい。全ファイルの解析、Embedding、Graph生成は後から要求に応じて行う。軽量な参照は、索引や生成AIが利用不能でも有効である。

GitHub、GitLab等のホスティングサービスをSourceとして扱う場合、公開リポジトリ・非公開リポジトリ・ローカル作業ツリーを区別する。非公開情報は現在の資格で取得できる範囲に限り、検索・タグ候補・Constellationの件数にも閲覧境界を適用する。

## 3. 同じ「リポジトリ」を指しても時点は違う

次の参照を同一視しない。

- **Repository URL**：プロジェクトの入口。現在の内容を固定しない。
- **Branch / Tag**：特定の名前で参照する対象。Branchは移動し、Tagも変更され得る。
- **Commit SHA**：Git上の特定のツリーを再現する手掛かり。外部依存や実行環境までは固定しない。
- **Working Tree**：コミット前の変更、未追跡ファイル、未保存の編集を含み得る。HEADのSHAだけで内容を再現できない。
- **TEI Model Revision**：TEIが意味的に受理・管理するモデル版。GitのSHAと自動的に同じではない。
- **Artifact Revision / Deployment**：生成・ビルドされた内容と、実際に配備されたもの。リポジトリのmainが本番稼働版であるとは限らない。

検索や閲覧では最新のBranchが便利でも、改修案の根拠、AI Context Pack、外部ワークフローへの提出には、取得した時点のRef解決結果、Source状態、Revision、必要な範囲を固定する。

Sourceが削除・権限失効・移動・部分取得・A→B→Aとなった場合には、参照や索引の再資格化を行う。digest一致だけで最新版・意味同一・アクセス権継続を主張しない。取得先が不明なら「未取得／不明」を保持する。

## 4. TEIの意味モデルをConstellationへ投影する

TEIリポジトリでは、`*.tei.md`、TEIのモデル定義、生成器が認識する対象と、その根拠となるSource、関係を段階的に取得できることを目指す。

| TEI側の情報 | SUIの探索上の用途 | 必須の境界 |
| --- | --- | --- |
| 要件・制約 | 改修要求との照合、影響範囲候補 | 自然文の類似を正式要件の同一性にしない |
| Data・項目・関係 | モデル間の参照、Graphやアウトラインへ投影 | ID、向き、多重性、null/不明を保持 |
| Function・Operator・Rule | 処理と業務規則へのドリルダウン | 未接続の宣言を稼働中の処理とみなさない |
| UI／Query／生成先 | 表示・検索・Target側への影響調査 | 生成コードやHostを意味の正本にしない |
| Build・Evidence | 改修後の確認、原因と結果の照合 | Source一致とOwner意味受理を混同しない |
| Issue／ADR／PR／Harness Session | 設計判断の背景や異論の再発見 | 古いAccepted ADRを新SUIの必須制約にしない |

Constellation上では、**TEIに明示されたRelation**、Git由来の履歴や参照、全文・Embeddingから推測された関連候補、人間が付けたRelationを異なる表示で扱う。グラフ距離や近接位置が「変更すれば動く」という保証にはならない。

TEI側での同一性の境界（Model ID、Source位置、Revision）とSUI側のOccurrenceを混同しない。複数のキャンバスに同じ要素を置いても、元モデルを複製したことにはならない。

> **現在地の上限**：2026-11-11付のTEI実装パケットは、SUI構造のread-only参照、限定的なCanonical定義、record／Disclosure投影等を報告するもの。逆向きの「任意TEI Repository → SUIの意味モデル探索」や、稼働システムへの変更反映を実証した資料ではない。ここでは新しいTEI能力を**要件候補**として扱う。

## 5. 改修を考えるときの標準的な利用経路

1. **粗く接続する**：対象RepositoryをInboxへ登録し、Issueや自然文の変更要求にリンクする。取得対象を全ファイルに広げる必要はない。
2. **必要なところへ潜る**：検索語から要件・関連モデル・参照文書を開く。TEIが返せる識別子・関係は明示関係として表示する。
3. **組み替える**：関係しそうなモデル要素をアウトラインやKJキャンバスへ配置し、反例・影響範囲・過去の設計判断を並べる。保留と少数意見も残す。
4. **新しい案を記録する**：選択したSource、コミット、モデル要素、調査時点をContext Packに固定して、独立した改修案Documentを作る。AIによる提案は人間の考えと区別する。
5. **TEI側へ引き渡す**：変更候補、対象版、改修意図、根拠、未確認事項を渡す。SUI内でSourceを編集できるとしても、その操作はTEI／Hostが定める書込契約と権限に従う。
6. **戻って確認する**：TEIの生成、外部コンパイル、テスト、承認された意味、実配備の結果を別々に受け取り、元の改修要求・Sourceへリンクする。未実施は未実施と表示する。

この循環は、SUIで思考した内容がそのまま運用中の業務システムを書き換えることを意味しない。正式なモデル更新と実Effectには、それぞれのOwnerによる資格確認が必要である。

## 6. レビューは思考の活動、承認は組織の制度

SUIは、個人のAIレビュー、自己検討、比較、反証、他者との検討などを、通常の情報活動として記録・検索・関連付けできるようにする。**組織共通の正式な承認ワークフローを、SUIの基本機能にはしない。**

- **Review**：どのSourceや文書のどの版・範囲について、誰／どのHarness・Modelが何を指摘したか。複数のレビューが食い違ってよい。
- **Observed activity**：セッション中の再質問、手動編集、テスト等。深く吟味した可能性は示せても、人間が正式に確認した証明とは限らない。
- **Acknowledgment**：本人が特定内容を確認したという明示記録。レビュー結果や内容の正しさとは別。
- **Formal approval**：組織の規則に従う決裁。SUI内の状態を更新するより、外部の承認対象と承認結果をSourceとして参照できればよい。

正式な提出は**特定版の成果物**を対象にする。リポジトリRefやSUI Document Revisionに加え、実際に出したMarkdown、Office、PDF等のbyte列・生成器情報・提出先・提出時点が必要になり得る。提出後も探索空間で改修を続けられ、提出した版は変わらないことを優先する。

LockはSUIの必須機能にはせず、文書管理・組織制度が必要とする場合にTEIまたは外部DMS側で実現する。ロックによる強制が不要なら、Snapshot、内容識別、版照合で運用する。承認の記録が無い文書は、承認されたとも不承認とも推測しない。

## 7. 外部文書の境界を尊重し、Exportは基本機能として残す

SUIの情報は柔軟につながり、ドリルダウンで発散する。**独立した正式文書としての境界を、SUIのすべてのDocumentへ強要しない。**

- 組織がWord、PDF、Git管理Markdown、既存業務システムを正本としているなら、その文書をリンクし、SUIでは注釈・検討経緯・関連情報を保持する。
- 文書成果物が必要なときは、対象範囲と参照Sourceを選択し、固定したSnapshotから出力する。編集できる元Documentをロックせず、提出した版の再現性を確認する。
- **標準の持出し口はMarkdownと通常のURL**とする。関係・属性・複数Occurrence等を厳密に戻したい場合は構造化Sidecar／JSON等と損失宣言を併用する。
- Word／PDF／Excelなどの完成品の組版・変換はSHO／TEI／外部Toolに委ねられる。SUIがOfficeアプリそのものになる必要はない。
- 作成したファイルが承認済み・正式文書であるかは組織が決める。SUIのExport操作自体は承認ではない。

参照範囲を束ねて書き出す際には、原文URLの相対パス調整、引用可否、未取得のリンク、非公開情報の混入、出力内容のdigest、生成器・Templateの版を必要に応じて検査する。**成功したExportと、相手が受領・保存・承認したことを分ける**。

## 8. 構想から実装へ：TEI実用化後の小さな縦断

| Gate | 最小スライス | 独立に確認したいこと |
| --- | --- | --- |
| **RS0** | 任意の公開Git Repository URLをSUIで一件登録・再読・Markdownで書き出す | 参照先へ戻れる。未取得と内容取得済みを混同しない。AI OFF |
| **RS1** | Repository→特定commit→一つのMarkdown節へ潜る | Branch移動、同文別箇所、非公開／失効、再読時のAnchorを区別 |
| **RS2** | 小さな`*.tei.md`プロジェクトの要件・Data・RuleをTEI Readerから取得し、SUIの別ビューへ表示 | Sourceを編集せず、実ID・明示Relation・未解決を維持。TEIの実Provider実行は別 |
| **RS3** | TEIモデルの2要素と旧Issueをキャンバス上で比較し、改修案Documentを作る | AI候補／人手記録の差、Context Pack固定、元Sourceへの復帰 |
| **RS4** | 変更候補をTEIに渡し、生成ArtifactのReceiptを受け取り関連付ける | 送信・受領・生成・意味受理・配備を混同しない |
| **RS5** | 同一SnapshotからMarkdown成果物をExportし、外部の模擬承認先で特定版にリンクする | 出力byteと生成器版、提出後の元Document更新、外部承認とSUIの分離 |

実行順は[TEI再構築・知見蒸留計画](sui_tei_reconstruction_distillation_plan.md)の再開ゲートに従い、旧TypeScript／Pythonで新規実装を始める口実にしない。RS0・RS1の一部はTEIのモデル生成前にも**設計・Fixture・独立Expected**を作れるが、SUI機能が既に動くとは主張しない。

### 負例を先に残す

1. 同内容の別リポジトリ・別コミット・別出典を、同一文書として自動統合しない。
2. GitのHEADが変わっても、承認の対象にした固定commit／Export Artifactを黙って付け替えない。
3. Dirty Working TreeをHEADで表現したことにしない。
4. TEIが宣言した関係とAIが推測した類似性を、同じ確定Relationへ自動統合しない。
5. Repoのmainと「稼働中」Deploymentを根拠なく同一視しない。
6. 旧ADRの`Accepted`を次期SUIの設計拘束として取り込まない。
7. 読める情報を`reviewed`へ自動昇格せず、レビュー実績から正式承認を捏造しない。
8. 権限のないRepoの星・リンク・候補・件数を検索結果へ混ぜない。別Harnessへ無断送信しない。
9. 索引だけ残ってSource取得が不可能になったとき、閲覧可能な本文として再提示しない。
10. Exportに非公開の関連文書が混入した場合、拒否または明示的に除外した状態で扱う。
11. TEIから取得した読取専用モデル投影を、別の更新可能な正本へ書き換えない。
12. Linked Repoから新Documentを作っても、元Repoのファイルは無断で変更されない。

## 9. 固定対象・問い・Sourceの現在性をつなぐ（2026-11-23追補）

Repositoryのリンクをキャンバス上で開いているとき、利用者が見ている要素と、AIに調査させたい要素は一致するとは限らない。SUIでは表示中の選択を一時的なものとして扱い、別の操作で**「今、何について考えているか」**を固定できるようにする。

例えば、TEIの`Order`モデル、別ブランチの`Order`、過去の改修案を比較する際は、次のような関係を保持する。

| 対象・文脈 | 何を保持するか | 勝手に行わないこと |
| --- | --- | --- |
| 現在の表示 | フォーカス、ビュー、表示中のSource範囲 | そのまま外部AIへ全送信 |
| 固定した対象 | Repository／commit／モデルID／Source Locator／対象の役割 | 表示名や座標だけで別モデルへ付け替える |
| 問い | 比較する理由、主対象・比較対象、未確認事項 | AIが推測した問いを本人の判断に昇格 |
| AI送出時 | 解決済みのSource Revision、取得範囲、送信可能なContext Pack | その後の画面操作で既送出の対象を変更 |
| 提案を適用するとき | 現行のWriter対象、版、現在の権限と受理条件 | Pinned参照を保存・実行Grantとみなす |

この設計は、TEIの[GUI/CUI固定対象・文脈棚構想](https://github.com/hat47x/tei-platform/blob/main/plan/design/GUI_CUI_PINNED_CONTEXT_WORKBENCH_2026-11.md)と共通の問題を解く。ただし、新しい共通Context StoreやHarness Runtimeの導入を決めるものではない。まず既存のURL／Context Pack／Operationに対するFit/Gapを確認する。

### TEIで生成するUIとの接続

SUIの探索用UIでは、同じItemをアウトライン、KJ、表、Constellationで見られることを優先する。TEIのDataとFunctionの間にあるContextを利用すれば、業務用の具体的なフォームや検索画面は、固定した画面型からではなく、対象と操作の意味に沿って生成できる。

ただし、生成されたUIで操作が表示されたことと、書き込み権限があり実行できることは別である。Contextが部分取得のときに全件操作を提案しない、元モデルが更新されたら編集候補を再評価する、といった境界を先に確認する。

最初はTEI Repositoryの一つのData・Function・Ruleを**読める**ことから始める。二つのモデル要素を選んで改修案を作り、その案をTEIの正式なWriterへ渡すのは後の段階とする。TEIでの保存・ビルド・外部Host実行の結果は独立に観測する。

### 2026-11-29：TEIの標準機能・既存コード・AI選定と接続する

Repositoryを単にフォルダー単位で表示するだけでなく、TEIによる構成情報がある場合は、**標準Recipe、データのContext、Provider、既存SQLや個別Operator、生成Targetとの関係**を、そのSourceが実際に説明できる粒度で探索できるようにする。何も宣言されていないソースコードから、AIが推測した依存を正式な契約として表示しない。

改修の候補を検討するときは、まず既存アプリと正本を保つ選択肢を含め、生成AIが対象の変更規模、既存技術、利用環境から導入方式を**提案**できる形を目指す。例えば既存Java／C#へ生成したライブラリを組み込むか、独立したモジュールや外部Providerとするかを、個々の案件の制約で選ぶ。SUIが実行可能なHostや既存のビルド系を勝手に変更するわけではない。

また、Gitで版を固定しても、実行に使われたSQL、Plugin、外部DBやTargetの依存閉包までは自動的に確定しない。改修を承認または再現するときは、TEIのBuild／Evidenceと実観測に基づいて、固定できた範囲だけを示す。この方向は[再構築計画の第13〜14節](sui_tei_reconstruction_distillation_plan.md)にまとめる。

## 10. 依存と利用の痕跡を、思考に使える関係へ変える（2026-11-30追補）

リポジトリ全体をSourceとして扱う利点は、単に大量のファイルを一度に検索できることではない。ファイルやモデルの関係を手がかりに、**「この概念は何を使い、どこで使われ、どの変更に影響するか」**という問いから次の調査へ進めることである。

TEIの[ソース管理改善 #6105](https://github.com/hat47x/tei-platform/issues/6105)では、`imports`、`invokes`、`test-selects`、`path-triggers`、`embeds`、`documents`、`historical-pin`、`external-consumer`、`unresolved`などの参照関係が検討されている。これらをそのままSUIの必須Schemaにするのではなく、**関係の根拠と観測方法を示す探索候補**として利用する。

一つのモデル要素から「参照する業務規則」「関連する設計文書」「検証を行うテスト」「実際に生成された成果物」へ潜れるとき、SUIはシステム改修のための思考キャンバスとして価値を持つ。ただし、コード上のimportやREADMEの記述だけでは、実際に実行されたことを証明できない。逆に、静的索引で参照が見つからないことも未使用の証拠にはならない。

TEI Studioの[Source現在性検証 #4583](https://github.com/hat47x/tei-platform/issues/4583)と[SHOの実エディタ検証 PR #54](https://github.com/hat47x/sho-composer/pull/54)からは、**検索結果→選択→原文編集→正式Writerの保存**が、それぞれ異なる資格を持つことが明らかになっている。SUIが扱うキャンバス上のモデル要素・検索候補を、編集対象の原byte位置や正式な変更権限へ自動昇格させない。

次期SUIで優先する一つの縦断は、Repositoryリンク→要素と参照関係を一部だけ展開→元資料へ復帰→SUIで改修の問いを記録→SHO／TEIへ限定的な編集案として渡す→Source現在性・Writer・別Reader・Exportを独立に確認する、という流れである。詳細な実証条件は[TEI再構築計画第15節](sui_tei_reconstruction_distillation_plan.md)に置き、二重の進捗台帳は作らない。

### 宣言された直接Readと、完全な変更影響を区別する

TEIの[Rule直接Readの型付き投影 PR #6364](https://github.com/hat47x/tei-platform/pull/6364)では、Ruleに宣言されたAttribute参照とLiteralを区別し、既存Source Indexの**Rule定義位置**へ結び付ける限定的な実装が進んでいる。2026年11月30日時点では未マージのPRで、参照WorkspaceをLoadして実Source Indexに結び付ける試験コードが追加された段階である。Product Reader／CIの合格、各入力の厳密なSource Span、実際のDB Readや完全な影響閉包が証明されたわけではない。

次期SUIでは、依存を単に「関係がある」という線にせず、**何を根拠に、どの範囲まで分かったか**で区別する。

| 探索で得る関係 | 利用者に説明すること | 主張しないこと |
| --- | --- | --- |
| Ruleの宣言済み直接Read | 対象Rule、参照したAttribute、Literalとの区別、Source Indexで確認した定義位置、観測版 | Literalをデータ参照とみなすこと、各入力の未確認Spanを捏造すること |
| Query・Native SQL・Providerの依存候補 | Sourceに現れたQueryやOperator、解析できた部分、Opaque／未解析の範囲 | SELECTで返していない列は使っていない、依存関係がすべて閉じた、と断定すること |
| 実行時の読取・変更影響 | 対応する実行記録・対象Source・実取得集合がある場合のみ別の根拠として提示 | 宣言済みの辺だけで、実DBを読んだことや本番への影響を証明すること |

最初のFixtureは、(a)一つのRuleにAttribute参照と型付きLiteralが混在、(b)別のRuleが同名のAttributeを別Sourceから参照、(c)Query内部の非出力列やSQLの`EXISTS`条件が取得集合に影響、(d)Source IndexのRule定義位置だけは分かるが入力Spanは分からない、(e)取得後にSourceが更新される、という組合せとする。

SUIのKJ・Constellationには**確定した直接参照**と**未調査の依存範囲**を併せて示し、後者を「関係なし」に変換しない。TEI #988／#2387／#1127等のOwnerに属する正式な依存解析・SQL意味解析を、SUI側に重複実装しない。ここで価値を検証するのは、改修前に調査すべき箇所を発見しやすくなるか、元Sourceへ戻って判断を修正できるかである。

### 意味IDの欠落・静的な「未使用」判定に引きずられない

TEIの[三要素モデル検証 #6113](https://github.com/hat47x/tei-platform/issues/6113)では、派生した関係表でRelation IDが残らないこと、Data Relationで参照される対象も一方の集計では「未使用」と表示されること、未知入力が黙って落ちることなどが報告された。**SUI側のRepository検索やConstellationは、そのような読取Projectionを無条件に確定済みの意味関係へ変換しない。**

最初の探索用Fixtureには、同名二ノードと同方向の平行二辺（各辺のIDを別にする）、別Sourceだが同一Content、同じDataが関係上の依存先だがFunctionから呼ばれていない例を含める。取得・表示・Export・原資料への復帰で、各要素の同一性と**関係の根拠**がどこまで残るかを比較する。失われた場合は明示的なLossとして示し、「SUI側で仮のIDを生成したから元のRelationを特定できた」とは主張しない。

この検証は[再構築計画の二つの価値軸と負例](sui_tei_reconstruction_distillation_plan.md)の情報統合側の独立した研究であり、TEI正式Writerの成立前にも設計・Fixture化できる。一方、編集・保存の実受理は従来の技術ゲートに従う。

## 11. 取得できた情報と、変更できる対象の境界（2026-11-30追補）

Repository全体をSUIへリンクすることと、その背後の各Providerへ同じQuery・集計・更新を実行できることは異なる。[TEI SmartDB一般化 #2622](https://github.com/hat47x/tei-platform/issues/2622)が検討するNative／Equivalent／Unsupported／Unknownは、**操作ごとの対応状況を説明する候補**であって、全Sourceに共通の実行許可ではない。SUIが関係図を表示する際も、Sourceの取得範囲（full／partial／未取得）と対応機能の確かさを別々に示す。Native SQLや手書きコードを持つ情報源であっても、標準Queryに無理に置換して正本を失わない。

特に、[TEIのView変更の逆写像 #2500](https://github.com/hat47x/tei-platform/issues/2500)は次期SUIのCanvas操作と接点が大きい。**表示上のOccurrenceやJOINの結果行は、更新可能な業務実体と一対一とは限らない。** 同じItemの複数配置、同一Nodeへ至る複数Path、N:M Relation、集計値をそれぞれ区別し、確定した元Subject／Edgeへ戻れない場合はread-onlyまたは候補として提示する。編集可能なViewであっても実Writer／Grant／別Reader確認は別の受入である。

[TEI PR #6257](https://github.com/hat47x/tei-platform/pull/6257)では、三つの後端経路の実PostgreSQL 17.12・参照実装6試験PASSが得られた一方、関係の全件性、方言差、更新範囲、正式認可、生成UI等は未対応として明示された。SUIの初回縦断では、**公開できるSourceのリンク→取得の完全性→明示的な関係の探索→元資料へ復帰**を先に検証する。その後、対象が一意に決まる単一Fieldの編集候補をTEIへ渡して正式保存を独立に検証する。

詳細な保証境界と負例は[TEI再構築・知見蒸留計画第17節](sui_tei_reconstruction_distillation_plan.md)へ集約する。SUI用のSQL実行器、第二の逆写像Engineや権限Hostは追加しない。

## 12. 複数ビューを巡っても元の関係を取り違えない（2026-12-01追補）

RepositoryやTEIモデルの関係をSUIのTable・Tree・KJ・Constellationへ投影するとき、**意味上の関係と表示上の線・配置を分ける**。次期SUIの一つのItem／Subjectが複数の場所に現れることは、情報の重複でも業務上の二重登録でもない。

TEIの[平行辺の表・図往復 #6091](https://github.com/hat47x/tei-platform/issues/6091)では、同じ始点・終点を持つ二本のEdgeの一方だけを選び、属性を変更したときに、もう一方を取り違えないための検証条件が課題になっている。次期SUIの最小Fixtureも、**元EdgeのID、向き、属性、選択したOccurrence、Source Revision**を別々に観測する。Canvasの別の位置に再表示したこと、Graphの線が重なったこと、同じラベルであることを元Edgeの同一性の証拠にしない。

さらに[TEI三要素モデルのPR #6473](https://github.com/hat47x/tei-platform/pull/6473)は、型付き宣言`crossReferences`が一部の表示Projectionには入力されず、それでも未使用判定では使用と数えられるという現状を記録した。したがって、SUIでは「**元定義にある関係**」「**このViewが実際に表示した関係**」「**別の実行・検査で確認した関係**」を区別し、表示されない関係を自動的に不存在としない。SUIで推測した関連候補もTEIの正式な関係へ無断昇格させない。

[TEI Rule直接Read PR #6364](https://github.com/hat47x/tei-platform/pull/6364)は2026-11-30にmain統合済みとなったため、前節の「未マージの候補」という記述は**当時の履歴**として残す。実SourceのRule定義位置を読み取る入口は前進した一方、Native SQLの全依存、入力Spanごとの証拠、実DB Readや現在のWriter権限には依然として別の検証が必要である。

### SUIで最初に確かめる利用体験

同じRepositoryの二本の関係線をキャンバスへ配置し、片方のSourceを開き、Tableで見ていたのと**同じ関係へ戻れるか**を確かめる。別のCanvasへ複製した表示の位置を変更しても元の関係IDは変わらないこと、未取得・欠落した関係があればそのことが分かることを確認する。

最初はread-onlyの往復だけでよい。特定のEdgeを変更する案は、後からTEIの型付きOperationへつなぐ。実Writerの成功、変更後の独立再読、E2不変は[再構築計画のCV-01〜07](sui_tei_reconstruction_distillation_plan.md)で個別に検証する。これを理由に、SUI専用のGraph正本、第二のRelation ID発行器、Reader／Writer、異なるViewを常時同期する新Hostを先行導入しない。

## 13. 検索結果と候補集合を、変更後にどう再確認するか（2026-12-01追補）

Gitリポジトリ全体を情報源として扱うとき、**見つけたファイル・モデル要素・Edgeが変わっていない**という事実は、「今でもこれが最も関係する要素である」「ほかに影響先がない」ことの証明にはならない。例えば改修対象に関連する上位5件を表示している間に、別ブランチや未表示の候補が変われば、結果の順位や影響範囲は変わり得る。

TEIの[変更影響研究 GE-41〜50](https://github.com/hat47x/tei-platform/issues/2493#issuecomment-7306136965)では、供給されたQuery IR・Context Bindingが正しい条件で`retain`／`recheck`／`unknown`を区別する隔離試験が進んだ。特に候補母集団を「選択済みの結果だけ」と誤宣言した場合、変化しても`retain`になり得ることが負例として確認された。実TEI Analyzer、実Provider、SUIのRepository Indexへの接続はまだ未実証である。

SUI側でまず区別するのは次の三つである。

| 利用者の操作 | 保持するもの | 更新後の扱い |
| --- | --- | --- |
| **要素をPinする** | 明示したSourceとModel／RelationのID、観測版、問いの中での役割 | 元Sourceの移動・変更・権限失効があれば再資格化。別対象へ自動付替えしない |
| **検索条件をPinする** | Query、条件、順位付け、対象範囲、参照するProviderと取得の完全性 | 条件は保持できるが、現在の結果集合は必要に応じ再評価する |
| **結果をSnapshotとして保存する** | その時点で実際に取得・表示した集合、出典・版・未取得範囲 | 過去の比較・AI出力・Exportの根拠として保持。最新結果で暗黙上書きしない |

Source Indexの版が変わっても、利用者が書いたKJの配置や解釈・未採用案はそのまま残し、必要な関係候補だけを再確認する。未解析Native SQL、部分的なRepository取得、AI類似検索の非公開Predicateについては、確定した依存閉包を装わず`unknown`や限定Coverageとして扱う。再評価が必要なことと、SUI・TEIの成果物をすべて再生成することも別である。

**最初の確認**は、固定した一件のRepositoryと二つのメモについて「新しい関連候補が追加された」「元のEdgeは不変」「Sourceの最新版が取得不能になった」を比較するread-only Fixtureとする。元資料に戻って、候補が変わる理由と判断の根拠を人間が検査できるかを測る。正式Writer・業務Effectは[TEI再構築計画第19節](sui_tei_reconstruction_distillation_plan.md)へ委譲し、SUIに第二のQuery EngineやReactive Runtimeを実装しない。

## 14. 発見したことと、見つからなかったことを区別する（2026-12-01追補）

SUIでGit Repository全体を参照しているとき、「このRuleが使うDataを一件見つけた」ことは、「ほかに依存がない」ことを意味しない。同じく「関連する上位5件を取得した」ことから、全Sourceの最良5件であることも導けない。**探索できた範囲での発見**と、**全件・不存在・順位の保証**を別々に説明する。

[TEIの経路・変更影響研究 GE-33〜50](https://github.com/hat47x/tei-platform/issues/2493#issuecomment-7306029108)では、選択済みの経路が残っていても競合する経路の追加・短縮やTie-breakで「最良」が変わること、部分取得や誤った依存宣言から強い保証を作れないことが確認された。合成試験の結果をGit全件索引やTEIの本番Providerの完全性へ一般化しない。

最初は一件の公開できるRepositoryと二つのメモを使い、(1)既存の依存関係が一つ見つかる、(2)まだ索引していないファイルに別の関係がある、(3)同順位の候補が追加される、(4)以前参照したSourceが読めなくなる、という四つを観察する。SUIのReaderやCanvasで**見つけた根拠・未取得の範囲・以前のSnapshot・利用者の判断履歴**を行き来できることを評価する。

この際、`not found`、`not indexed`、`not disclosed`、`not applicable`は異なる。ただし閲覧資格のないSourceについて、その存在や件数が分かる説明を出さない。実行時のSource Grantと、外部AIへの送信・公開資格も分離する。**全件性の保証ができない場合でも、出典付きの一件の発見には価値がある**というSUIの基本方針を保つ。

既存のSUI実装担当[Issue #3441](https://github.com/hat47x/sui-sensemaking/issues/3441)のRaw→Card→保存→別Process再読→元資料復帰が製品P0であることは変えない。上述はread-onlyの価値調査と将来の検証条件であり、独立したQuery Engine、索引の正本、更新HostをSUIに作る指示ではない。保証範囲と実証順序は[TEI再構築計画第20節](sui_tei_reconstruction_distillation_plan.md)へ集約する。

## 15. 元資料の同一性、依存の種類、開示資格を重ねて探索する（2026-12-02追補）

Git Repositoryを調査しているとき、一つのRuleとDataのつながりが見つかれば、その根拠を持ったままKJやConstellationへ置ける。しかし、そのつながりを使って**再計算すること、改修を確定すること、外部AIへ送ること**は、いずれも別の条件を必要とする。

[TEIの型付き依存研究](https://github.com/hat47x/tei-platform/issues/3791#issuecomment-7320232612)から、読取り・計算・確定・資源・資格の違いをSUIの探索時にも見失わない方針を取り込む。SUIに五種類の共通Edge型を必須化するのではなく、**何の判断に使う依存なのか**を、元Sourceや実行結果の出典とともに示せることを重視する。

例えば、同じTEIモデルの構造指紋が変わらなくても、モデルの診断やAuthorityLimitsは変わり得る。[TEI PR #6541](https://github.com/hat47x/tei-platform/pull/6541)で明示されたとおり、それらは構造Fingerprintの計算対象から除かれる。したがって「モデル指紋が同じ」は、古い検索結果を現在も公開してよい、現在も編集できる、過去の改修候補をそのまま適用できるという根拠にはならない。

[TEI PR #6482](https://github.com/hat47x/tei-platform/pull/6482)により、Ruleの宣言済み直接Readを一回のWorkspace Loadに結び付ける内部Inspectorは前進した。これは**宣言の読取Projection**であり、QueryやNative SQLの推移的な依存、実DB Read、現行Writer資格を網羅するものではない。SUIで関連線を見つけても、それらの未確認を「依存なし」と表示しない。

**最初の比較**では、(1)原文を引用してCardに残す、(2)元Sourceの位置だけを変更する、(3)構造が同じまま現在の閲覧資格を変更する、(4)関連候補の条件だけを改める、というケースを扱う。元Cardの内容・当時の判断は残しながら、Source復帰・再取得・再計算・現在の開示資格の必要性を分けて説明できるかを観察する。外部Operationの確定・失敗・応答喪失はTEIの正式な実行結果照会へ委ねる。

受入条件と技術的な限界は[TEI再構築・知見蒸留計画第21節](sui_tei_reconstruction_distillation_plan.md)へ集約する。旧SUIの新機能実装を再開したり、SUI専用の認可Authority・変更影響Engine・永続Claim Storeを追加したりするための提案ではない。

## 16. 将来の採否と停止条件

Repositoryのリンク登録、モデル要素へのドリルダウン、改修案の作成、成果物の参照は同じ道筋で使う。各段階で本当に発想と改修に価値があるかを確認し、単なる索引の規模や解析した要素数を成功指標にしない。

第二のConsumerが現れないうちに、SUI固有のGraphやModel IDをTEI全体のCanonical仕様へ押し込まない。巨大なGit Index Store、独自のAgent Host、汎用承認ワークフロー、Office互換エディタを標準搭載する前提も置かない。

短いRepositoryリンクとMarkdownだけで目的が果たせる場合は、そこで止める。必要性が確かめられたときに限り、TEIのSource Reader／Plugin／Generator、SHOの編集・出力、KONの保存API候補へ広げる。
