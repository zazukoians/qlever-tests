# qlever

## 0.11.1

### Patch Changes

- 7c8a132: Bump pipx to 1.22.0
- 089d590: Use `sha256:857f19614768762f1477b8f0d002670f11ae700d16744aebd721d35ffb07f555` sha as base layer

## 0.11.0

### Minor Changes

- 648c66a: Bump QLever CLI to 0.7.0
- 24cd125: Bump server base image digest to `sha256:13a5c3fec0d96cf5cc3ea27bdf7259e691b19942f177ca378347d526897f7c4a`

### Patch Changes

- 8d5cee8: Bump pipx to 1.19.4

## 0.10.4

### Patch Changes

- c86b802: Bump pipx to 1.18.19
- 4a3e676: Bump server base image digest to `sha256:22bada6032ee54e80aabd94b745143f9e753ecc5921b2e2f3bd0796e75eb8c94`

## 0.10.3

### Patch Changes

- 428ff15: Bump server base image to `sha256:fabc4660fd56b3a94bec9a1f95f34b54541860140b35a0b54a10448b5bf14770`
- b85c68f: Bump pipx to 1.17.11

## 0.10.2

### Patch Changes

- cf2ccad: Include all `qlever-` binaries
- c222809: Bump server base image to `sha256:faebf9a1d36dae584b06074dc79a303e968f93c6e53135e2f4edd90d256d80c1`

## 0.10.1

### Patch Changes

- c8c62f3: Bump server base image to `sha256:cbea3e13051a984a875f179a16e58aa2216843a08f733ff9b0f6a0bfe4cd887d`
- 830b598: Bump pipx to 1.17.2
- 830b598: Use build binaries for sophia-cli (`sop`)

## 0.10.0

### Minor Changes

- e7935bb: Bump `qlever` cli to 0.6.0
- d9e39bf: Bump server base image to `sha256:37d5ede193f1bffb6aebf734d15d2a4c2a3228ee102858b0c6c2e65c149a78ec`

## 0.9.11

### Patch Changes

- a3528ca: Bump server base image to `sha256:abeb20ae245184cee2991a99c22a9bb0a62f6884bb1a03747bf7e56165cb0ca6`
- b890a1c: Upgrade pipx to 1.16.6

## 0.9.10

### Patch Changes

- 0d8466c: Bump pipx to 1.16.5
- e3be205: Bump server to `sha256:e2c9e702c99295656f1ac349595ef787af00104e0dc988a60a78e169e24fd16a`

## 0.9.9

### Patch Changes

- 4e9e379: Bump `pipx` to 1.16.1
- 0276ffb: Use `sha256:3d3959f9cd97ca70a5b878ba647c4671a059597db2472bc1850f3ada99124bf5` digest for server base image

## 0.9.8

### Patch Changes

- 4977011: Bump qlever CLI to 0.5.50
- 47f7642: Use `sha256:3c4664ac63ca5322bdd5b8130dbc38ae43ad588495d8938b4d87f7cf83101870` as sha for server base image
- fdeaad2: Include `liburing2` in server container image
- 993ff85: Bump pipx to 1.15.0

## 0.9.7

### Patch Changes

- 743d19f: Bump `sophia-cli` to `04085445c3ecbbfb86a308c830705ee52eb1d07f`
- 6a24c39: Bump server base image to `sha256:bbdd39185b9d324c5bc5a389877f97f2eed9cb8f8dd5010806e5386d9e27b4e5`

## 0.9.6

### Patch Changes

- 69118eb: Bump pipx to 1.12.0
- 216f960: Bump server base image to `sha256:405b26993a03c636c55cf8e1b54be49463aa0f5968176e5528abd7a25c2e346e`
- b92d8e2: Upgrade `sophia-cli` to `2b7221ca0e6776c3a382f90f9c66cc0d0b37cb71`

## 0.9.5

### Patch Changes

- 1c3871a: Bump server base image to `6c8d7a5`
- 25f40a0: Bump CLI to 0.5.47
- a0c2b50: Bump UI base image to `2bdbfac`

## 0.9.4

### Patch Changes

- 3c4f066: Bump UI base image to `6110515`
- 9694979: Bump qlever CLI to 0.5.46
- 565b366: Replace `npm` with `pnpm`
- ce42df7: Bump server base image to `dfa487c`

## 0.9.3

### Patch Changes

- 26ae640: Upgrade UI base image to `6b06d1d`
- fe667ca: Upgrade sophia-cli to `95a6d1fa170973cfdaaf3743099ba91153fb58f8`
- 54a5030: Upgrade server base image to `09ca5e7`

## 0.9.2

### Patch Changes

- 9f0b423: This adds `sophia-cli` as `sop` into the server image

## 0.9.1

### Patch Changes

- c39faa3: Bump server base image to `b346898`

## 0.9.0

### Minor Changes

- e37a139: Binaries were renamed to `qlever-index` and `qlever-server`
- 35d79bc: Bump server base image to `90c0cff`
- fb3f45e: Bump `qlever` CLI to 0.5.45

## 0.8.4

### Patch Changes

- ac5b85b: Upgrade UI base image to `a28aabe`
- 5178a0c: Upgrade qlever CLI to 0.5.43
- 26164cf: Upgrade server base image to `09303d5`

## 0.8.3

### Patch Changes

- d96090d: Bump server base image to e3b60e1
- 84b6b62: Upgrade qlever CLI to 0.5.33

## 0.8.2

### Patch Changes

- 5323291: Upgrade `qlever` CLI to 0.5.32
- 48510ee: Use ARG to configure pipx version
- 7636487: Upgrade pipx to 1.8.0
- ad0d486: Upgrade UI base image to `797c89c`
- e51bd55: Upgrade server base image to `99582d5`

