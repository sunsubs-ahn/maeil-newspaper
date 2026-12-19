# 📰 매일경제 신문보기 (웹앱 · PWA)

매일경제 조간 1~5면의 주요 기사 요약을 날짜별로 골라 읽는 GitHub Pages용 웹앱입니다.

**앱 열기 → https://sunsubs-ahn.github.io/maeil-newspaper/**

## 기능

- **날짜별 1~5면 기사 요약** — 날짜를 고르면 그날의 1~5면 기사 제목 · 분류(kicker) · 요약 · 기자 · 매경 원문 링크가 보입니다.
- **면 탭** — 전체 / 1면 / 2면 / 3면 / 4면 / 5면. 전체에서는 면별로 나누어 보여 줍니다.
- **키워드 검색** — 제목 · 요약 · 본문 · 기자 · 면 제목에서 1~5면 전체를 검색하고, 일치한 글자를 노랗게 표시합니다.
- **읽음 · 북마크** — 기사마다 `○ 읽음` / `☆ 북마크` 버튼. 기사를 열면 자동으로 읽음 표시가 되고, `안 읽은 기사` · `북마크` 필터로 모아 볼 수 있습니다.
- **기사 상세 모달** — 기사를 누르면 요약 전문과 함께 `매경 원문 보기 ↗`, `이 면 지면 보기(PressReader) ↗` 버튼이 열립니다.
- **PressReader 바로 열기** — 날짜 상단의 버튼으로 그날 1면 지면(`https://pressreader.nl.go.kr/korea-republic/maeil-business-newspaper/YYYYMMDD/page/1`)을 엽니다. 이 주소는 국립중앙도서관 로그인 세션이 없으면 국립중앙도서관 로그인 페이지(`https://www.nl.go.kr/NL/contents/N60100000000.do`)로 안내되므로, 버튼 아래에 작은 **국립중앙도서관 로그인 ↗** 버튼과 안내 문구를 함께 둡니다. 국립중앙도서관에 로그인한 뒤 PressReader를 열면 지면이 보입니다.
- **라이트/다크 모드** 자동, 모바일 우선 레이아웃, PWA(홈 화면에 추가).

## 저작권 보호 — 지면 이미지는 넣지 않습니다

이 저장소는 **Public**입니다. 매일경제 지면 이미지(`p1.png`~`p5.png`, 로컬 `mk-newspaper/images/`)는 **절대 포함하지 않습니다.** 저장소에는 기사 요약 데이터(`data/issues.json`)와 앱 코드·아이콘만 들어 있고, 지면 원본은 PressReader 링크로 엽니다.

`data/issues.json`에는 이미지 경로(`image`, `width`, `height`)가 들어가지 않으며, 날짜별 1~5면의 `pageLabel`, `section`, `pressreaderPage`, `pressreaderUrl`과 기사별 `title`, `kicker`, `summary`, `body`, `byline`, `url`만 저장합니다.

## 매일 아침 자동 업데이트

`scheduled-actions/📰-매일경제-아침-브리핑/action.md`의 아침 6시 작업이
`build/maeil-newspaper/data/issues.json` 맨 앞에 오늘 자 데이터를 추가하고 이 저장소로 push합니다. (최근 30일치만 유지)

`data/issues.json` 형식:

```json
{
  "updatedAt": "2026-12-19T15:30:00+09:00",
  "source": "매일경제 1~5면 기사 요약",
  "issues": [
    {
      "date": "2026-12-12",
      "weekday": "토요일",
      "edition": "조간",
      "paper": "매일경제",
      "pressreaderUrl": "https://pressreader.nl.go.kr/korea-republic/maeil-business-newspaper/20261212/page/1",
      "holiday": false,
      "sections": {
        "p1": {
          "pageLabel": "A1면",
          "section": "1면(톱)",
          "pressreaderPage": 1,
          "pressreaderUrl": "https://pressreader.nl.go.kr/korea-republic/maeil-business-newspaper/20261220/page/1",
          "articles": [
            { "title": "…", "kicker": "…", "summary": "…", "body": "…", "byline": "…", "url": "https://www.mk.co.kr/…" }
          ]
        }
      }
    }
  ]
}
```

`issues` 배열은 최신 호가 맨 앞에 옵니다. 앱은 열 때마다 `./data/issues.json?t=<현재시각>`을 `fetch(..., {cache:'no-store'})`로 새로 읽습니다.

## 저장 방식

읽음 · 북마크 표시는 서버로 전송되지 않고 그 기기의 브라우저 `localStorage`에만 저장됩니다.
- `maeil_read_v1` — 읽은 기사 ID 배열 (`YYYY-MM-DD::p1::0`)
- `maeil_book_v1` — 북마크한 기사 ID 배열

## 파일

| 경로 | 설명 |
| --- | --- |
| `index.html` | 앱 본체(HTML/CSS/JS 한 파일) |
| `data/issues.json` | 날짜별 1~5면 기사 요약 데이터 (이미지 없음) |
| `manifest.webmanifest` | PWA 매니페스트 |
| `icon-192.png` · `icon-512.png` · `apple-touch-icon.png` | 홈 화면 아이콘(블루 NEWS) |
| `.nojekyll` | GitHub Pages Jekyll 처리 건너뛰기 |

**서비스워커(`sw.js`)는 등록하지 않습니다.** 캐시 때문에 새 신문·수정이 안 보이는 일을 막기 위해서입니다.

## 폰트

Google Fonts **Gaegu**(`wght@400;700`)를 전체 글꼴(제호 · 제목 · 요약 · 버튼 · 모달)로 불러오고, **Pretendard**와 시스템 글꼴을 폴백으로 둡니다. 네트워크가 없으면 기본 글꼴로 표시됩니다.
