## 🌭 Branch Strategy
### Git Repository
사진

### Organization
- Git Repository를 팀원들과 사용하기 위해 제공되는 GitHub의 협업 서비스이다
- 소속된 Repository를 Upstream Remote Repository(최신 소스코드 저장소)로 사용한다

### 형식
    type/domain/body


## 🍕 Commit Convention
### 형식
    [#이슈번호]type: subject
    body

- type
    - feat: 기능 추가
    - fix: 기능 변경 o 코드 수정 o
    - refactor: 기능 변경 x 코드 수정 o (버그 픽스나 기능 추가 없는 코드 변화)
    - style: 코드의 의미가 변경 안 되는 경우 (띄어쓰기, 포맷팅, 줄 바꿈 등)
    - chore: 기능 변경 x 코드 수정 x
    - test: 테스트 코드 추가/수정
    - design: CSS 등 사용자 UI 디자인 변경 [FE]
- subject
    - 제목은 50글자를 넘지 않도록 한다.
    - 개조식 구문 사용
        - 중요하고 핵심적인 요소만 간추려서 (항목별로 나열하듯이) 표현
    - 마지막에 특수문자를 넣지 않는다. (마침표, 느낌표, 물음표 등)
- body (선택)
    - 각 라인별로 balled list로 표시한다.
        - 예시) - 어쩌구
    - 본문의 양에 구애받지 않고 최대한 상세히 작성한다.
    - “어떻게”보다는 “무엇을" “왜” 변경했는지 설명한다.

## 🍔 Issue & PR Guide
    - 개발 전 Issue 발행 우선
    - Issue는 본인이 감당할 개발의 최소 단위로 발행하기
    - Git Convention을 반드시 지키기
    - 각자 Branch에서 개발 후 dev Branch로 PR하기 (dev, master로 push 금지)
    - PR에 댓글 적극적으로 남기기
    - 최소 한 명 이상의 PR승인이 이루어져야 Merge 가능