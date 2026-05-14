**③ 세 번째 페이지: Troubleshooting**
* 우측 상단의 **[New Page]** 클릭
* **Title:** `Troubleshooting`
* **Content:** 복붙 후 **[Save page]** 클릭!
```markdown
# 🚨 Troubleshooting (문제 해결)

개발 중 자주 발생하는 에러와 해결 방법을 정리한 문서입니다.

## 🧨 1. ChromaDB SQLite 버전 에러
**증상:** `RuntimeError: Your system has an unsupported version of sqlite3...`
**해결법:** `pip install pysqlite3-binary`를 실행하고, 코드 최상단에 아래 코드를 추가하세요.
```python
__import__('pysqlite3')
import sys
sys.modules['sqlite3'] = sys.modules.pop('pysqlite3')

---
` ``` `
### 🔗 관련 문서 살펴보기
* [🏠 메인 화면으로 돌아가기](Home)
* [🚀 Getting Started (시작 가이드)](getting-started)
* [🛠️ Development Guide (개발 가이드)](Development-Guide)