---
title: DevOps Actions & Workflows
tags:
  - devops
  - github-actions
  - ci-cd
---

# DevOps Actions & Workflows (`KAnggara/DevOps`)

Koleksi _reusable GitHub Composite Actions_ dan skrip orkestrasi untuk mempercepat proses CI/CD—mulai dari _build_, _testing_, _containerization_, _semantic versioning_, _image hygiene_, hingga _Helm deployment_ ke Kubernetes.

> **Source Repository**: [github.com/KAnggara/DevOps](https://github.com/KAnggara/DevOps) (MIT License — `v1.0.0` / `@latest`)
> **GitHub Actions Marketplace**: Mendukung _root_ `action.yml` (**DevOps Actions Suite**), serta pemanggilan langsung per sub-action menggunakan `@latest` atau `@v1.0.0`.

---

## Katalog Action

| Action            | Fungsi Utama                                                                                                           | Runtime / Tool        |
| :---------------- | :--------------------------------------------------------------------------------------------------------------------- | :-------------------- |
| **`dockerbuild`** | Build & push image dengan BuildKit inline cache & dynamic branch tagging (`release-*`, `sit-*`, `dev-*`).              | Docker BuildKit, GHCR |
| **`ghcr/delete`** | Menghapus versi image lama di GitHub Container Registry sesuai kebijakan retensi (`keep_release`, `keep_non_release`). | GHCR API              |
| **`helmDeploy`**  | Deployment atomik Helm ke Kubernetes berbasis deteksi Git diff pada `apps/*.yaml` dan GitVersion.                      | Helm 3, GitVersion    |
| **`lcov`**        | Mengompilasi laporan _code coverage_ `lcov.info` menjadi HTML report menggunakan `genhtml` dan verifikasi Bun.         | LCOV, Bun             |
| **`mavenbuild`**  | Packaging aplikasi Java dengan Eclipse Temurin JDK, injeksi `application.properties`, dan upload artifact `.jar`.      | Java / Maven          |
| **`test/bun`**    | Menjalankan test suite TypeScript/JavaScript dengan runtime Bun dan injeksi `.env`.                                    | Bun                   |
| **`test/go`**     | Menjalankan `go test` beserta _coverage profiling_ (`coverage.out`).                                                   | Go                    |
| **`test/mvn`**    | Menjalankan `mvn test` dengan setup JDK dan properti testing.                                                          | Java / Maven          |
| **`test/node`**   | Menjalankan test suite Node.js (`npm test` / `node --test`).                                                           | Node.js               |
| **`version`**     | Menghitung _semantic versioning_ otomatis menggunakan GitVersion dan mengunggah hasilnya sebagai artifact.             | GitVersion            |

---

## Contoh Penggunaan

### 1. Docker Build & Push (`dockerbuild`)

```yaml
- name: Build and Push Docker Image
  uses: KAnggara/DevOps/dockerbuild@main
  with:
    path: "./"
    dockerfile_path: "./Dockerfile"
    username: ${{ github.actor }}
    password: ${{ secrets.GITHUB_TOKEN }}
    registry: "ghcr.io"
    image_name: ${{ github.repository }}
    tag_strategy: "date" # 'date' atau 'run_number'
```

### 2. GHCR Image Pruner (`ghcr/delete`)

```yaml
- name: Prune Old GHCR Images
  uses: KAnggara/DevOps/ghcr/delete@main
  with:
    github_token: ${{ secrets.GITHUB_TOKEN }}
    keep_release: "5"
    keep_non_release: "2"
```

### 3. Kubernetes Helm Deploy (`helmDeploy`)

```yaml
- name: Deploy to Kubernetes via Helm
  uses: KAnggara/DevOps/helmDeploy@main
  with:
    kubeconfig: ${{ secrets.KUBECONFIG_BASE64 }}
```

### 4. Maven Build (`mavenbuild`)

```yaml
- name: Build Maven Application
  uses: KAnggara/DevOps/mavenbuild@main
  with:
    path: "./"
    java-version: "21"
    distribution: "temurin"
    application-properties: ${{ secrets.APP_PROPERTIES }}
    override-properties: "true"
    retention-days: "7"
```

### 5. Testing (`test/bun`, `test/go`, `test/mvn`, `test/node`)

```yaml
# Contoh Go Test
- name: Run Go Tests
  uses: KAnggara/DevOps/test/go@main
  with:
    path: "./"
    go-version: "1.23.x"
    dot_env: ${{ secrets.GO_DOTENV }}
    coverage: "true"
```

### 6. Semantic Versioning (`version`)

```yaml
- name: Calculate Semantic Version
  uses: KAnggara/DevOps/version@main
  with:
    path: "./"
```
