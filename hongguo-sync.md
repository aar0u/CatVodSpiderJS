# Syncing the Hongguo spider from hongguo-open-player

The Hongguo spider goes stale faster than `hongguo-open-player`, which is actively maintained.
Both use the same protocol: an anonymous Hongguo App device, Gorgon/Helios/Medusa signing, `video_model` endpoints, CENC-AES-CTR MP4, and the `spade_a` key derivation.
Use open-player as the upstream reference and port protocol changes into the spider.

## Files

| File | Role |
|---|---|
| `js/hongguo.js` | The spider, for new FongMi (`import {Spider} from "catvod"`, `export default class`; app builds from 2026-10-19, `970862c65`, on). Served by `proxy/src/config/sites.json`. |
| `js/hongguo_gzip.js` | fflate `gunzipSync`, imported by `hongguo.js` for audiobook subtitles. |

There is no old-FongMi (`__jsEvalReturn`) build: Hongguo videos are CENC-encrypted MP4 played through a ClearKey `drm` result, and old FongMi TV's local player cannot decrypt them, so an old-runtime spider could browse but never play.
TVBox Web runs the spider (its JS runtime implements the new API), so home, category, search and detail work there, but browsers cannot play the videos (non-fragmented CENC MP4, no EME path).

Upstream reference: GitHub `zfdang/hongguo-open-player`.

## Baseline

Last open-player commit the spider was synced to:

- `e3a0017` (2026-11-26) "Add playback diagnostics logging across the video-loading pipeline (#113)"

Ported at this baseline:

- Playback model: player POST (`multi_video_model/player/v1`, gzip body, v5 signing) over 5 hosts, then video_tab GET over 3 hosts, with a 25 s overall deadline.
- v5 profile `PGT-AN10` / `vivo_8662_64` / 7.4.3.32 (video_tab overrides to 7.3.9.32), `V5_UA`, and the `install_id; store-region` cookie.
- A model without an inline `video_list` is resolved through its `fallback_api`.
- Device registration: host `log5-applog-lf.fqnovel.com`, 7.4.3.32 header and request headers. The old `log.snssdk.com` registration failed.
- Built-in device = upstream `DEFAULT_VERIFIED_DEVICE`.
- Hot rankings (2026-11-30): the four `RANKS` lists of `hongguo-app-catalog.js` (`cell/change/v`, `tab_type` 26 then 18, `offset` + `session_id`, content types 1/1004) are classes `hot-drama`, `hot-real-drama`, `hot-comic-drama`, `hot-ai-drama`; `homeVideoContent` returns page 1 of `hot-drama`, so the home page is no longer empty.

Not ported: the shortplay route (`aid=1967`, needs X-Argus/X-Ladon from `argus.js`), device pools, rate-limit cooldown, and actors (`/api/actors/*`, low use). The official-site plain-MP4 source (`fetchPlayUrlFromWeb`, JSON-LD `contentUrl`, unencrypted) would let browsers play, but on 2026-11-30 all 16 sampled series were `protectedPlayback` (preview only), so it is not ported; recheck before porting.

Also ported, ahead of upstream main (2026-11-29): open PR #115 (`fadcc13`, "v5 medusa field21=312 and complete device info block", issue #114). With `field21=377` and the short device block, every playback endpoint answered HTTP 200 with an empty body; with the PR layout `video_tab` returns the model again. The player POST still returns empty, so playback currently comes from the `video_tab` fallback. `proto` now encodes numeric 0 (the device block has float 0 fields); the layout was checked byte for byte against the PR's encoder. When upstream merges #115, move the baseline past it. PR #116 (episode list via signed detail) only concerns open-player's web episode source; the spider's `video_detail` call still works.

Update this section after each sync.

## Step 1: find what changed upstream

```bash
cd hongguo-open-player
git pull
git log --oneline e3a0017..HEAD -- src/server/native
git diff e3a0017..HEAD -- src/server/native/app-source.js src/server/native/v5-sign.js \
  src/server/native/playback-device.js src/server/native/argus.js src/server/native/hongguo.js
```

