# GVCS 학생 포털

급식·학사일정·학교 규정·학년별 스케줄러·스터디 블로그·커뮤니티·GPA 계산기를 한 곳에 모은 정적 웹 앱입니다.

**배포 주소:** https://stu5042-ops.github.io/gvst-portal/

## 구성

- `index.html` — 앱 전체 (단일 파일, 빌드 과정 없음)
- 외부 의존성: Pretendard 폰트(CDN), PeerJS(DM 테스트용 CDN), GPA OCR용 Paddle 모델(CDN)

## 기능

| 탭 | 설명 |
|---|---|
| 홈 | 오늘의 급식 요약, 다가오는 학사일정, 규정 바로가기 |
| 급식 | gvcs-es.org 급식 페이지를 CORS 프록시로 불러오고, 실패 시 저장된 스냅샷 표시 |
| 학사일정 | 월간 달력 + 일정 목록 |
| 학년별 스케줄러 | 학년/반/항목 필터, 일정 추가 (브라우저 localStorage) |
| 스터디 블로그 | 글 작성/목록 (localStorage) |
| 학교 규정 | 카테고리·키워드 검색, 아코디언 |
| 커뮤니티 | 게시판(localStorage) + PeerJS 기반 DM 테스트 |
| GPA 계산기 | 성적표 사진 OCR → 과목표 편집 → 가중 GPA 계산, CSV 저장 |

## 로컬 실행

```bash
# 별도 빌드 없이 파일을 열면 됩니다.
python3 -m http.server 8080
# http://localhost:8080
```

## 참고

- 브라우저 저장 기능(localStorage)은 기기별로만 유지됩니다. 여러 기기 공유에는 서버 저장소가 필요합니다.
- 급식/일정 데이터 출처: gvcs-es.org
- 디자인: 화이트 모노크롬 minimal (그라데이션·그림자 없는 플랫 UI, 반응형)
