# Relatra — Windows 先行版の案内

[English](README.md) · [Relatra の概要](../README.ja.md)

Relatra 1.2.1rc1 は Windows 11 x64 向けの先行版です。個人・商用ともに無償です。EA-1.0 利用条件は、OURS Labs ブランドで Relatra を個人として運営・提供する Kazuki (kazuki1729) が、一式を外部利用者に初めて提供した時点で発効します。ここで文書を閲覧しても、導入や条件への同意にはなりません。

## 入手前に読む文書

[EA-1.0 利用条件](reference/TERMS.ja.md) · [重要事項](reference/IMPORTANT.ja.md) · [データの取扱い](reference/DATA_HANDLING.ja.md) · [第三者通知](reference/THIRD_PARTY.md) · [MIT ライセンス](reference/LICENSE)

## 入手と照合

1. [公式の v1.2.1rc1 プレリリース](https://github.com/ours-labs/Relatra/releases/tag/v1.2.1rc1)を開いてください。Release が公開され、Assets 欄に `Relatra-Windows-x64.zip` がある場合に限り入手できます。どちらかが確認できない場合、ミラーや出所不明のコピーを入手しないでください。GitHub が自動生成するソースのアーカイブはインストーラーではありません。
2. PowerShell で ZIP の保存先に移動し、`Get-FileHash -Algorithm SHA256 -LiteralPath .\Relatra-Windows-x64.zip` を実行してください。結果を Release 本文の ZIP の SHA-256 と照合してください。
3. 照合した ZIP を展開してください。展開先で `Get-FileHash -Algorithm SHA256 -LiteralPath .\Relatra-Setup.exe` を実行し、結果を Release 本文の Setup の SHA-256 と別途照合してください。

未署名のインストーラーが許可された環境でのみ Setup を使ってください。ハッシュはファイルの一致を確認するもので、発行元は認証しません。署名が必須、入手元が不明、ハッシュが不一致、または Windows が警告や実行拒否を表示した場合は中止してください。警告を回避したり保護設定を変更したりしないでください。導入・アプリの手動更新・削除は[パッケージ案内](reference/README.ja.md)をご覧ください。

通常の不具合と脆弱性が疑われる場合の報告先は、[セキュリティの案内](../SECURITY.ja.md)をご覧ください。
