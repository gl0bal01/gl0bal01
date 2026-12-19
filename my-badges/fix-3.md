<img src="https://my-badges.github.io/my-badges/fix-3.png" alt="I did 3 sequential fixes." title="I did 3 sequential fixes." width="128">
<strong>I did 3 sequential fixes.</strong>
<br><br>

Commits:

- <a href="https://github.com/gl0bal01/selfhosted-secrets-stack/commit/4de9cd9e26857d8a98948cb8af8cd8b01a49f62d">4de9cd9</a>: fix(images): bump stale pins and patch DB images at build time

Caddy 2.11.4 -> 2.11.9 (Go module overrides raised to clear its binary's CVEs), MariaDB 11.8.8 -> 11.8.10, PostgreSQL 16.14 -> 16.16, Redis 8.8.0 -> 8.12.2. Even the latest upstream tags still lag distro fixes (busybox, shadow-utils), so the three DB images now follow the documented gate policy: digest-pinned FROM plus an apt/apk upgrade, MariaDB's own packages held.

Also corrects the README's stale Infisical version.
- <a href="https://github.com/gl0bal01/selfhosted-secrets-stack/commit/3c6ff1defe973b809abf43f012c03b46ec0817cb">3c6ff1d</a>: fix(passbolt): hold passbolt-ce-server during the build-time apt upgrade

Once a newer CE was published, the upgrade tried to move Passbolt off the pinned version and its postinst failed in the build (policy-rc.d denies the restart), so image-scan could not build the image at all.
- <a href="https://github.com/gl0bal01/selfhosted-secrets-stack/commit/674daf42ce31043613295676f2b35bc53bd2ea8d">674daf4</a>: fix: restore validator accepts backup.sh's root ./ tar member

backup.sh packs with `tar -C stage .`, which always includes a root "./"
directory member; the archive validator added in the restore-hardening
merge rejected it, breaking every legitimate backup. Allow exactly that
root directory entry, nothing similar.


Created by <a href="https://github.com/my-badges/my-badges">My Badges</a>