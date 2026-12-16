# Veyra — Phase 0 technical audit

**As of:** 2026-12-15  
**Status:** Software baseline verified; hardware validation and approval gates remain open.  
**Scope:** Research, provenance, reproducible baseline and blockers only. No production feature or UI implementation.

## 1. Repository starting state

Veyra: https://github.com/westwoode/Veyra

- Public, standalone repository; default branch `main`.
- Initial commit: `1ade3d60fb893c372bcc343da3a7c0212c2e511d`.
- At audit start, the only tracked file was `README.md` containing the project title, and there were no other branches or pull requests.
- Main was reported unprotected; no application, CI, tests, database, authentication or hosting has been established.
- Repository visibility is separate from application access control. If source confidentiality is desired, the owner should decide whether to make the repository private before development. Do not store credentials in Git regardless of visibility.

Reference: https://github.com/ymandoesnotexist/educationalassistant

- Public JavaScript repository, default branch `main`, 12 historical commits in the examined clone.
- Pinned reference commit: `636966b41bae0a587b2ce41e010b60e8e209ecea` (README: recommend premium models).
- License introduced in commit `a3e7772cf706480154decaacef5e5d3e9f14afeb`.
- Source project is called Page Reader. Veyra remains the independent project and permanent development repository.
- No modifications were made to the reference repository.

## 2. Licensing and provenance

