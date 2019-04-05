![](https://user-images.githubusercontent.com/45917183/55617934-3e353800-57d0-11e9-9224-b615002d36d3.PNG)
![](https://user-images.githubusercontent.com/45917183/55617976-5907ac80-57d0-11e9-9e2b-0e0576dcc9b8.PNG)
![](https://user-images.githubusercontent.com/45917183/55617989-615fe780-57d0-11e9-9278-0d37e2c59a90.PNG)

Welcome to the eStore wiki!

1. 기존의 eStore 프로그램을 이용했습니다. Product.jsp View page에서 상세페이지(ViewProduct)로 가는 링크를 달았습니다.

2. 그 링크를 클릭하면 /viewProduct/{productId} 형태로 url이 넘겨집니다.

3. 이 url은 ProductController.java의 viewProduct 메소드와 매핑이 됩니다.
   그 후, Product 객체를 만들어서 ProductService의 getProductById로 product를 저장합니다.

4. 저장된 객체(Product)를 model에 담고 view의 logical name으로 viewProduct 를 지정합니다.

5. viewProduct.jsp는 받아온 model을 띄웁니다. 이는 상세페이지로써 물건의 정보를 더욱 자세히 알 수
   있게끔 도와주는 페이지입니다.
