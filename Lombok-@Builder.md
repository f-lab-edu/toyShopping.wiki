## @Builder
- Lombok에는 @Builder Annotation을 사용할 수 있다. Model 객체를 생성할 때 Builder를 자동으로 추가해 주는 Annotation이다.
- 이를 이용하면 Builder Pattern을 적용할 수 있다.
### Builder Pattern
- Builder Pattern 장점
  - 불필요한 생성자의 제거
  - 데이터의 순서에 상관없이 객체생성 가능
  - 명시적 선언으로 이해하기가 쉽고 각 인자가 어떤 의미인지 알기 쉽다. **(가독성)**
  - setter 메서드가 없으므로 변경 불가능한 객체를 만들 수 있다. **(객체불변성)**
  - 한번에 객체를 생성하므로 **객체 일관성이 깨지지 않는다.**
  - build() 메서드가 null인지 체크해주므로 검증가능.

### @Builder 예시
```java
package com.iam.shopping.domain;

import lombok.Builder;
import lombok.Data;

@Data
@Builder
public class Item {
    private String itemId;
    private String itemName;
    private int price;
    private String categoryId;
    private UploadFile uploadFile;

}
```

```java
List<Item> itemList = items.stream()
                .map(itemDTO -> Item.builder()
                        .itemId(itemDTO.getItemId())
                        .itemName(itemDTO.getItemName())
                        .price(itemDTO.getPrice())
                        .categoryId(itemDTO.getCategoryId())
                        .uploadFile(new UploadFile(itemDTO.getUploadFilename(), itemDTO.getOriginalFilename()))
                        .build())
                .collect(Collectors.toList());
```