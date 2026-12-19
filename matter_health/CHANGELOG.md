# Changelog

## [0.3.0](https://github.com/skjall/home-assistant-matter-health/compare/v0.2.0...v0.3.0) (2026-12-19)


### Features

* tell restarts, stranded devices and silent border routers, grouped by area ([#14](https://github.com/skjall/home-assistant-matter-health/issues/14)) ([0917b79](https://github.com/skjall/home-assistant-matter-health/commit/0917b79a6b4c4ab7463df3bc5227bd9bbf710f87))


### Bug Fixes

* update dependency aiohttp to v3.14.5 ([#8](https://github.com/skjall/home-assistant-matter-health/issues/8)) ([ea68fef](https://github.com/skjall/home-assistant-matter-health/commit/ea68fef615d01f99a3a6d7206eece19fc7ff8c30))
* update dependency d3-hierarchy to v3.1.3 ([#24](https://github.com/skjall/home-assistant-matter-health/issues/24)) ([22928d9](https://github.com/skjall/home-assistant-matter-health/commit/22928d982424c379a3055479d2937baa0ef33843))
* update dependency pytest to v9.2.0 ([#20](https://github.com/skjall/home-assistant-matter-health/issues/20)) ([60745f8](https://github.com/skjall/home-assistant-matter-health/commit/60745f888ec127cda63be0a161b6b36c4c9a4f50))
* update dependency pytest-asyncio to v1.4.1 ([#17](https://github.com/skjall/home-assistant-matter-health/issues/17)) ([06ff779](https://github.com/skjall/home-assistant-matter-health/commit/06ff779a9dcb7fddbc750fd9d95340da7a459ca0))
* update dependency ruff to v0.17.0 ([#7](https://github.com/skjall/home-assistant-matter-health/issues/7)) ([26f6b7c](https://github.com/skjall/home-assistant-matter-health/commit/26f6b7ce00890b0a4502c42c62ddefdde33772d2))
* update dependency ruff to v0.17.1 ([#13](https://github.com/skjall/home-assistant-matter-health/issues/13)) ([e377eb0](https://github.com/skjall/home-assistant-matter-health/commit/e377eb084f9a8e9937e106ff4d74025603d2fb3c))
* update dependency ruff to v0.17.2 ([#16](https://github.com/skjall/home-assistant-matter-health/issues/16)) ([a8fe0fd](https://github.com/skjall/home-assistant-matter-health/commit/a8fe0fd9517123ee096a31d4cf021bd719488a63))
* update dependency ruff to v0.17.3 ([#19](https://github.com/skjall/home-assistant-matter-health/issues/19)) ([0a549ad](https://github.com/skjall/home-assistant-matter-health/commit/0a549adce27e0c86f00de7364f8dd0addf5fb795))
* update python dependencies ([#3](https://github.com/skjall/home-assistant-matter-health/issues/3)) ([84826d2](https://github.com/skjall/home-assistant-matter-health/commit/84826d23a530b8768a10417eb0e39dce315cbc8e))

## [0.2.0](https://github.com/skjall/home-assistant-matter-health/compare/v0.1.0...v0.2.0) (2026-09-25)


### Features

* explain Matter and Thread trouble in everyday words ([90397cd](https://github.com/skjall/home-assistant-matter-health/commit/90397cd0a05d187de2ea53e7ba00e883248e0682))
* keep a finding's consequences folded until asked ([41d4385](https://github.com/skjall/home-assistant-matter-health/commit/41d43858775e8a3d5f7428fa7b9e4ae233b0439a))
* learn from network equipment how gateways reach the home network ([a2e7db8](https://github.com/skjall/home-assistant-matter-health/commit/a2e7db8fd70d2c3b900a5fa6d35e9e57ab963497))
* learn which devices come and go, and explain host, radio and route trouble ([c2a7d2d](https://github.com/skjall/home-assistant-matter-health/commit/c2a7d2d2e02f261d9db571655272e570939a2073))
* let the user mark a finding as dealt with ([0275360](https://github.com/skjall/home-assistant-matter-health/commit/02753607acfe5c55d158e71436b5db99d3beef3b))
* mention data sources only when one is missing ([d07adb5](https://github.com/skjall/home-assistant-matter-health/commit/d07adb5f1addfdb8d44ad050061ac392acc0fd9f))
* name access points by what their devices are connected to ([916f3c8](https://github.com/skjall/home-assistant-matter-health/commit/916f3c830bf4e79a6ab50cf7b41d8318a486fe0e))
* name an access point whose Wi-Fi channel shares the Thread channel ([c4d586a](https://github.com/skjall/home-assistant-matter-health/commit/c4d586ab405e222f443ae1ac5d61ab92d98a6bf3))
* report devices away before the start and acknowledge earlier findings ([259c401](https://github.com/skjall/home-assistant-matter-health/commit/259c4010274b7af6a3aefa219505412f5de2cba2))
* say less where nothing needs saying ([0d3df6d](https://github.com/skjall/home-assistant-matter-health/commit/0d3df6d496600cbf70f02cfe6a6a06645956422c))
* see where the Thread mesh splits and where its channel is disturbed ([9e1b210](https://github.com/skjall/home-assistant-matter-health/commit/9e1b210b08b073c17a675b3053a961eec9cc9e05))
* show border routers by the names given in Home Assistant ([ad3b24b](https://github.com/skjall/home-assistant-matter-health/commit/ad3b24b9e31ee817f81b997910403f0bc539e414))
* show devices behind Matter bridges and draw gateway uplinks neutral ([10c62f3](https://github.com/skjall/home-assistant-matter-health/commit/10c62f3d622a1a8f99788f7ea46e6dae03bf7599))
* show how the network hangs together as a calm tree ([bb9c9d5](https://github.com/skjall/home-assistant-matter-health/commit/bb9c9d52fa019cfefd26ba3a9ea5302485bb1a5a))
* tell border routers of other Thread networks apart ([ccdb1e1](https://github.com/skjall/home-assistant-matter-health/commit/ccdb1e1442ab56fa1c971cfff82f9e13e8574f6f))
* tell one incident as one story ([6cdf434](https://github.com/skjall/home-assistant-matter-health/commit/6cdf4342d91e9fdb9c4d67fbccda796ff96357e7))
* treat Thread, Wi-Fi and Ethernet as transport modules side by side ([5e3b713](https://github.com/skjall/home-assistant-matter-health/commit/5e3b713ba0f1d2c9f975f47de48f94aa4da275ba))
* **ui:** draw every transport in one network tree with a colour switch ([473f2d4](https://github.com/skjall/home-assistant-matter-health/commit/473f2d40bbdbb9a07ff16177b898db8e6cd19ab2))
* **ui:** use the width of wide screens ([90316cd](https://github.com/skjall/home-assistant-matter-health/commit/90316cdbd75bc704e86a2370ece2d59af8c6f68a))


### Bug Fixes

* judge a device's reception by what it hears itself ([aadc1c4](https://github.com/skjall/home-assistant-matter-health/commit/aadc1c407bc9fb7f92e345033c6ca12a36d6a977))
* keep events that arrive while subscribing and report ended streams ([148d477](https://github.com/skjall/home-assistant-matter-health/commit/148d477ed50329e3670efba9a1593813a8dc85f5))
* name the missing data sources plainly ([eb7a565](https://github.com/skjall/home-assistant-matter-health/commit/eb7a5657abeccc106ab345bd55df30830ba5349d))
* only name a switch as a border router's power when the evidence holds ([bcd0637](https://github.com/skjall/home-assistant-matter-health/commit/bcd0637a29e0b2263b72f94ed474bdf25ee59b19))
* read add-on logs once, prefer current device names, link device pages ([5f00ac4](https://github.com/skjall/home-assistant-matter-health/commit/5f00ac49cf1d2814cc0cb8061cbca16cbfb7a0ae))
* reload a page left open across an update of the add-on ([a08ad07](https://github.com/skjall/home-assistant-matter-health/commit/a08ad070dcbdef3fdadbb0421de411c58566f38f))
* say what was measured, not where ([48194aa](https://github.com/skjall/home-assistant-matter-health/commit/48194aa1c23f39a57f12480a0be2e1f2bf9ab449))
* **ui:** drop explanatory stats and hints, shorten section titles ([3684018](https://github.com/skjall/home-assistant-matter-health/commit/3684018368248acdd7594d60341137eb0a61d5c1))
* **ui:** mark device state on the symbol so it keeps the size of its kind ([8a379b8](https://github.com/skjall/home-assistant-matter-health/commit/8a379b813bb6e82b18cb4cfca913c36c0cd42477))

## Changelog
