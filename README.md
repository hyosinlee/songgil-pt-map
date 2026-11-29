# 손길 (Songgil) — 물리치료사·PT 선생님 지도

내 주변 물리치료사·PT 선생님을 **사람 단위**로 비교하는 재활·운동 지도 웹앱 프로토타입입니다.
네이버·카카오 지도 리뷰가 병원·센터 단위로만 쌓이는 틈을 겨냥해, 선생님 개인의
주력 스타일·자격·이수 교육·실제 후기 태그를 지도에서 확인하고 1회 체험·상담으로 연결합니다.

- **라이브 데모**: GitHub Pages 배포 후 `https://hyosinlee.github.io/songgil-pt-map/`
- **단일 파일 정적 앱**: `index.html` 하나로 동작 (빌드·의존성 없음)

## 실행

```bash
# 방법 1: 파일을 그대로 연다
open index.html

# 방법 2: 로컬 서버
python3 -m http.server 8080
# → http://localhost:8080
```

## 구현된 기능

| 영역 | 내용 |
| --- | --- |
| 지도 | 구로 수궁동·신도림·여의도·강남 4개 권역, 선생님별 핀(역할 색상), 내 위치 기준 거리, 드래그 이동·확대/축소 |
| 목록 | 카드 리스트, 거리·평점·후기·경력 정렬, 지도/목록 전환(모바일) |
| 검색·필터 | 이름·센터·지역·스타일 검색, 도수치료·근막이완·체형교정·스포츠재활·산전산후, 여성 선생님, 1회 체험 가능, 찜 |
| 프로필 | 아바타, 소속 센터·주소, 경력·평점·후기 수, 주력 스타일 비중, 자격·이수 교육, 추천 대상, 상담 시간, 후기 태그·상세 후기 |
| 상담 | 1회 체험·상담 문의 폼(날짜·시간대·고민 부위·메모·동의), 접수 화면, 문의함(localStorage 저장) |
| 찜 | 카드·프로필에서 찜, 필터로 모아보기, localStorage 유지 |
| 기획 | 예비창업패키지용 사업 요약 10개 섹션, 한 장 요약 복사, 인쇄/PDF |
| 반응형 | 데스크톱(목록+지도 2단) / 모바일(지도·목록 전환, 바텀시트 프로필) |

## 데이터 구조

모든 예시 데이터는 `index.html`의 `TEACHERS` 배열 하나에 들어 있습니다.
실서비스에서는 이 배열을 API 응답으로 교체하면 됩니다.

```js
{
  id, name, role,            // '물리치료사' | 'PT 트레이너' | '재활 필라테스'
  gender, center, type,      // '의원' | '센터' | '헬스장'
  area, lat, lng,            // 거리 계산용 좌표
  x, y, lp,                  // 지도 핀 위치(%), 라벨 방향('top'|'right'|'bottom')
  years, rating, reviewCount,
  styles: [{ name, v }],     // 주력 스타일과 비중(%)
  certs: [], edu: [],        // 자격·이수 교육
  intro, forWho: [], hours,
  trial: { price, session, note } | null,
  reviewTags: [{ label, n }],
  reviews: [{ date, who, text, tags }]
}
```

권역 좌표는 `AREAS`, 필터 목록은 `STYLE_FILTERS`에서 수정합니다.

## 배포

정적 파일이라 어디든 올릴 수 있습니다. GitHub Pages 기준:

```bash
gh repo create <owner>/songgil-pt-map --public --source=. --remote=origin --push
gh api --method POST repos/<owner>/songgil-pt-map/pages \
  -f 'source[branch]=main' -f 'source[path]=/'
```

## 주의

- 화면의 선생님·센터·후기는 **모두 예시 데이터**입니다. 실존 인물·기관과 무관합니다.
- 의료법 제27조(무면허 의료행위)·제56조(의료광고)와 PT 소속 규정을 고려해,
  앱은 진단·시술을 중개하지 않고 **소속 확인 프로필 + 상담 연결**만 담당하도록 설계했습니다.
  실제 서비스 문구는 법률 검토가 필요합니다.
- 상담 문의는 데모이며 실제로 전송되지 않고 브라우저(localStorage)에만 저장됩니다.

## 파일

```
index.html   # 앱 전체 (HTML + CSS + JS, 외부 의존성 없음)
README.md
```
