---
title: "Contributions"
hideMeta: true
ShowToc: true
TocOpen: false
---

Open source contributions to projects I don't maintain — bug fixes, features, translations, and docs.

## evergreen-it-dev/folio

Security advisories, HA clustering, Kanban tables, OIDC/MCP auth, and release builds (v0.4.6 to v0.4.18).

* [11 published security advisories](https://github.com/evergreen-it-dev/folio/security/advisories) (6 high, 5 medium): authorization and page-restriction bypasses, SSO email account takeover, Confluence import path and ACL flaws, Git sync restriction takeover, `.agent/` write guard, and DoS fixes (first: [GHSA-q7mj-rv5j-pw2m](https://github.com/evergreen-it-dev/folio/security/advisories/GHSA-q7mj-rv5j-pw2m), latest: [GHSA-v6qr-8f7m-h3rm](https://github.com/evergreen-it-dev/folio/security/advisories/GHSA-v6qr-8f7m-h3rm)) — 2026
* HA clustering and concurrency: [Stage 2 hot-standby active/passive failover](https://github.com/evergreen-it-dev/folio/pull/91), [atomic asset, whiteboard, and git writes](https://github.com/evergreen-it-dev/folio/pull/90), [per-space FIFO mutex](https://github.com/evergreen-it-dev/folio/pull/88), [PG advisory lock boot serialization](https://github.com/evergreen-it-dev/folio/pull/87), and [Stage 1 order persistence](https://github.com/evergreen-it-dev/folio/pull/79) — 2026
* Data table Kanban views: [Kanban layout](https://github.com/evergreen-it-dev/folio/pull/85) and [intra-column manual card ordering](https://github.com/evergreen-it-dev/folio/pull/89) — 2026
* Auth, MCP, and hardening: [external OIDC Bearer JWTs on /mcp](https://github.com/evergreen-it-dev/folio/pull/81), [MCP page, space, and comment tools](https://github.com/evergreen-it-dev/folio/pull/74), [space and page existence oracles](https://github.com/evergreen-it-dev/folio/pull/78), and parser/ReDoS fixes ([#116](https://github.com/evergreen-it-dev/folio/pull/116), [#117](https://github.com/evergreen-it-dev/folio/pull/117), [#118](https://github.com/evergreen-it-dev/folio/pull/118), [#119](https://github.com/evergreen-it-dev/folio/pull/119)) — 2026
* Editor, Git, and UI fixes: [Mermaid zoom, pan, and fullscreen viewer](https://github.com/evergreen-it-dev/folio/pull/71), [connected-space Git token rotation](https://github.com/evergreen-it-dev/folio/pull/64), [deploy kit fixes](https://github.com/evergreen-it-dev/folio/pull/115), and DB, trash, form, and UI fixes ([#58](https://github.com/evergreen-it-dev/folio/pull/58), [#59](https://github.com/evergreen-it-dev/folio/pull/59), [#60](https://github.com/evergreen-it-dev/folio/pull/60), [#61](https://github.com/evergreen-it-dev/folio/pull/61), [#62](https://github.com/evergreen-it-dev/folio/pull/62), [#77](https://github.com/evergreen-it-dev/folio/pull/77)) — 2026
* [Build release images on native runners and sign them (ported in v0.4.6)](https://github.com/evergreen-it-dev/folio/pull/25) — 2026

## pingdotgg/t3code

* [Recognize CLIProxyAPI retry-after cooldowns](https://github.com/pingdotgg/t3code/pull/53987) — 2026

## fluidd-core/fluidd

* [Reload the video preview on file change](https://github.com/fluidd-core/fluidd/pull/2025) — 2026

## rustfs/rustfs

* [Fix S3 Select case-insensitive enums, LINES key order, and path names](https://github.com/rustfs/rustfs/pull/9021) — 2026
* [Add existingSecret handling and support for extra manifests (Helm)](https://github.com/rustfs/rustfs/pull/992) — 2025

## atuinsh/atuin

* [Add accept-cd and return-cd keymap actions](https://github.com/atuinsh/atuin/pull/4319) — 2026

## IsmaelMartinez/teams-for-linux

Deeplink routing fixes for calls, in-page navigation, and compose focus.

* [Put the caret in the compose box after an in-page route (deeplinks)](https://github.com/IsmaelMartinez/teams-for-linux/pull/2991) — 2026
* [Keep a running call through the fallback, on any Teams host (deeplinks)](https://github.com/IsmaelMartinez/teams-for-linux/pull/2988) — 2026
* [Take a document title change as in-page route consumption (deeplinks)](https://github.com/IsmaelMartinez/teams-for-linux/pull/2985) — 2026

## OpenActionAPI/plugins

* [Catalogue: add the two rotary OpenDeck plugins](https://github.com/OpenActionAPI/plugins/pull/11) — 2026

## olivier-j/ccanalyzer

* [Add tool/skill/MCP usage dashboard](https://github.com/olivier-j/ccanalyzer/pull/2) — 2026
* [Add sortable columns to project and session tables](https://github.com/olivier-j/ccanalyzer/pull/1) — 2026

## datvm/TimberbornMods

* [Add FillValveSettings for building duplication (ModdableTimberborn)](https://github.com/datvm/TimberbornMods/pull/33) — 2026

## realiti4/claude-swap

* [Tolerate throwaway artifacts in legacy→XDG migration](https://github.com/realiti4/claude-swap/pull/35) — 2026
* [Store backups under $XDG_DATA_HOME on Linux/WSL](https://github.com/realiti4/claude-swap/pull/27) — 2026

## root-gg/plik

Added generic OIDC authentication with security hardening.

* [Extract id_token claims, enforce email_verified, harden sub validation](https://github.com/root-gg/plik/pull/590) — 2026
* [Add generic OIDC authentication provider](https://github.com/root-gg/plik/pull/548) — 2026

## osscontainertools/kaniko

CI rework and tracing hardening on the community-maintained Kaniko fork.

* [Harden span export and telemetry semantics](https://github.com/osscontainertools/kaniko/pull/913) — 2026
* [Rework CI for clarity](https://github.com/osscontainertools/kaniko/pull/419) — 2025
* [Use GHCR as primary registry, separate dev builds from release](https://github.com/osscontainertools/kaniko/pull/368) — 2025

## chainguard-forks/kaniko

* [Fix ENV syntax in Dockerfile](https://github.com/chainguard-forks/kaniko/pull/33) — 2025

## external-secrets/external-secrets

* [Fix GitLab group variable regression](https://github.com/external-secrets/external-secrets/pull/4379) — 2025

## kyverno/kyverno & kyverno/policies

* [Add OpenTelemetry inject-otel-environment-variable policy](https://github.com/kyverno/policies/pull/1212) — 2024
* [Fix global context error message logic](https://github.com/kyverno/kyverno/pull/11815) — 2024
* [Remove policy exception dependency from globalcontext](https://github.com/kyverno/kyverno/pull/11788) — 2024

## rdvencioneck/aws-vpn-client-docker

* [Update Dockerfile with OpenVPN 2.6.12 support](https://github.com/rdvencioneck/aws-vpn-client-docker/pull/6) — 2024

## mdaverde/jsonpath

* [Add SetKeepNilAsNull to set null values](https://github.com/mdaverde/jsonpath/pull/6) — 2024

## helm-unittest/helm-unittest

* [Attempt to fix #471](https://github.com/helm-unittest/helm-unittest/pull/476) — 2024

## GoogleContainerTools/kaniko

* [Add flag to remap registries for any registry mirror](https://github.com/GoogleContainerTools/kaniko/pull/2935) — 2024

## project-zot/zot & zui

* [Add generic OIDC with customizable name](https://github.com/project-zot/zot/pull/1691) — 2023
* [Add customizable generic OIDC login button](https://github.com/project-zot/zui/pull/375) — 2023
* [Fix apikey case in docs](https://github.com/project-zot/zot/pull/1693) — 2023

## kopia/kopia

* [Add Custom Root CA option for S3](https://github.com/kopia/kopia/pull/2845) — 2023

## keel-hq/keel

* [Allow change of pollDefaultSchedule via env var](https://github.com/keel-hq/keel/pull/709) — 2023

## oauth2-proxy/oauth2-proxy

Session management, Keycloak provider, and unix socket upstream support.

* [Fix test race condition on htpasswd file](https://github.com/oauth2-proxy/oauth2-proxy/pull/1882) — 2022
* [Session aware logout with backend logout URL](https://github.com/oauth2-proxy/oauth2-proxy/pull/1876) — 2022
* [Fix uninitialized user claim](https://github.com/oauth2-proxy/oauth2-proxy/pull/1873) — 2022
* [Add support for unix socket as upstream](https://github.com/oauth2-proxy/oauth2-proxy/pull/1866) — 2022
* [Keycloak provider — retain user and preferred_username](https://github.com/oauth2-proxy/oauth2-proxy/pull/1815) — 2022

## acme-dns/acme-dns

* [Use LastUpdate to also track creation date](https://github.com/acme-dns/acme-dns/pull/321) — 2022

## lensapp/lens

* [Fix AppImage windows not showing application icon](https://github.com/lensapp/lens/pull/6444) — 2022

## saltstack/salt

Multiple contributions across Elasticsearch, apt, git, and MongoDB modules.

* [Fixes #62662 — apt pkgrepo.managed signed-by and test=true](https://github.com/saltstack/salt/pull/62663) — 2022
* [Fix sources.list multi-arch definition](https://github.com/saltstack/salt/pull/62134) — 2022
* [Add ssl argument to Mongo connection](https://github.com/saltstack/salt/pull/59927) — 2021
* [Fix git state identity lacking user expansion](https://github.com/saltstack/salt/pull/48462) — 2018
* [Fix elasticsearch.index_template_present on ES <6.x](https://github.com/saltstack/salt/pull/48445) — 2018
* [Fix elasticsearch.index_template_present with check_definition](https://github.com/saltstack/salt/pull/47703) — 2018
* [Add doc about state.sls_id mods comma separated list](https://github.com/saltstack/salt/pull/38054) — 2016

## duncs/clusterssh

* [Override config via cssh_* environment variables](https://github.com/duncs/clusterssh/pull/138) — 2021

## jacopotediosi/OctoPrint-Telegram

* [Add silent message option for chosen events](https://github.com/jacopotediosi/OctoPrint-Telegram/pull/256) — 2020

## minio/mc

* [Fix code block issue in doc's remote section](https://github.com/minio/mc/pull/3531) — 2020

## strdn/rundeck-jdbc-executor-plugin

* [Add jdbc-password-storage-path in README.md](https://github.com/strdn/rundeck-jdbc-executor-plugin/pull/7) — 2019

## michaelluich/phpIPAM

* [Factorization and docstring cleanup](https://github.com/michaelluich/phpIPAM/pull/2) — 2017

## espressif/esptool

* [Add optional progress while reading flash](https://github.com/espressif/esptool/pull/88) — 2016
* [Look at env before using default values](https://github.com/espressif/esptool/pull/87) — 2016

## kleiram/transmission-php

* [Add comment field to Torrent model](https://github.com/kleiram/transmission-php/pull/57) — 2016

## collectd/collectd

* [Named IRQ plugin with AppendNum](https://github.com/collectd/collectd/pull/1373) — 2015

## bojidar-bg/dokuwiki-callflow-plugin

* [Add order directive and colwidth directives](https://github.com/bojidar-bg/dokuwiki-callflow-plugin/pull/7) — 2015

## pilot51/voicenotify

* [Enable fast scroll in application list](https://github.com/pilot51/voicenotify/pull/48) — 2015

## nullptrlabs/pgmodeler

French translation maintainer — 20+ PRs including translations, bug fixes, shortcut conflicts, and startup tuning.

* [Fixed shortcut translation making it inoperant](https://github.com/nullptrlabs/pgmodeler/pull/145) — 2013
* [All pgmodeler PRs](https://github.com/nullptrlabs/pgmodeler/pulls?q=is%3Apr+author%3Ababs)

## bottlepy/bottle

* [Plugins](https://github.com/bottlepy/bottle/pull/99) — 2010
