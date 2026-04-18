## 家計簿

### DDL

ここを参照: https://github.com/firedial/midas-bocchi/blob/main/azusa/initdb.d/101_ddl.sql

### ER 図

```mermaid
erDiagram
  m_balance }|--|| m_kind_element: ""
  m_balance }|--|| m_purpose_element: ""
  m_balance }|--|| m_place_element: ""
  m_kind_element }|--|| m_kind_category: ""
  m_purpose_element }|--|| m_purpose_category: ""
  m_place_element }|--|| m_place_category: ""
```

### m_balance

|カラム名|型|NULL可|キー|デフォルト|備考|説明|
|----|----|----|----|----|----|----|
| id                 | bigint(20) unsigned | NO   | PRI | NULL    | auto_increment |主キー|
| amount             | int(11)             | NO   |     | NULL    |                |金額|
| item               | varchar(50)         | NO   |     | NULL    |                |項目|
| kind_element_id    | bigint(20) unsigned | NO   | MUL | NULL    |                |種別要素の主キー(m_kind_element.id)|
| purpose_element_id | bigint(20) unsigned | NO   | MUL | NULL    |                |予算要素の主キー(m_purpose_element.id)|
| place_element_id   | bigint(20) unsigned | NO   | MUL | NULL    |                |場所要素の主キー(m_place_element.id)|
| date               | date                | NO   |     | NULL    |                |日付|
| created_at         | timestamp           | YES  |     | NULL    |                |作成日時|
| updated_at         | timestamp           | YES  |     | NULL    |                |更新日時|

### m_kind_element

|カラム名|型|NULL可|キー|デフォルト|備考|説明|
|----|----|----|----|----|----|----|
| id          | bigint(20) unsigned | NO   | PRI | NULL    | auto_increment |主キー|
| name        | varchar(20)         | NO   | UNI | NULL    |                |名前(一意)|
| description | varchar(20)         | NO   |     | NULL    |                |説明|
| priority    | int(11)             | NO   |     | 0       |                |表示の優先度|
| category_id | bigint(20) unsigned | NO   | MUL | NULL    |                |親カテゴリーの主キー(m_kind_category.id)|
| created_at  | timestamp           | YES  |     | NULL    |                |作成日時|
| updated_at  | timestamp           | YES  |     | NULL    |                |更新日時|

### m_purpose_element

|カラム名|型|NULL可|キー|デフォルト|備考|説明|
|----|----|----|----|----|----|----|
| id          | bigint(20) unsigned | NO   | PRI | NULL    | auto_increment |主キー|
| name        | varchar(20)         | NO   | UNI | NULL    |                |名前(一意)|
| description | varchar(20)         | NO   |     | NULL    |                |説明|
| priority    | int(11)             | NO   |     | 0       |                |表示の優先度|
| category_id | bigint(20) unsigned | NO   | MUL | NULL    |                |親カテゴリーの主キー(m_purpose_category.id)|
| created_at  | timestamp           | YES  |     | NULL    |                |作成日時|
| updated_at  | timestamp           | YES  |     | NULL    |                |更新日時|

### m_place_element

|カラム名|型|NULL可|キー|デフォルト|備考|説明|
|----|----|----|----|----|----|----|
| id          | bigint(20) unsigned | NO   | PRI | NULL    | auto_increment |主キー|
| name        | varchar(20)         | NO   | UNI | NULL    |                |名前(一意)|
| description | varchar(20)         | NO   |     | NULL    |                |説明|
| priority    | int(11)             | NO   |     | 0       |                |表示の優先度|
| category_id | bigint(20) unsigned | NO   | MUL | NULL    |                |親カテゴリーの主キー(m_place_category.id)|
| created_at  | timestamp           | YES  |     | NULL    |                |作成日時|
| updated_at  | timestamp           | YES  |     | NULL    |                |更新日時|

### m_kind_category

|カラム名|型|NULL可|キー|デフォルト|備考|説明|
|----|----|----|----|----|----|----|
| id          | bigint(20) unsigned | NO   | PRI | NULL    | auto_increment |主キー|
| name        | varchar(20)         | NO   | UNI | NULL    |                |名前(一意)|
| description | varchar(20)         | NO   |     | NULL    |                |説明|
| created_at  | timestamp           | YES  |     | NULL    |                |作成日時|
| updated_at  | timestamp           | YES  |     | NULL    |                |更新日時|

### m_purpose_category

|カラム名|型|NULL可|キー|デフォルト|備考|説明|
|----|----|----|----|----|----|----|
| id          | bigint(20) unsigned | NO   | PRI | NULL    | auto_increment |主キー|
| name        | varchar(20)         | NO   | UNI | NULL    |                |名前(一意)|
| description | varchar(20)         | NO   |     | NULL    |                |説明|
| created_at  | timestamp           | YES  |     | NULL    |                |作成日時|
| updated_at  | timestamp           | YES  |     | NULL    |                |更新日時|

