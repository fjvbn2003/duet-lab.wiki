[Duet Lab](https://github.com/fjvbn2003/duet-lab/wiki) · [English](https://github.com/fjvbn2003/duet-lab/wiki/Troubleshooting)

## 실패한 단계부터 확인하기

**쓰기를 요청한 뒤 오류가 나면 요청 ID를 보존하세요.** 시간 초과만 보고 같은 주문을 새 번호로 만들면 중복 처리될 수 있습니다. [두 요청의 결과를 비교](https://fjvbn2003.github.io/duet-lab/orders.html?case=new_id_new_order&lang=ko)하세요.

### 실습을 실행하기 전

검증한 ZIP을 풀고 `Duet/duet-lab`에서 실행합니다. 이 예시는 로컬 파일과 SQLite 환경만 확인합니다.

```sh
python3 -B duet-lab doctor --tool sqliteduet --json --lang ko
```

| 증상 | 확인 방법 |
| --- | --- |
| `missing`에 `duet-tools.tar`가 나옴 | Lab과 함께 온 `../duet-tools.tar`의 존재, 길이와 [검토한 해시](https://github.com/fjvbn2003/duet-lab/blob/main/docs/release.ko.md)를 확인합니다. 파일이 없을 때, 잘렸을 때, 내용이 바뀌었을 때 모두 종료 코드 1이 나옵니다. |
| `ready`가 `true`인데 원격 연결이 안 됨 | `scope`는 `local_only`입니다. 서버 주소, 접속 권한, TLS와 복제 상태는 [별도 확인](https://github.com/fjvbn2003/duet-lab/blob/main/docs/deployment.ko.md)이 필요합니다. |
| `deploy switch` 후에도 도구 선택이 그대로임 | 출력한 계획만 확인했는지, `--apply`까지 실행했는지 구분합니다. [현재 상태와 승인한 경로](https://github.com/fjvbn2003/duet-lab/wiki/Client-rollout-KO)를 다시 읽으세요. 다른 사람이 먼저 적용했다면 새 계획부터 검토합니다. |
| S3용 Quadlet 생성 시 `plain absolute paths`가 나옴 | Python과 `weedduet`의 실제 절대 경로에 공백이나 `%` 등이 있는지 확인합니다. 고정된 설치 경로를 준비한 뒤 정책과 생성된 유닛을 검토하세요. |

### 백업과 장애 시험을 실행한 뒤

**SQLite 영수증이 거부됩니다.** [두 서버 실습](https://github.com/fjvbn2003/duet-lab/wiki/SQLite-transfer-KO)의 세 번째 단계에서만 의도한 오류입니다. 그 외에는 양쪽의 페어 이름, 인증 키 선택, B에 보관한 요청 번호, 시계와 허용 기간을 확인하세요. 검사를 끄거나 이전 요청 번호를 재사용하지 마세요.

**SeaweedFS `make compare`가 `Both copies of base.bin matched` 뒤에 멈춥니다.** [이 시험 코드](https://github.com/fjvbn2003/weedduet/blob/3ef5ce00812f95dcff68b0c29eeac3e5ca22d081/test/compare_volumes.py)는 단일 클러스터의 `001` 복제와 독립된 두 사이트를 비교합니다. 처음 나오는 파일 일치 메시지는 기존 파일 한 개만 확인한 결과입니다.

지연을 준 임시 디스크에서 3.85가 [처음 만드는 볼륨 6개](https://github.com/seaweedfs/seaweedfs/blob/3.85/weed/topology/volume_growth.go#L50-L56) 중 하나만 쓰기 가능한 순간을 관찰했습니다. 다른 실험에서는 B를 내린 뒤 새 쓰기가 45초 안에 끝나지 않았습니다. 볼륨 여섯 개가 양쪽에 등록된 뒤 B를 내리는 조건으로 세 번 시험했을 때는 기존 파일을 읽었고, 복제할 수 없다는 HTTP 500 응답을 받은 뒤 새 경로가 없음을 확인했습니다. 이 시간은 다른 환경의 상한이 아닙니다.

- 시간 초과, 임의의 500 응답, 연결 오류만으로 새 쓰기가 거부됐다고 판정하지 마세요. 실제 서비스 노드를 내려서 재현하지 마세요.
- 파일 목록과 데이터를 [별도 기록과 대조](https://github.com/fjvbn2003/duet-lab/blob/main/monitoring/tree.ko.md)하고 쓰기 경로를 격리합니다. 복구 여부는 [운영자가 판단](https://github.com/fjvbn2003/duet-lab/wiki/Recovery-decisions-KO)합니다.

### 문제를 공유할 때

프로젝트와 커밋, OS와 런타임 버전, 테스트한 단계, 예상한 결과와 실제 종료 코드를 [이슈](https://github.com/fjvbn2003/duet-lab/issues)에 적으세요. 공개 가능한 최소 재현만 사용합니다. 키, 접속 문자열, 영수증 원문, 고객 데이터와 내부 주소는 제외하세요. [보안 문제는 비공개로 신고](https://github.com/fjvbn2003/duet-lab/blob/main/SECURITY.md)하세요.

---

[관측과 운영 도입 기준](https://github.com/fjvbn2003/duet-lab/wiki/Operations-KO) · [첫 기여와 브랜치 전략](https://github.com/fjvbn2003/duet-lab/wiki/Contributing-KO)
