## 기본
- 클래스 선언부와 필드 사이에 공백 하나 추가
- 어노테이션은 클래스 혹은 메서드와 가장 관련된 것을 선언부와 가깝게
- 객체 필드와 메소드 파라미터에 ```final``` 무조건 붙이기
- 패키지명은 단수로
- DTO는 매개변수가 3개 이상일 경우 생성한다
- 생성자 선언 순서
  1. 기본 생성자
  2. 모든 파라미터를 받는 생성자
  3. 이후 파라미터가 많은 생성자가 상단에 오도록 선언

## Class Name
    Domain + Controller/Service/Repository

## Method Name (Camel Case)
    - C : create/register + 명사
    - R : find/get + 명사
    - U : update + 명사
    - D : delete + 명사

## DTO

    DTO(Data Transfer Object)는 Request와 Response로 나누어 제작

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