## 0.8.1

### Patch Changes

- 40c017e: Use `eeadf22` as server base image

## 0.8.0

### Minor Changes

- 8b0c0b0: Various changes on the server image:

  - Use Ubuntu 24.04 as base image (downgrade from 24.10)
  - Upgrade pipx so that the `--global` option is available
  - Upgrade server base image to `d8f20f4`

### Patch Changes

- e3970a0: Upgrade UI base image to `3841dee` and `qlever` CLI to 0.5.24

## 0.7.0

### Minor Changes

- ac9848d: Change the way how the QLever server is started.
- ac9848d: Remove the `SHOW_LOGS` environment variable ; logs are shown by default.

### Patch Changes

- 8586449: Bump server base image to `382acdf`.
- ac9848d: Add `START_ADDITIONAL_ARGS` environment variable to configure additional arguments to the `qlever start` command.

## 0.6.2

### Patch Changes

- 47c4732: Bump server base image to `3bc8906`.

## 0.6.1

### Patch Changes

- 8379488: Update `PATH` directly in the Dockerfile, so that it includes `/qlever`
- 05d060c: Upgrade `server` base image to `7872df7`
- 8379488: Change order of steps in the Dockerfile

## 0.6.0

### Minor Changes

- 2ae3db4: Reduce size for server image

### Patch Changes

- dddb578: Bump server base image to `40d73f4`

## 0.5.14

### Patch Changes

- 79fecfd: Upgrade server base image to `f0a79a2`

## 0.5.13

### Patch Changes

- 1db872f: Upgrade server base image to `02361b6`
- ee2b2fa: Upgrade UI base image to `6992d93`

## 0.5.12

### Patch Changes

- 7ddfcac: Bump server base image to `a621b41`
- 0c71af5: Bump UI base image to `d506825`

## 0.5.11

### Patch Changes

- c8a7560: Upgrade qlever-control to 0.5.23 in the UI image.
- e152ca1: Upgrade UI base image to 1d6ed08
- ed70ff5: Upgrade server base image to 64a9a68

## 0.5.10

### Patch Changes

- cfad1f0: Bump UI server image from `607452e` to `274bb6b`.
- c6d8fec: Bump UI base image from `408ddf1` to `a51cbe8`.

## 0.5.9

### Patch Changes

- cf5b304: Upgrade UI base image to 408ddf1
- da577c0: Upgrade server base image to 607452e

## 0.5.8

### Patch Changes

- ece5f30: Bump UI base image to `0516203`
- 0c30c11: Bump server to `aa3a7f1`
- 7bba7de: Bump server base image to `5e69507`

## 0.5.7

### Patch Changes

- a2ab448: Bump qlever-control to 5.18
- 86ce176: Bump UI base image to `8fe9599`
- 6f6b709: Bump server base image to `4f3c3ed`

## 0.5.6

### Patch Changes

- 3b0c2f8: Fix: Handle case where `qlever start` is not giving the prompt back on error.
- 3b0c2f8: Show logs by default (could be disabled using `SHOW_LOGS=false`)

## 0.5.5

### Patch Changes

- 4146888: chore(deps): bump adfreiburg/qlever-ui from `2114bd3` to `5ab6e9a`
- ccc1b2d: chore(deps): bump adfreiburg/qlever from `526b36f` to `6cd5edc`
- 327c5e0: Bump qlever CLI to 0.5.17

## 0.5.4

### Patch Changes

- 7466945: Set some environment variables by default
- 7466945: Add support for Stop On Call, in order to trigger a restart of the instance.
  To enable it, set the `STOP_ON_CALL_ENABLED` environment variable to `true`.

## 0.5.3

### Patch Changes

- ec5cd7a: Add support for `auto` value for `QLEVER_GENERATE_CONFIG_FILE`

## 0.5.2

### Patch Changes

- d5e17da: Upgrade server base image to `latest@sha256:526b36fbdcbf0629c07060368b09d838b60759d8f50bf7eee70d496236a8d2cb`

## 0.5.1

### Patch Changes

- 7bb4128: Add support for multiple files

## 0.5.0

### Minor Changes

- d16eb8a: Add support for db persistence for the UI

## 0.4.0

### Minor Changes

- e1512c7: Permissions were updated to make sure that the server and the UI can run without any issue with any user ID.
  The persistent data is now stored in the `/data` directory.
  Make sure to update your deployments/stacks to use the new path.
  The default user is now `nobody` (UID: 65534).

## 0.3.1

### Patch Changes

- d4c9ed2: Upgrade `qlever` CLI to 0.5.12

## 0.3.0

### Minor Changes

- 861a0d3: Add support for petrimaps.

  To configure the button that redirects to the map view, just define the `MAP_VIEW_BASE_URL` environment variable for the UI container.
  The default value is `""`, which will not display any button to open the map view.

## 0.2.0

### Minor Changes

- 43fac9a: Check if the data needs to be downloaded and if the index needs to be computed.

### Patch Changes

- cbc49cf: Upgrade base image to `adfreiburg/qlever:latest@sha256:90c4b7646489e3ea39a9f683b513b966ef435cbf9be6ccfc6b4c88e9446e476b`

## 0.1.3

### Patch Changes

- 78540d7: Upgrade server to latest@sha256:921390670128231d772be55817b2ed79484989f3891b1318e5f568d96f2249ae

## 0.1.2

### Patch Changes

- 5605f07: Bump qlever server to commit-2ebca4d
- 752f237: Bump qlever cli to 0.5.8

## 0.1.1

### Patch Changes

- c1f3518: Upgrade Docker base images

## 0.1.0

### Minor Changes

- 5e31a9c: First release
