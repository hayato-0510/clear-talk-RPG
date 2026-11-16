# clear-talk-RPG

パソコン甲子園2024 モバイル部門 **本戦出場**作品。
RPG形式で発話の練習ができるAndroidアプリです。

![タイトル画面の背景](app/src/main/res/drawable/title_screen_background_image.png)

## 概要

シナリオを選んでキャラクターとの会話を進める、RPG風の発話改善アプリです。
画面は次の4つで構成されています。

| 画面 | 内容 |
| :--- | :--- |
| タイトル | 起動画面 |
| シナリオ選択 | 練習するシナリオを選ぶ |
| シナリオ | キャラクターとの会話を進める |
| 結果 | 練習の結果を表示する |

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
