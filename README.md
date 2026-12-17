# UltraGrid セルごとにマスクや表示書式を変更する方法

UltraGrid で、セルごとに入力マスクと表示書式を変えるサンプルです。
`InitializeRow` イベントで、行ごとに `DefaultEditorOwnerSettings` に `MaskInput` と `Format` を指定し、`EditorWithMask` を作ってセルの `Editor` に割り当てています。

## ポイント

- [Form1.cs](KB5225-SampleApp1/Form1.cs): `ultraGrid1_InitializeRow` で、1 行目の `Col1` セルには `#.000` と `N3`、2 行目には `#.0000` と `N4` を指定したエディターを割り当てています。

詳しい解説は、KB 記事「[UltraGrid セルごとにマスクや表示書式を変更する方法](https://kb.jp.infragistics.com/?p=5225)」を参照してください。

## 実行方法

Visual Studio でソリューション `KB5225-SampleApp1.sln` を開いて実行してください。
ターゲットフレームワークは .NET Framework 4.8 で、Infragistics Windows Forms の 20.2 (`Infragistics4.*.v20.2`) を参照します。Infragistics 製品のライセンスと、該当バージョンのアセンブリが必要です。
このサンプルは、作成時点の版のまま保存しています。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
