Welcome to the midas-bocchi wiki!

## 構成図


```mermaid
flowchart LR
subgraph internet[Internet]
    subgraph lan[LAN]
        subgraph raspberry[Raspberry Pi]
            konata[Konata<br>Reverse Proxy]
            eru[Eru<br>Analyze]
            haruhi[Haruhi<br>Application]
            yui[(Yui<br>Database)]
            rikka[Rikka<br>Task Server]
        end
        user[User]
        nas[NAS]
    end
    cloud[Cloud]
end
    user -- https://(app|eru).midas.home.arpa --> konata
    konata -- eru.midas.home.arpa --> eru
    konata -- app.midas.home.arpa --> haruhi
    eru -- metabase<br>midas_analyze --> yui
    haruhi -- midas_api --> yui
    rikka -- task --> yui
    rikka -- encryption --> nas
    nas -- synchronization --> cloud
style raspberry fill:#fdc
style lan fill:#C4E4B1
```


* User
  * システムのユーザ
  * Haruhi と Eru のアカウントを所持
* Konata
  * リバースプロキシサーバ
  * 静的なファイルを保持
  * eru.midas.home.arpa に対しては Eru へ、 app.midas.home.arpa に対しては Haruhi にプロキシされる
* Eru
  * 分析サーバ
  * Metabase で動いている
  * Eru 用の DB アカウントは二つある
    * metabase: Metabase の設定を管理するデータベースへアクセス(metabese に対して全権限を持つ)
    * midas_analyze: midas データベースの読み取り専用ユーザ
* Haruhi
  * アプリケーションサーバ
  * DB アクセスユーザとしては midas_api を持ち midas データベースへの全権限を持つ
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

