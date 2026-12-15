# 운영 중단 (2026-12-15)

원장님 요청으로 마켓바이탈(@market.vitals) 자동 발행을 멈췄습니다. 계정·기존 게시물·저장소·코드는 그대로입니다.

## 꺼 둔 것
- 클라우드 예약 작업 4개 (claude.ai/code/routines 에서 '꺼짐')
  - 평일 아침 뉴스·발행 `trig_019vQHaWFx4ggbv9KYVXvBwS`
  - 평일 저녁 장 마감 발행 `trig_01H2Eh3uSWPu54LWWsxAa3UH`
  - 일요일 주간 경제뉴스 `trig_01H3WspeWo1hDBTBZiHzLeu5`
  - 월요일 주간 성과 리포트 `trig_01L1112KSTcsnQJ7CT3x9qeV`
- GitHub 예약(cron) 4개는 주석 처리: weekly.yml(토 주간 정리), edu.yml(화·목 1분 경제 공부), metrics.yml(매일 수치 기록), token-check.yml(월 토큰 점검)
- daily·evening·weekly_news·candidates 워크플로는 예약 작업이 inbox 파일을 push 할 때만 돌기 때문에, 예약 작업이 꺼져 있으면 돌지 않습니다.

## 다시 켜려면
1. 위 4개 워크플로 파일의 `# schedule:` 두 줄 주석을 푼다.
2. claude.ai/code/routines 에서 예약 작업 4개를 켠다.
3. 인스타 토큰(IG_ACCESS_TOKEN, 60일 만료)이 만료됐을 수 있다 — token-check 워크플로를 수동 실행해 확인하고, 만료면 새 토큰을 GitHub Secrets 에 넣는다.
4. 1분 경제 공부는 content/explainers.json 에서 아직 안 올린 편부터 이어진다.
