# Security patch layers

Stopgap Dockerfiles that patch an existing image in place when its original
source cannot be rebuilt quickly. Each file builds `FROM ${BASE_IMAGE}`, upgrades
the vulnerable packages and **fails the build** unless the fixed versions are present
(look for `CHECK_OK` in the build log).

| File | Base OS | Fixes |
|---|---|---|
| `debian-patch.docker` | Debian 12 | libbrotli1 >= 1.0.9-2+deb12u1, .NET 8 >= 8.0.33 (older 8.0.x removed), PowerShell >= 7.4.22 |
| `alpine-patch.docker` | Alpine | brotli-libs >= 1.1.1-r0 |

Context: Zen Garden brotli findings (CVE-2026-111497 / CVE-2026-114148).

## Build and roll out

```bash
az acr build -r <acr> -t pods/compiler:<tag>-p1 \
  --build-arg BASE_IMAGE=<acr>.azurecr.io/pods/compiler:<tag> \
  -f Initialize/container/patches/debian-patch.docker Initialize/container/patches

kubectl -n default set image deployment/compiler '*=<acr>.azurecr.io/pods/compiler:<tag>-p1'
kubectl -n default rollout status deployment/compiler
```

Rollback: `kubectl -n default set image deployment/compiler '*=<acr>.azurecr.io/pods/compiler:<tag>'`

## Notes

- These layers are a stopgap. The proper fix is rebuilding each image from source on
  the patched base image (`base_image.docker`).
- A helm upgrade of nginx-ingress resets the controller image; point the helm values at
  the patched tag (or a newer upstream release) to keep the fix.
- `src/Pods/Compiler` in this repo is a placeholder app and is not the source of the
  deployed compiler image; do not publish the compiler image from it.
