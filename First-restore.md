[Duet Lab](https://github.com/fjvbn2003/duet-lab/wiki) · [한국어](https://github.com/fjvbn2003/duet-lab/wiki/First-restore-KO)

## Restore two orders

**An intact backup can omit the last order.** The [browser exercise](https://fjvbn2003.github.io/duet-lab/recovery.html) compares two recorded restores. The commands here create a real temporary SQLite database on your computer.

### Set up

Use Linux or macOS with Python 3.9+ linked to SQLite 3.31+. Start in a fresh directory. You need no production access, administrator rights, Docker or pip.


On a connected machine, clone the lab. It fetches a tested SQLite client and checks its hash before running it.

```sh
git clone https://github.com/fjvbn2003/duet-lab.git
cd duet-lab
python3 -B duet-lab demo --fetch
```

### Read the result

| Step | Expected observation |
| --- | --- |
| 1 | The lab backs up order 42, then adds order 43. |
| 2 | The first file passes validation. Restoring it returns only 42. |
| 3 | The receiver refuses the old file for a new request. This refusal is expected. |
| 4 | A fresh backup restores both 42 and 43. |

The lab removes temporary keys and databases on normal exit. This single-host exercise leaves [transfer and freshness checks](https://github.com/fjvbn2003/duet-lab/blob/main/docs/standby.md) for your own pair.

**If your output differs**, inspect the actual interpreter with `python3 -c "import sqlite3, sys; print(sys.version, sqlite3.sqlite_version)"`. On a disconnected machine follow the [offline guide](https://github.com/fjvbn2003/duet-lab/blob/main/docs/release.md). Stop on a checksum mismatch and recheck the reviewed source.

---

[Choose one of 12 tools](https://github.com/fjvbn2003/duet-lab/wiki/Choose-a-tool)
