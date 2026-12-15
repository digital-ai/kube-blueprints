# AGENTS.md

## Purpose

Source of the XL CLI installer blueprints (`xl-infra`, `xl-op`) that install/upgrade Digital.ai Deploy, Release (+ Digital.ai Agent Studio, LLM Service, Release Runner) and supporting operators (CloudNativePG, RabbitMQ, ingress-nginx) on Kubernetes. Packaged as `xl-op-blueprints-<version>.zip` consumed by `xl-cli`. See `README.md` for details.

## Layout

- `xl-infra/` – K8s setup/ingress blueprint.
- `xl-op/` – main blueprint: `blueprint.yaml` (parameters/prompts), `override-defaults.yaml` (pinned image tags), `digitalai/{dai-deploy,dai-release,dai-release-runner,postgresql-operator,rabbitmq-operator}`.
- `index.json` – ordered list of blueprint dirs (`xl-infra`, `xl-op`).
- `tests/answers/` – golden answer files; `tests/e2e/` – kind-based e2e scenarios.
- `scripts/` – `generate_answers.sh`, `image-operator-list.sh`, `scan-with-trivy.sh`, `integtest-chart-docker.sh`.
- `buildSrc/` – Kotlin Gradle tasks (chart download, doc generation); `documentation/` – Docusaurus sources; `docs/` – generated site.

## Build / test

- JDK 21, Node 24 / Yarn 1.22 (docs only); Helm is downloaded by Gradle.
- `./gradlew build` or `./gradlew buildBlueprints` – produce `build/distributions/xl-op-blueprints-<version>.zip`.
- `./gradlew blueprintsArchives` – archive only; `./gradlew updateDocs` – regenerate `docs/`.
- `scripts/generate_answers.sh` – regenerate answer files after parameter changes.
- No separate lint step.

## CI / release

- `Jenkinsfile`: `./gradlew clean uploadArchives devSnapshot -x updateDocs -x test`, then Trivy scan of operator images. `RELEASE_EXPLICIT` = `<version>-<branch>`.
- Version in `gradle.properties` (`version=`) and `Jenkinsfile#getCurrentVersion()` — keep in sync.
- Published to Nexus; `syncToDistServer -PversionToSync=<v>` copies to the dist server.

## Branches

`master` = next (27.1.x); `26.3.x-maintenance`, `26.1.x-maintenance`. Older maintenance branches (25.x and earlier) also exist remotely; there are also ad-hoc beta/fix branches.

## Conventions / gotchas

- Template files `*.tmpl` use xl-cli blueprint templating; numeric prefixes (e.g. `503-`) define apply order.
- Adding/changing parameters in `xl-op/blueprint.yaml` requires updating `tests/answers/`.
- Image/chart tags live in `xl-op/override-defaults.yaml`, not in the templates.
- `getRemoteRunnerHelmChart` clones `release-runner-helm-chart` (ssh by default, branch via `-Pbranch`, default `master`), so build needs repo access.
- Don't commit secrets or customer data.
