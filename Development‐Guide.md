> 💡 **AI 사용 안내:** 본 위키 문서의 초기 가이드라인 및 템플릿 구조는 AI 도구의 도움을 받아 정돈되었습니다.

# 🛠️ Development Guide (개발 환경 가이드)

본 문서는 사하구청 AI 상담사 프로젝트의 개발 환경 설정 및 코드 기여를 위한 가이드입니다. 

---

## 1. 사전 요구 사항 (Prerequisites)
- **Language:** Python 3.10 이상
- **Version Control:** Git

## 2. 개발 시작하기 (Installation)
자세한 로컬 환경 세팅 및 패키지 설치, 가상환경 활성화 방법은 아래의 [🚀 Getting Started](getting-started) 가이드를 참고하여 순서대로 진행해 주세요.

## 3. 브랜치 전략 및 개발 규칙
팀의 협업을 위해 아래 규칙을 준수해 주세요.
- `main` 브랜치로의 직접적인 push는 금지됩니다.
- 새로운 기능 개발 시 개별 브랜치(`feature/기능명`)를 생성하여 작업한 후, Pull Request(PR)를 통해 코드를 병합합니다.
- 코드에 반영해야 할 환경 변수가 추가될 경우, 반드시 `.env.example` 파일에도 함께 업데이트해 주세요.

---

### 🔗 관련 문서 살펴보기 (상호 링크)
- [🏠 메인 화면으로 돌아가기](Home)
- [🚀 Getting Started (시작 가이드)](getting-started)
- [🚑 Troubleshooting (문제 해결)](Troubleshooting)
