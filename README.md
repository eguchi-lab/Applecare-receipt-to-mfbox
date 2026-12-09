# Mail Receipt to Money Forward Cloud Box

メール領収書を Gmail から拾い、本文PDFまたは添付PDFを Google Drive に保存します。
設定を有効にすると Money Forward クラウドBoxのメール取込アドレスへ PDF 添付メールを送ります。

## 対象メール

現在の対象ルール:

### AppleCare

```text
from:no_reply@email.apple.com subject:"Apple からの領収書です" newer_than:7d -label:mf-box-sent -label:mf-box-skip
```

さらに本文に `AppleCare` または `AppleCare+` が含まれるメールだけ処理します。
AppleCare はメールにPDF添付がないため、メール本文をPDF化します。
過去分をまとめて処理したい場合だけ、`newer_than:30d` や `newer_than:180d` に一時変更してください。

### Apple 請求金額のお知らせ

```text
from:noreply@email.apple.com subject:"請求金額のお知らせ" newer_than:30d -label:mf-box-sent -label:mf-box-skip
```

差出人が `noreply@email.apple.com`、件名が `請求金額のお知らせ: <番号>` 形式のメールを処理します（全角コロンにも対応）。
番号は固定せず、通常運用の検索期間は `newer_than:30d` とします。
AppleCareの差出人 `no_reply@email.apple.com` とは異なる専用ルールです。
添付された請求書PDFを原本証憑として保存・転送し、案内だけのメール本文はPDF化しません。PDFが複数あればすべて処理します。
PDFの内容は変更せず、ファイル名は下記の共通規則で付け直します。PDF添付がない場合はエラーにし、処理済みラベルを付けません。

### Google Workspace

```text
from:payments-noreply@google.com subject:"Google Workspace:" subject:"の請求書の用意ができました" newer_than:30d -label:mf-box-sent -label:mf-box-skip
```

差出人が `payments-noreply@google.com`、件名が `Google Workspace: <ドメイン> の請求書の用意ができました` 形式のメールを処理します。
ドメインは固定せず、受信した日本語のGoogle Workspace請求書メールを対象にします。
月次請求のため通常運用の検索期間は `newer_than:30d` とします。
添付された請求書PDFを原本証憑としてそのまま保存・転送し、メール本文はPDF化しません。PDF添付がない場合はエラーにし、処理済みラベルを付けません。
過去分も処理したい場合は、このルールの検索期間を一時的に広げてください。

### Microsoft 請求書

差出人が `microsoft-noreply@microsoft.com`、件名が `Microsoft 請求書 <請求書番号> の準備ができました` のメールを、過去30日分から検索します。
添付の請求書PDFをGoogle Driveに保存し、設定に従ってクラウドBoxへ転送します。PDF添付がない場合はエラーとして記録します。

### OpenAI ChatGPT

```text
from:noreply@tm.openai.com subject:"経費精算用の ChatGPT の請求書" newer_than:30d -label:mf-box-sent -label:mf-box-skip
```

差出人が `noreply@tm.openai.com`、件名が `経費精算用の ChatGPT の請求書` と一致するメールを処理します。
通常運用の検索期間は `newer_than:30d` です。
添付された請求書PDFを原本証憑として保存・転送し、案内だけのメール本文はPDF化しません。
添付名が `attachment` のように拡張子なしでも、Content-Type が `application/pdf` なら対象です。
PDFの内容は変更せず、ファイル名には `OpenAI_ChatGPT_Invoice` を使用します。本文に金額がない場合、ファイル名の金額部分は省略します。
PDFが複数あればすべて処理し、PDF添付がない場合はエラーにして処理済みラベルを付けません。

### Anthropic

```text
from:invoice+statements@mail.anthropic.com subject:"Your receipt from Anthropic, PBC" newer_than:30d -label:mf-box-sent -label:mf-box-skip
```

件名が `Your receipt from Anthropic, PBC` で始まるメールを処理します。
Anthropic はメールに添付されているPDFをそのまま保存・転送します。メール本文のPDF化はしません。

### Google Store Pixel Care+

```text
from:googlestore-noreply@google.com subject:"Pixel Care+" newer_than:7d -label:mf-box-sent -label:mf-box-skip
```

Google Store の Pixel Care+ 定期購入領収書を処理します。
Pixel Care+ はメールにPDF添付がないため、メール本文をPDF化します。

### PayPal Google Payments

```text
from:service-jp@paypal.com subject:"様への支払いを承認されました" newer_than:7d -label:mf-box-sent -label:mf-box-skip
```

PayPal から届く、グーグル・ペイメント合同会社への支払い承認メールを処理します。
差出人が `service-jp@paypal.com` で、件名に `グーグル・ペイメント合同会社` と `様への支払いを承認されました` が含まれるメールだけ対象にします。
PDF添付がある場合は添付PDFをそのまま保存・転送し、PDF添付がない場合はメール本文をPDF化します。

