# EC-CUBE3 各ページで渡される変数一覧

## 全ページ・ブロック共通

* `app` : [[Eccube\Application]]
* `BaseInfo` : [[Eccube\Entity\BaseInfo]]
* `PageLayout` : [[Eccube\Entity\PageLayout]]
* `title` : タイトル文字列

## ブロック

### カゴの中 

`Block/cart.twig`

* `Cart` : [[Eccube\Entity\Cart]]

### カテゴリ 

`Block/category.twig`

* `Categories` : array\<[[Eccube\Entity\Category]]\>

### ログイン 

`Block/login.twig`

* `error ` : `$app['security.last_error']($request)`
* `email` : `$request->cookies->get('email')`
* `form` : [[Symfony\Component\Form\FormView]]

### 新着情報 

`Block/news.twig`

* `NewsList` : array\<[[Eccube\Entity\News]]\>

### 商品検索 

`Block/search_product.twig`

* `form` : [[Symfony\Component\Form\Form]]

## ページ

### 商品一覧ページ 

`Product/list.twig`

* `subtitle ` :  string
* `pagination ` :  [[Knp\Component\Pager\Pagination\SlidingPagination]]
* `search_form ` :  [[Symfony\Component\Form\FormView]]
* `disp_number_form ` :  [[Symfony\Component\Form\FormView]]
* `order_by_form ` :  [[Symfony\Component\Form\FormView]]
* `forms ` :  array\<[[Symfony\Component\Form\FormView]]\>
* `Category ` :  [[Eccube\Entity\Category]] 

### 商品詳細ページ

`Product/detail.twig`

* `subtitle ` :  string (商品名)
* `form` : [[Symfony\Component\Form\FormView]]
* `product` : [[Eccube\Entity\Product]]
* `is_favorite` : boolean

### MYページ

`Mypage/index.twig`

* `pagination ` :  [[Knp\Component\Pager\Pagination\SlidingPagination]]

### MYページ/会員登録内容変更(入力ページ)

`Mypage/change.twig`

* `form` : [[Symfony\Component\Form\FormView]]

### MYページ/会員登録内容変更(完了ページ)

`Mypage/change_complete.twig`

### MYページ/ログイン

`Mypage/login.twig`

* `error` :  string (エラー内容)
* `form` : [[Symfony\Component\Form\FormView]]
