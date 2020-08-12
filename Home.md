## Convention for Contributing
### 브랜치와 커밋의 타입과 예제
---
브랜치와 커밋의 타입을 적되, 하단에 있는 타입만 사용해야 하는 것은 아닙니다.
본인이 한 일과 적절하다고 생각하는 타입이 있다면 적절히 사용하면 됩니다.(design 등)

**Example types**

- chore (프로덕션 코드가 바뀌지 않은 가벼운 일들)
- docs(or doc) (도큐먼트/문서화 업데이트)
- feat (새로운 기능/특징)
- fix (버그를 고침)
- hotfix(시급한 버그를 고침 - 현 production에 critical)
- refactor (production 코드를 리팩토링)
- style (Code의 스타일, 포맷 등이 바뀐 경우 - 세미콜론(;)이 빠졌다거나 등)
- test (테스트 코드 추가 및 업데이트)
- deps (Dependency와 관련 있는 내용)

### Git branch 이름 작명
---
브랜치 이름은 영어로 짓습니다.

슬래시(`/`)로 카테고리화 시키고, 뒤에 붙는 기능 및 내용을 대표하는 문구는 대시(`-`)로 연결합니다.

#### `branch type: 대표 내용을 간단한 단어의 조합으로 표기`

**Examples**

- `feat/init-structure`
- `feat/disconnected-push`
- `refactor/rename-variables`
- `fix/wrong-type-declarations`


### Git commit 메세지
---
먼저 해당 커밋의 타입을 적습니다.

커밋의 내용은 과거 시제를 사용하지 않고, 현재 무엇을 했는지 적고 명령형으로 적어 명확하게 내용을 알 수 있도록 합니다.

#### `commit type: 현재 형으로 무엇을 했는지 적되, 명령형으로 적기`

**Examples**

- `chore: 빌드 스크립트 추가`
- `doc: README.md에 대한 설명 추가`
- `feat: 통신 끊김 푸쉬 기능 추가`
- `fix: response 메시지 문제 제거`
- `hotfix: production에서 잘못 보내던 메시지 제거`
- `refactor: 4d3d3d3 커밋의 abuser check logic refactoring`
- `style: 탭을 2칸 띄어쓰기로 바꿈`
- `test: PushService에 대한 Mock Test`
- `deps: fluent-logger dependency 삭제`

참고 문헌 : [이 문서](http://karma-runner.github.io/0.10/dev/git-commit-msg.html) 와 [이 문서](https://seesparkbox.com/foundry/semantic_commit_messages)