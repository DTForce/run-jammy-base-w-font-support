# Releasing

Our versions track upstream one to one. When `paketobuildpacks/run-jammy-base:<ver>` comes out, we
release:

- the image `dtforce/run-jammy-base-ttfonts:<ver>`, plus `:latest`, for linux/amd64 and linux/arm64;
- the git tag `v<ver>` on the merge commit;
- a GitHub release `v<ver>`, whose notes are the tag message.

A release has two parts: first a pull request with the bump, then, after it merges, the publication.

## Prerequisites

The release works the same on macOS (Apple silicon or Intel) and on Linux (amd64 or arm64). Every
machine needs:

- `docker login` with push rights to `dtforce/` on Docker Hub;
- `gh`, authenticated to GitHub, `trivy`, `curl`, `python3` and `perl`;
- Docker with the buildx plugin, set up to build the platform the machine is not.

### Multi-platform builds

The image is built for linux/amd64 and linux/arm64 from one machine. The platform the machine isn't
is built under QEMU emulation.

The apps that use this image run on amd64. The arm64 variant, published since 0.1.315, is for
developers on Apple silicon Macs who run `bootBuildImage` locally. With it, their build and the
resulting container run natively, not under emulation. Keep both platforms:

- Upstream `paketobuildpacks/run-jammy-base` ships both, and our additions (freetype, fontconfig, the
  MS core fonts) don't depend on the architecture.
- Building both platforms also guards against a plain `docker build` on an Apple silicon Mac
  producing an arm64-only `latest`, which would break every amd64 app.
- `latest` has carried arm64 since 0.1.315, so dropping it would be a `breaking` change for anyone
  who pulls it.

**macOS (Docker Desktop):** buildx and QEMU come with Docker Desktop. Nothing else to install.

**Linux (Docker Engine):** install the buildx plugin, which is the `docker-buildx-plugin` package from
Docker's apt/dnf repository, then register the QEMU emulators. The emulators have to be registered
again after every reboot unless the distribution's `qemu-user-static` / `binfmt-support` packages
are installed:

```bash
docker buildx version                                            # the plugin is present
docker run --privileged --rm tonistiigi/binfmt --install amd64,arm64
```

**Both:** create a builder once per machine. The default `docker` driver can't push a
multi-platform image, so the builder uses the `docker-container` driver:

```bash
docker buildx inspect ttfonts >/dev/null 2>&1 || docker buildx create --name ttfonts --driver docker-container
docker buildx inspect --bootstrap ttfonts | grep -i platforms    # must list linux/amd64 and linux/arm64
```

## 1. Bump and open the pull request

Find the newest upstream version and compare it with the pin in `Dockerfile`:

```bash
head -1 Dockerfile
curl -s 'https://hub.docker.com/v2/repositories/paketobuildpacks/run-jammy-base/tags?page_size=10&ordering=last_updated' \
  | python3 -c 'import json,sys; [print(t["name"], t["last_updated"]) for t in json.load(sys.stdin)["results"]]'
```

The newest numeric tag (not `latest`) is the new version. Set both versions, then bump every reference:

```bash
OLD=0.1.315 NEW=0.1.321
git switch main && git pull --ff-only
grep -rn "$OLD" . --exclude-dir=.git        # expect Dockerfile:1 and the two README lines
perl -pi -e "s/\Q$OLD\E/$NEW/g" Dockerfile README.md
```

Compare the vulnerabilities of the old and new upstream images. The result goes into the commit
message and the tag:

```bash
for v in "$OLD" "$NEW"; do echo "== $v"
  trivy image -q --format json "paketobuildpacks/run-jammy-base:$v" | python3 -c '
import json,sys,collections
d=json.load(sys.stdin)
s={(v["VulnerabilityID"],v["PkgName"],v["Severity"]) for r in d.get("Results",[]) for v in r.get("Vulnerabilities") or []}
print(collections.Counter(x[2] for x in s))
for x in sorted(s):
    if x[2] in ("HIGH","CRITICAL"): print(*x)'
done
```

Build the image locally and check that the fonts are there:

```bash
docker build -q . -t "run-jammy-fonts-test:$NEW"
docker run --rm --entrypoint fc-list "run-jammy-fonts-test:$NEW" | grep -ciE 'msttcorefonts|dejavu'   # must be > 0
```

Commit the change on a branch and open the pull request:

```bash
git switch -c "update-$NEW"
git add Dockerfile README.md
git commit -m "update to base image $NEW" -m "<CVEs fixed, or the trivy delta>"
git push -u origin "update-$NEW"
gh pr create --title "update to base image $NEW" --body "<what changed, the trivy delta, how it was verified>"
```

## 2. Publish after the merge

Update `main` and check that you are building exactly what was merged:

```bash
git switch main && git pull --ff-only && git branch -d "update-$NEW"
git diff --quiet origin/main -- Dockerfile
```

Publish the image first, so that the release never points to an image that doesn't exist yet:

```bash
docker buildx build --builder ttfonts --platform linux/amd64,linux/arm64 \
  -t "dtforce/run-jammy-base-ttfonts:$NEW" -t dtforce/run-jammy-base-ttfonts:latest --push .
```

Then tag the merge commit and create the release. The tag message is a bullet list of what the
release ships since the previous tag, one change per line, each with a type prefix: `deps`, `feature`,
`fix`, `security`, `breaking`, `refactor`, `ci` or `doc`. It has no subject line and no other text.
Build the list with `git log "v$OLD"..origin/main`.

```bash
git tag -a "v$NEW" origin/main -F - <<EOF
- deps: paketobuildpacks/run-jammy-base $NEW (<CVEs fixed, or the trivy delta>)
EOF
git push origin "v$NEW"
gh release create "v$NEW" --title "v$NEW" --verify-tag --notes-from-tag
```

Finally, check Docker Hub. `$NEW` and `latest` must have the same digest, with both an `amd64` and an
`arm64` image:

```bash
curl -s 'https://hub.docker.com/v2/repositories/dtforce/run-jammy-base-ttfonts/tags?page_size=3' \
  | python3 -c 'import json,sys; [print(t["name"], t["digest"], [i["architecture"] for i in t["images"]]) for t in json.load(sys.stdin)["results"]]'
```
