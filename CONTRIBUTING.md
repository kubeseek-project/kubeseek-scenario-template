# Contributing scenarios

시나리오 변경은 한 pull request에 한 가지 공격 경로 주제로 좁혀 주세요.

1. `scenarios/`의 기존 파일을 복사하거나 `scenario-engine template`으로 새 파일을 만듭니다.
2. 고유한 ID와 경로 ID를 사용하고, 필요한 입력과 `UNKNOWN` 조건을 명시합니다.
3. 실제 클러스터 데이터 대신 합성 예시로 설명합니다.
4. 로컬 또는 GitHub Actions에서 catalog 등록 검사를 통과시킵니다.
5. pull request에 공격 전제, 성립 조건, 불성립 조건, 필요한 수집 필드를 적습니다.

시나리오 엔진 자체의 기능 변경은 이 템플릿이 아니라 [KubeSeek 저장소](https://github.com/kubeseek-project/kubeseek)에 제안해 주세요.