## PDFファイル名

生成されるPDF名は、同じ日付・同じ金額でも区別できるように、メール日時とGmailメッセージIDの末尾を含めます。

例:

```text
2026-09-16_121530_Apple_AppleCare_9800yen_ab12cd34ef.pdf
2026-09-19_175602_Anthropic_Receipt_110usd_ab12cd34ef.pdf
2026-09-19_194625_PayPal_GooglePayments_880yen_ab12cd34ef.pdf
2026-11-02_194741_GoogleWorkspace_Invoice_ab12cd34ef.pdf
2026-11-11_173606_Apple_Invoice_ab12cd34ef.pdf
```

Google Drive は同名ファイルを作成しても上書きしませんが、一覧上で区別しやすいように最初から一意に近い名前にしています。

## セットアップ

1. Google Apps Script の新規プロジェクトを作る。
2. `Code.gs` の内容を貼り付ける。
3. Drive に保存先フォルダを作り、フォルダ ID を控える。
4. `installDefaultProperties()` を実行する。
5. Apps Script の「プロジェクトの設定」からスクリプト プロパティを設定する。

必要なスクリプト プロパティ:

```text
DRIVE_FOLDER_ID=<PDF保存先のGoogle DriveフォルダID>
MF_BOX_EMAIL=<Money ForwardクラウドBoxのメール取込アドレス>
TEST_EMAIL=<テストコピーの送信先。通常は自分のメール>
SEND_TO_MF_BOX=false
SEND_TEST_COPY=true
MAX_THREADS=20
```

最初は `SEND_TO_MF_BOX=false` のままテストしてください。

## DRIVE_FOLDER_ID の確認方法

`DRIVE_FOLDER_ID` は、PDFを保存するGoogle DriveフォルダのIDです。

1. Google DriveでPDF保存先フォルダを作る。
2. そのフォルダをブラウザで開く。
3. アドレスバーのURLを確認する。

URLは次のような形になります。

```text
https://drive.google.com/drive/folders/1AbCdEfGhIjKlMnOpQrStUvWxYz
```

この場合、`DRIVE_FOLDER_ID` に入れる値は最後のこの部分です。

```text
1AbCdEfGhIjKlMnOpQrStUvWxYz
```

フォルダURLに `?usp=sharing` などが付いている場合も、`/folders/` の後から `?` の手前までがフォルダIDです。

## テスト手順

1. `previewAppleCareReceipts()` を実行する。
2. 実行ログに対象メールと Drive URL が出ることを確認する。
3. Drive に生成された PDF を開き、領収書として読めるか確認する。
4. `processAppleCareReceipts()` を実行する。
5. `TEST_EMAIL` に PDF 添付メールが届くことを確認する。
6. 問題なければ `SEND_TO_MF_BOX=true` に変更する。
7. 再度 `processAppleCareReceipts()` を実行し、クラウドBoxにPDFが入ることを確認する。

`processAppleCareReceipts()` が成功すると Gmail スレッドに `mf-box-sent` ラベルが付き、次回以降は対象外になります。

同じメールを再実行した場合は、同じファイル名のPDFがDrive内に既にあれば新規作成せず、既存ファイルを再利用します。
実行ログの `driveFileCreated` が `false` なら既存ファイルを使っています。

## 定期実行

動作確認後、Apps Script のトリガーで `processAppleCareReceipts()` を時間主導型にします。

おすすめ:

```text
1時間おき
```

トリガーに設定する関数は `previewAppleCareReceipts()` ではなく、`processAppleCareReceipts()` です。
`previewAppleCareReceipts()` は手動確認用で、処理済みラベルを付けません。

カード明細の未分類検知と連動させる場合でも、このスクリプト側は「領収書PDFを先にクラウドBoxへ置く」役割にしておくと安全です。

## ラベル

自動作成される Gmail ラベル:

```text
mf-box-sent
mf-box-skip
mf-box-error
```

`mf-box-error` が付いたスレッドは、ログを確認してから手動でラベルを外すと再処理できます。

## 注意

- Money Forward クラウドBoxのメール取込は添付ファイル保存用なので、このスクリプトはPDFを添付して送ります。
- Apple のメールHTMLが変わった場合、本文PDF化の見た目や金額抽出が崩れる可能性があります。
- Anthropic の添付ファイル形式やファイル数が変わった場合、PDF検出の調整が必要になる可能性があります。
- PayPal の件名や添付ファイル形式が変わった場合、対象条件やPDF検出の調整が必要になる可能性があります。
- 金額抽出はファイル名用です。仕訳金額の確定には Money Forward 側の明細とPDF本文を確認してください。
