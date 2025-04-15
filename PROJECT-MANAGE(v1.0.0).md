### Translate
- 수행 기간 : 2025.04월 중
- [v1.0.0](https://github.com/daehyun99/Using-AI-Tools-Front/milestone/1)
- MVP

# 요구사항 분석 & 기획
## 요구사항 분석
- [가정] 번역된 논문을 읽으면, 사용자의 학습 효율이 향상될 것이다.
- 해당 서비스 이용자는 번역된 논문을 얻을 수 있다.
- 프롬프팅을 활용해서, 논문 번역 품질을 향상시킬 수 있을 것이다. ([관련 이슈](https://github.com/daehyun99/Using-AI-Tools/issues/18))
- 구글 설문을 활용해서, 사용자의 수요 및 개선점을 확인할 수 있을 것이다.
- 메일 계정 당 무료 번역 횟수를 1회로 제한하고, 구글 설문에 응답 시 무료 번역 3회를 제공한다.

## 기획
- 일일 OpenAI API 무료 사용량 제한(토큰)에 따른, 번역할 수 있는 논문의 갯수(페이지 수) : `확인 필요`
```
You're eligible for free daily usage on traffic shared with OpenAI through April 30, 2025.

Up to 250 thousand tokens per day across gpt-4.5-preview, gpt-4.1, gpt-4o and o1
Up to 2.5 million tokens per day across gpt-4.1-mini, gpt-4.1-nano, gpt-4o-mini, o1-mini and o3-mini
Usage beyond these limits, as well as usage for other models, will be billed at standard rates. Some limitations apply. 
```
- 메일 일일 전송 한도 : 500회 ([Gmail 전송 한도](https://support.google.com/a/answer/166852?hl=ko))
- 메일 계정 당 무료 번역 횟수 제한 : 1회
- 기본으로 제공하는 번역 논문 리스트 작성 필요

| 일자 | 논문 정보 | 프롬프트 버전 | 번역 엔진1 | 번역 엔진2 |
| --- | --- | --- | --- | --- |
| 2024.04 | Attentions Is All You Need | - | DeepL | GPT-4o |
| 2024.04 | BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding | - | GPT-4o | GPT-4.1 |
| 2024.04 | RoBERTa: A Robustly Optimized BERT Pretraining Approach | - | GPT-4.1 | GPT-4.1-mini |
| 2024.04 | ALBERT: A Lite BERT for Self-supervised Learning of Language Representations | - | GPT-4.1-mini | GPT-4.1-nano |
| 2024.04 | Improving Language Understanding by Generative Pre-Training | - | gpt-4.5-preview | o1 |
- LLaMA


## 프론트엔드
- E-mail 입력 칸
- PDF 파일 업로드 버튼
- 실행 버튼
    - 성공 메시지 : `[Success] 요청이 완료되었습니다. 메일을 확인해주세요. (번역에는 3 ~ 5분 정도 소요됩니다)`
    - 실패 메시지 : `[Fail] 메일 일일 전송 한도 초과 (서비스 문제)`
    - 실패 메시지 : `[Fail] 메일 무료 번역 횟수 초과 (서비스 문제)`
    - 실패 메시지 : `[Fail] OpenAI API 토큰 제한 (서비스 문제)`
    - 실패 메시지 : `[Fail] 잘못 된 파일 형식 (PDF만 가능)`
    - 실패 메시지 : `[Fail] 잘못된 이메일 입력`
    - 실패 메시지 : `[Fail] 파일 업로드 필요`
    - 실패 메시지 : `[Fail] 이메일 입력 필요`


## 백엔드
- 메일 전송 기록 DB에 저장
- 번역 전, 메일 주소 확인 쿼리 추가

# 설계
![v1](https://github.com/daehyun99/Using-AI-Tools-Front/blob/main/images/v1.PNG)

# 개발
- 프론트엔드 : 바이브 코딩

# 테스트 및 디버깅
- None

# 배포
- GCP or Ngrock

# 유지보수 & 사용자 피드백 반영
- 구글 설문 폼

## Reference
- None