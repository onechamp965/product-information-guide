# 상품 정보 가이드 시안

Nintendo Wii를 사례로, 사람이 구매 조건을 확인하고 AI도 근거 있는 답을 찾기 쉽도록 구성한 정적 정보 설계 시안입니다.

[라이브 시안](https://chae-junhyeok-public-portfolio.vercel.app/apps/wii-guide/index.html) · [포트폴리오의 연구 방법과 범위](https://chae-junhyeok-public-portfolio.vercel.app/#product-information-research)

## 연구 질문

모델 차이, TV 연결, 구성품처럼 구매 결정에 영향을 주는 정보를 질문과 근거에 연결하면 사용자와 로컬 AI가 필요한 조건을 얼마나 명확히 확인할 수 있을까요?

## 작업과 확인

- 공식 사양으로 모델별 기능과 연결 조건을 대조했습니다.
- 모델 비교, TV 연결, 구성품 확인을 별도 섹션과 질문 흐름으로 구성했습니다.
- 두 로컬 AI 모델에 같은 구매 질문 8개를 적용해 답과 페이지 근거를 확인하고, 수정 뒤 결과도 살폈습니다.
- 이 시안은 실제 쇼핑몰이나 운영 서비스가 아닙니다.

## 실행

~~~sh
python3 -m http.server 8000
~~~

이 저장소 폴더에서 명령을 실행한 뒤 http://127.0.0.1:8000 을 엽니다.

## 이미지 출처

제품 사진은 [Wikimedia Commons의 Evan-Amos 사진](https://commons.wikimedia.org/wiki/File:Wii-Console.png)이며 퍼블릭 도메인입니다. 시안 안의 각 이미지에도 출처를 표시했습니다.

## 화면

![Wii 구매 가이드 페이지 화면](docs/images/wii-guide-page.png)
