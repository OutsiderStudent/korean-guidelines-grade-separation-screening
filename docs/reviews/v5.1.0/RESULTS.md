[종합 보고서](README.md) · [통합 설계안](KHCA-INTEGRATION.md)

# 독립 대조 [실행확인] @dcaa0be
모든 경로는 _review 기준. 비교 전 약속은 oracle/PROTOCOL.md. inputs는 blind/S1/catalog.json. J1은 audit/XY.md만 보고 원문을 대조했다. 판정은 audit/j1/VERDICT.md 참조.

- tests/q1/compare.py → comparison.json. G14·G15(대조표1 X 제품 Y 독립), V4(표2 Y 제품 X 외부 지정) 세 건은 서로 다른 조건. 공통 녹색으로 바꿔 대표값을 출력한 제품에는 방향별 두 절편이 없다. 2.1 외부 EHV는 편람 표준 1.8과 다름. 두 차로 별도 분리. 판정 일치만으로 세 건의 수치 검증 성공으로 간주하지 않았다.
- 대조표3 X 제품 직접입력, 4 X 도표 Y 운영 제약, 5 Y 시간당으로 오해한 입력 X 녹색한시간 환산, 6 X 원식, 7 X 제품, 8 Y 제품, 9 Y 불일치 인자를 준 API. 공학적 영향과 미세 정밀도는 구분. audit/c1/repro.json, audit/r1/results.json, tests/q1/probes.json 참조.
- tests/history.py → scenarios/history.json. 2013 태그 소스와 현행. 일반 87개에서 좌직우·편도차로·중차량만 남겨 기본 자동식을 비교(중복 기하 포함). 구판 기본 EL=2,ER=1.5, EHV=1.8을 명시한 현행 legacy는 P,P′,영역 차이 0. 현행 기본 자동과 비교하면 R02A/B, R05A/B, X03, X04의 6개 B→A. EL,ER를 원래 값으로 맞추면 수치 차이 없음. 전부 편람 개정 자체로 귀속할 수는 없고 대표 가정 변경으로 설명됨. 구판의 복잡형 쌍 등급은 현행 초 단위와 대조 불가.
- tests/check_suite.py → scenarios/kgss/. 기존 추적 86건 통과. 사본에서 1800→1810은 기존 실패 5, 중차 누락은 실패 2. A·B 경계의 ≤1+오차를 각각 <1로 바꾼 두 변이에는 각 86건 모두 통과. 추가 독립 검사는 각 JSON의 P 또는 area가 false로 4종 모두 검출. 원본과 테스트 미수정.
- 최초 광역 unittest 탐색은 같은 디렉터리의 별도 프로젝트 테스트까지 포함해 실행 오류 및 진단 시간초과. 그 결과는 제외하고 git 기준선에 있는 K-GSS 테스트만 이름으로 제한하여 다시 실행했다. 테스트 환경은 오프스크린, 사용자 경로는 임시화했다.
