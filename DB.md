# 各テーブル

```
CREATE TABLE IF NOT EXISTS `user` (
  id           varchar(40),
  name         varchar(40)not null ,
  login_id         varchar(40) not null,
  hashed_password         varchar(40) not null,
  created_date datetime not null default CURRENT_TIMESTAMP,
  updated_date datetime not null default CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (id));

仮データ
INSERT INTO user (id,name,login_id,hashed_password) VALUES ('1','ゴン','hunter1','killua');

CREATE TABLE IF NOT EXISTS `book` (
  id            varchar(40),
  image_src     varchar(40) ,
  title         varchar(40) ,
  description   varchar(40) ,
  recommend_level    int(2) COMMENT "レビュー",
  user_id       varchar(40),
  FOREIGN KEY  (user_id)  REFERENCES user(id),
  created_date datetime not null default CURRENT_TIMESTAMP,
  updated_date datetime not null default CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY(id));
```