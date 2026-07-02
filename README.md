# auth-app-practice

## 概要
COACHTECH 教材 Tutorial 10-1「認証機能 ハンズオン演習」で作成した成果物です。
ログイン画面とダッシュボード画面を作成しました。

## 使用技術
- PHP 8.5.7
- Laravel 10.50.2
- Laravel Fortify（認証）
- MySQL

## 学んだこと
- Laravel Fortify を使ったユーザー登録 / ログイン / ログアウトの仕組み
- auth ミドルウェアでルートを保護する方法
- リダイレクト設定（ログイン後の dashboard、未ログイン時の login）

## 詰まったポイントと解決方法
- ログアウトボタンを押下した後に、ログイン画面に戻らなかったため、FortifyServiceProvider.phpを修正

## 動作確認
http://localhost/loginにアクセスし、完成イメージと同様の画面が表示されるか確認
