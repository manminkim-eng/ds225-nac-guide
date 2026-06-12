# 시놀로지 DS225+ NAS 설치 설명서

> 처음 NAS를 다루는 분도 그림만 따라 하면 완성되는, **시놀로지 DS225+ 구축 완전 가이드**
> 작업용/백업용 분리 · 주 1회 자동 백업 · USB 외장 2차백업 · 원격·모바일 접속

**MANMIN Engineering Platform** · 건축사 김만민

---

## 🔗 바로 보기

배포 후 아래 주소에서 열람할 수 있습니다 (저장소명에 맞게 변경).

```
https://manminkim-eng.github.io/ds225-nas-guide/
```

---

## 📂 파일 구조

| 파일 | 설명 |
|------|------|
| `index.html` | 설명서 본문 (자족형 단일 파일, 반응형, A4 인쇄 대응) |
| `og-image.png` | 공유 링크 카드용 이미지 (1200×630). 카카오톡·네이버·페북에서 표시 |
| `link-card.png` | 블로그 본문 삽입용 클릭 유도 카드 (1080×400) |
| `README.md` | 이 문서 |

---

## 🚀 GitHub Pages 배포 방법 (초보자용)

1. **새 저장소 만들기**
   GitHub 우측 상단 `+` → `New repository`
   - Repository name: `ds225-nas-guide` *(원하는 이름으로. 단, 정하면 아래 URL도 맞춰야 함)*
   - 공개 범위: **Public**
   - `Create repository`

2. **파일 4개 올리기**
   저장소 화면 → `Add file` → `Upload files` →
   `index.html`, `og-image.png`, `link-card.png`, `README.md`를 끌어다 놓고 `Commit changes`

3. **Pages 켜기**
   `Settings` → 좌측 `Pages` →
   - Source: **Deploy from a branch**
   - Branch: **main** / **/ (root)** → `Save`

4. **몇 분 뒤 접속**
   ```
   https://<본인-아이디>.github.io/ds225-nas-guide/
   ```

5. **공유 카드 URL 맞추기 (중요)**
   `index.html` 상단의 `og:image`·`og:url` 두 줄에 적힌
   `ds225-nas-guide`를 **2번에서 정한 실제 저장소명**으로 바꿔 주세요.
   그래야 네이버·카카오에 링크를 붙였을 때 `og-image.png`가 카드로 표시됩니다.

---

## 📝 다중 플랫폼 활용

- **GitHub Pages**: 본 `index.html` 그대로
- **네이버 블로그**: `naver-blog-post.md` 본문을 스마트에디터에 붙여넣고, 하단에 위 Pages 링크 + `link-card.png` 삽입
- **유튜브**: 영상 제작 시 설명란에 Pages 링크 연결

---

## ⚠️ 참고

- 모델 사양·호환성 정책은 변경될 수 있습니다. 하드 구입 전 시놀로지 호환성 목록과 현재 시세를 확인하세요.
- 기준: **DSM 7.3 (2025.10)** — 이 버전부터 WD Red Plus 등 서드파티 하드 제한이 해제되었습니다.

---

© MANMIN Engineering Platform · 개인 학습·참고용 가이드
