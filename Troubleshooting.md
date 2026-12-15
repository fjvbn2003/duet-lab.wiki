[Duet Lab](https://github.com/fjvbn2003/duet-lab/wiki) · [한국어](https://github.com/fjvbn2003/duet-lab/wiki/Troubleshooting-KO)

## Troubleshoot a failed step

**Keep the original request ID after a write error.** A fresh ID after a timeout can book the same order twice. [Compare the outcomes](https://fjvbn2003.github.io/duet-lab/orders.html?case=new_id_new_order&lang=en).

### Before the exercise

Extract the verified ZIP and run this command in `Duet/duet-lab`. This example checks the local files and SQLite prerequisites.

```sh
python3 -B duet-lab doctor --tool sqliteduet --json --lang en
```

| Symptom | What to check |
| --- | --- |
| `missing` includes `duet-tools.tar` | Check that `../duet-tools.tar` came with this copy of Lab. Compare its size and [reviewed digest](https://github.com/fjvbn2003/duet-lab/blob/main/docs/release.md). A missing file, a truncated archive and an altered archive each produce exit code 1. |
| `ready` is `true` but a remote connection fails | The scope is `local_only`. Check the endpoint, permissions, TLS and replication [separately](https://github.com/fjvbn2003/duet-lab/blob/main/docs/deployment.md). |
| `deploy switch` left the same version selected | Check whether you reviewed a plan or ran `--apply`. Read [the current selection and approved path](https://github.com/fjvbn2003/duet-lab/wiki/Client-rollout) again. Review a fresh plan if another operator acted first. |
| S3 Quadlet generation asks for `plain absolute paths` | Check the resolved paths of Python and `weedduet` for spaces, `%` and other unsupported characters. Use stable install locations and review the S3 policy and generated units. |

### After a backup or outage drill

**SQLite rejects a receipt.** Expect this only in step three of the [two-host exercise](https://github.com/fjvbn2003/duet-lab/wiki/SQLite-transfer). Otherwise check the pair name, key selection, B's original challenge, clock and age budget. Keep verification enabled and use a fresh challenge for each request.

**SeaweedFS `make compare` stops after `Both copies of base.bin matched`.** [This test revision](https://github.com/fjvbn2003/weedduet/blob/3ef5ce00812f95dcff68b0c29eeac3e5ca22d081/test/compare_volumes.py) compares a single cluster with `001` placement against two independent sites. The first match confirms the contents of one file.

On delayed scratch storage we observed just one writable volume in the [initial batch of six](https://github.com/seaweedfs/seaweedfs/blob/3.85/weed/topology/volume_growth.go#L50-L56) in 3.85. In another trial the new write timed out after 45 seconds with B down. In three trials that waited for all six volumes on both servers before stopping B, the old file was readable. The new upload returned HTTP 500 with an explicit placement error and the path remained absent. These observations give no time limit for other environments.

- A timeout, a generic 500 or a connection error leaves the write outcome unknown. Keep this experiment off production hosts.
- Isolate write traffic and [check the files and their contents against separate records](https://github.com/fjvbn2003/duet-lab/blob/main/docs/seaweed.md). [An operator decides whether to recover](https://github.com/fjvbn2003/duet-lab/wiki/Recovery-decisions).

### Sharing a problem

Include the project and commit, OS, runtime versions, step, expected outcome and exit code in an [issue](https://github.com/fjvbn2003/duet-lab/issues). Use a small public reproduction. Omit keys, connection strings, raw receipts, customer data and internal addresses. [Report security problems privately](https://github.com/fjvbn2003/duet-lab/blob/main/SECURITY.md).

---

[Monitor and assess readiness](https://github.com/fjvbn2003/duet-lab/wiki/Operations) · [Make a first contribution](https://github.com/fjvbn2003/duet-lab/wiki/Contributing)
