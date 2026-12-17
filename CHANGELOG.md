# Changelog

## [1.6.1](https://github.com/rudderlabs/rudder-cp-sdk/compare/v1.6.0...v1.6.1) (2026-12-17)


### Miscellaneous

* add dependabot cooldown ([#232](https://github.com/rudderlabs/rudder-cp-sdk/issues/232)) ([dc1f398](https://github.com/rudderlabs/rudder-cp-sdk/commit/dc1f398a963f11b955adc18cc0319824f9792e71))
* bump rudder-go-kit to v0.91.0 ([#241](https://github.com/rudderlabs/rudder-cp-sdk/issues/241)) ([30d278d](https://github.com/rudderlabs/rudder-cp-sdk/commit/30d278d36e1c784108914e96707aaacad93cabae))
* **ci:** bump Go to 1.27.5 and align workflows with standard CI ([#239](https://github.com/rudderlabs/rudder-cp-sdk/issues/239)) ([cc6412e](https://github.com/rudderlabs/rudder-cp-sdk/commit/cc6412edeb76b8ce226a13577f694dec5d85c1de))
* **ci:** remove codecov ([#227](https://github.com/rudderlabs/rudder-cp-sdk/issues/227)) ([d7cd748](https://github.com/rudderlabs/rudder-cp-sdk/commit/d7cd748eb65ea486f442768441c5142af4c2952a))
* **ci:** remove pr-description-enforcer workflow ([#238](https://github.com/rudderlabs/rudder-cp-sdk/issues/238)) ([796bf20](https://github.com/rudderlabs/rudder-cp-sdk/commit/796bf2041f010ee311a77246bbb034b0fb625d07))
* **deps:** bump actions/create-github-app-token from 3.3.0 to 3.4.0 ([#226](https://github.com/rudderlabs/rudder-cp-sdk/issues/226)) ([61ca1de](https://github.com/rudderlabs/rudder-cp-sdk/commit/61ca1de2ef9d3c19205d75e403af8c04207217ec))
* **deps:** bump actions/setup-go from 7.0.0 to 7.1.0 ([#224](https://github.com/rudderlabs/rudder-cp-sdk/issues/224)) ([53e0ae3](https://github.com/rudderlabs/rudder-cp-sdk/commit/53e0ae3c4e2e9075d7536a52e55885aebab2eac4))
* **deps:** bump amannn/action-semantic-pull-request ([#230](https://github.com/rudderlabs/rudder-cp-sdk/issues/230)) ([a2cacff](https://github.com/rudderlabs/rudder-cp-sdk/commit/a2cacffba134917d8243e1a62d078d06964af1d6))
* **deps:** bump github.com/rudderlabs/rudder-go-kit ([#219](https://github.com/rudderlabs/rudder-cp-sdk/issues/219)) ([a8e3f82](https://github.com/rudderlabs/rudder-cp-sdk/commit/a8e3f82bba23c755360295dc44183c4d6fdd65d5))
* **deps:** bump github.com/rudderlabs/rudder-go-kit ([#242](https://github.com/rudderlabs/rudder-cp-sdk/issues/242)) ([7641f70](https://github.com/rudderlabs/rudder-cp-sdk/commit/7641f703fde5a5dd05175453ac52074aff3d6d77))
* **deps:** bump rudder-go-kit to v0.86.1 ([#231](https://github.com/rudderlabs/rudder-cp-sdk/issues/231)) ([169b7c0](https://github.com/rudderlabs/rudder-cp-sdk/commit/169b7c0df5110a32ea9ab9c38f6c7b23a0eae4b8))
* **deps:** bump step-security/harden-runner from 2.22.2 to 2.23.0 ([#225](https://github.com/rudderlabs/rudder-cp-sdk/issues/225)) ([627a70a](https://github.com/rudderlabs/rudder-cp-sdk/commit/627a70a89d197ede136f0f456bef9c98e0f5844c))
* **deps:** bump step-security/harden-runner from 2.23.0 to 2.24.0 ([#237](https://github.com/rudderlabs/rudder-cp-sdk/issues/237)) ([3deb955](https://github.com/rudderlabs/rudder-cp-sdk/commit/3deb955f6c7485a2b31037892545f8c5640c2892))

## [1.6.0](https://github.com/rudderlabs/rudder-cp-sdk/compare/v1.5.0...v1.6.0) (2026-11-19)


### Features

* optionally send a workload identity token from a file ([#222](https://github.com/rudderlabs/rudder-cp-sdk/issues/222)) ([d517387](https://github.com/rudderlabs/rudder-cp-sdk/commit/d51738752cee2961fdf7fde599bd8ceb6a1b172c))

## [1.5.0](https://github.com/rudderlabs/rudder-cp-sdk/compare/v1.4.2...v1.5.0) (2026-10-26)


### Features

* support incremental definitions ([#207](https://github.com/rudderlabs/rudder-cp-sdk/issues/207)) ([936d378](https://github.com/rudderlabs/rudder-cp-sdk/commit/936d37803623e68ee96b98313542f9d1eceffd64))

## [1.4.2](https://github.com/rudderlabs/rudder-cp-sdk/compare/v1.4.1...v1.4.2) (2026-10-23)


### Bug Fixes

* bump dependency versions ([#214](https://github.com/rudderlabs/rudder-cp-sdk/issues/214)) ([79e4f31](https://github.com/rudderlabs/rudder-cp-sdk/commit/79e4f316cf2da6f1f4588bef53ebe73538a7d668))


### Miscellaneous

* bump go to 1.27.2, rudder-go-kit to v0.84.0 and github actions ([#209](https://github.com/rudderlabs/rudder-cp-sdk/issues/209)) ([9b13231](https://github.com/rudderlabs/rudder-cp-sdk/commit/9b13231d578413b40634c45d8260e9e352dbae23))
* enforce errors.AsType and add AGENTS.md ([#213](https://github.com/rudderlabs/rudder-cp-sdk/issues/213)) ([1970b06](https://github.com/rudderlabs/rudder-cp-sdk/commit/1970b06860681cafdd9737788571ecc114ebc9d7))

## [1.4.1](https://github.com/rudderlabs/rudder-cp-sdk/compare/v1.4.0...v1.4.1) (2026-08-18)


### Bug Fixes

* diff cache not being updated when a workspace is deleted ([#191](https://github.com/rudderlabs/rudder-cp-sdk/issues/191)) ([1160af1](https://github.com/rudderlabs/rudder-cp-sdk/commit/1160af12f6f3fd3b1ccae9804f5168a8a9dd2e2d))


### Miscellaneous

* **deps:** bump actions/checkout from 7.0.0 to 7.0.1 ([#192](https://github.com/rudderlabs/rudder-cp-sdk/issues/192)) ([9cc2bcc](https://github.com/rudderlabs/rudder-cp-sdk/commit/9cc2bcc20b80c348cfc567d742f482a171d1d70b))

## [1.4.0](https://github.com/rudderlabs/rudder-cp-sdk/compare/v1.3.0...v1.4.0) (2026-08-18)


### Features

* add option for controlling secret embedding ([#188](https://github.com/rudderlabs/rudder-cp-sdk/issues/188)) ([671f948](https://github.com/rudderlabs/rudder-cp-sdk/commit/671f948a902ffe329083de0d967810e7efe2d76a))


### Bug Fixes

* **vuln:** pin and bump action refs (SEC-171) ([#178](https://github.com/rudderlabs/rudder-cp-sdk/issues/178)) ([087c96b](https://github.com/rudderlabs/rudder-cp-sdk/commit/087c96b1f00228cb88dee7e3637b1ca46978d3ac))


### Miscellaneous

* **deps:** bump github.com/stretchr/testify from 1.11.1 to 1.12.0 ([#190](https://github.com/rudderlabs/rudder-cp-sdk/issues/190)) ([f3a3d39](https://github.com/rudderlabs/rudder-cp-sdk/commit/f3a3d3934222f06423eceb89657cde84fa9c2e63))
* **deps:** bump step-security/harden-runner from 2.19.4 to 2.21.0 ([#179](https://github.com/rudderlabs/rudder-cp-sdk/issues/179)) ([52641e6](https://github.com/rudderlabs/rudder-cp-sdk/commit/52641e68943f62ba49a79cf56cb1784f5cc525bc))
* **vuln:** scope workflow permissions to least privilege (SEC-167) ([#185](https://github.com/rudderlabs/rudder-cp-sdk/issues/185)) ([bf95a89](https://github.com/rudderlabs/rudder-cp-sdk/commit/bf95a891d4f1601999278b40bb4a04c583dae8ad))

## [1.3.0](https://github.com/rudderlabs/rudder-cp-sdk/compare/v1.2.2...v1.3.0) (2026-03-09)


### Features

* modernize project ([#158](https://github.com/rudderlabs/rudder-cp-sdk/issues/158)) ([593ffcc](https://github.com/rudderlabs/rudder-cp-sdk/commit/593ffccb7ed9b440c8b284400f6377630529817b))
* namespace workspaces endpoint ([#167](https://github.com/rudderlabs/rudder-cp-sdk/issues/167)) ([45f3ff3](https://github.com/rudderlabs/rudder-cp-sdk/commit/45f3ff3014372bb230177dffaefa26708d40a5a7))


### Bug Fixes

* release please missing required manifest config: .github/release-please-config.json ([#159](https://github.com/rudderlabs/rudder-cp-sdk/issues/159)) ([cde7f74](https://github.com/rudderlabs/rudder-cp-sdk/commit/cde7f7404688aa27ae52cb9a909530edb7676724))


### Miscellaneous

* **deps:** bump amannn/action-semantic-pull-request from 5 to 6 ([#119](https://github.com/rudderlabs/rudder-cp-sdk/issues/119)) ([82e4c97](https://github.com/rudderlabs/rudder-cp-sdk/commit/82e4c9784a2cd62fc23f1825f3f701ce7d839651))
* replace goimports with gci ([#163](https://github.com/rudderlabs/rudder-cp-sdk/issues/163)) ([d5043b3](https://github.com/rudderlabs/rudder-cp-sdk/commit/d5043b311e458c4b623b72569ec8c8401ba90978))

## [1.2.2](https://github.com/rudderlabs/rudder-cp-sdk/compare/v1.2.1...v1.2.2) (2025-07-17)


### Bug Fixes

* handle empty response in UpdateCache ([#108](https://github.com/rudderlabs/rudder-cp-sdk/issues/108)) ([fe6b940](https://github.com/rudderlabs/rudder-cp-sdk/commit/fe6b940aae15b2564b2e6d698531bc26caeb646e))

## [1.2.1](https://github.com/rudderlabs/rudder-cp-sdk/compare/v1.2.0...v1.2.1) (2025-03-24)


### Bug Fixes

* correct struct field ordering in ControlPlane definition ([#83](https://github.com/rudderlabs/rudder-cp-sdk/issues/83)) ([c21bb4e](https://github.com/rudderlabs/rudder-cp-sdk/commit/c21bb4e7e67d454c9d7a5cce7ed9fe0519b4204d))

## [1.2.0](https://github.com/rudderlabs/rudder-cp-sdk/compare/v1.1.1...v1.2.0) (2025-01-14)


### Features

* incremental updates with updatedAfter ([#71](https://github.com/rudderlabs/rudder-cp-sdk/issues/71)) ([854720a](https://github.com/rudderlabs/rudder-cp-sdk/commit/854720ade90c34e5c5effa04dda859f0df89601e))

## [1.1.1](https://github.com/rudderlabs/rudder-cp-sdk/compare/v1.1.0...v1.1.1) (2024-06-12)


### Bug Fixes

* base url options ([#46](https://github.com/rudderlabs/rudder-cp-sdk/issues/46)) ([290c147](https://github.com/rudderlabs/rudder-cp-sdk/commit/290c14795fa8d435d2e8f088b633f23c86df4343))

## [1.1.0](https://github.com/rudderlabs/rudder-cp-sdk/compare/v1.0.0...v1.1.0) (2024-06-07)


### Features

* update endpoint to new ha service ([#44](https://github.com/rudderlabs/rudder-cp-sdk/issues/44)) ([06ecef1](https://github.com/rudderlabs/rudder-cp-sdk/commit/06ecef106a1b05ccbd21c51b5b4b7babc046bbef))

## 1.0.0 (2024-05-13)


### Features

* compression and streaming ([#37](https://github.com/rudderlabs/rudder-cp-sdk/issues/37)) ([4427253](https://github.com/rudderlabs/rudder-cp-sdk/commit/4427253e2bd7fd6d47b4011e32dbddebbc682f9e))
* initial client setup ([#1](https://github.com/rudderlabs/rudder-cp-sdk/issues/1)) ([5638a16](https://github.com/rudderlabs/rudder-cp-sdk/commit/5638a16b99508c0417f7df86e690372aa16e8e34))
* Poller implementation periodically fetches workspace configs ([#2](https://github.com/rudderlabs/rudder-cp-sdk/issues/2)) ([6a9bbf4](https://github.com/rudderlabs/rudder-cp-sdk/commit/6a9bbf4da5c13fc1b6618174e959e83e8005d985))


### Bug Fixes

* workspace config connection as map ([#12](https://github.com/rudderlabs/rudder-cp-sdk/issues/12)) ([18b146c](https://github.com/rudderlabs/rudder-cp-sdk/commit/18b146c507c28b5db6d3a9a10884e599fd6e83c6))
