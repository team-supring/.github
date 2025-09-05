# Spec Up Project

## 📋 프로젝트 개요
이 프로젝트는 Spring Boot와 Next.js를 사용한 풀스택 웹 애플리케이션입니다.

## 🏗️ 프로젝트 구조
```
spec-up-project-main/
├── backend/                 # Spring Boot 백엔드
│   ├── src/
│   ├── pom.xml
│   └── mvnw
├── frontend/               # Next.js 프론트엔드
│   ├── src/
│   ├── package.json
│   └── next.config.ts
├── src/                    # 메인 Spring Boot 프로젝트
│   ├── main/java/
│   ├── main/resources/
│   └── main/webapp/
├── GIT_COLLABORATION_RULES.md  # Git 협업 규칙
├── SETUP_REMOTE_REPO.md        # 원격 저장소 설정 가이드
└── README.md                   # 이 파일
```

## 🚀 시작하기

### 1. 프로젝트 클론
```bash
git clone https://github.com/본인아이디/저장소명.git
cd 저장소명
```

### 2. 백엔드 실행 (Spring Boot)
```bash
cd backend
./mvnw spring-boot:run
```
이후 localhost:8080으로 접속하면 node.js 만든 웹페이지가 접속됨 현재는 아직 node로 백엔드 개발 하지않았기때문에 아무것도 뜨지가 않음음

### 3. 프론트엔드 실행 (Next.js)
```bash
cd frontend
npm install
npm run dev
```

** 주의점 : 해당 경로 파일을 cmd 에서 ★정확한 경로에서 실행시켜야함 
(ex C:spec-up-project-main/spec-up-project) 여기서 main 폴더를 실행시키는 것이아니라,
main 폴더 안에있는 spec-up-project를 실행 시키기에  cd C:spec-up-project-main/spec-up-project 으로 경로 변경해줘야함

이유는 main 폴더에서는 react next.js 환경 뿐만아니라 spring boot 자바 환경도있기에 한번에 다 실행되지않아 오류가나 실행되지않음. 


이후 localhost:3000 으로 접속하면 해당 웹페이지가 접속됨


## 🔧 개발 환경

- **Java**: 17+
- **Maven**: 3.6+
- **Node.js**: 18+
- **Spring Boot**: 3.x
- **Next.js**: 14+

## 📚 주요 문서

- [Git 협업 규칙](./GIT_COLLABORATION_RULES.md) - Trunk-based 개발 방식
- [원격 저장소 설정](./SETUP_REMOTE_REPO.md) - GitHub 연결 가이드

## 🤝 협업 규칙

이 프로젝트는 **Trunk-based 개발 방식**을 사용합니다:

1. **main 브랜치에서 직접 작업하지 않음**
2. **새 작업은 feature 브랜치로 시작**
3. **Pull Request를 통한 코드 통합**
4. **코드 리뷰 필수**

자세한 내용은 [GIT_COLLABORATION_RULES.md](./GIT_COLLABORATION_RULES.md)를 참고하세요.

## 📝 라이선스

이 프로젝트는 MIT 라이선스 하에 배포됩니다.

---

**💡 팁**: 개발을 시작하기 전에 반드시 Git 협업 규칙을 읽고 이해하세요!

## Commit Message

| 이모지 | 유형        | 설명                                                   | 예시                                              |
|--------|-------------|--------------------------------------------------------|---------------------------------------------------|
| ✨      | feat        | 새로운 기능 추가                                       | ✨ feat: 버튼 컴포넌트 디자인 변경                 |
| 🐛      | fix         | 버그 수정                                               | 🐛 fix: 이메일 필드가 비어 있을 때 발생하는 오류 수정 |
| ⚡      | update      | Fix와 달리 원래 정상적으로 동작했지만 보완의 개념       | ⚡ update: 에러 팝업 기본 alert에서 UI Modal 컴포넌트로 수정 |
| ♻      | refactor    | 코드 리팩터링 (기능 변경 없음)                         | ♻ refactor: 사용자 인증 로직을 서비스 레이어로 분리 |
| 🎨      | design      | CSS 등 사용자 UI 디자인 변경                           | 🎨 design: 메인 페이지에 CSS 그리드 레이아웃 적용   |
| 🛠️      | chore       | 빌드 업무 수정, 패키지 매니저 수정                      | 🛠️ chore: React 버전을 16.8로 업데이트             |
| 📚      | docs        | *.md, *.txt와 같은 문서 파일 수정                      | 📚 docs: README.md에 시스템 구성도 추가            |
| 💬      | comment     | 주석 추가 및 변경                                      | 💬 comment: 복잡한 정렬 알고리즘 설명을 위한 주석 추가 |
| 💄      | style       | 코드 스타일 변경 (세미콜론 누락, 로직 변경 없음)        | 💄 style: 들여쓰기 적용, 빠진 중괄호를 추가하여 코드 가독성 향상 |
| 🗑️      | remove      | 파일 삭제                                              | 🗑️ remove: 더 이상 사용되지 않는 로컬 스토리지 헬퍼 함수 삭제 |
| 🚚      | rename      | 파일 혹은 폴더명 수정 또는 이동 작업만                 | 🚚 rename: 컴포넌트 파일명을 더 명확하게 변경       |

## Code Review

| 이모지 | 용어        | 설명                                                                                         |
|--------|-------------|--------------------------------------------------------------------------------------------|
| ✍      | LGTM        | (Look Good To Me) 내가 보기엔 괜찮아                                                          |
| ✍      | SGTM        | (Sounds Good To Me) 나에게는 좋다. PR(Pull Request)를 날리면 Reviewer가 LGTM 대신 SGTM으로 작성하는 경우도 있다. |
| ✍      | IMO         | (In My Opinion) 내 생각에는, 개인적인 의견 입니다만.                                            |
| ✍      | IMHO        | (In My Humble Opinion) 제 견해는... (IMO 보다 조금 더 격식있음)                                   |
| ✍      | FYI         | (For Your Information) 참고로                                                                  |
| ✍      | ASAP        | (As Soon As Possible) 가능한 빨리, 최대한 빠르게                                                |
| ✍      | TL;DR       | (Too Long; Didn't Read) 보통 문장 앞 부분에 긴 글을 요약할 때 쓰인다.                           |
| ✍      | PTAL        | (Please Take Another Look) 제발 좀 봐주세요. 리뷰어가 리뷰를 해주다가 중간에 stop된 상태에서 리뷰좀 해달라고 부탁할때 쓰는 것으로 보인다. |
| ✍      | AFAIK       | (As Far As I Know) 내가 알기에는, 내가 기억하는 한                                               |
</div>
