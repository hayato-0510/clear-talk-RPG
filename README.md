# clear-talk-RPG

パソコン甲子園2024 モバイル部門 **本戦出場**作品。
RPG形式で発話の練習ができるAndroidアプリです。

![タイトル画面の背景](app/src/main/res/drawable/title_screen_background_image.png)

## 概要

シナリオを選んでキャラクターとの会話を進める、RPG風の発話改善アプリです。
話す練習をゲームの会話シーンの形にすることで、繰り返し声に出す練習を続けやすくしています。

登場キャラクター（カマキリ）:

![キャラクター](app/src/main/res/drawable/kamakiri.png)

## 画面と流れ

| 画面 | 内容 |
| :--- | :--- |
| タイトル | 起動画面。背景イラストとタイトルロゴ |
| シナリオ選択 | 練習するシナリオをカードから選ぶ。各カードに所要時間の目安を表示 |
| シナリオ | キャラクターの名前プレートと会話ウィンドウで会話が進む。セリフは1文字ずつ表示されるタイプライタ演出 |
| 結果 | 練習の結果と【一言コメント】を表示する |

## 工夫した点（UI）

- 会話ウィンドウは半透明のグレーにして、背景イラストの上でもセリフが読みやすいようにした
- セリフのタイプライタ表示は LaunchedEffect で1文字ずつ（50ms間隔）送る実装
- 画面遷移は Navigation Compose で構成し、各画面をパッケージごとに分けて実装した

## 担当

杉本 隼都はUIの実装を担当しました。

## 使用技術

- Kotlin
- Jetpack Compose（Material 3）
- Navigation Compose
- Android SDK 34（minSdk 24）

## 動かし方

Android Studio でプロジェクトを開くか、コマンドラインからビルドします。

```bash
./gradlew assembleDebug
```

生成されたAPKは `app/build/outputs/apk/debug/` に出力されます。

## プレイ中の画面

会話画面では、ぼかした学校の廊下の背景の上にキャラクターが表示され、画面下の半透明のウィンドウにセリフが1文字ずつ表示されます。実際にゲームで使われている背景とキャラクターです。

| 背景（学校の廊下） | キャラクター（カマキリ） |
| :---: | :---: |
| <img src="app/src/main/res/drawable/title_screen_background_image.png" width="420" alt="会話画面の背景"> | <img src="app/src/main/res/drawable/kamakiri.png" width="220" alt="キャラクターのカマキリ"> |
