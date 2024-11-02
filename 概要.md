Welcome to the midas-bocchi wiki!

## 構成図


```mermaid
flowchart LR
subgraph internet[Internet]
    subgraph lan[LAN]
        subgraph raspberry[Raspberry Pi]
            konata[Konata\nReverse Proxy]
            eru[Eru\nAnalyze]
            haruhi[Haruhi\nApplication]
            yui[(Yui\nDatabase)]
            rikka[Rikka\nTask Server]
        end
        user[User]
        nas[NAS]
    end
    cloud[Cloud]
end
    user -- https://midas.home.arpa --> konata
    konata -- /eru --> eru
    konata -- / --> haruhi
    eru -- metabase\nmidas_analyze --> yui
    haruhi -- midas_api --> yui
    rikka -- task --> yui
    rikka -- encryption --> nas
    nas -- synchronization --> cloud
style raspberry fill:#fdc
style lan fill:#C4E4B1
```


* User
  * 使用するユーザ
  * Haruhi と Eru のアカウントを所持
* Konata
  * リバースプロキシサーバ
  * /eru に対しては Eru へ、 / に対しては Haruhi にプロキシされる
* Eru
  * 分析サーバ
  * Metabase で動いている
  * Eru 用の DB アカウントは二つある
    * metabase: Metabase の設定を管理するテーブルへアクセス(metabe に対して全権限を持つ)
    * midas_analyze: midas テーブルへの読み取り専用ユーザ
* Haruhi
  * アプリケーションサーバ
  * DB アクセスユーザとしては midas_api を持ち全権限を持つ
* Yui
  * DB サーバ
  * midas と metabase の二つのデータベースを持つ
* Rikka
  * タスクサーバ
  * DB には task ユーザでアクセス
    * midas と metabase に対して全権限を持つ
  * NAS へのバックアップもする
    * その際、暗号化(AES-256-CBC)をして Raspberry Pi の外では暗号化ファイルとして扱う
* NAS
  * LAN 内に存在
  * クラウドへの同期をしている

