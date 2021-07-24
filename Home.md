## IoT **室内環境計測** システム
- [1. ハードウェア](#1-ハードウェア)  
- [2. ファームウェア](#2-ファームウェア)  
- [3. Webサーバー](#3-webサーバー)  
- [4. データベース](#4-データベース)  
- [5. データ受信&データ保存](#5-データ受信データ保存)  
- [6. 管理ページ](#6-管理ページ)  
- [7. データ表示ページサンプル](#7-データ表示ページサンプル)
- [8. 最後に](#8-最後に)  
---
<div style="page-break-before:always"></div>

## 1. ハードウェア

構成
| 名称 | 型番 | メーカー |
| --- | --- | --- |
|CPU(マイコン)|Spesense|Sony|
|CO2センサー|SCD41|SCD41|
|通信モジュール|SIM7080G|SIMCOM|
|SIMカード|さくらセキュアモバイルSIM|さくらインターネット|

<span style="color: red; ">*ここに回路図*</span>

<span style="color: red; ">*ここに3D図*</span>

---
<div style="page-break-before:always"></div>

## 2. ファームウェア

開発言語 : mruby/c  

環境構築時に参考にしたサイト  
　[Windows10 gcc インストール](http://mingw-w64.org/doku.php)  
　[Windows10 Ruby インストール](https://prog-8.com/docs/ruby-env-win)  
　[mruby/cの開発環境の構築手順10個](https://www.fenet.jp/infla/column/technology/127-2/)  
　[Spresense mruby/cの環境構築](https://qiita.com/baggio/items/6da01ec23c3ad3950d53#hello-world-%E3%82%B5%E3%83%B3%E3%83%97%E3%83%AB%E3%82%B3%E3%83%BC%E3%83%89)  

ファームウェア開発時に参考にしたサイト  
　[mruby/c](https://www.s-itoc.jp/activity/research/mrubyc/)  
　[mruby/cで始めるオリジナルIoTデバイス作り](https://magazine.rubyist.net/articles/0059/0059-original_mrubyc_iot_device.html)  

<span style="color: red; ">*ここに開発環境インストール手順*</span>  
<span style="color: red; ">*ここにソースコード*</span>

---
<div style="page-break-before:always"></div>

## 3. Webサーバー
サーバー : さくらのレンタルサーバ スタンダード  

   * ディスク容量 100GB  
   * データベース MySQL 5.7  
   * サーバー nginx + Apache2.4系  
   * Rubyバージョン 2.5.x  


---
<div style="page-break-before:always"></div>

## 4. データベース

MySQL

<span style="color: red; ">*ここにER図*</span>

<span style="color: red; ">*ここにテーブル作成SQL*</span>

---
<div style="page-break-before:always"></div>

## 5. データ受信&データ保存
開発言語 : Ruby

<span style="color: red; ">*ここにソースコード*</span>

---
<div style="page-break-before:always"></div>


## 6. 管理ページ
開発言語 : Ruby

   * ユーザー登録/管理ページ  
    **主な機能**  
    - ユーザー登録/修正  
    - パスワード再発行  
    - アクセスレベル設定  
  

<span style="color: red; ">*ここに画面キャプチャー*</span>
   * デバイス管理ページ  
    **主な機能**  
    - デバイス登録/修正  
    - 補正値の設定  
    - アラート設定  
    - 死活監視設定  
    - エッジデバイスのデータアップロード間隔設定  


<span style="color: red; ">*ここに画面キャプチャー*</span>
   * データ管理ページ  
    **主な機能**  
    - データ一覧  
    - グラフ表示  
    - CSVダウンロード  


<span style="color: red; ">*ここに画面キャプチャー*</span>

<span style="color: red; ">*ここに全体のソースコード*</span>

---
<div style="page-break-before:always"></div>


## 7. データ表示ページサンプル
開発言語 : Ruby

<span style="color: red; ">*ここに画面キャプチャー*</span>

<span style="color: red; ">*ここにソースコード*</span>

---
<div style="page-break-before:always"></div>

## 8. 最後に  

このシステムは元々 C++、PHPで構成していたものを自身の学習として rmruby/c、Ruby で再構築しました。  
これから、IoTシステムを構築される方、IoTシステムを学習される方の参考になればと思い、  
エッジデバイスの回路図、基板のガーバデータを含めすべてのプログラムをオープンソースとして公開しています。  

[MITライセンス](https://opensource.org/licenses/mit-license.php)

