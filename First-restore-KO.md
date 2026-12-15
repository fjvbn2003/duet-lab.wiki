[Duet Lab](https://github.com/fjvbn2003/duet-lab/wiki) · [English](https://github.com/fjvbn2003/duet-lab/wiki/First-restore)

## 주문 두 건 복원하기

**백업 파일이 멀쩡해도 마지막 주문이 빠질 수 있습니다.** [브라우저 실습](https://fjvbn2003.github.io/duet-lab/recovery.html?lang=ko)에서는 같은 데이터를 두 시점에 복원한 기록을 비교합니다. 아래 실습은 컴퓨터에 임시 SQLite DB를 직접 만듭니다.

### 준비하기

Linux 또는 macOS에서 Python 3.9 이상과 Python에 포함된 SQLite 3.31 이상을 사용합니다. 빈 작업 폴더에서 시작하세요. 운영 DB, 관리자 권한, Docker, pip는 필요 없습니다.

[v0.1.0-rc.1 파일](https://github.com/fjvbn2003/duet-lab/releases/tag/v0.1.0-rc.1)에서 [Duet-offline.zip](https://github.com/fjvbn2003/duet-lab/releases/download/v0.1.0-rc.1/Duet-offline.zip)을 받으세요. [출처와 SHA-256 검증](https://github.com/fjvbn2003/duet-lab/blob/cdf1a56dbfc2272e77f3027e79156b3836201cdf/docs/release.ko.md)을 마치고 빈 디렉터리에 압축을 풉니다. 검토한 커밋과 해시는 독립적으로 보관하세요. GitHub가 자동으로 묶은 소스 파일에는 다른 도구가 들어 있지 않습니다.

브라우저에서 `Duet/START.html`을 열면 실습 화면 여섯 개를 볼 수 있습니다. 실제 복원을 실행하려면 `Duet` 디렉터리에서 다음 두 명령을 차례로 실행하세요.

```sh
python3 -B duet-lab/duet-lab doctor --lang ko
python3 -B duet-lab/duet-lab demo --lang ko
```

### Git으로 시작할 때


인터넷에 연결된 환경에서는 Lab을 복제한 뒤 시험한 SQLite 클라이언트를 받아 해시를 확인하고 실행합니다.

```sh
git clone https://github.com/fjvbn2003/duet-lab.git
cd duet-lab
python3 -B duet-lab demo --fetch --lang ko
```

### 결과를 읽는 법

| 순서 | 실제로 확인하는 것 |
| --- | --- |
| 1 | 주문 42를 백업한 뒤 43을 추가합니다. |
| 2 | 처음 만든 파일의 검사는 통과하지만 복원된 주문은 42뿐입니다. |
| 3 | 새 요청에 같은 파일을 제출하면 거부됩니다. 이 거부가 정상입니다. |
| 4 | 새로 백업하고 복원하면 42와 43이 모두 보입니다. |

정상 종료 시 임시 DB와 키를 정리합니다. 이 시험은 한 호스트에서 실행합니다. 두 호스트 사이의 전송과 현재 운영 데이터의 최신성은 [따로 검증](https://github.com/fjvbn2003/duet-lab/blob/main/docs/standby.ko.md)하세요.

**결과가 다르면** `python3 -c "import sqlite3, sys; print(sys.version, sqlite3.sqlite_version)"`으로 실제 런타임을 확인하세요. 네트워크를 쓸 수 없다면 [반입 절차](https://github.com/fjvbn2003/duet-lab/blob/main/docs/release.ko.md)를 따르세요. 해시 오류가 나면 실행을 멈추고 검토한 원본을 다시 확인하세요.

---

[도구 12개 비교하기](https://github.com/fjvbn2003/duet-lab/wiki/Choose-a-tool-KO)
