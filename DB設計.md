# テーブル一覧  
  
## 商品情報テーブル・products  
・ID　id int pk/autoIncreament  
・商品名　product_name varchar nn  
・商品価格　product_price int nn  
・在庫数　product_num int nn  
・商品写真　product_img varchar  
・削除フラグ　del_flg　smallint default:0  
  
## ユーザー情報テーブル・users  
・ID　id int pk/autoIncreament  
・ユーザーEMAIL　user_email varchar nn/uq  
・ユーザーパスワード　 user_password int nn  
・ユーザー名前　 user_name varchar  
・ユーザー電話番号 user_tel varchar  
・ユーザー住所　 user_address varchar  
・削除フラグ　del_flg　smallint default:0  
  
  
## カート情報テーブル・cart  
・ID　id int autoIncreament  
・ユーザーID　user_id  varchar nn  
・商品ID　product_id  varchar nn  
・購入数 buy_num int  
・購入時間　cart_time datetime　default:now  
・削除フラグ　del_flg　smallint default:0  
  
  
## オーダー情報テーブル  
・ID　id int pk/autoIncreament  
・ユーザーID　user_id  varchar  
・商品ID　product_id  varchar  
・住所 order_address varchar nn  
・電話番号 order_tel  varchar nn  
・購入時間　order_time datetime　default:now  
・クレジットカードナンバー　varchar nn  
・削除フラグ　del_flg　smallint ・default:0  


## オーダー詳細情報テーブル  
・ID　id int pk/autoIncreament  
・オーダーID　order_id int fk(order.id)  
・商品ID product_id  varchar  
・購入数　product_num  varchar  
・商品価格   product_price  
・削除フラグ　del_flg　smallint ・default:0  
  
  
