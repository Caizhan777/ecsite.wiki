# テーブル一覧  
  
## 商品情報テーブル・products  
・ID　id int pk/autoIncreament  
・商品名　product_name varchar nn  
・商品価格　product_price int nn  
・在庫数　product_num int nn  
・商品写真　product_img varchar  
・作成時間　created datetime default:now  
・更新時間　updated datetime  
・削除フラグ　del_flg　smallint default:0  
  
## ユーザー情報テーブル・users  
・ID　id int pk/autoIncreament  
・ユーザーEMAIL　user_email varchar nn/uq  
・ユーザーパスワード　 user_password varchar nn  
・ユーザー名前　 user_name varchar  
・ユーザー電話番号 user_tel varchar  
・ユーザー住所　 user_address varchar  
・作成時間　created datetime default:now  
・更新時間　updated datetime  
・削除フラグ　del_flg　smallint default:0  
     
## オーダー情報テーブル order  
・ID　id int pk/autoIncreament  
・ユーザーID　user_id  varchar  
・住所 order_address varchar nn  
・電話番号 order_tel  varchar nn  
・名前 order_name varchar nn  
・email order_email varchar nn  
・クレジットカードナンバー credit_code varchar nn  
・作成時間　created datetime default:now  
・更新時間　updated datetime  
・削除フラグ　del_flg　smallint ・default:0  
・支払い状態 buy_status int fk 


## オーダー詳細情報テーブル order_detail  
・ID　id int pk/autoIncreament  
・オーダーID　order_id int fk(order.id)  
・商品ID product_id  varchar  
・商品名　product_name varchar  
・購入数　product_num  int  
・商品価格   product_price  int  
・商品写真　product_img varchar  
・作成時間　created datetime default:now  
・更新時間　updated datetime  
・削除フラグ　del_flg　smallint ・default:0  

## 支払い状態詳細情報テーブル mtb_order_status  
・ID　id int pk/autoIncreament  
・状態名 status_name pk
  
