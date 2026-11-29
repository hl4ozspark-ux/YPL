YOUTH PITCH LAB - 자료 올리는 법

폴더 구성
  index.html   사이트 본체 (수정할 필요 없음)
  data.json    자료 목록 (여기에 자료를 추가)
  images/      차트 이미지를 넣는 폴더

자료 한 개 추가하는 순서
1) 차트 이미지를 images/ 폴더에 넣는다. 파일 이름은 영문/숫자/하이픈만 쓴다. 예: 2026-11-pass-rate.png
2) data.json 의 "entries" 안에 아래 형식으로 한 개를 추가한다. (항목 사이는 쉼표)
3) 폴더 전체를 Netlify의 Deploys 화면에 다시 끌어다 놓는다.

[내 분석 - ANALYSIS]
{
  "id": "2026-11-pass-rate",
  "room": "analysis",
  "title": "U-12 리그 패스 성공률 분석",
  "subtitle": "포지션별로 보면 차이가 더 크다",
  "body": "분석 내용을 여기에 적는다.",
  "tags": ["패스", "U12"],
  "images": ["images/2026-11-pass-rate.png"],
  "date": "2026-11-28"
}

[논문/글 - RESEARCH]
{
  "id": "2026-11-pressing-paper",
  "room": "research",
  "title": "논문 제목",
  "subtitle": "한 줄 요약",
  "source": "저자, 학술지, 2023",
  "url": "https://원문주소",
  "body": "핵심 내용과 내 생각을 내 말로 정리한다. (원문 전체를 붙여넣지 않는다)",
  "tags": ["압박", "논문"],
  "images": [],
  "date": "2026-11-20"
}

주의
- id 는 자료마다 달라야 한다 (영문/숫자/하이픈).
- 따옴표(")는 반드시 쌍으로, 마지막 항목 뒤에는 쉼표를 붙이지 않는다.
- 줄바꿈은 본문 안에서 \n 으로 쓴다.
- url 은 https:// 로 시작해야 링크가 보인다..
