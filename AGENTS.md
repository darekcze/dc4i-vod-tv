# Agent Operating Instructions | DC4I VOD TV

## Mandatory shared LG IPK deployment (all LG app projects, 2026-12-14)

For every owner-authorized, developer-installable IPK on the provisioned LG OLED55G42LW, use the existing shared `dc4i-tv` v1.0.4 driver. The authoritative policy is `/Volumes/AI-Hot/Services/LGWebOSRemote/LG-DEPLOY-STANDARD.md`, also accessible on Mac mini at `/Volumes/Mac mini Data/AI-Hot/Services/LGWebOSRemote/LG-DEPLOY-STANDARD.md`. Read it and the driver's AGENTS.md, RUNBOOK.md and SKILL.md before any TV deployment.

Standard physical installation command in the shared driver's working directory:

```sh
./dc4i-tv deploy --tv livingroom --app com.dc4i.vodtv --ipk /absolute/package.ipk --sha256 VERIFIED_SHA256
```

Replace the app ID with the exact IPK package ID for FeedTV, AIOS TV or another developer-installable app. This single command validates package identity/hash, wakes the TV when needed, closes only the target application, runs official webOS ares-install and reads back installed ID/version. No Home foreground prerequisite, no interruption of unrelated apps, no automatic app launch and no blind retry. Do not build an app-specific installation pipeline or route routine updates through legacy `scripts/install-vodtv.sh` or `install-vodtv.sh`.

Preserve application-specific build, review, rollback, data-preservation and owner-authorization gates. An installed IPK does not prove playback. Full physical standby wake is not yet hardware validated, and unpaired LG devices require independent qualification. This policy supersedes old physical installation commands below, not product release requirements.


1. **Read first:** [DC4I-BRAND-001](https://app.notion.com/p/3fb522ca403c81199c9bff92c1e84098), [project Notion](https://app.notion.com/p/403522ca403c812d9ffbf5a031d5e026), PROJECT.md, DELIVERY.md.
2. Corporate identity follows DC4I-BRAND-001; for this application the Chairman additionally approved the dedicated neon DC4I VOD TV image from this conversation (assets/brand/DC4I_VOD_TV_Neon_Approved_2026-10-24.png). Preserve that neon product image in icon and splash. The canonical company logo is a separate asset.
   Preserve exact approved circuit-D + profile-C logo geometry in corporate brand uses. Asset: `assets/brand/DC4I_Official_Circuit_Profile_2026-10-24.png`, SHA256 `3f8624833ca1eb1609bb42013bfc703d185b59207778afab6802a0723a5e8771`. Never substitute the neon wordmark or AI-regenerated approximation.
3. **New app ID from v1.2.0** is `com.dc4i.vodtv`. Do not revert to legacy `com.dc4i.boringtv`. Update in place; never uninstall/reset. Preserve playlists, profiles and history. Display `DC4I VOD TV`.
4. Never write API key values to Git, Notion, issue comments, logs or public-facing URLs. Gitignores: `build/`, `private/`, `dist/`. Cloudflare Pages encrypted secret bindings are preferred when permitted. Local YouTube key is in `private/youtube_api_key.txt`, read-only for owner.
5. The owner wants no TV-side API typing. Never put unusable missing-key warnings into the public UI. TMDB is available; YouTube Data API integration must be tested independently before marking complete.
6. Default region Poland. Provide PL/EN language setting and weather city entries for Europe/US; exclude Asia-specific city presets. Hide root-only features for normal Developer Mode devices.
7. Build: `python3 build_vod_tv.py`; package with `npm exec --yes --package=@webos-tools/cli -- ares-package build/dc4i-vodtv -o private --no-minify`; verify with `python3 test_vod_tv.py`; generate catalogue with `python3 publish_vod_tv.py`.
8. Preview at 1920x1080 using a server bound to localhost, test remote navigation, PL/EN, root/nonroot settings and loading states. Do not claim real LG hardware testing based on Chrome alone.
9. Deploy Cloudflare Pages project `lg-webos-repo` only after passing smoke tests; check `https://lg.darc.dev/`, `/api/apps.json`, app IPK SHA256 and logo. Avoid use of paid GitHub Actions; no paid model subagents or extra schedulers.
10. Preserve all user-approved assets/decisions, create a rollback path and keep a bilingual English/Polish Git documentation mirror. Read source license and avoid unverified claims.


## REUSE-VERIFIED-PROCEDURES-001: repeatable project operations

Before repeating installation, build, deploy, configuration, migration, backup/recovery or test operations, find and follow the existing project runbook and evidence of prior successful use. Do not invent a new procedure or switch tooling without concrete evidence the documented path is stale/incompatible. Check current prerequisites and device/service state first. Honor scope limits exactly, especially installation-only requests that prohibit launch or on-device testing. If a known-good path fails, capture the error, diagnose rather than blindly retry, and update the canonical runbook only after a revised path is verified. Keep exact commands, locations, expected results, rollback, and VERIFIED/NOT VERIFIED status in the project repository. Never store secrets.

## EXECUTABLE-RUNBOOKS-001: scripts first for repeatable operations (owner decision 2026-10-26)

For recurring technical operations such as installation, updates, builds, deployments, backups, migrations, configuration and routine verification, the canonical procedure MUST be an executable, version-controlled script or established automation, not prose-only commands. Documentation explains where the script lives, prerequisites, parameters, safety boundaries, expected results, evidence and rollback. Reuse the same script across sessions and tools rather than copying commands or reimplementing workflows. Prefer a script already proven in the target environment; mark new or modified scripts UNVERIFIED until an authorized real execution succeeds. Add non-disruptive --help and --dry-run where practical, explicit arguments, preflight checks, predictable exit codes, bounded timeouts and safe failure handling; never embed or print secrets. Preserve the user's scope, including install-only without app launch or interactive testing. Keep scripts in the canonical project repository, with host deployment paths documented and tracked for consistency. After a verified improvement, update the existing script and its tests rather than creating another competing procedure. Do not mistake a successful dry run for proof of a live installation.


## RESILIENT-OPERATIONS-001: anticipate known operational failures (owner decision 2026-10-26)

When creating or improving reusable scripts, installers, deployment tools and automations, handle known environmental failure modes as part of the normal implementation, not as an afterthought. Use fast non-disruptive preflight checks for device/service reachability, distinguish observable facts from inferred causes (e.g. unreachable does not prove asleep), set bounded connect/auth/action timeouts, return actionable diagnostics and stable nonzero exit codes, terminate only owned stalled processes, and avoid endless or blind retries. Preserve the user's authority and non-disruption requirements: do not automatically wake, restart, launch, or alter production services unless explicitly approved. Add tests for failure paths and document verified behavior and remaining unknowns. Extend the existing canonical script and project AGENTS.md rather than inventing parallel procedures. A dry run does not prove real failure recovery.

## Mac Pro installation entrypoint
For approved physical installation of a developer IPK, use the shared `dc4i-tv deploy` command above. Existing `scripts/install-vodtv.sh` and historical installer instructions are for special-case legacy recovery only, not the normal deployment transport. Keep original release and rollback gates.
