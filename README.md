# psi verify kit

Verify one PSI admission record with nothing but the kit and the public key you pin. No gate, no package, no accounts.

Download the latest kit (stable link, no login - the same URL carries the newest kit):

    https://github.com/toolstackdev658/psi-verify-kit/releases/download/latest/psi-verify-kit.tgz
    https://github.com/toolstackdev658/psi-verify-kit/releases/download/latest/SHA256SUMS

    sha256sum -c SHA256SUMS
    tar xzf psi-verify-kit.tgz && cd kitpub4

The kit unpacks into `kitpub4/` and holds six files: README.md, verify_record.py, _ed25519.py, example-v2-identity-chain.json, r94-admission-record.json, revocations.json.

Schema 2 (identity chain) - the record says who signed, and a system-key certificate vouches for that key:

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
