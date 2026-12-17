# STRUCTURE · suabella-sample

```
suabella-sample/
├─ index.html              한 페이지 전체(CSS · JS 인라인 · sample_base 포함)
├─ sb-pretendard.woff2     본문(Pretendard 300–700 · 화면 글자 서브셋)
├─ sb-hahmlet.woff2        제목 명조(Hahmlet 200–500 · 제목 글자만 · 「」 없음)
├─ sb-jost.woff2           영문 라벨(Jost 300–500 · 기본 라틴)
├─ sb-petal.webp           첫 화면 꽃잎
├─ sb-body.webp            수아본 도면 흑백 상체(853×543 · 번호 좌표 = 이 크기 기준)
├─ sb-veil.webp            웨딩 베일
├─ sb-flower.webp          꽃 띠 문장 배경
├─ sb-logo.png             한글 세로 로고(투명 · 푸터는 CSS로 흰색)
├─ sb-mark.png             리본 마크(초대장 봉인)
├─ favicon-sb.png          파비콘(마크 + 크림)
├─ og-sb.jpg               공유 썸네일 1200×630
├─ wrangler.toml           name = suabella-sample
├─ .assetsignore           배포 제외(img · CHANGELOG · STRUCTURE 등)
├─ CHANGELOG.md · STRUCTURE.md
└─ img/                    인스타 저장 원본 262장 + _원문.md (배포 안 됨)
```

## 화면 순서 (index.html)
- 헤더(sticky · 불투명 크림): 로고 | 수아본 · 프로그램 · 웨딩 · 지점 | 압구정 예약(네이버) · 광주 예약(카톡). 900 미만 = 로고 줄 + 메뉴 줄(.snav) · --head 108px.
- #top 첫 화면: 제목 + 설명 + 두 지점 한 줄 + 예약 버튼 2 | 꽃잎 사진. 빨간 선(.flow · PC) / 흰 선(.flow2 · 900 미만 사진 위) 1.8초 그려짐(setInterval).
- #name 이름 풀이(dl.eq 수아하다 + 벨라 = 수아벨라) + 소개 3문장.
- #suabone 와인 배경 도면: figure.plate(사진 + svg.marks 번호 5 · 쇄골 선) + ol.tech 버튼 5 · 2.8초 자동 순환 · 누르기/올리기 = 멈춤.
- #program 지점 스위치(.switch[data-br]) + 초대장(.invite · 첫 방문가 지점별) + 메뉴(.cat 4 · 괄호 표기 .ap/.gj).
- #wedding 베일 사진 + 문구 + 가격 2.
- .band 꽃 띠 문장.
- #branch 지점 카드 2(.ap-card · .gj-card · 구글 지도 주소 검색) · PC 나란히 · 900 미만 탭(.br-tabs)으로 하나씩.
- 푸터(와인) · 900 미만 하단 바(압구정 예약 · 광주 예약 · 오시는 길).

## 지점 상태
- `<html data-br="ap|gj">` 하나로 관리. `.ap`/`.gj` 글자 숨김 · 카드 `.is-off`(900 미만만 숨김). 모든 `button[data-br]`가 같은 상태를 씀(프로그램 스위치 = 지점 탭).
