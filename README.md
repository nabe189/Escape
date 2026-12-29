# Escape

『8番出口』をヒントに、繰り返す通路で異変を探す一人称ゲームを作りながら Unity を学ぶプロジェクトです。

## 現在の進捗

制作中のシーンは [Escape.unity](Assets/Scenes/Escape.unity) です。床とライトを置き、`Character Controller` を付けた `Player` の子に `Main Camera` を配置しました。移動操作や異変を判定する仕組みはまだ実装していません。

## Unity で開く

1. このリポジトリをクローンします。
2. Unity Hub で、`Assets`、`Packages`、`ProjectSettings` があるフォルダをプロジェクトとして追加します。
3. Unity **6000.7.0f1** で開き、パッケージの読み込みが終わるまで待ちます。
4. Project ウィンドウで `Assets/Scenes/Escape.unity` をダブルクリックします。

ビルド設定には、テンプレート付属の `SampleScene` が登録されています。

## 使用したテンプレート

Unity の 3D URP テンプレート（`com.unity.template.urp-blank@17.3.2`）を使用しています。テンプレートのライセンス表記は [ThirdPartyNotices.md](ThirdPartyNotices.md) に記載しています。
