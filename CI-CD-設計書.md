## 概要

CI/CD についての説明。

## タグ管理

イメージを管理するにあたり、 git のタグと image のタグを併用する。

* 例として git に `{name}-v1.0.0` とタグ付けられているとする
  * `{name}` には konata, haruhi, yui, eru, rikka が入る
* ステージングビルドの際、新しくイメージを作ったものに対してタグ `stag-v1.1.0` と `stag-latest` をつける
  * マイナーバージョンの部分を 1 つアップさせる
* リリース時にイメージの昇格を行う
  * ステージングビルドしたイメージに `prod-v1.1.0` と `prod-latest` をつける
  * git の最新の main ブランチに `{name}-v1.1.0` をつける

## ビルド

main ブランチ or 開発ブランチで build を行う。  
url: https://github.com/firedial/midas-bocchi/actions/workflows/build.yaml

以下のディレクトリで **1つ前のコミット** と差分があるものに対して、ビルドが行われる。

* konata / nagisa
  * konata としてイメージ作成される
* haruhi
* yui
* eru
* rikka

差分があるディレクトリに対して、新しくイメージをビルドする。  
その際、タグ `stag-v1.x.0` と `stag-latest` のタグをつける。

## テスト

現状 URL だけを実施。  
上記ステージングビルド後のイメージ( `stag-latest` タグが付けられているイメージ)をつかってテストが行われる。

## 昇格

ステージングでのテストが終わればリリースを行う。  
main ブランチで昇格を実行する。
URL: https://github.com/firedial/midas-bocchi/actions/workflows/promote.yaml

## デプロイ

Raspberry Pi の方で、バックアップボタンを2秒以上押し続けてデプロイを行う。