Commits titled `fix(playback)`, `fix(device)`, or `sign` are the important ones.
Also read open issues and PRs: fixes can sit in unmerged PRs for days (PR #115 did).
UI, danmaku, comments, accounts, logging, and ByteVC2 transcoding do not matter to the spider.

## Step 2: map upstream code to the spider

| Concern | open-player | spider (`__hgApi` / `__hgSecurity` / `__hgSign`) |
|---|---|---|
| Playback routes, profile, UA | `app-source.js` `VIDEO_APIS`, `TAB_APIS`, `V5_PLAYBACK_QUERY`, `V5_PLAYBACK_UA`, `playbackRequest`, `tabRequest`, `buildPlaybackSteps` | `PLAYER_URLS`, `TAB_URLS`, `V5_PROFILE`, `V5_UA`, `playerModel`, `tabModel`, `videoModel` |
| v5 signing | `v5-sign.js` `signPlaybackV5`, `medusaV5`, `heliosV5` | `signMobile`, `medusaV5`, `speckSignature`, `mobile*` constants |
| Catalog/search profile | `app-source.js` `DEVICE`, `SEARCH_UA`, `signedSearchRequest` | `commonParams`, `UA`, `signedGet`, `signedPost` |
| Hot rankings | `hongguo-app-catalog.js` `RANKS`, `RANK_API`, `parsePage` (ranking branch) | `RANKS`, `rankList`, `rankCategory`, `rankPage`, `homeVideoContent` |
| X-Gorgon | `app-source.js` `xGorgon` | `__hgSign.gorgon` |
| Device registration | `playback-device.js` `REGISTER_URL`, `createRegistrationRequest` | `REG_URL`, `REG_UA`, `registerDevice` |
| Stream selection | `app-source.js` `parseEntryPlayInfo` | `streamTracks`, `pickStream`, `compatibleModel` |
| `spade_a` to AES key | `app-source.js` `deriveContentKey` | `__hgSign.deriveContentKey` |
| Encrypted play URL | `app-source.js` `decryptSpadeUrl` | `__hgSign.playbackUrl` |
| X-Argus / X-Ladon | `argus.js` | not ported |

Search by name; line numbers drift.

## Step 3: port into `hongguo.js`

The spider runs in FongMi's QuickJS, not Node:

- No `Buffer`, `crypto`, `zlib`, or `require`. Use `__hgCrypto` (crypto-js) and the `Uint8Array` helpers (`toBytes`, `bytesToWords`, `wordsToBytes`, `b64decode`, `hex`, `md5Hex`). A pure-JS `sm3` already exists in `__hgSecurity`.
- Gzip encode uses the stored-block writer `gzipStore`; it is valid gzip.
- `proto` encodes numeric 0 and skips only empty strings/bytes and null, like upstream's `protoField`; compare a changed layout byte for byte with upstream's encoder.
- The spider does not decrypt media. `playbackResult` returns `drm: {type: 'clearkey', key: <JSON license>}`; FongMi passes `key` to the Media3 license URI. The MP4 rewriting and AES-CTR code in open-player does not need porting.
- ByteVC2 is not playable in FongMi. Keep it filtered out in `streamTracks`.
- Keep query key order identical to upstream; the signature covers the exact query string.

## Step 4: verify

An HTTP 200 with an empty body on every playback endpoint means the signature or device payload is out of date, not the network: on 2026-11-29 it was the v5 Medusa layout (fixed by PR #115), and it reproduced identically on Tokyo and Singapore IPs and on a phone. Check open-player's open issues and PRs, not only `main`, when this happens. Live playback was verified from a Singapore IP.

Checks used for the baseline sync. TVBox Web's JS runtime runs the spider unchanged (add a config whose site `api` points at `hongguo.js`); steps 2 to 4 need a Node harness that maps `catvod` and `assets://js/vendor/crypto-js.js` and mocks the API (rebuild it if needed):

1. Run home/search/detail/category live. These work from any IP.
2. Mock the API with a synthetic `spade_a` (invert `deriveContentKey`) and check three routes: player POST answers, only video_tab answers, player returns `fallback_api` only. The output URL and ClearKey `k`/`kid` must match.
3. Check the synthetic `spade_a` against upstream `deriveContentKey` from `app-source.js`.
4. Compare the player request URL with upstream `playbackRequest(...).url`, ignoring `_rticket`.
5. Run `playerContent` live and fetch the first bytes of the returned URL (expect 206 `video/mp4` with `encv`/`tenc`).

On a device (new FongMi): home, category, search, play one H.264 and one HEVC episode with seeking, then the next episode.
