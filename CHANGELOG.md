# Changelog

## [2.6.1](https://github.com/svenjacobs/lokksmith/compare/v2.6.0...v2.6.1) (2026-12-08)


### Bug Fixes

* **deps:** update compose.multiplatform to v1.12.2 ([#607](https://github.com/svenjacobs/lokksmith/issues/607)) ([1264df8](https://github.com/svenjacobs/lokksmith/commit/1264df889d3e18ffd6ee9efea07a5832352e918c))
* **deps:** update ktor monorepo to v3.6.1 ([#612](https://github.com/svenjacobs/lokksmith/issues/612)) ([9b5b1d0](https://github.com/svenjacobs/lokksmith/commit/9b5b1d061e282c43b492e3ed3115c97d57b08a0d))
* **deps:** update ktor monorepo to v3.6.2 ([#619](https://github.com/svenjacobs/lokksmith/issues/619)) ([b757950](https://github.com/svenjacobs/lokksmith/commit/b7579505f31a1c1980d2d0ee8403f85f4a63aa5b))
* **deps:** update spotless to v8.10.4 ([#604](https://github.com/svenjacobs/lokksmith/issues/604)) ([1598c71](https://github.com/svenjacobs/lokksmith/commit/1598c71ee4d24d941b1e804b11df9070c2a5554d))

## [2.6.0](https://github.com/svenjacobs/lokksmith/compare/v2.5.1...v2.6.0) (2026-10-11)


### Features

* **core:** expose the HTTP status code on ResponseException ([#591](https://github.com/svenjacobs/lokksmith/issues/591)) ([11363f4](https://github.com/svenjacobs/lokksmith/commit/11363f4f6e0cf9ba15b51a6e28006b48d1841e51)), closes [#587](https://github.com/svenjacobs/lokksmith/issues/587)


### Bug Fixes

* **android:** return an error result when the system refuses to start the browser ([#590](https://github.com/svenjacobs/lokksmith/issues/590)) ([d4b5d8d](https://github.com/svenjacobs/lokksmith/commit/d4b5d8dd8f11a3cc3d38c6dede4a889de180ead1))
* **core:** keep the session nonce until the code exchange succeeds ([#589](https://github.com/svenjacobs/lokksmith/issues/589)) ([404bd54](https://github.com/svenjacobs/lokksmith/commit/404bd54daae8aa19630eff32e4aa995d08498a49)), closes [#585](https://github.com/svenjacobs/lokksmith/issues/585)
* **core:** replace compose-stable-marker with runtime-annotation ([#582](https://github.com/svenjacobs/lokksmith/issues/582)) ([1d4c985](https://github.com/svenjacobs/lokksmith/commit/1d4c9854f6029d196755285afa519dfb2bd2b23e)), closes [#581](https://github.com/svenjacobs/lokksmith/issues/581)
* **deps:** update kotlin monorepo to v2.4.21 ([#600](https://github.com/svenjacobs/lokksmith/issues/600)) ([60e8244](https://github.com/svenjacobs/lokksmith/commit/60e8244e8c7b07cb3145edbf90fb10e1b909c78d))
* **dev:** use mkShellNoCC for the Nix dev shell ([#583](https://github.com/svenjacobs/lokksmith/issues/583)) ([999f310](https://github.com/svenjacobs/lokksmith/commit/999f310ce252475376674d0d30f4f2594bc3e386))

## [2.5.1](https://github.com/svenjacobs/lokksmith/compare/v2.5.0...v2.5.1) (2026-09-30)


### Bug Fixes

* **deps:** update compose.multiplatform to v1.12.1 ([#564](https://github.com/svenjacobs/lokksmith/issues/564)) ([9574bd2](https://github.com/svenjacobs/lokksmith/commit/9574bd23619204f387ff5943cb9c0a454fdf7fb4))
* **deps:** update dependency androidx.core:core-ktx to v1.19.1 ([#565](https://github.com/svenjacobs/lokksmith/issues/565)) ([663388f](https://github.com/svenjacobs/lokksmith/commit/663388fe8dab93f469db164f0ba893aeb25b6c38))
* **deps:** update spotless to v8.10.3 ([#568](https://github.com/svenjacobs/lokksmith/issues/568)) ([4522529](https://github.com/svenjacobs/lokksmith/commit/4522529aaf2ceb5c92402ea55b5b3da58061a5f5))
* **ios:** only set additionalHeaderFields where the session supports it ([#569](https://github.com/svenjacobs/lokksmith/issues/569)) ([bcc473c](https://github.com/svenjacobs/lokksmith/commit/bcc473c67584ce99630f00fd232bdefbd50e0e05))

## [2.5.0](https://github.com/svenjacobs/lokksmith/compare/v2.4.0...v2.5.0) (2026-09-20)


### Features

* **android:** allow choosing the browser that presents the tab ([#551](https://github.com/svenjacobs/lokksmith/issues/551)) ([895198c](https://github.com/svenjacobs/lokksmith/commit/895198c4d2b76e6a65f72c88974f5a8d5e7c9efb))


### Bug Fixes

* **android:** do not offer sharing from the auth Custom Tab ([#552](https://github.com/svenjacobs/lokksmith/issues/552)) ([b66f7ef](https://github.com/svenjacobs/lokksmith/commit/b66f7ef80f677771ef3ed66ecaf3619fee26be44)), closes [#549](https://github.com/svenjacobs/lokksmith/issues/549)
* **android:** return an error result when no browser can open the auth flow ([#550](https://github.com/svenjacobs/lokksmith/issues/550)) ([b2dffde](https://github.com/svenjacobs/lokksmith/commit/b2dffdee94c30f7ca9f5a9c5123f8fda024a8aa6))
* **deps:** update agp to v9.4.1 ([#560](https://github.com/svenjacobs/lokksmith/issues/560)) ([57b7b20](https://github.com/svenjacobs/lokksmith/commit/57b7b207f48d50c4ef65b50868769c649ee83e3a))
* **deps:** update ktor monorepo to v3.6.0 ([#555](https://github.com/svenjacobs/lokksmith/issues/555)) ([45725f2](https://github.com/svenjacobs/lokksmith/commit/45725f2707917c5b5bf4de219bf72870572c7352))

## [2.4.0](https://github.com/svenjacobs/lokksmith/compare/v2.3.0...v2.4.0) (2026-09-17)


### Features

* add support for OAuth extension grants ([#542](https://github.com/svenjacobs/lokksmith/issues/542)) ([da86deb](https://github.com/svenjacobs/lokksmith/commit/da86deba40c39f16eadde5372785530f02964218))


### Bug Fixes

* **ios:** complete the auth flow after the browser returns ([#544](https://github.com/svenjacobs/lokksmith/issues/544)) ([a63e0cb](https://github.com/svenjacobs/lokksmith/commit/a63e0cbdef9e36261615ead8140a2fec61aabbd9))

## [2.3.0](https://github.com/svenjacobs/lokksmith/compare/v2.2.0...v2.3.0) (2026-09-14)


### Features

* **swift:** expose client options to Swift ([#532](https://github.com/svenjacobs/lokksmith/issues/532)) ([656425d](https://github.com/svenjacobs/lokksmith/commit/656425dee91d7ca401a0fbf199bfdbdffc5860ad))


### Bug Fixes

* **ci:** recompile agentic workflow lock with gh-aw v0.88.7 ([#529](https://github.com/svenjacobs/lokksmith/issues/529)) ([acef1f5](https://github.com/svenjacobs/lokksmith/commit/acef1f567c594a0fa28b7cece4680b409f3e8a39))
* **deps:** update dependency co.touchlab:kermit to v2.2.0 ([#531](https://github.com/svenjacobs/lokksmith/issues/531)) ([fb70e3a](https://github.com/svenjacobs/lokksmith/commit/fb70e3ae43e4f39588195ee849c387a6ef218074))
* exchange authorization code with the client's options ([#533](https://github.com/svenjacobs/lokksmith/issues/533)) ([3b4f599](https://github.com/svenjacobs/lokksmith/commit/3b4f59954841390e898d219f1b7d1bf22743d762))

## [2.2.0](https://github.com/svenjacobs/lokksmith/compare/v2.1.1...v2.2.0) (2026-09-11)


### Features

* **swift:** publish the Swift package via SPM ([#526](https://github.com/svenjacobs/lokksmith/issues/526)) ([4c67576](https://github.com/svenjacobs/lokksmith/commit/4c67576ae59b35a8bf0b6558a33ed77dbb838340))


### Bug Fixes

* **deps:** update kotlin monorepo to v2.4.20 ([#525](https://github.com/svenjacobs/lokksmith/issues/525)) ([cc70724](https://github.com/svenjacobs/lokksmith/commit/cc7072470d61c8ca4d1ed108300c8a58b339b071))
* **deps:** update spotless to v8.10.2 ([#523](https://github.com/svenjacobs/lokksmith/issues/523)) ([1e140c7](https://github.com/svenjacobs/lokksmith/commit/1e140c7d9b54a1c055316f661df26d419173b28d))

## [2.1.1](https://github.com/svenjacobs/lokksmith/compare/v2.1.0...v2.1.1) (2026-09-05)


### Bug Fixes

* **deps:** update agp to v9.3.2 ([#510](https://github.com/svenjacobs/lokksmith/issues/510)) ([8cb1c3f](https://github.com/svenjacobs/lokksmith/commit/8cb1c3f465508c5e40a7334c75aa51cde1acba8b))
* **deps:** update agp to v9.4.0 ([#518](https://github.com/svenjacobs/lokksmith/issues/518)) ([2747908](https://github.com/svenjacobs/lokksmith/commit/2747908d7fdd274620679298f00e2f77389dd9e4))
* **deps:** update compose.multiplatform to v1.12.0 ([#512](https://github.com/svenjacobs/lokksmith/issues/512)) ([3f96024](https://github.com/svenjacobs/lokksmith/commit/3f960249e75d847dce0492db0c6b096964a60a40))
* **deps:** update spotless to v8.10.1 ([#515](https://github.com/svenjacobs/lokksmith/issues/515)) ([ec43a54](https://github.com/svenjacobs/lokksmith/commit/ec43a5430d4f33e84c7f6a74c17584e198af240b))
* read refresh grant from the store instead of a lagging StateFlow ([#520](https://github.com/svenjacobs/lokksmith/issues/520)) ([0f462f0](https://github.com/svenjacobs/lokksmith/commit/0f462f07d81b80f79d5999929ffdbbe370270cc8)), closes [#517](https://github.com/svenjacobs/lokksmith/issues/517)

## [2.1.0](https://github.com/svenjacobs/lokksmith/compare/v2.0.0...v2.1.0) (2026-08-25)


### Features

* allow additional parameters on token requests ([#506](https://github.com/svenjacobs/lokksmith/issues/506)) ([6289c15](https://github.com/svenjacobs/lokksmith/commit/6289c155688db7f978f3a993b1a4d3bc0e7cbb43))


### Bug Fixes

* seed snapshot nonce in Migration.setTokens ([#503](https://github.com/svenjacobs/lokksmith/issues/503)) ([5465787](https://github.com/svenjacobs/lokksmith/commit/5465787ff80f5e3621c5af3bf05a2de726228140)), closes [#497](https://github.com/svenjacobs/lokksmith/issues/497)

## [2.0.0](https://github.com/svenjacobs/lokksmith/compare/v1.1.4...v2.0.0) (2026-08-21)


### ⚠ BREAKING CHANGES

* the minimum supported Android version is now API 23 (6.0).

### Features

* encrypt persisted snapshots at rest ([#488](https://github.com/svenjacobs/lokksmith/issues/488)) ([9fb46bd](https://github.com/svenjacobs/lokksmith/commit/9fb46bd9ee51150f37c563a5b459201618930c30))


### Bug Fixes

* **deps:** update agp to v9.3.1 ([#470](https://github.com/svenjacobs/lokksmith/issues/470)) ([b547557](https://github.com/svenjacobs/lokksmith/commit/b5475579b6cf16f5c4a6a37087fe94cef23ec67f))
* **deps:** update androidx.lifecycle to v2.11.0 ([#466](https://github.com/svenjacobs/lokksmith/issues/466)) ([309707d](https://github.com/svenjacobs/lokksmith/commit/309707df82a0d2a01d44e41365571ea6e255f086))
* **deps:** update dependency androidx.appcompat:appcompat to v1.8.0 ([#491](https://github.com/svenjacobs/lokksmith/issues/491)) ([c0a1d56](https://github.com/svenjacobs/lokksmith/commit/c0a1d5671aa022dbc3eaca096f6fbff9ad8016bf))
* **deps:** update dependency androidx.constraintlayout:constraintlayout to v2.2.2 ([#481](https://github.com/svenjacobs/lokksmith/issues/481)) ([1c182fa](https://github.com/svenjacobs/lokksmith/commit/1c182fa132c4fcecd5bb02e80611ce19296269ec))
* **deps:** update dependency org.jetbrains.androidx.lifecycle:lifecycle-runtime-compose to v2.11.0 ([#467](https://github.com/svenjacobs/lokksmith/issues/467)) ([f33d26b](https://github.com/svenjacobs/lokksmith/commit/f33d26bf0120f447223d132205bc52b9d5fe9436))
* **deps:** update dependency org.jetbrains.androidx.lifecycle:lifecycle-viewmodel-compose to v2.11.0 ([#469](https://github.com/svenjacobs/lokksmith/issues/469)) ([aeaddc1](https://github.com/svenjacobs/lokksmith/commit/aeaddc19b9c1566095ac6841b1c23ec2c654f73c))
* **deps:** update kotlin monorepo to v2.4.10 ([#468](https://github.com/svenjacobs/lokksmith/issues/468)) ([9eebf66](https://github.com/svenjacobs/lokksmith/commit/9eebf6669a36940d48b1246133b875baec7d92c5))
* **deps:** update ktor monorepo to v3.5.2 ([#483](https://github.com/svenjacobs/lokksmith/issues/483)) ([638840a](https://github.com/svenjacobs/lokksmith/commit/638840ad78e147cc7cb5eb030301c11916c55ae9))
* **deps:** update spotless to v8.10.0 ([#493](https://github.com/svenjacobs/lokksmith/issues/493)) ([2aaf014](https://github.com/svenjacobs/lokksmith/commit/2aaf0143ec77c7c1d2d6d5f0df596eedeae14bbd))
* **deps:** update spotless to v8.8.0 ([#461](https://github.com/svenjacobs/lokksmith/issues/461)) ([b9f6c2d](https://github.com/svenjacobs/lokksmith/commit/b9f6c2dddd0fccd55ea4bc2cb328754ce56e4c2a))
* **deps:** update spotless to v8.9.0 ([#479](https://github.com/svenjacobs/lokksmith/issues/479)) ([9eff018](https://github.com/svenjacobs/lokksmith/commit/9eff018fefb51ef76fcac82619394d171fb15e48))

## [1.1.4](https://github.com/svenjacobs/lokksmith/compare/v1.1.3...v1.1.4) (2026-06-27)


### Bug Fixes

* **deps:** update dependency org.jetbrains.kotlinx:kotlinx-collections-immutable to v0.5.0 ([#441](https://github.com/svenjacobs/lokksmith/issues/441)) ([aace2ca](https://github.com/svenjacobs/lokksmith/commit/aace2ca5b06ebd4f99e1c9a422b5c0cb5038dee0))
* **deps:** update ktor monorepo to v3.5.1 ([#451](https://github.com/svenjacobs/lokksmith/issues/451)) ([47a64af](https://github.com/svenjacobs/lokksmith/commit/47a64af0c9c0e116f227b93ed130ecf229663c26))
* **deps:** update spotless to v8.7.0 ([#444](https://github.com/svenjacobs/lokksmith/issues/444)) ([2b9d759](https://github.com/svenjacobs/lokksmith/commit/2b9d759f2345515dfb3080c72ca9c98be4ffdb22))

## [1.1.3](https://github.com/svenjacobs/lokksmith/compare/v1.1.2...v1.1.3) (2026-06-09)


### Bug Fixes

* recompile workflow lock file ([#430](https://github.com/svenjacobs/lokksmith/issues/430)) ([63ebb7c](https://github.com/svenjacobs/lokksmith/commit/63ebb7ced02ee2ea0ef9bdad94542d4e88e82e9c))

## [1.1.2](https://github.com/svenjacobs/lokksmith/compare/v1.1.1...v1.1.2) (2026-06-09)


### Bug Fixes

* allow release-please bot to trigger Update Dependency Matrix workflow ([#427](https://github.com/svenjacobs/lokksmith/issues/427)) ([d723158](https://github.com/svenjacobs/lokksmith/commit/d7231583a84ecf8a42b1c666d77782d7170b4154))
* pass --repo to gh release edit to avoid missing git context ([#425](https://github.com/svenjacobs/lokksmith/issues/425)) ([8af8848](https://github.com/svenjacobs/lokksmith/commit/8af8848aa3794c83e6791f3878c918d4f7b7f3a9))

## [1.1.1](https://github.com/svenjacobs/lokksmith/compare/v1.1.0...v1.1.1) (2026-06-09)


### Bug Fixes

* **deps:** update dependency org.jetbrains.kotlinx:kotlinx-browser to v0.5.0 ([#420](https://github.com/svenjacobs/lokksmith/issues/420)) ([c4cfdda](https://github.com/svenjacobs/lokksmith/commit/c4cfdda400c077d69b06cc2f4474809bece57595))
* **deps:** update kotlinx.browser to v0.5.0 ([#421](https://github.com/svenjacobs/lokksmith/issues/421)) ([37df266](https://github.com/svenjacobs/lokksmith/commit/37df2662fd4e5117232eb9ce5c6634e0f20a9bb4))

## [1.1.0](https://github.com/svenjacobs/lokksmith/compare/v1.0.0...v1.1.0) (2026-06-09)


### Features

* add Kotlin/Wasm (wasmJs) Web target ([#418](https://github.com/svenjacobs/lokksmith/issues/418)) ([27972bb](https://github.com/svenjacobs/lokksmith/commit/27972bb1e6969183e142d94317e5e898eb9574dc))

## [1.0.0](https://github.com/svenjacobs/lokksmith/compare/v0.13.0...v1.0.0) (2026-06-08)


### Features

* **platform:** add jvm/desktop target ([#382](https://github.com/svenjacobs/lokksmith/issues/382)) ([0b3619d](https://github.com/svenjacobs/lokksmith/commit/0b3619dd3c134b6b67a8e3c7b0d7bf6c07470ab6))


### Bug Fixes

* **deps:** update kotlinx-coroutines monorepo to v1.11.0 ([#408](https://github.com/svenjacobs/lokksmith/issues/408)) ([a95c70f](https://github.com/svenjacobs/lokksmith/commit/a95c70f5d387fcf52b50a1c969eb9ad431b093ac))
* **deps:** update kotlin monorepo to v2.4.0 ([#405](https://github.com/svenjacobs/lokksmith/issues/405)) ([d949a68](https://github.com/svenjacobs/lokksmith/commit/d949a68601788426547dca264c4defacd097fffe))
* **deps:** update androidx.core to v1.19.0 ([#406](https://github.com/svenjacobs/lokksmith/issues/406)) ([4f4fdfe](https://github.com/svenjacobs/lokksmith/commit/4f4fdfe4fcafbee5000a8762c8a559c2535ccf7f))
* **deps:** update compose.multiplatform to v1.11.1 ([#403](https://github.com/svenjacobs/lokksmith/issues/403)) ([06dacbc](https://github.com/svenjacobs/lokksmith/commit/06dacbcc659dfd982044bb1e8eb17afce55e43c9))
* **deps:** update dependency org.jetbrains.kotlinx:atomicfu to v0.33.0 ([#402](https://github.com/svenjacobs/lokksmith/issues/402)) ([870c373](https://github.com/svenjacobs/lokksmith/commit/870c373509e3984f74089349e25ce2000e612a93))
* **deps:** update spotless to v8.6.0 ([#398](https://github.com/svenjacobs/lokksmith/issues/398)) ([fc25b16](https://github.com/svenjacobs/lokksmith/commit/fc25b16357e90a98879c8a3e0366774f1119253f))
* **deps:** update spotless to v8.5.1 ([#397](https://github.com/svenjacobs/lokksmith/issues/397)) ([2a85bcd](https://github.com/svenjacobs/lokksmith/commit/2a85bcd0803562a4bee9b569315ae0d9e74de1ce))
* **deps:** update compose.multiplatform to v1.11.0 ([#394](https://github.com/svenjacobs/lokksmith/issues/394)) ([8e8e526](https://github.com/svenjacobs/lokksmith/commit/8e8e526e228c829951d6927623ce10aeea204592))
* **deps:** update dependency org.jetbrains.kotlinx:kotlinx-datetime to v0.8.0 ([#389](https://github.com/svenjacobs/lokksmith/issues/389)) ([7e5554a](https://github.com/svenjacobs/lokksmith/commit/7e5554ae717b35798d725ed04b8ca99d843e3b36))
* **deps:** update ktor monorepo to v3.5.0 ([#395](https://github.com/svenjacobs/lokksmith/issues/395)) ([557f456](https://github.com/svenjacobs/lokksmith/commit/557f45677750e944d65f73c4258ac69d0feb4267))
* **deps:** update kotlinx-coroutines monorepo to v1.11.0 ([#390](https://github.com/svenjacobs/lokksmith/issues/390)) ([dd4a0b9](https://github.com/svenjacobs/lokksmith/commit/dd4a0b96280c0e480481a81a94345765a53dc592))
* **deps:** update agp to v9.2.1 ([#388](https://github.com/svenjacobs/lokksmith/issues/388)) ([a8b8292](https://github.com/svenjacobs/lokksmith/commit/a8b829231d11db2a23c5dd406e7785f01c83e3ed))
* **deps:** update kotlin monorepo to v2.3.21 ([#379](https://github.com/svenjacobs/lokksmith/issues/379)) ([b88b9b5](https://github.com/svenjacobs/lokksmith/commit/b88b9b5ba6d471116d2ecfd1b09c11bbbe50b24c))
* **deps:** update ktor monorepo to v3.4.3 ([#380](https://github.com/svenjacobs/lokksmith/issues/380)) ([e558850](https://github.com/svenjacobs/lokksmith/commit/e558850f26911933c2ebf7f3a8281463079f5074))
* **deps:** update agp to v9.2.0 ([#378](https://github.com/svenjacobs/lokksmith/issues/378)) ([daa645b](https://github.com/svenjacobs/lokksmith/commit/daa645bb278a7c691b5ed83120bd6e71ca3ad695))
* **deps:** update agp to v9.1.1 ([#367](https://github.com/svenjacobs/lokksmith/issues/367)) ([8be9181](https://github.com/svenjacobs/lokksmith/commit/8be91816984c3c48e8d42c7900b82b33e7da91bb))
* **deps:** update kotlinx.serialization to v1.11.0 ([#362](https://github.com/svenjacobs/lokksmith/issues/362)) ([f9a425d](https://github.com/svenjacobs/lokksmith/commit/f9a425d57dcb5810cb0a68894f61e310525cd9d7))
