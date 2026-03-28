
## フォーマット
 
```
E + カテゴリ番号 + 連番（3桁）
```
 
例: `E101`, `E201`, `E305`
 
## カテゴリ一覧
 
| カテゴリ | 範囲 | 概要 | HTTP Status |
|---------|------|------|-------------|
| バリデーション | E1xx | リクエストパラメータの不正 | 400 |
| 認証・認可 | E2xx | 認証・権限エラー | 401 |
| リソース | E3xx | データの存在・整合性 | 404 / 409 |
| システム | E9xx | サーバー側の想定外エラー | 500 |
 
## エラーコード一覧
 
### E1xx: バリデーション
 
リクエストパラメータが不正な場合に返す。クライアント側で修正可能なエラー。
 
| コード | 名前 | 説明 | HTTP Status |
|-------|------|------|-------------|
| E101 | INVALID_TYPE | 型が不正（例: 文字列を期待するフィールドに数値） | 400 |
| E102 | INVALID_RANGE | 値が範囲外（例: amount が 0 以下） | 400 |
| E103 | INVALID_FORMAT | フォーマット不正（例: 日付が YYYY-MM-DD でない） | 400 |
| E104 | INVALID_NULL | パラメータが null 不可なのに null | 400 |
| E105 | INVALID_LENGTH | 文字列長が不正 | 400 |
| E106 | INVALID_VALUE | 値が不正 | 400 |
| E107 | MOVE_SAME_ID | 移動元と移動先が同じ | 400 |
| E108 | USING_MOVE_ID | 移動先 ID を使っている | 400 |
| E109 | MISSING_REQUIRED | 必須パラメータが未指定 | 400 |

基本的には、以下の優先順位で判定する。

1. MISSING_REQUIRED (パラメータなし)
2. INVALID_NULL (パラメータが null)
3. INVALID_TYPE (型不正)
4. INVALID_RANGE (数字範囲不正)
5. INVALID_LENGTH (文字列長さ不正)
6. INVALID_FORMAT (文字列フォーマット不正)
7. INVALID_VALUE (その他の不正入力)

### E2xx: 認証・認可
 
認証・権限に関するエラー。
 
| コード | 名前 | 説明 | HTTP Status |
|-------|------|------|-------------|
| E201 | UNAUTHORIZED | 未認証（ログインが必要） | 401 |
 
### E3xx: リソース
 
データの存在や整合性に関するエラー。
 
| コード | 名前 | 説明 | HTTP Status |
|-------|------|------|-------------|
| E301 | RECORD_NOT_FOUND | 対象レコードが見つからない | 404 |
| E302 | PARENT_RECORD_NOT_FOUND | 参照先の親レコードが存在しない（外部キー制約: 1452） | 409 |
| E303 | CHILD_RECORD_EXISTS | 子レコードが存在するため削除不可（外部キー制約: 1451） | 409 |
| E304 | DUPLICATE_ENTRY | ユニーク制約違反（MariaDB: 1062） | 409 |
| E305 | PAGE_NOT_FOUND | ページが見つからない | 404 |
 
### E9xx: システムエラー
 
コードのバグや想定外のエラー。発生時はログに記録される。
 
| コード | 名前 | 説明 | HTTP Status |
|-------|------|------|-------------|
| E901 | UNEXPECTED_ATTRIBUTE_NAME | 想定外の attribute_name が渡された | 500 |
| E902 | UNEXPECTED_AMOUNT | 想定外の amount 値 | 500 |
| E903 | UNEXPECTED_DIFFERENCE_ID_MOVE | 移動処理で想定外の ID 差異 | 500 |
| E904 | UNEXPECTED_NULL_READ | 処理中に null の読み込み発生 | 500 |
| E999 | UNEXPECTED | その他の想定外エラー | 500 |
 
## レスポンス形式
 
```json
{
    "code": "E101",
    "message": "amount must be an integer type"
}
```
 
- `code`: エラーコード（固定値。クライアント側のハンドリングに使用）
- `message`: エラーの詳細（可変。デバッグ用の補足情報）
 
## 設計方針
 
- エラーの種別は `code` で判別し、`message` は補足情報として扱う
- バリデーションエラー（E1xx）はフィールドごとではなく種別で分類し、`message` でフィールド名を補足する
- システムエラー（E9xx）は本来到達しないコードパスで発生するバグ。ログに記録し調査対象とする
- E1xx〜E3xx はログに記録しない（`Handler.php` の `report` で制御）
- E9xx はログに記録する