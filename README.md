# 21_ai-assistant-chatbot

일반 대화용 AI 비서 챗봇 단일 HTML 페이지.

## 데모

질문을 보내고 답이 스트리밍되는 화면 ([MP4](docs/media/chatbot.mp4)). Claude 밖에서 녹화해서 답변은 미리 넣어 둔 예시 문장으로 재생함.

![AI 비서 데모](docs/media/chatbot.gif)

## 기능

- 스트리밍 응답, 중지, 다시 생성, 복사, 새 대화.
- 최근 대화 30개를 문맥으로 전송.
- 대화 기록은 브라우저 `localStorage`에만 저장.

## 실행 방법

- Claude 아티팩트 런타임(`window.claude.use('sample')`)으로 모델을 호출하므로 Claude 아티팩트 안에서 열어야 응답이 생성됨.
- 로컬(`python -m http.server`)에서 열면 화면은 보이지만 응답은 생성되지 않음. 단독 실행하려면 `sample` 호출부를 Claude API 호출로 교체 필요.
