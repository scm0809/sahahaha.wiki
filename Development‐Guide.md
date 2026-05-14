# 🛠️ Development Guide (개발 환경 가이드)

본 문서는 로컬 환경에서 프로젝트를 실행하기 위한 세팅 가이드입니다.

## 1. 사전 요구 사항 (Prerequisites)
- Python 3.10 이상
- Git

## 2. 설치 및 실행 (Installation)
```bash
# 1. 저장소 클론
git clone [https://github.com/팀명/sahahaha.git](https://github.com/팀명/sahahaha.git)

# 2. 가상환경 생성 및 활성화
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# 3. 패키지 설치
pip install -r requirements.txt

# 4. 환경변수 세팅
# .env.example 파일을 복사하여 .env 파일을 만들고 OpenAI API 키를 입력하세요.

---
### 🔗 관련 문서 살펴보기
* [🏠 메인 화면으로 돌아가기](Home)
* [🚀 Getting Started (시작 가이드)](getting-started)
* [🚑 Troubleshooting (문제 해결)](Troubleshooting)