### m_place_category

|カラム名|型|NULL可|キー|デフォルト|備考|説明|
|----|----|----|----|----|----|----|
| id          | bigint(20) unsigned | NO   | PRI | NULL    | auto_increment |主キー|
| name        | varchar(20)         | NO   | UNI | NULL    |                |名前(一意)|
| description | varchar(20)         | NO   |     | NULL    |                |説明|
| created_at  | timestamp           | YES  |     | NULL    |                |作成日時|
| updated_at  | timestamp           | YES  |     | NULL    |                |更新日時|

### m_fixed_balance

|カラム名|型|NULL可|キー|デフォルト|備考|説明|
|----|----|----|----|----|----|----|
| id                 | bigint(20) unsigned | NO   | PRI | NULL    | auto_increment |主キー|
| amount             | int(11)             | NO   |     | NULL    |                |金額|
| item               | varchar(50)         | NO   |     | NULL    |                |項目|
| kind_element_id    | bigint(20) unsigned | NO   | MUL | NULL    |                |種別要素の主キー(m_kind_element.id)|
| purpose_element_id | bigint(20) unsigned | NO   | MUL | NULL    |                |予算要素の主キー(m_purpose_element.id)|
| place_element_id   | bigint(20) unsigned | NO   | MUL | NULL    |                |場所要素の主キー(m_place_element.id)|

### template
|カラム名|型|NULL可|キー|デフォルト|備考|説明|
|----|----|----|----|----|----|----|
| id   | int(11)     | NO | PRI | NULL | auto_increment | 主キー |
| name | varchar(20) | NO |     | NULL |                | テンプレート名 |
 
### template_detail
|カラム名|型|NULL可|キー|デフォルト|備考|説明|
|----|----|----|----|----|----|----|
| template_id            | int(11)             | NO  | PRI | NULL |                | テンプレートの主キー(template.id) |
| seq                    | int(11)             | NO  | PRI | NULL |                | 並び順(1始まり) |
| type                   | tinyint(4)          | NO  |     | NULL | 1:収支, 2:予算移動, 3:場所移動 | 明細種別 |
| amount                 | int(11)             | NO  |     | NULL |                | デフォルト金額 |
| item                   | varchar(50)         | NO  |     | NULL |                | 項目 |
| kind_element_id        | bigint(20) unsigned | NO  | MUL | NULL |                | 種別要素の主キー(m_kind_element.id) |
| purpose_element_id     | bigint(20) unsigned | YES | MUL | NULL |                | 予算要素の主キー(m_purpose_element.id) |
| place_element_id       | bigint(20) unsigned | YES | MUL | NULL |                | 場所要素の主キー(m_place_element.id) |
| move_before_purpose_id | bigint(20) unsigned | YES | MUL | NULL |                | 移動元予算要素の主キー(m_purpose_element.id) |
| move_after_purpose_id  | bigint(20) unsigned | YES | MUL | NULL |                | 移動先予算要素の主キー(m_purpose_element.id) |
| move_before_place_id   | bigint(20) unsigned | YES | MUL | NULL |                | 移動元場所要素の主キー(m_place_element.id) |
| move_after_place_id    | bigint(20) unsigned | YES | MUL | NULL |                | 移動先場所要素の主キー(m_place_element.id) |

### m_kind_purpose_element_relation (作成中)

|カラム名|型|NULL可|キー|デフォルト|備考|説明|
|----|----|----|----|----|----|----|
| purpose_element_id | bigint(20) unsigned | NO   | | NULL    |                |主キー|
| kind_element_id | bigint(20) unsigned | NO   | | NULL    |                |主キー|

### m_kind_purpose_category_relation (作成中)

|カラム名|型|NULL可|キー|デフォルト|備考|説明|
|----|----|----|----|----|----|----|
| purpose_category_id | bigint(20) unsigned | NO   | | NULL    |                |主キー|
| kind_element_id | bigint(20) unsigned | NO   | | NULL    |                |主キー|

## 補助テーブル

### r_check_place_sum

|カラム名|型|NULL可|キー|デフォルト|備考|説明|
|----|----|----|----|----|----|----|
| id               | bigint(20) unsigned | NO   | PRI | NULL    | auto_increment |主キー|
| sum              | int(11)             | NO   |     | NULL    |                |その時の金額|
| place_element_id | bigint(20) unsigned | NO   | MUL | NULL    |                |場所|
| date             | date                | NO   |     | NULL    |                |日付|

