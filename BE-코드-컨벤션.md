## 기본
- 클래스 선언부와 필드 사이에 공백 하나 추가한다.
- 어노테이션은 클래스 혹은 메서드와 가장 관련된 것을 선언부와 가깝게한다.
- 객체 필드와 메소드 파라미터에 ```final``` 무조건 붙인다.
- 패키지명은 단수로 한다.
- DTO는 매개변수가 3개 이상일 경우 생성한다.
- 생성자 선언 순서
  1. 기본 생성자
  2. 모든 파라미터를 받는 생성자
  3. 이후 파라미터가 많은 생성자가 상단에 오도록 선언

## Class
```
Entity(도메인) + Controller/Service/Repository
```

## Method
### Presentation Layer
- CUD는 save, update, delete로 통일한다.

- 단일건에 대한 Read의 경우에는 파라미터에 따라 정한다. ```findById(final long Id)```

- 복수건에 대한 Read의 경우 메서드 네임에 도메인 복수명과 파라미터에 대해서 작성한다. ```findByMemberId(final long memberId)```

- Read를 할 때 URL이 /me로 끝나는경우 My로 시작하는 메서드 네이밍으로 작성한다. ```url : /api/category/me -> findMyCategories(final long MemberId)```
  - 예외: ```Member``` 도메인은 findMe()로 한다.

### Service Layer
- CUD는 컨트롤러 메서드와 네이밍을 통일한다.

- Read의 경우에는 파라미터에 따라 네이밍을 정한다. ```findByIdAndMemberId(final long Id, final long memberId)```

- 검증에 대한 로직을 Repository에서 처리하고 불가피하게 검증을 하는 로직이 필요한경우 validate로 시작하고 검증하려는 로직에 대해서 적는다.
```validateExistCategory(final long Id)```

### Repository Layer
- Spring Data Jpa가 지원하는 쿼리 메서드를 작성하는 네이밍 방식과 통일한다. 
[[Spring Data Jpa 쿼리 메서드]](https://docs.spring.io/spring-data/jpa/docs/current/reference/html/#jpa.query-methods)

- 조회에 관한 메서드는 getXXX() 시작 하도록 통일한다.

## DTO
- DTO(Data Transfer Object)는 Request와 Response로 나누어 제작한다. ```SignUpRequest, SignUpResponse```

## Test Code
- 테스트 메서드명을 한글로 작성한다.

- 테스트 메서드의 ```@DisplayName``` 어노테이션을 생략한다.

- 테스트가 어려운 외부 서비스는 Test Double을 적용한다.

- Test Fixture는 Inner Class를 활용한 메서드 체이닝을 적극 활용한다.

- 테스트 클래스의 bean 주입은 필드 주입을 사용한다.

- given, when, then 주석을 명시적으로 붙인다. 생략하지 않는다.
  - given, when, then 절을 나누기 곤란한 경우 given, when & then 과 같이 ```&``` 으로 합쳐 작성한다.
    ``` 
    // given & when
    // when & then
    // given & when & then
    ```
- 예외케이스에 대한 테스트 메서드 네이밍은 ```~ 하면 예외가 발생한다.```로 통일한다.
```
 @Test
 void 없는_이미지를_조회하려_하면_예외가_발생한다() {
     // given
     // when & then
 }
```
- 생성로직에 대한 테스트 메서드 명은 ```~ 생성한다.```로 통일한다.
```
 @Test
  void 카테고리를_생성한다() {
      // given
      // when
      // then
  }
```