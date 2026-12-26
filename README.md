# RadioStateBerth 1.0 | PDFラジオボタン外観状態照合・同期

[配布ZIP](./RadioStateBerth-v1.0.zip) · English（配布ZIP内: README.en.md） · 技術・一次資料・検証（配布ZIP内: docs/evidence.md） · [MIT](LICENSE)

ラジオグループの保存値が /A なのに、画面や印刷にはBが選択済みと表示される。フォームの論理値 `/V` と各ウィジェットの外観状態名 `/AS` が食い違うことがあります。

RadioStateBerthは、**すでに保存されている論理 `/V` を明示的に採用し、既存の通常外観 `/AP /N` とラジオ属性から唯一に確定する状態に限り、利用者が選択したグループの各 `/AS` を追記で同期**します。論理値を書き換えたり、画像/外観ストリームを作り直したりしません。

両ページの同値ラジオを既存Vへ戻した実Poppler描画（配布ZIP内: examples/radio-proof.png）

## 1分で試す

Python 3.10+、無料のpypdf（検証版6.21.4）。CLIはオフライン。ZIP内の例は個人情報のない合成PDFです。展開済みフォルダで：

~~~sh
python radio_state.py audit examples/03-unison-multiple.source.pdf --report audit.json
python radio_state.py sync examples/03-unison-multiple.source.pdf synchronized.pdf --group 10 --expect-sha256 0bf03a5fbf27185a47fcf7d245eadd619eaa3401a9d8fd6ac8d7346a0f24f253 --report result.json
~~~

`--group` はauditに記載のルートフィールドの世代0オブジェクト番号。複数選択は繰り返します。自分のファイルでは監査票のSHA-256と対象を目視確認して指定してください。同じ原本との照合とグループ選択が必要です。同期先は既に保存された論理値であり、それが利用者の本来の意図かどうか判断しません。

- 既存値が1つのon-stateにのみ一致：そのウィジェットだけON、他OFF
- 同じon-stateが複数あり `RadiosInUnison` あり：一致する全ウィジェットがON。なし：どれを選ぶべきか一意でなければHOLD
- `/V /Off`：`NoToggleToOff` なしの場合のみ全部OFF。ありはHOLD
- 欠落/不明なV、`/Opt` による送信値指定、外観の不足、状態不一致で一意性がない場合、アクティブ文書などはHOLD

**PASS_STRUCTURAL**：選択対象の変更が必要なウィジェットだけ追記して再読込確認。**UNCHANGED**：選択グループはすでに一致、元とバイト同一の別名PDF。**HOLD**（終了2）：選択の一つでも保留なら修復版なし、診断JSONのみ。ファイル名はすべて別の新規パスにしてください。

## 保持するもの

元PDFを全バイトそのまま先頭に残し、変更対象widget辞書の新しい `/AS` 以外の意味を変更せず、追加xrefとtrailerのみを書きます。対象外のxref offset、全他オブジェクトの辞書/ストリーム、既存 `/V` /DV、AP stream参照・バイト、ページ描画命令を再読込照合。元trailerにIDがある場合、永続の第1 IDは保持し、第2 IDのみ新追記内容に基づき更新。

**旧状態も元revisionに残ります。** 平坦化・墨消し・機密削除・署名保存の用途ではありません。署名・暗号化・既存追記履歴・アクティブ文書は保留。既存の論理値が正しいか、人間の操作意図がどれかを推定しません。確認済みの文書コピーを使い、出力は元ファイルと同様に取り扱ってください。

## 実測

独立状態全列挙：1,800例、201,648状態割当。一意754、曖昧226、解なし820。独立生成PDF180件で76 PASS/104 HOLD、276 widgetのみ追記変更、844 AP状態参照/内容、元200,707B prefix、対象外xref保持を実測。

実Poppler26.05とMuPDF1.26.6、72/144 DPIの28合成PDF：12 PASS（11修正、1不変）、16構造HOLD。24 widgetのみ更新、元24,180B prefix保持。各アプリ7,056,000 RGB画素で候補と独立正常参照が完全一致、62ヶ所の選択/非選択中心色各一致。変更widget矩形＋2pxの外に生じた画素差0。元誤表示からの解消はPoppler27,320、MuPDF29,220画素（各11例）。同じVのunison両頁同時ONや非unison重複保留、未選択グループが古い状態のまま保持される例も確認しました。

別ID付き追加制御1件：永続ID保持・更新ID変更、2 widget追記、双方の実レンダラで正常参照588,000画素ずつ一致。これは主28例とは別です。

実アプリのクリック操作、再保存後の操作挙動、全PDFビューア、任意の図形内容の意味を保証するものではありません。既存APの命名と保存Vが正しいことを前提とした状態同期です。

## 限定範囲

受動・単一revisionのclassic xref PDF、世代0の連続間接オブジェクト、8MiB以下、4096オブジェクト、32ページ、64ルートフィールド、1グループ128widget、全512widget以下。平坦なルートfield＋別個のwidget（ページAnnotsに一度だけ）、非回転ページ、crop内で重ならない/接触しない矩形、通常表示/印刷フラグのみ。明示 `/FT /Btn` radio, allowed flags, explicit /V Name、通常AP/NにOffとonが各1個（別Formストリーム）、正のBBox、Matrixなし/標準identity。NeedAppearancesなし/false。選択対象にこの範囲外の構成があればHOLD。/Opt、XFA、署名、/AA /A等能動属性、埋め込み、計算順、名前ツリー、Metadata、未知のtrailer/obj stream/混在xref等は保留。対応外でも正当なPDFは存在します。

これは署名/セキュリティ/全PDF妥当性の認証ツールではありません。実アプリ検証はオリジナル合成図形のみに実施。

## 再現

~~~sh
python3 -B tests/oracle.py
python3 -B tests/test_cli.py
python3 -B tests/native.py new-native-results
python3 -B tests/test_evidence.py new-native-results
python3 -B tests/test_id.py new-native-results
python3 -B tests/visual.py new-native-results
~~~

CLI/pure state+PDF testsにpypdf。実描画に既存Poppler CLIとPyMuPDF、図にPillow。依存ソフトは同梱せずライセンスを収録。ネットワーク利用・外部画像・音声なし。
