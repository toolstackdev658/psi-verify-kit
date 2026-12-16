# psi verify kit

Verify one PSI admission record with nothing but the kit and the public key you pin. No gate, no package, no accounts.

## For real use: read LATEST.txt, then fetch the file it names

`LATEST.txt` is a pointer, not the kit. Its first line is a checksum line naming the current version, so it is both readable by a person and usable by `sha256sum`:

    BASE=https://github.com/toolstackdev658/psi-verify-kit/releases/download/latest
    curl -sLO $BASE/LATEST.txt
    F=$(awk '/^[0-9a-f]{64}  /{print $2}' LATEST.txt)
    V=${F#psi-verify-kit-}; V=${V%.tgz}
    curl -sLO $BASE/$F
    curl -sLO $BASE/SHA256SUMS-$V
    sha256sum -c SHA256SUMS-$V
    tar xzf $F && cd psi-verify-kit

`LATEST.txt` is the only mutable thing in this release, and it is allowed to lag: if it names the previous version you get a real, verifiable version, just not the newest. It never names a file that does not exist, and the file it names is never replaced.

Each version is published under its own name and is never replaced. The name carries the first eight characters of the file's sha256, so the name is a claim you can check:

| version | file | sha256 | published |
| --- | --- | --- | --- |
| 83daa125 | `psi-verify-kit-83daa125.tgz` | `83daa125392e04ab250a519dcc407c5ba66a14bd983de7f29b6dc271cacaef10` | 2026-12-16 12:48 — carries the revocation fix: without a list it prints "revocation not checked" |
| 72799718 | `psi-verify-kit-72799718.tgz` | `72799718cd4f20f4cc0a879710e2a6f413fdc26c66adfe1f31a038c5307fce47` | 2026-12-16 12:18 — superseded; prints a bare VERIFIED when no revocation list is passed |
| 2b5795bd | `psi-verify-kit-2b5795bd.tgz` | `2b5795bd9a276e28357f23b1d0f73dc05737d7f2b521643ea376e342fe7b560d` | 2026-12-16 12:16 |
| c26bc965 | `psi-verify-kit-c26bc965.tgz` | `c26bc965af126ee1ac0a1a4cd62033b31663e659c61ab1cdc8212382d6dd2588` | 2026-12-16 12:15 |
| fac8c8e4 | `psi-verify-kit-fac8c8e4.tgz` | `fac8c8e42b46e16220a2b697aed17eebdca3427db681d196576e223e7b5a8d41` | 2026-12-16 11:59 |
| bec084ad | `psi-verify-kit-bec084ad.tgz` | `bec084ad0c9c536606a7e97536a89ca36c93cb23594b328a642fd4af3febf627` | 2026-12-16 11:56 |
| c899a6aa | `psi-verify-kit-c899a6aa.tgz` | `c899a6aa1aafc5441726261cbfe693e958d3f7801911486b0509ce16848b300f` | 2026-12-16 11:52 |

Each version has its own `SHA256SUMS-<version>` beside it:

    BASE=https://github.com/toolstackdev658/psi-verify-kit/releases/download/latest
    V=83daa125
    curl -sLO $BASE/psi-verify-kit-$V.tgz
    curl -sLO $BASE/SHA256SUMS-$V
    sha256sum -c SHA256SUMS-$V
    tar xzf psi-verify-kit-$V.tgz && cd psi-verify-kit

## `psi-verify-kit.tgz` is a shortcut, not a pin

**shortcut, not a pin — it can serve the previous version for about 90 seconds after a change. Never use it in anything that has to verify.**

`psi-verify-kit.tgz` and `SHA256SUMS` always point at the newest version, but the name stays the same while the contents change. After every update the tarball behind the fixed name keeps serving the previous version while the name has already been repointed: measured at 93 seconds, sampled every 3 seconds after an upload. A fresh download in that window fails `sha256sum -c` and looks corrupt when it is not. No checksum file can close this: the fixed name carries one hash and the CDN serves two contents, and a line per published version does not help because the line for `psi-verify-kit.tgz` itself cannot be true of both. For anything you will rely on, use the hash-named file above.

First command (schema 2, full identity chain) - exits 0:

    ./verify_record.py --record example-v2-identity-chain.json \
        --public-key 0602eaeca0f896f39098a087b402bba81531d167406894681cbae6cdf4a7a5a3 \
        --issuer-key 8e97a66d18b799129f0577dc1dd268c603c0b78a0dedc1041c3f01a70b3e8f31 \
        --revocations revocations.json

Schema 1 (legacy: a key fingerprint and nothing else, so it cannot say who):

    ./verify_record.py --record r94-admission-record.json \
        --public-key 58ee0950e454b6cbd96dcc7041e5580dcdfd5ec7f7efcd12516460ff4a3ace6b --allow-legacy

`0` verified - `1` refused with the rule that failed - `4` could not run (never a refusal).

The kit checks the record: its digest, the gate version, the signature over the whole record, the issuer identity and certificate, the pinned keys, the revocation list's own signature, and the tier. It does not check the package bytes. Reproducing the transcript and the tree needs the package itself.

This repository holds the verification kit only. It contains no part of the admission gate.
