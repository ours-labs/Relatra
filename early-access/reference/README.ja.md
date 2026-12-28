# Relatra — Windows 先行提供

[English](README.md)

Relatra は、対応する Python プロジェクトの変更後に確認すべき候補を示します。Relatra 1.2.1rc1 は Windows 11 x64 向けで、個人利用・商用利用ともに無償です。入手前に [EA-1.0 の利用条件](TERMS.ja.md)、[重要事項](IMPORTANT.ja.md)、[データの取り扱い](DATA_HANDLING.ja.md)、[第三者の表示](THIRD_PARTY.md)をお読みください。

開発者は [Kazuki (kazuki1729)](https://github.com/kazuki1729) です。個人として [OURS Labs](https://github.com/ours-labs) を提供ブランドに用い、Relatra を運営・提供しています。保守担当は [kazuki1729](https://github.com/kazuki1729) です。

## Setup を始める前の確認

`Relatra-Setup.exe` は未署名です。未署名の Setup が許可される環境でのみ使用してください。公式の提供元を別途確認し、公開情報に記載された ZIP と Setup の SHA-256 をそれぞれ照合してください。ハッシュで確認できるのはファイルの同一性です。ZIP 内の `SHA256SUMS` は展開したファイルの確認に使えますが、入手元の証明にはなりません。署名が必須、Windows が警告を表示、入手元が不明、またはいずれかのハッシュが不一致の場合は中止してください。警告を回避したり Windows の保護を変更したりしないでください。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\Relatra-Windows-x64.zip
Get-FileHash -Algorithm SHA256 -LiteralPath .\Relatra-Setup.exe
```

最初のコマンドは ZIP を保存したフォルダーで実行してください。照合後に ZIP を展開し、展開先で2つ目のコマンドを実行してください。

## Relatra を使う

新規導入・更新は Setup での明示同意が必要です。拒否や取消では導入先や設定を変更しません。無人での導入・更新はできません。削除には同意は不要です。削除結果を確認し、必要なデータは別途バックアップしてください。

導入後は、Git の外に新しいフォルダーを作り、使い捨ての Python サンプルを数点置いてください。`relatra build` を実行し、確認画面を読みます。`relatra map --file example.py` の `example.py` は実在するファイルに置き換えてください。`relatra update` は解析マップを更新します。アプリを更新する場合は、公式の入手元から新しい一式を入手して照合し、Setup を手動で実行してください。Windows PowerShell 5.1 優先モードを選んだ場合、確認入力を伴うコマンドは導入先の `bin\relatra-cli.exe` を絶対パスで指定してください。解析はコードを実行せず、変更の安全性を証明するものでもありません。

Relatra の PowerShell ファイル補完では、ドットで始まる名前と、Windows で隠し属性またはシステム属性が付いたファイル・フォルダーを候補に出しません。ファイル補完に対応する場面では `.\example.py` のような相対パスも使えます。対象は Relatra の補完機能です。シェル標準の補完や、利用者によるパスの明示指定は変更しません。

## 不具合を報告する


リポジトリの一般公開後、通常の不具合は [GitHub Issues](https://github.com/ours-labs/Relatra/issues) で報告してください。内容が公開されるため、添付のない合成例から始め、非公開コード、認証情報、未加工のログは記載しないでください。脆弱性の疑いは [非公開報告フォーム](https://github.com/ours-labs/Relatra/security/advisories/new) が利用可能な場合に、そちらから送ってください。詳細を Issue に投稿しないでください。

## ライセンスとクレジット

Copyright (c) 2026 Kazuki (kazuki1729)。[MIT ライセンス](LICENSE)と[第三者の表示](THIRD_PARTY.md)を参照してください。MIT ライセンスで提供する部分を再利用する際は、次のクレジットを掲載していただけると幸いです。掲載は任意で、MIT ライセンスに条件を追加しません。

```text
Relatra — 開発: Kazuki (kazuki1729) — 提供ブランド: OURS Labs — https://github.com/ours-labs/Relatra
```
