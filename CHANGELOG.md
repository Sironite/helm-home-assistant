# Changelog

## [3.4.0](https://github.com/Sironite/helm-home-assistant/compare/home-assistant-v3.3.5...home-assistant-v3.4.0) (2027-01-01)


### Features

* pin the default image to its digest ([#65](https://github.com/Sironite/helm-home-assistant/issues/65)) ([bcf4f69](https://github.com/Sironite/helm-home-assistant/commit/bcf4f69516e3466fd1e73b9414fa8dca337ef995))

## [3.3.5](https://github.com/Sironite/helm-home-assistant/compare/home-assistant-v3.3.4...home-assistant-v3.3.5) (2026-12-30)


### Bug Fixes

* **deps:** update lscr.io/linuxserver/homeassistant docker tag to v2026.12.4 ([#63](https://github.com/Sironite/helm-home-assistant/issues/63)) ([8e41e3d](https://github.com/Sironite/helm-home-assistant/commit/8e41e3d150f304fcd1d6f899ac4086f09a8c83a0))

## [3.3.4](https://github.com/wouterdamman/helm-home-assistant/compare/home-assistant-v3.3.3...home-assistant-v3.3.4) (2026-12-28)


### Bug Fixes

* **deps:** update lscr.io/linuxserver/homeassistant docker tag to v2026.12.2 ([#58](https://github.com/wouterdamman/helm-home-assistant/issues/58)) ([dc1e2ca](https://github.com/wouterdamman/helm-home-assistant/commit/dc1e2ca647ba73b3140514d92b53b053d0c7ca4f))
* **deps:** update lscr.io/linuxserver/homeassistant docker tag to v2026.12.3 ([#62](https://github.com/wouterdamman/helm-home-assistant/issues/62)) ([df83db1](https://github.com/wouterdamman/helm-home-assistant/commit/df83db139bd37442b586c4ebc1a3264c769a655a))

## [3.3.3](https://github.com/Sironite/helm-home-assistant/compare/home-assistant-v3.3.2...home-assistant-v3.3.3) (2026-11-17)


### Bug Fixes

* **deps:** update lscr.io/linuxserver/homeassistant docker tag to v2026.11.2 ([#54](https://github.com/Sironite/helm-home-assistant/issues/54)) ([182273f](https://github.com/Sironite/helm-home-assistant/commit/182273f966e3865ab46fcc9c6f8b586bd6f38507))

## [3.3.2](https://github.com/Sironite/helm-home-assistant/compare/home-assistant-v3.3.1...home-assistant-v3.3.2) (2026-11-07)


### Bug Fixes

* **addons:** configurable securityContext for the Matter Server sidecar ([#52](https://github.com/Sironite/helm-home-assistant/issues/52)) ([af5a65c](https://github.com/Sironite/helm-home-assistant/commit/af5a65cec00c737690285fa809eb5897ee4b8b6b))

## [3.3.1](https://github.com/Sironite/helm-home-assistant/compare/home-assistant-v3.3.0...home-assistant-v3.3.1) (2026-11-06)


### Bug Fixes

* **addons:** Matter Server image from ghcr.io/matter-js ([#50](https://github.com/Sironite/helm-home-assistant/issues/50)) ([8ed49a1](https://github.com/Sironite/helm-home-assistant/commit/8ed49a18fd81f8a95d8cc494238b5fc757a9f1c2))

## [3.3.0](https://github.com/Sironite/helm-home-assistant/compare/home-assistant-v3.2.2...home-assistant-v3.3.0) (2026-11-06)


### Features

* **addons:** optional Matter Server sidecar ([#48](https://github.com/Sironite/helm-home-assistant/issues/48)) ([42b8e8b](https://github.com/Sironite/helm-home-assistant/commit/42b8e8b723ea68c3ebed70a1f833bf9c885180d0))


### Bug Fixes

* **deps:** update lscr.io/linuxserver/homeassistant docker tag to v2026.11.0 ([#47](https://github.com/Sironite/helm-home-assistant/issues/47)) ([a16878b](https://github.com/Sironite/helm-home-assistant/commit/a16878b1996662ab7a4c71bbe680c55962ee77eb))

## [3.2.2](https://github.com/Sironite/helm-home-assistant/compare/home-assistant-v3.2.1...home-assistant-v3.2.2) (2026-10-13)


### Bug Fixes

* **deps:** update homeassistant to v2026.10.1 ([9e70146](https://github.com/Sironite/helm-home-assistant/commit/9e70146be01c3417c1697b940c730d9a674c8fae))

## [3.2.1](https://github.com/Sironite/helm-home-assistant/compare/home-assistant-v3.2.0...home-assistant-v3.2.1) (2026-09-05)


### Bug Fixes

* merge namespaceLabels into PSS labels instead of duplicating keys ([940bdc3](https://github.com/Sironite/helm-home-assistant/commit/940bdc3c4fad6beb45144c2ad9e77dce6acbf6bf))

## [3.2.0](https://github.com/Sironite/helm-home-assistant/compare/home-assistant-v3.1.0...home-assistant-v3.2.0) (2026-08-06)


### Bug Fixes

* mount coder-only secrets straight to destination, skip config staging ([0a04049](https://github.com/Sironite/helm-home-assistant/commit/0a0404937a0329fdc94f9c1b1962a31a9a17846d))
* sync Chart.yaml version to release, guard against future drift in CI ([73008e2](https://github.com/Sironite/helm-home-assistant/commit/73008e23bf8e5ce0e716d85894544f43c6148e60))


### Documentation

* update artifacthub changelog annotation for 3.2.0 ([6330339](https://github.com/Sironite/helm-home-assistant/commit/63303394e57670d00b1468d7c92baad2ed341aef))


### Miscellaneous Chores

* release home-assistant as 3.2.0 ([3c7c9d4](https://github.com/Sironite/helm-home-assistant/commit/3c7c9d42f2c2619af78bd934f715190f552db811))

## [3.1.0](https://github.com/Sironite/helm-home-assistant/compare/home-assistant-v3.0.1...home-assistant-v3.1.0) (2026-08-02)


### Features

* make liveness/readiness probes configurable via values.yaml ([c781483](https://github.com/Sironite/helm-home-assistant/commit/c7814833c4743a65493e6c6d13075cce53ecaf81))

## [3.0.1](https://github.com/Sironite/helm-home-assistant/compare/home-assistant-v3.0.0...home-assistant-v3.0.1) (2026-07-14)


### Bug Fixes

* reapply Helm v3/v4 CI matrix and version pins ([32c96ff](https://github.com/Sironite/helm-home-assistant/commit/32c96ff30b1d772a1ee5ae59045c1e8d788170f2))

## [3.0.0](https://github.com/Sironite/helm-home-assistant/compare/home-assistant-v2.1.0...home-assistant-v3.0.0) (2026-07-14)


### ⚠ BREAKING CHANGES

* CI now matrix-tests lint/unit-tests against Helm v3.21.3 and v4.0.4. Release workflows (release-please.yml, release.yaml) pinned to Helm v4.0.4 for packaging/signing/publish. helm-unittest plugin install made conditional on Helm major version (--verify flag only exists on v4). release.yaml guarded against dispatch from non-main refs.

### Features

* verify chart compat with Helm v3 and v4 in CI/release pipeline ([571f337](https://github.com/Sironite/helm-home-assistant/commit/571f3371851e3ce8a98547e0ccecfc30dbe79d13))

## [2.1.0](https://github.com/Sironite/helm-home-assistant/compare/home-assistant-v2.0.2...home-assistant-v2.1.0) (2026-07-12)


### Features

* support mountPath on any externalSecrets item, not only coderOnly ([dfcb01d](https://github.com/Sironite/helm-home-assistant/commit/dfcb01d29cb92942cf2bcd18aefd5dac8a2a3e62))

## [2.0.2](https://github.com/Sironite/helm-home-assistant/compare/home-assistant-v2.0.1...home-assistant-v2.0.2) (2026-07-09)


### Bug Fixes

* update artifacthub.io/changes for 2026.7.1 and goauthentik 2026.5.4 ([fcaa2b0](https://github.com/Sironite/helm-home-assistant/commit/fcaa2b0d3f7a73409304fce1a3769e152adc9409))

## [2.0.1](https://github.com/Sironite/helm-home-assistant/compare/home-assistant-v2.0.0...home-assistant-v2.0.1) (2026-06-23)


### Bug Fixes

* update ArtifactHub README with 2.0.0 docs ([3e0bc42](https://github.com/Sironite/helm-home-assistant/commit/3e0bc422fc545fef5a2019128163f1e9e4fcaa1d))

## [2.0.0](https://github.com/Sironite/helm-home-assistant/compare/home-assistant-v1.2.1...home-assistant-v2.0.0) (2026-06-23)


### ⚠ BREAKING CHANGES

* networkPolicy.enabled is removed. Replace with

### Features

* add Ingress, Kubernetes NetworkPolicy, and custom policy rules ([8556d03](https://github.com/Sironite/helm-home-assistant/commit/8556d0331c8fc1f05c475446fa5458860917f940))

## [1.2.1](https://github.com/Sironite/helm-home-assistant/compare/home-assistant-v1.2.0...home-assistant-v1.2.1) (2026-06-23)


### Bug Fixes

* export secret keyring for helm package --sign ([87718f6](https://github.com/Sironite/helm-home-assistant/commit/87718f627e4ebc818b4dab4abe420f953b100545))
* use legacy OpenPGP keyring format for helm package --sign ([ac8d42c](https://github.com/Sironite/helm-home-assistant/commit/ac8d42c3e213044d6d0ee6c4e78e5ca6b64474d5))

## [1.2.0](https://github.com/Sironite/helm-home-assistant/compare/home-assistant-v1.1.4...home-assistant-v1.2.0) (2026-06-22)


### Features

* add values schema and GPG chart signing ([fed8a4d](https://github.com/Sironite/helm-home-assistant/commit/fed8a4d9f35709e68d00e6ed45c1146324a9c0d7))

## [1.1.4](https://github.com/Sironite/helm-home-assistant/compare/home-assistant-v1.1.3...home-assistant-v1.1.4) (2026-06-22)


### Bug Fixes

* add ArtifactHub icon ([193949e](https://github.com/Sironite/helm-home-assistant/commit/193949ef41b1718f514b21fbe61a0b0320aba35c))

## [1.1.3](https://github.com/Sironite/helm-home-assistant/compare/home-assistant-v1.1.2...home-assistant-v1.1.3) (2026-06-22)


### Bug Fixes

* use valid ArtifactHub category slug (integration-delivery) ([86e76e9](https://github.com/Sironite/helm-home-assistant/commit/86e76e98302c599551cc6c289001fee662f147d2))

## [1.1.2](https://github.com/Sironite/helm-home-assistant/compare/home-assistant-v1.1.1...home-assistant-v1.1.2) (2026-06-22)


### Bug Fixes

* sync authentik proxy tag in values.yaml.example to 2026.5.3 ([167fe56](https://github.com/Sironite/helm-home-assistant/commit/167fe568cf731cd57da9f9404926912a4bd64e7f))

## [1.1.1](https://github.com/Sironite/helm-home-assistant/compare/home-assistant-v1.1.0...home-assistant-v1.1.1) (2026-06-22)


### Bug Fixes

* **ci:** add workflow_dispatch to trigger initial chart publish ([0146488](https://github.com/Sironite/helm-home-assistant/commit/0146488c3d383336dd7c0a912fd4ff927503e4fa))
* **ci:** match release-please helm tag format (home-assistant-v*) ([6976f61](https://github.com/Sironite/helm-home-assistant/commit/6976f619ae423d48b33401985125a1d477811fc6))

## [1.1.0](https://github.com/Sironite/helm-home-assistant/compare/home-assistant-v1.0.0...home-assistant-v1.1.0) (2026-06-22)


### Features

* initial release of home-assistant Helm chart ([b9c9e1a](https://github.com/Sironite/helm-home-assistant/commit/b9c9e1ae2d49c3e00ae2c210492d6d82cc8fbc9f))


### Bug Fixes

* **ci:** remove gitleaks (org license required), add --verify=false to helm-unittest install ([18988b9](https://github.com/Sironite/helm-home-assistant/commit/18988b96c777d858875024e76424284e3c84e0f9))
* **ci:** suppress KSV014 Trivy finding — LSIO s6-overlay incompatible with readOnlyRootFilesystem ([6411808](https://github.com/Sironite/helm-home-assistant/commit/641180880e5315f9373688fc3645daebf64e0f53))
