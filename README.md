# 안녕하세요, 유창희입니다

Python·Django 기반 웹 서비스와 Go 네트워크 서버를 학습하고 개발하고 있습니다.
기능을 구현한 뒤 실제 사용 중 생기는 문제를 재현하고, 원인을 찾아 개선하는 데 관심이 있습니다.

## MeetAlign

회의 녹음을 전사·요약하고, 모호한 결정을 진행자가 검토한 뒤 팀원이 확인하는 팀 프로젝트입니다.

- Django 기반 인증과 데이터 모델, STT·LLM 연동, 결정 확인 기능을 구현했습니다.
- 녹음 업로드 실패와 전사 엔진 충돌을 재현하고, 처리 중단·재시도 흐름을 보완했습니다.
- AI가 생성한 결과의 원문 근거를 확인하고, 검토가 필요한 결정을 진행자에게 전달하도록 개선했습니다.

[팀 저장소](https://github.com/cocoa030722/AdvancedProjectLab-04) · [내 PR 모아보기](https://github.com/cocoa030722/AdvancedProjectLab-04/pulls?q=is%3Apr+author%3AYooch2)

| 대표 작업 | PR |
| --- | --- |
| 녹음 조각 업로드 성공 후 종료하도록 변경 | [#70](https://github.com/cocoa030722/AdvancedProjectLab-04/pull/70) |
| GPU 전사 작업을 별도 프로세스로 분리해 스레드 충돌 대응 | [#28](https://github.com/cocoa030722/AdvancedProjectLab-04/pull/28) |
| AI 추출 실패 시 데모 결정이 저장되는 문제 수정 | [#71](https://github.com/cocoa030722/AdvancedProjectLab-04/pull/71) |

## 돌봄수첩 (CareServiceNote)

방문요양 요양보호사가 방문 직후 남긴 1분 음성 기록을 AI가 수급자의 말씀·관찰·다음 확인으로 정리하고, 요양보호사가 확인해 확정한 기록을 담당자 인계와 보호자 공유로 이어 주는 서비스입니다. 입학 연수 Term Project로 진행했습니다.

- AI는 초안만 만들고 사람이 확정하도록 했습니다. 항목마다 근거 구절을 달아 서버가 전사문에서 실제로 찾아 검증하고, 근거가 없는 값은 버립니다.
- 위험 판단은 AI에 맡기지 않고, 확정된 값에 서버 규칙을 적용했습니다(7일 안에 같은 부위 두 번, 식사량 2단계 감소). 규칙은 CI의 평가 시나리오로 고정했습니다.
- 역할 5종과 엔드포인트 조합을 표로 테스트해, 표에 없는 API가 생기면 테스트가 실패하도록 했습니다.
- 건강정보 동의가 없으면 녹음과 AI 처리를 막고, 음성·사진을 암호화해 저장한 뒤 보관 기간이 지나면 지우도록 했습니다. 전사문의 연락처·주민번호 형태는 AI에 넘기기 전에 가립니다.
- 가상 시나리오 평가셋으로 모델 출력을 반복 측정하고, 평가에서 찾은 문제를 고친 뒤 다시 측정했습니다(holdout으로 평가셋 과적합을 확인했습니다).

FastAPI · Next.js · TypeScript · PostgreSQL · Docker Compose · GitHub Actions를 사용했고, 설계 문서와 결정 이유를 단계별 PR에 남겼습니다. 모든 데이터는 가상입니다.

[저장소](https://github.com/Yooch2/CareServiceNote) · [단계별 PR](https://github.com/Yooch2/CareServiceNote/pulls?q=is%3Apr)

## Mermaid 오픈소스 기여

다이어그램 렌더링 버그를 재현하고 원인을 분석해 공식 저장소에 수정 PR을 제출했습니다.

- [타원 노드 렌더링 오류 수정 #8571](https://github.com/mermaid-js/mermaid/pull/8571): 기존 도형 매핑을 수정하고 단위 테스트와 E2E fixture를 추가했습니다.
- [인라인 코드 라벨 누락 수정 #8456](https://github.com/mermaid-js/mermaid/pull/8456): 마크다운 토큰 처리에서 누락된 인라인 코드를 보존하고 회귀 테스트를 추가했습니다.

2026년 11월 24일 기준 두 PR 모두 미병합이며, #8571은 리뷰어 승인을 받았습니다.

[팀 기여 과정 기록](https://github.com/Yooch2/openrun-mermaid)

## 기업탐색인턴십 — Prism 서버 과제

3학년 1학기 여름방학에 한 달 조금 넘게 진행한 기업탐색인턴십에서, 팀원들과 주어진 서버 과제를 함께 학습하고 설계를 논의하며 프로그램으로 구현·검증했습니다.

Go 기반 TCP 서버의 연결 관리와 리소스 사용량, 부하 테스트를 다뤘습니다.

## AWS 학사 안내 챗봇

학교 공개 문서를 근거로 답변과 출처를 제공하는 클라우드 아키텍처 수업 프로젝트입니다.

- S3·CloudFront 정적 웹과 API Gateway·Lambda를 연결하고, DynamoDB에 대화 기록을 저장하도록 구현했습니다.
- 배포·정리 스크립트와 IAM 정책을 작성했습니다.
- 현재 키워드 검색 기반 PoC 단계이며, 임베딩·벡터 검색·Bedrock 연동을 후속 단계로 계획하고 있습니다.

[저장소](https://github.com/Yooch2/cnu-academic-chatbot)

## 학습 기록

- [Mini NPU Simulator](https://github.com/Yooch2/codyssey-mission3): Python으로 MAC 연산과 패턴 판정, 행렬 연산 방식별 성능 비교를 구현했습니다.
- [콘솔 퀴즈 게임](https://github.com/Yooch2/codyssey-mission2): 객체 지향 설계, 입력 검증, JSON 상태 저장을 연습했습니다.
- [Docker 개발 환경 실습](https://github.com/Yooch2/mission1): nginx 컨테이너, 포트 매핑, 바인드 마운트와 볼륨을 실습하고 실행 기록을 정리했습니다.
