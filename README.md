<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/kubeseek-logo-dark.png">
    <img alt="KubeSeek" src=".github/assets/kubeseek-logo-light.png" width="520">
  </picture>
  <p><b>사용자 정의 공격 경로 시나리오를 작성하고 검증하는 시작 저장소</b></p>
</div>

<p align="center">
  <a href="LICENSE"><img alt="Apache-2.0 라이선스" src="https://img.shields.io/badge/license-Apache--2.0-3B82F6?style=flat-square"></a>
  <a href="https://github.com/kubeseek-project/kubeseek/releases/tag/v1.1.0"><img alt="KubeSeek 1.1.0" src="https://img.shields.io/badge/KubeSeek-1.1.0-3B82F6?style=flat-square"></a>
  <a href="https://github.com/kubeseek-project/kubeseek-scenario-template/actions/workflows/validate.yml"><img alt="시나리오 검증" src="https://github.com/kubeseek-project/kubeseek-scenario-template/actions/workflows/validate.yml/badge.svg"></a>
</p>

<p align="center">
  <a href="#시작하기">시작하기</a> &nbsp;|&nbsp;
  <a href="#파일-구조">파일 구조</a> &nbsp;|&nbsp;
  <a href="#검증">검증</a> &nbsp;|&nbsp;
  <a href="CONTRIBUTING.md">기여하기</a> &nbsp;|&nbsp;
  <a href="SECURITY.md">보안 제보</a> &nbsp;|&nbsp;
  <a href="https://github.com/kubeseek-project/kubeseek">KubeSeek</a>
</p>

이 저장소는 KubeSeek의 내장 시나리오를 복제하지 않습니다. 조직이나 프로젝트에 맞는 사용자 시나리오를 별도 저장소에서 버전 관리하고, KubeSeek 실행 시 `--scenarios-dir`로 불러오기 위한 템플릿입니다.

## 시작하기

1. GitHub에서 **Use this template**를 눌러 새 저장소를 만듭니다.
2. `scenarios/CUSTOM-900.yaml`의 `id`, `scenario_no`, 이름과 경로를 바꿉니다.
3. 파일을 추가할 때는 `CUSTOM-901.yaml`처럼 고유한 ID를 사용합니다.
4. pull request를 열면 검증 workflow가 모든 최상위 YAML을 검사합니다.

작성한 시나리오를 확인하고 함께 실행합니다.

```sh
kubeseek scenarios --scenarios-dir ./scenarios
kubeseek scan --scenarios-dir ./scenarios --html
```

여러 저장소나 디렉터리의 시나리오는 `--scenarios-dir`를 반복해서 지정할 수 있습니다. 사용자 정의 파일은 지정한 디렉터리의 최상위 `*.yaml`과 `*.yml`만 읽습니다.

## 파일 구조

```text
.
├── scenarios/
│   └── CUSTOM-900.yaml        # 복사해서 수정할 최소 예제
├── schemas/
│   └── scenario-2.2.json      # 편집기 자동 완성과 기본 구조 검사
└── .github/workflows/
    └── validate.yml           # 실제 scenario-engine 등록 검사
```

YAML의 첫 줄은 로컬 JSON Schema를 연결합니다. VS Code의 YAML 확장처럼 `yaml-language-server` 주석을 지원하는 편집기에서 자동 완성과 즉시 검사를 사용할 수 있습니다.

## 검증

CI는 KubeSeek v1.1.0 릴리스의 `scenario-engine`과 `checksums.txt`를 HTTPS로 내려받아 무결성을 확인한 뒤, 다음과 같은 검사를 수행합니다.

```sh
scenario-engine catalog --scenarios ./scenarios > catalog.json
jq -e '(.registration | length) == 0' catalog.json
```

스키마뿐 아니라 KubeSeek이 실제로 등록할 수 있는 정의인지, ID가 겹치지 않는지도 확인합니다. KubeSeek 버전을 올릴 때는 `.github/workflows/validate.yml`의 `KUBESEEK_VERSION`과 이 문서의 배지를 함께 바꾸세요.

## 작성 원칙

- 실제 클러스터 이름, 고객 데이터, 자격 증명, kubeconfig, 수집 결과를 커밋하지 않습니다.
- `id`와 `scenario_no`는 `CUSTOM-900`처럼 문자 접두사와 세 자리 이상의 숫자를 사용합니다.
- 하나의 파일은 하나의 시나리오만 포함하고 YAML 다중 문서를 사용하지 않습니다.
- 지원하지 않는 입력은 안전하다고 추정하지 않고 `UNKNOWN`으로 남깁니다.
- `flow.live_cluster_writes`는 `false`를 유지합니다. KubeSeek은 시나리오를 평가할 뿐 공격이나 변경을 실행하지 않습니다.

## 라이선스

[Apache License 2.0](LICENSE)

---

<p align="center">
  <sub>Copyright Ⓒ 2026 Team LGTM</sub><br>
  <sub>본 소스는 한국인터넷진흥원(KISA)이 주관하는 「차세대 보안리더 양성 프로그램(Best of the Best, BoB)」의 지원을 받아 수행된 결과물입니다.</sub><br>
  <sub>Developed with support from the Best of the Best (BoB) Program administered by the Korea Internet &amp; Security Agency (KISA).</sub>
</p>
