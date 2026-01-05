# 名刺管理アプリ - Business Card Manager

シンプルで使いやすい名刺管理モバイルアプリのデモです。

**デモURL**: https://unapis.github.io/meishi/

## 機能

- **名刺の登録・編集・削除**: 名前、会社名、役職、連絡先などを管理
- **カメラ撮影/画像取り込み**: 名刺の写真を保存（モバイル：カメラ撮影、PC：ファイル選択）
- **OCR機能**: 名刺画像から自動で情報を読み取り、フォームに反映
- **タグ管理**: カスタムタグを作成して名刺を分類
- **検索・フィルター**: 名前・会社名での検索、タグでの絞り込み
- **ダークモード対応**: システム設定に連動

## デモの使い方

1. 上記のデモURLにアクセス
2. 「設定」タブから「サンプルデータを読み込む」をタップ
3. サンプルの名刺とタグが読み込まれます
4. 各機能を自由にお試しください

## GitHub Pagesへのデプロイ方法

このリポジトリは `/meishi/` パスでホストされるように設定されています。

1. このリポジトリをフォークまたはクローン
2. リポジトリの Settings → Pages を開く
3. Source を「Deploy from a branch」に設定
4. Branch を「main」、フォルダを「/ (root)」に設定
5. Save をクリック
6. 数分後に `https://<username>.github.io/meishi/` でアクセス可能

## 技術スタック

- React Native + Expo SDK 54
- TypeScript
- NativeWind (Tailwind CSS)
- AsyncStorage (ローカルデータ保存)

## ライセンス

MIT License