The pinned revision contains the [MIT license](https://github.com/ymandoesnotexist/educationalassistant/blob/636966b41bae0a587b2ce41e010b60e8e209ecea/LICENSE), identifying copyright (c) 2026 ymandoesnotexist. MIT permits use, modification and redistribution subject to retaining the original copyright and permission notices in all copies or substantial portions. Preserve the entire upstream license verbatim alongside reused material, retain original author credit and record source paths and commit IDs. Any third-party material must be separately checked. Do not assume the earlier unlicensed historical snapshots were independently redistributable at their original publication dates. Preserve the reference's exact original history in its separate checkout, not in Veyra's published Git history.

The reference tree has no declared runtime or development package dependencies. This does not establish that all binary artwork or documentation is independently cleared. Do not reuse its icons, example artwork or branding unnecessarily. Veyra's own licensing remains an owner decision. A limited historical pattern scan examined 12 commits and 41 unique blobs (UTF-8 text only), finding no token/private-key-like matches; this is not a conclusive secret scan. Perform a dedicated secret and third-party rights review before selectively reusing any code.

## 3. Reference architecture and reuse assessment

| Source | Observed behavior | Recommendation |
|---|---|---|
| `server.mjs` | Dependency-free Node HTTP server; status and analyze endpoints; serves public directory; body size limit, input checking, shared access code | Learn from request validation, safe static serving and test injection; redesign authorization and credential selection |
| `src/providers.mjs` | Environment-based single provider configuration; Anthropic and OpenAI-compatible adapters; demo mode; text/image requests, normalized reply shape, errors and timeout | Candidate for selective adaptation; require provider/model verification, strict output validation, safe provider-specific errors and per-user credential routing |
| `public/app.js` | Browser rear-camera preference, photo upload, canvas JPEG resize, result rendering and speech synthesis; local page ledger | Candidate for selective reuse of capture and speech concepts; no external-camera selection or account isolation; validate real device behavior |
| `public/frames.js` | Frame signature and similarity calculation with lighting/movement tolerance | Optional research candidate only; no physical camera testing; evaluate with authorized sample material |
| `public/sw.js`, manifest | Basic installable web app and static cache; API requests excluded from caching | Reuse patterns only after reviewing authenticated content, logout behavior and cache isolation |
| `test/` | Node unit/integration tests, mocked HTTP services and synthetic frame tests | Reuse test methodology; add account-isolation, authorization, credential and real hardware acceptance tests |
| `README.md`, `.env.example`, `render.yaml` | Setup guidance and single-instance hosting configuration | Reference only; do not copy unverified model names, billing claims or deployment configuration |
| Visual assets and page | Existing reference branding and sample page | Avoid importing into Veyra's own branding/design unless separately cleared and approved |

Reference providers: Anthropic, Gemini, OpenRouter, Ollama, custom OpenAI-compatible. The provider configuration is global for the running server; it is not multi-user BYOK. OpenAI is not a dedicated preset, and DeepSeek/xAI are not dedicated adapters. The hard-coded model names and reasoning setting are not verified against current production APIs. Responses are non-streaming; speech uses the browser speech engine, not a provider audio stream.

## 4. Reproducible software baseline

Verified independently from Veyra, without real API credentials or paid requests, on Node v24.24.0 / npm 11.21.3. Upstream declares Node >=20.12. Git checkout was detached and clean.

```bash
git clone https://github.com/ymandoesnotexist/educationalassistant.git veyra-reference-audit
cd veyra-reference-audit
git checkout --detach 636966b41bae0a587b2ce41e010b60e8e209ecea
git rev-parse HEAD
node --version
npm test
git status --short
```

Result: **12 passed, 0 failed**. No dependency install required. Tests cover config selection, JSON parsing, student-answer checks, canned demo, mocked Anthropic/OpenAI-compatible calls, provider errors, static directory boundaries, shared access checks and synthetic frame matching.

A separate local process using a minimal environment (no inherited AI credentials) passed smoke checks:

- `GET /api/status` returned demo provider and no access code.
- `POST /api/analyze` with the demo sample flag returned canned results for Page 12, including correct/incorrect/none verdicts.
- `GET /` and `GET /sample-page.png` returned 200.
- `GET /.env` returned 404.
- Checkout remained clean.

To reproduce the demo on macOS/Linux in a fresh checkout with no .env file:

```bash
env -i PATH="$PATH" HOME="$HOME" node server.mjs
```

Open http://localhost:8787, select Try sample, then stop the process with Ctrl+C. No AI keys are needed. The demo does not interpret arbitrary real photos. The smoke test verified HTTP responses, not browser rendering, actual AI output, spoken playback or external camera access.

## 5. Proposed integration path (not performed)

Retain Veyra's existing main and its distinct development history. Keep a separate, pinned upstream clone containing the intact original history, as established in section 4. Do not import archival branches, subtree ancestry, or unrelated historical commits into Veyra's published repository. Never edit the original developer's repository or rewrite its authorship.

After the owner approves selective reuse and the applicable rights and secret review, create a Veyra development branch from its own main:

```bash
git clone https://github.com/westwoode/Veyra.git
cd Veyra
git switch main
git pull --ff-only origin main
git switch -c feat/approved-reference-adaptation
```

Selectively adapt only approved modules from the separate pinned checkout. Include the complete original license, original copyright, upstream URL, pinned commit SHA, source paths and a description of each adaptation. Verify and test the changes; inspect the author, committer and message metadata before publishing the focused development branch and opening a PR. See [AGENTS.md](../AGENTS.md) for permanent contribution and provenance rules. No code integration has been performed.

## 6. iPhone external endoscope feasibility — blocker

Apple documents UVC external cameras on compatible iPads; WebKit documents enumerating and selecting USB cameras on iPadOS 17. Apple staff explicitly stated in March 2025 that UVC camera support was limited to USB-3 iPads. No verified generic iPhone USB/UVC browser support was established during this audit. Physical connection alone is not proof of usable video input. A camera with an iPhone companion app may use a proprietary protocol or Wi-Fi stream rather than a WebRTC camera source.

Evidence:
- [Apple WWDC23: support external cameras in iPadOS apps](https://developer.apple.com/videos/play/wwdc2023/10106/)
- [WebKit Safari 17 features: USB cameras on iPadOS](https://webkit.org/blog/14445/webkit-features-in-safari-17-0/)
- [Apple staff response on iPhone USB-C UVC devices](https://developer.apple.com/forums/thread/776912)
- [MDN enumerateDevices](https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices/enumerateDevices)
- [Apple: install a website as a home-screen web app](https://support.apple.com/en-az/guide/iphone/iphea86e5236/26/ios/26)

### Target device and accessory

- Target: iPhone 17 running iOS 27.2.1.
- Prospective wired accessory: [Amazon ASIN B0F4QQK5BN](https://www.amazon.com/dp/B0F4QQK5BN), advertised as a dual-lens 1920P semi-rigid smartphone inspection camera (3.5 ft); cable options include USB-C and Lightning according to the owner.
- A separate user reported successful phone operation using the reference Page Reader project (ymandoesnotexist/educationalassistant). This is stronger preliminary evidence for a PWA-compatible capture path, but the exact phone, browser/install mode, accessory hardware, whether the actual external feed was visible, and whether a photo upload was used remain unverified. The report is not a completed hardware acceptance test.
- The device has not yet arrived for the target-device test. The exact manufacturer, accessory protocol, required companion app and support for browser camera enumeration remain unconfirmed. The Amazon page could not be directly retrieved during research. A third-party listing index confirms the ASIN and general product description, not its protocol or app.
- Plan under the working assumption that a usable camera feed exists, but keep live PWA integration conditional on the physical test.

The reference merely requests an ideal rear-facing camera via getUserMedia. It does not enumerate camera sources, select an external device by deviceId or implement an endoscope protocol. Existing PWA installability does not establish endoscope compatibility.

### Hardware acceptance procedure (owner/device required)

1. Record endoscope brand/model, connection method (USB-C, Lightning, Wi-Fi or other), companion app, iPhone model and exact iOS version.
2. Determine whether the endoscope exposes a standards-based video input, a documented network stream, file export, or proprietary app-only feed. Consult the vendor's official specifications.
3. Test with a harmless printed sample in Safari over HTTPS, comparing available video inputs before and after connecting the endoscope. A read-only diagnostic option is the [WebRTC device selection sample](https://webrtc.github.io/samples/src/content/devices/input-output/); it also requests microphone access, so use headphones and avoid private material. Do not enter any API keys.
4. If offered, select the external video source, verify by covering the iPhone's built-in lenses while moving the endoscope, and inspect legibility and stability. Record permission failures or missing inputs rather than assuming success.
5. Repeat from an installed home-screen web app (when the browser test succeeds), test permission recovery, unplug/reconnect, capture and foreground audio playback.
6. If direct capture fails, assess authorized camera-app photo export/import as a still-image fallback, a supported iPad/desktop source, or a documented vendor-supported network bridge. Never assume a companion app's video feed can be accessed by Safari. Do not bypass accessory protections.

**Pass:** confirmed real external source, usable printed study material capture, reliable reconnect, and installed-PWA behavior. A still-photo import is a partial alternative, not a pass for direct live external camera integration. No physical test has yet been performed or passed.

### Distribution options

| Option | Distribution cost/constraint | Assessment |
|---|---|---|
| Safari home-screen PWA | No Apple Developer Program membership required; hosting costs still depend on chosen infrastructure | Preferred for simple invitation-based installation |
| Native Xcode Personal Team | Free on-device personal testing, profiles expire after seven days | Viable for a private technical prototype; not suitable as routine distribution to nontechnical users |
| AltStore Classic personal sideload | Requires a computer/AltServer and recurring seven-day refresh with free accounts; tool support must be verified | Not preferred for nontechnical friends |
| TestFlight, App Store, unlisted or ad hoc native app | Apple Developer Program membership, normally USD 99 annually | Not permitted without owner approval of cost |
| Alternative native distribution | Regional eligibility and Apple authorization/membership requirements | Not a general zero-cost US distribution route |

Sources: [Apple Developer enrollment and pricing](https://developer.apple.com/help/account/membership/program-enrollment/), [Personal Team testing limitations](https://developer.apple.com/help/account/basics/about-your-developer-account), [AltStore Classic refresh](https://faq.altstore.io/altstore-classic/your-altstore), [Apple distribution regions](https://developer.apple.com/documentation/marketplacekit/participating-in-alternative-distribution-for-specific-regions), [iOS 27 home-screen web app](https://support.apple.com/en-ie/guide/iphone/iphea86e5236/27/ios/27).

Building a native wrapper around a web app does not automatically add accessory access or remove signing/distribution requirements. If the wired endoscope works only in its vendor app, first validate photo export/import as an authorized still-image fallback; no direct live feed is assumed. No hosting, membership or paid resource has been created.

## 7. Architecture/security release blockers

The reference is a useful prototype but not a deployable Veyra multi-user service:
- One server-wide key, provider, and access code; no individual identity, owner authorization, invite lifecycle, revocation, profile or user-specific key routing. The shared code is persisted in browser localStorage.
- The local page ledger is origin-wide; no database or isolated conversation history. PWA caches/browser state must not leak prior user data.
- No per-user quotas, request rate control, permission enforcement, audit events, deletion workflow or key rotation UI; no provider credential validation UI.
- Provider error details can be passed to the browser, so sanitize all errors and logs. Validate decoded image contents and enforce strict resource limits. Treat photo text as untrusted; model instructions are not a security boundary.
- Never expose raw provider credentials to admins. Credential storage architecture needs a threat model and security review before implementation, with encryption, key separation, authenticated access, redaction, deletion, rotation and isolation tests. Never permit arbitrary provider base URLs with user credentials; use approved endpoints and prevent SSRF/credential disclosure.
- Research official provider model capabilities, pricing/credits, terms/data handling and guided onboarding links. Verify real API calls later with each user's own credential and explicit consent for any usage charges.
- Hosting, authentication and database choices and costs are unresolved. Aim for free infrastructure; do not guarantee free service or create paid resources without owner approval. Render's reference configuration is a single-instance demo, not an approved platform.
- The Android/desktop/browser, iPhone PWA, camera-source and accessibility compatibility matrix remains untested. Test foreground audio, interruption behavior, offline/cache handling, and authorized photo capture separately.
- Educational use is limited to personal study and authorized practice materials; include uncertainty/retake feedback and review of AI answers.

## 8. Phase gate

| Item | Status |
|---|---|
| Veyra repo starting state | Verified |
| Pinned reference tree, history and license | Verified |
| Reuse/security gap analysis | Documented |
| Independently reproducible test/demo baseline | Verified (12/12 tests, HTTP smoke) |
| Selective reuse clearance and integration decision | Pending review; keep upstream history separate |
| Exact endoscope/iPhone compatibility | Pending physical device validation |
| Provider list, security model, hosting, product/visual specifications | Pending approved Complete Project Blueprint |
| Production UI or feature development | Not started |

Branch for this documentation: `docs/phase-0-audit`. Review in a draft PR; no merge or upstream code import until approved. After the hardware gate has been evaluated and the owner accepts the Phase 0 findings, conduct the reference-first Complete Project Blueprint Session before full implementation.
