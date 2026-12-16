# psi verify kit

Verify one PSI admission record with nothing but the kit and the public key you pin. No gate, no package, no accounts.

Download the latest kit (stable link, no login):

    https://github.com/toolstackdev658/psi-verify-kit/releases/download/latest/psi-verify-kit.tgz
    https://github.com/toolstackdev658/psi-verify-kit/releases/download/latest/SHA256SUMS

Check the download, then run it:

    sha256sum -c SHA256SUMS
    tar xzf psi-verify-kit.tgz && cd psi-verify-kit
    ./verify_record.py --record r94-admission-record.json --public-key 58ee0950e454b6cbd96dcc7041e5580dcdfd5ec7f7efcd12516460ff4a3ace6b

`0` verified - `1` refused with the rule that failed - `4` could not run (never a refusal).

The kit checks the record: its digest, the gate version, the signature over the whole record, that the signing key is the one you pinned, and that the tier is from the closed set. It does not check the package bytes. Reproducing the transcript and the tree needs the package itself.

This repository holds the verification kit only. It contains no part of the admission gate.
