## 데모

### 헤더

![header-하위 메뉴 이벤트](https://user-images.githubusercontent.com/62249058/166181486-47cd405d-d39b-40bb-98d2-89c975ca3a6c.gif)

### 슬라이드

![개선된 슬라이드 이벤트](https://user-images.githubusercontent.com/62249058/166181566-30b15e34-a20b-492a-a882-df912d60aafd.gif)

### 마우스 호버 -> 배송 정보 노출

![마우스 호버 배송정보 노출](https://user-images.githubusercontent.com/62249058/166181605-e011e211-c9b8-466b-b2a9-ec11d56a12ff.gif)


## 어려웠던 점

한 번에 카테고리에 속하는 
모든 반찬 데이터를 갖고 있는 것이 아니라 우클릭을 하면 추가적으로 데이터를 요청하는 방식이다.  
처음 데이터를 요청하면 다음과 같이 데이터가 온다.  
![small sidedish 응답](https://user-images.githubusercontent.com/62249058/166181854-c21817f0-b56b-4dc4-9007-ef59823315f2.JPG)

`hasNext`가 `true`이면 우클릭을 할 수 있고, `false`이면 할 수 없다.  
클릭 가능 여부는 화살표에 마우스를 올렸을 때 색을 통해 알 수 있다. (검은색으로 바뀌면 클릭 가능)  