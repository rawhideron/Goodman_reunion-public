# Goodman Family Reunion 2026 Website

Primary information hub for the 2026 Goodman family reunion. The site keeps family members informed, provides access to photos and videos, and supports planning committee coordination.

## CI/CD Status

| Service | Build |
| --- | --- |
| Reunion Web | [![web](https://github.com/rawhideron/goodman_reunion/actions/workflows/web.yml/badge.svg?branch=master)](https://github.com/rawhideron/goodman_reunion/actions/workflows/web.yml) |
| Attendees API | [![attendees-api](https://github.com/rawhideron/goodman_reunion/actions/workflows/attendees-api.yml/badge.svg?branch=master)](https://github.com/rawhideron/goodman_reunion/actions/workflows/attendees-api.yml) |
| Meeting Minutes API | [![meeting-minutes-api](https://github.com/rawhideron/goodman_reunion/actions/workflows/meeting-minutes-api.yml/badge.svg?branch=master)](https://github.com/rawhideron/goodman_reunion/actions/workflows/meeting-minutes-api.yml) |
| Pictures API | [![pictures-api](https://github.com/rawhideron/goodman_reunion/actions/workflows/pictures-api.yml/badge.svg?branch=master)](https://github.com/rawhideron/goodman_reunion/actions/workflows/pictures-api.yml) |
| Pictures Upload Sync | [![pictures-upload-sync](https://github.com/rawhideron/goodman_reunion/actions/workflows/pictures-upload-sync.yml/badge.svg?branch=master)](https://github.com/rawhideron/goodman_reunion/actions/workflows/pictures-upload-sync.yml) |
| Memory Book API | [![memory-book-api](https://github.com/rawhideron/goodman_reunion/actions/workflows/memory-book-api.yml/badge.svg?branch=master)](https://github.com/rawhideron/goodman_reunion/actions/workflows/memory-book-api.yml) |
| Survey API | [![survey-api](https://github.com/rawhideron/goodman_reunion/actions/workflows/survey-api.yml/badge.svg?branch=master)](https://github.com/rawhideron/goodman_reunion/actions/workflows/survey-api.yml) |
| Greeting Consumer | [![greeting-consumer](https://github.com/rawhideron/goodman_reunion/actions/workflows/greeting-consumer.yml/badge.svg?branch=master)](https://github.com/rawhideron/goodman_reunion/actions/workflows/greeting-consumer.yml) |
| Videos API | [![videos-api](https://github.com/rawhideron/goodman_reunion/actions/workflows/videos-api.yml/badge.svg?branch=master)](https://github.com/rawhideron/goodman_reunion/actions/workflows/videos-api.yml) |
| Videos Sync | [![videos-sync](https://github.com/rawhideron/goodman_reunion/actions/workflows/videos-sync.yml/badge.svg?branch=master)](https://github.com/rawhideron/goodman_reunion/actions/workflows/videos-sync.yml) |
| Videos Upload Sync | [![videos-upload-sync](https://github.com/rawhideron/goodman_reunion/actions/workflows/videos-upload-sync.yml/badge.svg?branch=master)](https://github.com/rawhideron/goodman_reunion/actions/workflows/videos-upload-sync.yml) |
| Sunday Program API | [![sunday-program-api](https://github.com/rawhideron/goodman_reunion/actions/workflows/sunday-program-api.yml/badge.svg?branch=master)](https://github.com/rawhideron/goodman_reunion/actions/workflows/sunday-program-api.yml) |
| Saturday Program API | [![saturday-program-api](https://github.com/rawhideron/goodman_reunion/actions/workflows/saturday-program-api.yml/badge.svg?branch=master)](https://github.com/rawhideron/goodman_reunion/actions/workflows/saturday-program-api.yml) |

## Tech Stack

![TypeScript](https://img.shields.io/badge/TypeScript-6-3178C6?logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-24-339933?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-5-000000?logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Hub-2496ED?logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-1.37-326CE5?logo=kubernetes&logoColor=white)
![k3s](https://img.shields.io/badge/k3s-videos%20cluster-FFC61C?logo=k3s&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-1.30-009639?logo=nginx&logoColor=white)
![Envoy Gateway](https://img.shields.io/badge/Envoy%20Gateway-ingress-AC6199?logo=envoyproxy&logoColor=white)
![ArgoCD](https://img.shields.io/badge/ArgoCD-gitops-EF7B4D?logo=argo&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-PR%20checks-D24939?logo=jenkins&logoColor=white)
![ffmpeg](https://img.shields.io/badge/ffmpeg-HLS%20transcode-007808?logo=ffmpeg&logoColor=white)
![HLS](https://img.shields.io/badge/HLS-streaming-E62117?logo=apple&logoColor=white)
![USB storage](https://img.shields.io/badge/USB%20drive-video%20storage-555555?logo=linux&logoColor=white)
![Google Drive](https://img.shields.io/badge/Google%20Drive-media%20source-4285F4?logo=googledrive&logoColor=white)
![Gmail](https://img.shields.io/badge/Gmail-video%20ingest-EA4335?logo=gmail&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-memory%20book-412991?logo=openai&logoColor=white)
![Keycloak](https://img.shields.io/badge/Keycloak-auth-4D4D4D?logo=keycloak&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-event%20streaming-000000?logo=apachekafka&logoColor=white)
![Sealed Secrets](https://img.shields.io/badge/Sealed%20Secrets-encrypted-8B0000?logo=kubernetes&logoColor=white)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-OTLP%20tracing-000000?logo=opentelemetry&logoColor=white)
![Multer](https://img.shields.io/badge/Multer-file%20uploads-555555?logo=nodedotjs&logoColor=white)
![JOSE](https://img.shields.io/badge/JOSE-JWT%20validation-555555?logo=jsonwebtokens&logoColor=white)
![Mocha](https://img.shields.io/badge/Mocha-tests-8D6748?logo=mocha&logoColor=white)
![Chai](https://img.shields.io/badge/Chai-assertions-A30701?logo=chai&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-web%20tests-6E9F18?logo=vitest&logoColor=white)

## Overview

This project delivers a folder-style website that organizes reunion information into separate sections for easy navigation. It is intended for family members, planning committee members, and general visitors. Only committee members can make changes. The site runs in the `reunion` Kubernetes namespace and is accessed at `https://goodmanreunion.duckdns.org/reunion` through Envoy Gateway.

## Goals

- Unite family members and keep everyone informed about the reunion.
- Collect and distribute photos and videos from current and past reunions.

## Non-Goals

- Collecting funds.
- Exposing personal information (emails, phone numbers, photos, videos) to anyone outside the family.

## Target Users

- Planning committee members
- Family members
- General visitors

## Functional Requirements

The website must:

- Use Keycloak (OpenID Connect) for authentication.
- Access Google Drive for photos, videos, and documents.
- Provide an online spreadsheet to track contributions and expenses.
- Show a weather forecast for venue locations and reunion dates.

The website must not:

- Collect funds.
- Expose private data to non-family visitors.

## Non-Functional Requirements

- Performance: Photos load in under 2 seconds. Videos are optimized for smooth playback on typical home and mobile internet; max 2 minutes per clip.
- Security: OAuth 2.0 login required for private areas. Personal data only available after login.
- Accessibility: Usable on phones and laptops once logged in.
- Browser support: Chrome, Safari, Edge, Firefox on desktop and mobile.

## Technology Constraints

- Frontend: React with lightweight supporting libraries.
- Backend: Kubernetes deployment in a dedicated namespace; containerized services for auth and minimal data handling.
- Storage: Google Drive; fallback to a database if integrations are too complex.
- Database (if needed): Postgres for user accounts and RSVPs.
- Hosting: Local Kubernetes cluster; routed via `goodmanreunion.duckdns.org/reunion` by Envoy Gateway (Gateway API HTTPRoutes).

## Architecture Diagram

```mermaid
flowchart TB
  user[👤 User Browser\nhls.js · React] -->|HTTPS| ingress

  subgraph host230["🖥️ Main Server"]
    ingress["Envoy Gateway\ngoodmanreunion.duckdns.org/reunion"]

    subgraph ns["☸️ Kind Cluster — Namespace: reunion"]
      web["Reunion Web\nReact + nginx"]
      keycloak["Keycloak\nOpenID Connect"]
      postgres[("PostgreSQL\nreunion_pictures · reunion_videos\nattendees · minutes\nprogram")]

      subgraph apis["APIs"]
        picapi["pictures-api"]
        attapi["attendees-api"]
        mmapi["meeting-minutes-api"]
        sunapi["sunday-program-api"]
        satapi["saturday-program-api"]
        survapi["survey-api"]
        membapi["memory-book-api"]
        vidapi["videos-api\nHLS · thumbnails · signed links"]
      end

      subgraph cronjobs["CronJobs (every 15 min)"]
        picup["pictures-upload-sync\nGmail → Drive"]
        vidup["videos-upload-sync\nGmail → Drive"]
      end

      subgraph kafkapipeline["Registration Welcome Email"]
        kafka[("Kafka Broker\ntopic: user-registration")]
        greetconsumer["greeting-consumer"]
      end
    end
  end

  subgraph host176["🖥️ Video Server"]
    subgraph k3s["☸️ k3s Cluster — Namespace: videos"]
      vidsync["videos-sync CronJob\nevery 15 min\nDrive → ffmpeg → HLS"]
      vidpv["PersistentVolume\nhostPath /mnt/usb\n/data/videos"]
    end

    usb["💾 USB Drive\n/mnt/usb\nHLS chunks · thumbnails"]
  end

  subgraph ext["☁️ External Services"]
    gdrive["Google Drive\nFamilyReunionPictures\nFamilyReunionVideos"]
    gmail["Gmail\nreunion mailbox"]
    gsa["Google Service Account\ndrive.readonly"]
    oauth["OAuth2\nGmail API"]
    openai["OpenAI\nWhisper · GPT-4o-mini · TTS"]
  end

  %% Gateway routing
  ingress --> web
  ingress --> picapi
  ingress --> attapi
  ingress --> mmapi
  ingress --> sunapi
  ingress --> satapi
  ingress --> survapi
  ingress --> membapi
  ingress --> vidapi

  %% Auth (browser logs in via OIDC; every API verifies JWTs against Keycloak's JWKS)
  web -->|OIDC login| keycloak
  picapi -->|JWKS| keycloak
  attapi -->|JWKS| keycloak
  mmapi -->|JWKS + admin users list| keycloak
  sunapi -->|JWKS| keycloak
  satapi -->|JWKS| keycloak
  survapi -->|JWKS| keycloak
  membapi -->|JWKS| keycloak
  vidapi -->|JWKS| keycloak
  keycloak -->|SMTP verification email| gmail

  %% APIs → Postgres (reunion)
  picapi --> postgres
  attapi --> postgres
  mmapi --> postgres
  sunapi --> postgres
  satapi --> postgres
  survapi --> postgres
  membapi --> postgres

  %% APIs → Google Drive
  picapi -->|service account| gsa --> gdrive
  vidsync -->|service account| gsa

  %% Memory Book → OpenAI
  membapi -->|transcribe · title · TTS| openai

  %% Registration welcome email
  keycloak -->|REGISTER event| kafka
  kafka -->|poll| greetconsumer
  greetconsumer -->|SMTP| gmail

  %% CronJobs → Gmail
  picup -->|OAuth2| oauth --> gmail
  vidup -->|OAuth2| oauth --> gmail

  %% CronJobs → Google Drive
  picup -->|upload images| gdrive
  vidup -->|upload videos| gdrive

  %% videos-sync pipeline
  vidsync -->|download videos| gdrive
  vidsync -->|ffmpeg transcode\nHLS chunks + thumbnail| vidpv
  vidsync -->|video list, port 5432| postgres
  usb --> vidpv
  vidapi -->|NFS, read-only| usb
  vidapi --> postgres
```

## Authentication & Authorization

- **Identity provider:** Keycloak, `master` realm, public client `reunion-web`. Users sign in with a local account or through the Google or Microsoft identity providers.
- **Login is required for the main site.** The frontend initializes `keycloak-js` with `onLoad: "login-required"`, so unauthenticated visitors are redirected to the Keycloak login page. The one exception is the public survey page (`/reunion/?publicSurvey`), which needs no login and posts to `/survey/public` until its closing date.
- **Registration:** new users self-register on the Keycloak form. Keycloak sends them its own verification email, and publishes a `REGISTER` event to Kafka so `greeting-consumer` sends them a welcome email (see [Registration Welcome Email](#registration-welcome-email-kafka-pipeline)). **No email goes to an admin.** An admin grants extra access by assigning roles in the Keycloak Admin UI. The Registered Users button on the Meeting minutes tab lists recent registrations; it appears only for users who have both `admin` and `meeting-minutes-uploader`.
- **Users and roles live in Keycloak**, not in the reunion Postgres database. The APIs read roles from the access token and store no user or permission records.
- **Admin:** the Keycloak `master` realm role `admin`. It unlocks every tab and every edit action except meeting-minutes upload, which requires `meeting-minutes-uploader` even for admins.
- **Roles:** checked as either a `reunion-web` client role or a realm role. "Tab" roles only control which tabs the frontend shows; the "Enforced by API" column says whether the server also checks the role:

  | Role | Grants | Enforced by API |
  | --- | --- | --- |
  | *(any signed-in user)* | Welcome, Saturday Program, Sunday Program, Videos (view), Memory Book, Family Tree | Yes (valid token) |
  | `tab-survey` | Family Reunion Survey tab | No |
  | `tab-survey-results` | Survey Results tab | No (the `/survey/results` API requires `admin` instead) |
  | `tab-attendees` | Attendees spreadsheet tab | No |
  | `tab-pictures` | Pictures tab | No |
  | `tab-pictures-edit` | Edit and delete pictures | Yes |
  | `tab-videos-edit` | Edit and delete videos | Yes |
  | `tab-meeting-minutes` | Meeting minutes tab | No |
  | `meeting-minutes-uploader` | Upload meeting minutes (no admin bypass) | Yes |
  | `tab-familysearch` | FamilySearch tab and its shared credentials | Yes |
  | `admin` | Every tab, picture/video edit, FamilySearch credentials, survey results, the Registered Users list (together with `meeting-minutes-uploader`), and editing or deleting any Memory Book entry. Publishing a memory stays owner-only. | Yes |

- **API enforcement:** each API verifies the bearer token with `jose` against the Keycloak JWKS (`/realms/master/protocol/openid-connect/certs`) and checks the issuer. Read endpoints accept any valid token; only the checks marked "Yes" above are applied on the server. The pictures and videos APIs also issue short-lived HS256 signed URLs so the browser can load images and HLS streams without an `Authorization` header.
- Tab client roles can be created with `scripts/setup-tab-permissions.sh`. That script predates some of the roles, so create `tab-survey`, `tab-survey-results`, `tab-familysearch`, `tab-pictures-edit`, `tab-videos-edit` and `meeting-minutes-uploader` in the Admin UI if they are missing.

```mermaid
sequenceDiagram
  actor U as User
  participant W as Reunion Web (React)
  participant K as Keycloak (master realm)
  participant Q as Kafka → greeting-consumer
  actor A as Admin
  participant API as Reunion APIs

  U->>W: Open /reunion
  W->>K: Redirect (login-required)
  alt New user
    U->>K: Register (local, Google, or Microsoft)
    K-->>U: Verification email
    K->>Q: REGISTER event
    Q-->>U: Welcome email
  end
  K-->>W: Access token (realm + client roles)
  W->>W: Show tabs the user's roles allow
  A->>K: Later: assign tab-* roles in the Admin UI (no email is sent to the admin)
  W->>API: Request with Bearer token
  API->>K: Fetch JWKS (cached)
  API->>API: Verify signature and issuer, check role (edit/admin endpoints only)
  API-->>W: Data, or 401/403
```

## Database

One Postgres database (`reunion`) is shared by all reunion-namespace APIs. User accounts and login are handled entirely by Keycloak — there is no active application table for user records. Each service's data lives in its own table, documented in that service's section below:

| Table | Owner |
| --- | --- |
| `reunion_pictures` | pictures-api — see [Pictures Tab](#pictures-tab) |
| `reunion_videos` | videos-api and videos-sync — see [Videos Tab](#videos-tab) |
| `reunion_attendees`, `reunion_attendees_versions` | attendees-api |
| `reunion_meeting_minutes` | meeting-minutes-api |
| `reunion_sunday_program` | sunday-program-api |
| `reunion_saturday_program` | saturday-program-api |
| `memory_book_memories`, `memory_book_config` | memory-book-api — see [Memory Book Tab](#memory-book-tab) |
| `reunion_survey_responses` | survey-api — see [Survey Tab](#survey-tab) |

`reunion_users` is also defined in `k8s/postgres-schema-configmap.yaml` but is unused by any service — a holdover from an early plan to store accounts in Postgres before Keycloak was adopted.

## Environment Configuration

Credentials are managed as **SealedSecrets** (encrypted Kubernetes secrets safe to commit to git).
Sealed secret files live in `k8s/sealed/` and are applied automatically by ArgoCD.

Secrets inventory:

| Secret | Keys |
| --- | --- |
| `reunion-secrets` | `DB_USER`, `DB_PASSWORD`, `OAUTH_CLIENT_SECRET`, `GOOGLE_DRIVE_SERVICE_ACCOUNT_JSON`, `GOOGLE_MAILBOX_*` |
| `attendees-sync-secret` | `ATTENDEES_SYNC_TOKEN` |
| `videos-api-secret` | `JWT_SECRET` (signs video links) |
| `meeting-minutes-sync-secret` | `MEETING_MINUTES_SYNC_TOKEN` |
| `sunday-program-sync-secret` | `SUNDAY_PROGRAM_SYNC_TOKEN` |

To rotate a secret, re-seal it with `kubeseal` and commit the updated file in `k8s/sealed/`. ArgoCD will apply it on the next sync.

## Kubernetes Manifests

Manifests live in `k8s/`. **ArgoCD automatically applies all manifests** in this directory when changes are merged to `master` — no manual `kubectl apply` needed for normal deployments.

### Manifest inventory

| File | Purpose |
| --- | --- |
| `k8s/sealed/` | SealedSecret files (encrypted — safe to commit) |
| `k8s/reunion-configmap.yaml` | App runtime config (base path, Keycloak settings) |
| `k8s/reunion-web.yaml` | React frontend deployment, service, HTTPRoute |
| `k8s/meeting-minutes-api.yaml` | Meeting minutes API deployment, service, HTTPRoute |
| `k8s/attendees-api.yaml` | Attendees API deployment, service, HTTPRoute |
| `k8s/sunday-program-api.yaml` | Sunday program API deployment, service, HTTPRoute |
| `k8s/saturday-program-api.yaml` | Saturday program API deployment, service, HTTPRoute |
| `k8s/pictures-api.yaml` | Pictures API deployment, service, HTTPRoute |
| `k8s/memory-book-api.yaml` | Memory Book API deployment, service, HTTPRoute — see [Memory Book Tab](#memory-book-tab) |
| `k8s/survey-api.yaml` | Survey API deployment, service, HTTPRoute — see [Survey Tab](#survey-tab) |
| `k8s/postgres.yaml` | Postgres StatefulSet, service, PVC |
| `k8s/postgres-schema-configmap.yaml` | SQL schema init scripts |
| `k8s/postgres-schema-job.yaml` | One-time schema migration Job |
| `k8s/videos-db.yaml` | The `reunion_videos` table in the `reunion` database, and the `videos` login that can use only that table |
| `k8s/videos-api.yaml` | Videos API deployment and service, and the NFS volume with the video files |
| `k8s/postgres-nodeport.yaml` | Lets the video computer reach the `reunion` database, through the forwarder container that `scripts/setup-postgres-forwarder.sh` runs on 230 |
| `k8s/postgres-backup-cronjob.yaml` | CronJob: backs up the `reunion` Postgres database |
| `k8s/backup-check-cronjob.yaml` | CronJob: emails Ron when a backup has had no recent success |
| `k8s/attendees-sync-cronjob.yaml` | CronJob: syncs attendees data |
| `k8s/sunday-program-sync-cronjob.yaml` | CronJob: syncs Sunday program |
| `k8s/saturday-program-sync-cronjob.yaml` | CronJob: syncs Saturday program |
| `k8s/pictures-db-sync-cronjob.yaml` | CronJob: syncs pictures metadata into Postgres |
| `k8s/argocd-app.yaml` | ArgoCD Application definition |
| `k8s/cert-manager-issuer.yaml` | Let's Encrypt ClusterIssuer (HTTP-01 via Envoy Gateway) |
| `k8s/envoy-gateway-app.yaml`, `k8s-envoy-230/` | Envoy Gateway install, Gateway `reunion-gateway`, per-hostname certs, ArgoCD route |
| `k8s/slack-archive.yaml` | Slack backup CronJob, archive PVC, viewer, HTTPRoute + Keycloak policy — see [Slack Archive](#slack-archive) |

Meeting minutes sync (`POST /meeting-minutes/sync`, protected by the `meeting-minutes-sync-secret` token) has no in-cluster CronJob calling it — unlike attendees, Sunday program, and Saturday program, it must be triggered externally.

Other ArgoCD-managed applications live in `k8s/` alongside the reunion app but are outside its runtime path: `envoy-gateway-app.yaml` (plus `-177`/`-178` for the other hosts), `cert-manager-app.yaml`, `metrics-server-app.yaml`, `sonarqube-app.yaml` (+ `sonarqube-postgres.yaml`, `sonarqube-storage.yaml`), `gramps-app.yaml` (+ `gramps-backup-cronjob.yaml`, `gramps-root-routes.yaml`, see `docs/gramps-web.md`), `headlamp-proxy.yaml` (route to the Headlamp Kubernetes UI), `trivy-operator-app.yaml` (+ `-178`, see [Vulnerability Scanning](#vulnerability-scanning-trivy-operator)), and `argocd-videos-app.yaml`.

### Cluster bootstrap (first-time or disaster recovery only)

`bootstrap.sh` creates the cluster, restores the encryption key, applies `k8s/sealed/`, installs ArgoCD and hands over to it. It doesn't restore any data, and the order matters. Follow `docs/runbook-backup-recovery.md`, section 6: on AWS (two servers built by Terraform) or on another machine at home.

## Host Maintenance (Daily Reboot)

The Kind cluster's 5 "nodes" (`reunion-control-plane`, `reunion-worker`, `reunion-worker2/3/4`) are all Docker containers running on a **single physical host**. Root's crontab on that host force-reboots it every day at 06:23:

```
23 6  * * 0-6  reboot -f
```

`reboot -f` calls the reboot syscall directly, skipping the normal shutdown sequence — so every container on the host, including all 5 Kind node containers and every pod's containers inside them, gets hard-killed (`SIGKILL`, not `SIGTERM`) the instant it fires. This surfaced as `gramps-redis`'s repeated `exit code 255 / Unknown` restarts (diagnosed 2026-09-08) — redis itself was healthy, it just never got a chance to shut down cleanly.

Because it's one host, there's no *other* node to migrate workloads to during this reboot — draining doesn't relocate anything, it can only make kubelet ask each pod to shut down gracefully (`SIGTERM`, then wait up to its `terminationGracePeriodSeconds`) instead of being killed outright. That's the entire value of cordoning and draining here.

### How it works

| Script | Runs | Purpose |
| --- | --- | --- |
| `scripts/cluster-pre-reboot-drain.sh` | Root crontab, `23 6 * * 0-6` (daily), before the reboot | Cordons all 5 nodes (`kubectl cordon`, blocks new scheduling), then drains them in parallel (`kubectl drain --ignore-daemonsets --delete-emptydir-data --force`) so every pod gets a graceful termination first |
| `scripts/cluster-post-reboot-uncordon.sh` | Root crontab, `@reboot` | Polls until the API server is reachable again, then `kubectl uncordon`s all 5 nodes so normal scheduling resumes |
| (fallback) `cluster-post-reboot-uncordon.sh` | Transient systemd timer armed by the drain script, 15 min after the drain | Runs the same uncordon if the reboot never happened. A transient timer doesn't survive a reboot, so after a normal reboot it never runs |

Root's crontab (after this change):

```
15 17 * * * sudo apt update > /var/log/apt-update.log 2>&1
22 17 * * * sudo apt upgrade -y > /var/log/apt-upgrade.log 2>&1
23 6  * * 0-6  /home/rongoodman/Projects/goodman_reunion/scripts/cluster-pre-reboot-drain.sh >> /var/log/cluster-reboot.log 2>&1 && sync && echo b > /proc/sysrq-trigger
@reboot        sleep 30 && /home/rongoodman/Projects/goodman_reunion/scripts/cluster-post-reboot-uncordon.sh >> /var/log/cluster-reboot.log 2>&1
```

Drain runs on all 5 nodes in parallel (backgrounded, `wait`ed on) rather than one at a time, so a stuck node can't multiply the total wait — each is capped at a 120s timeout, so the whole step adds at most ~2 minutes to the reboot.

**Caveats, both deliberate trade-offs, not bugs:**

- **The drain script always exits 0**, even if a node's drain times out — so the `&& sync && echo b > /proc/sysrq-trigger` after it always still fires. The daily reboot must keep happening on schedule; a stuck drain should degrade to today's hard-kill behavior for that node, not silently cancel the whole maintenance window.
- **Three pods can never be gracefully drained today**, because their PodDisruptionBudgets allow zero disruptions (`kubectl get pdb -A`): `kafka-broker`, `sonarqube-postgres-postgresql`, `mlpipeline-postgres-postgresql`. Each is a single replica with no headroom for a "safe" eviction, so `kubectl drain` retries until its 120s timeout and gives up on that pod specifically — it still gets hard-killed by the reboot exactly as before. Every other pod (including `gramps-redis`) has no such restriction and does get a clean shutdown.
- **The reboot is a SysRq emergency restart (`echo b > /proc/sysrq-trigger`), not `reboot -f`.** On 2026-10-07, `reboot -f` hung in the kernel: `kernel_restart` → `device_shutdown` → `i915_driver_shutdown` waited forever in `intel_wakeref_wait_for_idle` for the Intel GPU, which desktop apps were still using. The SysRq restart skips per-device shutdown, so a driver can't block it. Because it also skips the filesystem flush, the explicit `sync` runs first.
- **If the reboot doesn't happen**, the host stays up with every node cordoned. On 2026-10-07 that left all pods `Pending` for hours. The fallback timer uncordons the nodes 15 minutes after the drain. Check whether it's armed with `systemctl list-timers cluster-reboot-fallback-uncordon.timer`.
- **Post-reboot uncordon is not automatic recovery** — if `cluster-post-reboot-uncordon.sh` can't reach the API server within 10 minutes it gives up and logs an error; the nodes stay cordoned until someone runs `kubectl uncordon <node>` manually. Check `/var/log/cluster-reboot.log` after a reboot if pods seem stuck `Pending`.

## CI/CD Workflow (Jenkins + GitHub Actions + ArgoCD)

Every reunion-namespace service (`web`, `attendees-api`, `meeting-minutes-api`, `pictures-api`, `pictures-upload-sync`, `memory-book-api`, `survey-api`, `greeting-consumer`, `sunday-program-api`, `saturday-program-api`, `videos-api`, `videos-sync`, `videos-upload-sync`) has its own `.github/workflows/<service>.yml`, and all 13 follow the identical pattern below. (videos-sync builds the same way but deploys via a self-hosted runner on the video server instead of ArgoCD — see [Deploy workflow — videos services](#deploy-workflow--videos-services).)

### Pipeline stages

PR checks run on Jenkins (see [Jenkins (PR checks)](#jenkins-pr-checks)). Jenkins also builds the images on push to `dev`. The GitHub Actions service workflows run only on push to `master`: they retag and deploy the image Jenkins built.

```mermaid
flowchart TD
  fbranch["Feature/fix branch\nor Dependabot"] -->|"PR → dev"| devpr

  subgraph devpr["PR into dev — Jenkins"]
    direction TB
    devtest["npm ci + lint + npm test\n(changed services)"]
    devaudit["npm audit diff gate\n(new high/critical only,\nwhen package files change)"]
    devtest ~~~ devaudit
  end

  devpr -->|"🔒 continuous-integration/jenkins/pr-merge\nREQUIRED — blocks merge"| devbranch["dev branch"]
  devbranch -->|"PR → master\n(opened, then STOP —\nhuman reviews & merges)"| masterpr

  subgraph masterpr["PR into master — Jenkins"]
    direction TB
    mtest["Same Jenkins checks\n(informational)"]
  end

  masterpr -->|"🧑 human clicks Merge\nin GitHub UI\n⚠️ no required checks on master"| pushmaster["push event on master"]

  subgraph devbuild["Jenkins — push to dev\n(services that differ from master)"]
    direction TB
    ptest["Unit tests"] --> paudit["npm audit\n(high/critical skips build)"] --> sonar["SonarQube Scan"] --> dbuild["docker build + push\nIntel and ARM\ntag: dev-(folder hash)"]
  end

  subgraph promote["GitHub Actions — push to master"]
    direction TB
    mfind["Find the image dev built\n(none? test, scan and build here)"] --> mowasp["OWASP Dependency-Check\n(CVSS ≥ 7 skips deploy)"] --> retag["🐳 retag on Docker Hub, no rebuild\n7-char SHA + latest"] --> tagcommit["CI commits new image tag\nto k8s/*.yaml on master\n[skip ci]"]
  end

  devbranch --> devbuild
  pushmaster --> promote
  tagcommit --> argocd["ArgoCD detects k8s/ change\n(~3 min poll)"] --> rollout["Rolling deployment\nin reunion namespace"]
```

### What this answers

**When does the image actually get pushed to Docker Hub?**
On a push to `dev`, by the Jenkins job *Goodman Reunion dev images*, after the tests, `npm audit` and the SonarQube scan pass. The image is tagged `dev-<hash of the service's folder>`, and nothing deploys it. After a human merges the `dev → master` PR, the workflow's `promote` job finds that image by the same folder hash and adds the release tags (7-char SHA and `latest`) without rebuilding. If `dev` has no image for that code (for example, the Jenkins run failed or hasn't finished), the `master` run tests, scans and builds it first. Nothing is pushed during PR review. A manual run of the workflow on `master` always rebuilds.

**What runs before that push, and how hard is the gate?**

| Check | Runs on | Enforcement |
| --- | --- | --- |
| Jenkins tests + npm audit diff gate | Every PR into `dev` or `master` | 🔒 **Required** on `dev` — a PR into `dev` can't merge if it fails. **Informational on `master`**, which has no required checks; a human reviews it before clicking Merge (see [CLAUDE.md — Branch strategy and deploy workflow](CLAUDE.md#branch-strategy-and-deploy-workflow)). |
| Unit tests | The `dev` push (Jenkins); on `master` only when `dev` has no image | Gates the build: if they fail, no image is built or deployed. |
| `npm audit` | The `dev` push (Jenkins) | Any high/critical advisory stops that service's image from being built. |
| OWASP Dependency-Check | The `master` push, after merge | Fails at CVSS ≥ 7; the deploy is skipped and the old image keeps running. Fix with `npm audit fix` or a Dependabot bump on `dev`. |
| SonarQube Scan | The `dev` push (Jenkins), before `docker build`; on `master` only when `dev` has no image | For 12 of the 13 services, a failed scan step (e.g. SonarQube unreachable) stops the build and deploy; `web` goes ahead anyway. No workflow waits on the quality-gate result, so a failing quality gate doesn't block. It can't run on PRs: this repo runs SonarQube **Community Edition**, which has no PR/branch analysis. |

So: the Jenkins check is the only result visible on the PR before you merge, and it only blocks merges into `dev`. `npm audit` findings surface after the merge to `dev`, as a failed Jenkins run there. OWASP findings surface after the merge to `master`, as a skipped deploy. SonarQube findings surface only in the SonarQube dashboard; only a failed scan step skips a deploy (and not for `web`).

**Can `dev` run a live test/staging app before pushing to master?**
Not currently. `dev` gets PR checks and image builds, but there's no Kubernetes deployment tracking `dev`. ArgoCD's `reunion` Application watches `k8s/` on `master` only, so nothing gets deployed anywhere until that PR merges. Standing up a real staging environment (e.g. a second ArgoCD Application watching a `dev`-tracking overlay, deployed into its own namespace) would be new infrastructure.

**Are unit tests run on the feature branch or on `dev`?**
At each PR boundary, on Jenkins — when a feature/fix branch opens a PR into `dev`, and again when `dev` opens its PR into `master`. They don't run on a bare push to `dev`. GitHub Actions runs them once more on the `master` push before building.

### Jenkins (PR checks)

Since 2026-10-04 (issue #660, cutover in #669), Jenkins is the primary CI for pull requests. It runs in the `jenkins` namespace (deployed by `k8s/jenkins-app.yaml`) at `https://goodmanreunion.duckdns.org/jenkins/`.

- The multibranch job `goodman-reunion-prs` runs `jenkins/Jenkinsfile.pr` on every PR into `dev` or `master`. A repo webhook triggers it, with a 30-minute rescan as a fallback.
- For each service whose files changed, it runs `npm ci`, `npm run lint` (if the service has a lint script; today only `web`) and `npm test`. If the service's `package.json` or lockfile changed, `jenkins/audit-diff.js` fails the build only on high/critical `npm audit` advisories the PR **adds** compared with the target branch.
- It reports `continuous-integration/jenkins/pr-merge` through the GitHub App `goodman-reunion-jenkins`. That is the only required check on `dev`. `master` has no required checks, so on PRs into `master` the result is informational: check it before merging.
- The 13 service workflows no longer run on PRs. GitHub Actions still runs the push-to-`master` build and deploy described above.

The Jenkins deploy pipeline (`jenkins/Jenkinsfile`, job `goodman-reunion-ci`) exists but is manual-only and not used yet. See [jenkins/README.md](jenkins/README.md) for the architecture, setup, and remaining deploy-cutover work.

## Pictures Tab

The Pictures tab displays a full-screen auto-rotating slideshow of family photos stored in Google Drive. Photos rotate every 10 seconds and start automatically when the tab is selected. The slideshow stops when the user navigates to another tab. Images are served through a signed-token proxy — Google Drive URLs are never exposed to the browser.

### How it works

1. The React frontend calls `GET /reunion/api/pictures` (authenticated with a Keycloak bearer token) to retrieve the list of images.
2. The pictures-api recursively lists all image files under the configured Google Drive folder using a service account.
3. Image metadata is upserted into the `reunion_pictures` Postgres table.
4. For each photo to display, the frontend calls `GET /reunion/api/pictures/image/:id/signed-url` to obtain a short-lived signed URL (15-minute JWT).
5. The browser fetches the image via `GET /reunion/api/pictures/image/:id/view?token=<jwt>`, which streams the file directly from Google Drive through the proxy.

### Google Drive setup

- Photos live in one shared Google Drive folder. Its ID is set as `GOOGLE_DRIVE_PICTURES_FOLDER_ID` in `k8s/reunion-configmap.yaml`.
- A Google service account has Viewer access to that folder.
- The service account JSON key is stored in the `reunion-secrets` SealedSecret under the key `GOOGLE_DRIVE_SERVICE_ACCOUNT_JSON`.
- Photos are organized into subfolders by family member (e.g. `StellaGoodman/RonGoodman/ColeGoodman`). The `folder_path` column in the DB reflects this full hierarchy; `family_branch` stores only the top-level folder name (e.g. `StellaGoodman`).

### Kubernetes manifests

| File | Purpose |
| --- | --- |
| `k8s/pictures-api.yaml` | Deployment, Service, and HTTPRoute for the pictures-api |
| `k8s/reunion-configmap.yaml` | Supplies `GOOGLE_DRIVE_PICTURES_FOLDER_ID` to the pod |
| `k8s/postgres-schema-configmap.yaml` | Defines the `reunion_pictures` table schema |

#### `k8s/pictures-api.yaml` highlights

```yaml
# Deployment
image: rawhideron/reunion-pictures-api:<tag>
envFrom:
  - configMapRef: reunion-web-config    # KEYCLOAK_URL, KEYCLOAK_REALM
  - configMapRef: reunion-config        # GOOGLE_DRIVE_PICTURES_FOLDER_ID
env:
  - name: JWT_SECRET                    # Signs image proxy tokens
  - name: IMAGE_TOKEN_EXPIRY_MINUTES    # Default: 15
  - name: GOOGLE_DRIVE_SERVICE_ACCOUNT_JSON
    valueFrom:
      secretKeyRef:
        name: reunion-secrets
        key: GOOGLE_DRIVE_SERVICE_ACCOUNT_JSON

# HTTPRoute — rewrites /reunion/api/pictures/** → /pictures/**
- path: {type: PathPrefix, value: /reunion/api/pictures}
  filters:
    - type: URLRewrite
      urlRewrite:
        path: {type: ReplacePrefixMatch, replacePrefixMatch: /pictures}
```

### Second copy of the originals

The `originals-backup` CronJob (`k8s/originals-backup-cronjob.yaml`) runs every 30 minutes and copies new photos and videos from Google Drive to `originals/` in the backup bucket. It never deletes anything. Restore steps: `docs/runbook-backup-recovery.md`, section 2. Tests: `scripts/test-originals-backup.sh`.

### Database table: `reunion_pictures`

Table name: `reunion_pictures`

| Column | Type | Description |
| --- | --- | --- |
| `id` | `TEXT` (PK) | Google Drive file ID |
| `filename` | `TEXT NOT NULL` | Original filename from Drive |
| `title` | `TEXT` | Human-readable title (editable) |
| `description` | `TEXT` | Caption or story (editable, max 12 000 chars via API) |
| `location` | `TEXT` | Where the photo was taken (editable) |
| `link` | `TEXT NOT NULL` | Drive file ID used as reference link |
| `folder_path` | `TEXT` | Full subfolder path, e.g. `StellaGoodman/RonGoodman` |
| `family_branch` | `TEXT` | Top-level folder under `FamilyReunionPictures`, e.g. `StellaGoodman`. Derived from the first segment of `folder_path` on every sync. Enables filtering photos by family branch. |
| `thumbnail_small` | `TEXT` | Reserved for future thumbnail URLs |
| `thumbnail_medium` | `TEXT` | Reserved for future thumbnail URLs |
| `thumbnail_large` | `TEXT` | Reserved for future thumbnail URLs |
| `sent_by` | `TEXT` | Email address of the person who emailed the photo. Captured by `pictures-upload-sync` from the Gmail `From` header and stored as `properties.sentBy` on the Drive file. Written to this column by `pictures-api` on first sync. A notification email is sent to this address when the photo first appears on the website, but only if it was added to Drive in the last 2 days and the table wasn't empty, so a lost table can't email everyone. |

`title`, `description`, and `location` are editable via `PUT /reunion/api/pictures/:id` (authenticated, committee role).

`family_branch` is automatically populated from the Drive folder structure on every sync — it is not user-editable.

## Slack Archive

The GoodmanReunion Slack workspace is on the free plan, so Slack hides messages older than 90 days and deletes them after a year. A weekly CronJob keeps a full copy with [slackdump](https://github.com/rusq/slackdump) v4.5.5, and a viewer serves it (issue #951).

- **Viewer:** <https://slack.goodmanreunion.duckdns.org>, behind a Keycloak login (master realm). A login alone isn't enough, because the master realm allows self-registration and Google/Microsoft sign-in: the gateway also requires the realm role `admin` in the access token, and returns 403 to anyone without it. To give someone access, grant them the master realm's `admin` role.
- **Schedule:** Sundays 03:30 America/New_York (`slack-archive` CronJob in the `slack-archive` namespace).
- **Off-site copy:** each run also uploads the archive to S3 (`slack-archive/` in the backup bucket, newest 4 kept). If the upload fails, the daily check sends an email.
- **What's archived:** every channel, private channel, DM and group DM the archiving account belongs to, with files and pictures. Nothing outside GoodmanReunion.
- **Manifests:** `k8s/slack-archive.yaml`; gateway listener and certificate in `k8s-envoy-230/`. Tests for the scripts: `scripts/test-slack-archive.sh`.

There is no versioned upstream slackdump image, so both pods run a digest-pinned `alpine`, and an init container downloads the v4.5.5 release binary from GitHub and checks it against a hard-coded SHA-256 before installing it. Pod starts need github.com to be reachable.

### Where the archive lives

The `slack-archive-data` PVC (20Gi, `standard`/local-path, on one Kind node) holds:

| Path | What it is |
| --- | --- |
| `db/` | The cumulative slackdump archive (`slackdump.sqlite` + `__uploads/`). This is the full history; each run tops it up with `slackdump resume`. Never deleted by the backup; the first archive is built in `.tmp-db` and renamed to `db/` only when it succeeds. |
| `YYYY-MM-DD-HHMMSS/` | Slack-export-format snapshots converted from `db/`. Never modified once written; the newest and the previous one are kept. |
| `latest` | Symlink to the newest snapshot. The viewer serves this and restarts itself within a minute when it moves. |
| `.lock` | Held for the whole backup run. |

The volume is local to one node, so it is not a backup of the backup.

### Checking it's still working

The `slack-archive-check` CronJob runs daily at 09:00 America/New_York. It emails the address in `k8s/sealed/slack-archive-alert.yaml` (Gmail SMTP, the same account as the greeting emails) when `latest` is missing or more than 8 days old, so a failed Sunday backup is reported on Monday morning, and every day after until a backup succeeds. A failed `slack-archive-check` Job means an alert went out; its log says if the email itself couldn't be sent. The viewer keeps showing the last good snapshot meanwhile. To look by hand:

```bash
kubectl get cronjob slack-archive -n slack-archive -o jsonpath='{.status.lastSuccessfulTime}{"\n"}'
kubectl get jobs -n slack-archive
```

### Running a backup now

```bash
kubectl create job --from=cronjob/slack-archive -n slack-archive slack-archive-manual-$(date +%s)
kubectl logs -n slack-archive -f job/<that name>
```

If a backup is already running, the new one exits at once with `another backup is running`. That is expected.

### Replacing the Slack credential

A dead credential shows up as a failed `slack-archive` Job with `invalid_auth` or `token_revoked` in its logs. The viewer keeps serving the last good snapshot.

- **App token (normal):** the CronJob uses the User OAuth Token (`xoxp-…`) of the private, read-only `Reunion Archive` Slack app (manifest: `slack/slack-archive-app-manifest.yaml`, token rotation off). Reinstall the app or copy the token from its *OAuth & Permissions* page.
- **Browser token (fallback):** a `xoxc-…` token and `d` cookie, extracted per slackdump's `doc/login-manual.md`. These die when that browser session logs out.

Then re-seal and open a PR:

```bash
kubectl create secret generic slack-archive-auth -n slack-archive \
  --from-literal=SLACK_TOKEN=xoxp-... --dry-run=client -o yaml \
  | ~/.local/bin/kubeseal --controller-name sealed-secrets --controller-namespace kube-system --format yaml \
  > k8s/sealed/slack-archive-auth.yaml
```

(Add `--from-literal=SLACK_COOKIE=xoxd-...` for the browser token.)

### Rolling back

Nothing else depends on this app, and its only shared piece is one listener on `reunion-gateway`. A git revert alone does not remove it, though:

1. Revert through the normal dev → master PR. The `envoy-gateway` app prunes, so the `https-slack` listener and `slack-tls` certificate go away and the viewer becomes unreachable. Other sites are unaffected.
2. The `reunion` app does **not** prune, so the `slack-archive` namespace, CronJob, viewer, PVC and secrets keep running, and the weekly backup still fires, until deleted by hand.
3. To keep the archive, copy it off first (`kubectl cp` from the viewer pod). The local-path class deletes the data with the PVC; `Prune=false` only stops ArgoCD from deleting it.
4. `kubectl delete namespace slack-archive`.
5. Delete the `slack-archive` client in Keycloak's master realm.
6. Uninstall the `Reunion Archive` Slack app, which revokes its token.

## Videos Tab

The Videos tab provides YouTube/Netflix-style streaming of family reunion videos. Videos are organized by family branch (e.g. `StellaGoodman`, `MalGoodman`), displayed as a thumbnail grid, and played back using HLS (HTTP Live Streaming) — the same adaptive streaming technology used by YouTube and Netflix. The browser only downloads the small chunk it needs at any moment, so playback starts quickly even on slow connections.

### How a video goes from your phone to the website

The pipeline has three stages:

```
[Your phone] → Gmail (subject = family folder name)
      ↓
[videos-upload-sync] (every 15 min, reunion namespace on the main server)
  — Reads the email
  — If Gmail kept the attachment: downloads bytes directly
  — If Gmail "Added to Drive" (large files): downloads from your personal Drive
  — Uploads the video file to the correct family subfolder in Google Drive
      ↓
[Google Drive] — FamilyReunionVideos/<FamilyBranch>/
      ↓
[videos-sync] (every 15 min, 5 minutes after videos-upload-sync, k3s cluster on the video server)
  — Scans Google Drive for new/changed video files
  — Downloads each new video
  — Runs ffmpeg to split it into 6-second .ts chunks + a playlist.m3u8 index
  — Extracts a thumbnail image (frame at 5 seconds)
  — Stores chunks and thumbnail on a persistent USB drive (PersistentVolume)
  — Writes metadata (title, family branch, duration, resolution, paths) to the reunion database on the main server
      ↓
[videos-api] (always running, reunion namespace on the main server)
  — Serves the playlist and video chunks to the browser on demand
  — All URLs are protected with short-lived JWT tokens
  — Envoy Gateway on the main server sends /reunion/api/videos to it
      ↓
[Browser] — hls.js loads the playlist, requests chunks as you watch
```

### Why a separate cluster?

Converting video (ffmpeg) is resource-intensive. Running it on the same Kind cluster as the reunion website would risk destabilizing the main site, so a k3s cluster on the video server does it. The web service and the videos table are on the main server with everything else (#1052).

### Storage infrastructure

Video chunks and thumbnails are stored on a USB drive attached to the video server, mounted at `/mnt/usb`. A `hostPath` Kubernetes **PersistentVolume** exposes it to `videos-sync` at `/data/videos`. If the converted files are lost, `videos-sync` makes them again from Google Drive.

The drive is also shared over NFS, read-only and only with the main server (`scripts/setup-videos-nfs.sh`). `videos-api` reads the files from there. `videos-sync` reaches the `reunion` database through a forwarder on the main server (`scripts/setup-postgres-forwarder.sh`), with a login that can use only the videos table.

### Sending a video

1. Send an email to the reunion email address
2. Set the subject line to the exact family folder name (e.g. `StellaGoodman`, `MalGoodman`)
3. Attach the video file
4. Within 15 minutes `videos-upload-sync` copies it to the correct Google Drive subfolder
5. About 5 minutes later `videos-sync` starts converting it, which takes roughly 10 minutes per minute of video. Then it appears on the Videos tab and the sender gets an email

> Note: Gmail automatically moves large video attachments to your personal Google Drive ("Added to Drive"). The pipeline handles this automatically — it detects the Drive link in the email body and downloads the file from there.

### Accessing the k3s video cluster

The converter runs on a k3s cluster on the video server. Access it via SSH:

```bash
ssh <user>@<video-server>

# All resources across all namespaces
sudo k3s kubectl get all -A

# Video services only
sudo k3s kubectl get all -n videos

# Pod logs
sudo k3s kubectl logs -n videos job/<job name from the list below> --tail=50

# CronJob / job status
sudo k3s kubectl get cronjobs -n videos
sudo k3s kubectl get jobs -n videos --sort-by=.metadata.creationTimestamp | tail -5
```

The web service and the table are on the main server:

```bash
kubectl logs -n reunion deployment/videos-api
kubectl exec -n reunion deploy/reunion-postgres -- sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -c "SELECT id, title, family_branch, synced_at FROM reunion_videos ORDER BY synced_at DESC LIMIT 10;"'
```

Don't apply manifests by hand. ArgoCD on the main cluster manages `k8s-videos/` (app `videos`, defined in `k8s/argocd-videos-app.yaml`), syncs it from `master`, and reverts manual changes. Change these files through the normal dev → master PR.

The two Secrets on this cluster aren't in git. To rebuild the cluster or recover them, see [Scenario C in the recovery runbook](docs/runbook-backup-recovery.md#7-scenario-c--rebuild-the-video-cluster-k3s-on-1921681176).

### Kubernetes manifests — videos cluster (k8s-videos/)

ArgoCD on the main cluster applies these manifests to the k3s video cluster.

| File | Purpose |
| --- | --- |
| `k8s-videos/namespace.yaml` | `videos` namespace |
| `k8s-videos/videos-pv.yaml` | PersistentVolume backed by the USB drive on the video server (`hostPath: /mnt/usb`) |
| `k8s-videos/videos-pvc.yaml` | PersistentVolumeClaim for video file storage |
| `k8s-videos/postgres.yaml` | The old video database. Unused; removed in step 9 of #1052 |
| `k8s-videos/postgres-schema-configmap.yaml` | Schema for the old video database. Unused |
| `k8s-videos/videos-api.yaml` | The old copy of videos-api (NodePort 30080). Unused; removed in step 9 of #1052 |
| `k8s-videos/videos-sync-cronjob.yaml` | CronJob: Drive scan every 15 min + ffmpeg transcode |

### Kubernetes manifests — main cluster (k8s/)

| File | Purpose |
| --- | --- |
| `k8s/videos-proxy.yaml` | Route from `/reunion/api/videos` to `videos-api` |
| `k8s/videos-upload-sync-cronjob.yaml` | CronJob: every 15 min, Gmail → Google Drive upload |

### Database table: `reunion_videos`

| Column | Type | Description |
| --- | --- | --- |
| `id` | `TEXT` (PK) | Google Drive file ID |
| `filename` | `TEXT NOT NULL` | Original filename |
| `title` | `TEXT` | Human-readable title |
| `description` | `TEXT` | Caption or story |
| `family_branch` | `TEXT` | Top-level Drive folder name (e.g. `StellaGoodman`) |
| `folder_path` | `TEXT` | Full subfolder path in Drive |
| `hls_path` | `TEXT` | Relative path to `playlist.m3u8` on the PersistentVolume |
| `thumbnail_path` | `TEXT` | Relative path to `thumbnail.jpg` on the PersistentVolume |
| `duration_seconds` | `INTEGER` | Video length in seconds |
| `resolution` | `TEXT` | e.g. `1920x1080` |
| `file_size_bytes` | `BIGINT` | Original file size |
| `drive_modified_time` | `TIMESTAMPTZ` | Drive modification timestamp (used to detect changes) |
| `synced_at` | `TIMESTAMPTZ` | When the row was last processed by videos-sync |
| `created_at` | `TIMESTAMPTZ` | When the row was first inserted |
| `sent_by` | `TEXT` | Email address of the person who emailed the video. Captured by `videos-upload-sync` from the Gmail `From` header and stored as `properties.sentBy` on the Drive file. Written to this column by `videos-sync` on first transcode. A notification email is sent to this address when the video is ready to view, but only if it was added to Drive in the last 2 days and the table wasn't empty, so a lost table can't email everyone. |

### Deploy workflow — videos services

All three build on `ubuntu-latest`. videos-sync deploys via a self-hosted runner on the video server (label: `videos-cluster`). Videos API and videos-upload-sync follow the standard ArgoCD deploy flow. Until the move in #1052 is finished, the Videos API workflow updates the image tag in both `k8s/videos-api.yaml` and `k8s-videos/videos-api.yaml`, and ArgoCD deploys both.

| Workflow | Trigger path | Build runner | Deploy runner |
| --- | --- | --- | --- |
| `videos-api.yml` | `videos-api/**` | ubuntu-latest | ArgoCD (via k8s yaml update) |
| `videos-sync.yml` | `videos-sync/**` | ubuntu-latest | self-hosted (videos-cluster) |
| `videos-upload-sync.yml` | `videos-upload-sync/**` | ubuntu-latest | ArgoCD (via k8s yaml update) |

## Memory Book Tab

The Memory Book tab lets family members record and share spoken memories honoring one another, organized by family branch. Memories are stored with their audio, AI-generated transcripts, and synthesized narrator voices so they can be heard or read.

### Memory creation flow

1. A family member clicks **Add My Memory**, selects the honoree and family branch, and records their story in the browser (audio is uploaded via `POST /memories/:id/audio`, 8 MB max).
2. The API sends the audio to **OpenAI Whisper** (`whisper-1`) for transcription (`POST /memories/:id/transcribe`). The transcript is saved back to Postgres.
3. **GPT-4o-mini** reads the transcript and suggests a short title (`POST /memories/:id/generate-title`). The contributor can accept or edit both the title and transcript.
4. Optionally, the contributor picks a TTS voice and the API uses **OpenAI TTS** (`tts-1`) to re-read the transcript in that voice (`POST /memories/:id/tts`).
5. On publish (`POST /memories/:id/publish`), the API generates a narrator intro — "This is [name]'s memory of [honoree]" — in the `nova` voice and marks the memory as published.
6. Published memories are listed on the tab by family branch. Playback sequences: narrator intro → original recorded audio (or TTS substitution) → transcript available as text.

A single cached intro audio explains how the memory book works (`GET /intro-audio`), generated once and stored in Postgres.

### API routes

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/memories` | List published memories (optional `?branch=` filter) |
| `POST` | `/memories` | Create a draft memory |
| `GET` | `/memories/:id` | Get memory metadata and transcript |
| `PUT` | `/memories/:id` | Update title, transcript, or TTS voice |
| `DELETE` | `/memories/:id` | Delete memory (owner or admin) |
| `POST` | `/memories/:id/audio` | Upload recorded audio |
| `GET` | `/memories/:id/audio` | Stream original recorded audio |
| `POST` | `/memories/:id/transcribe` | Transcribe audio with Whisper |
| `POST` | `/memories/:id/generate-title` | Generate AI title from transcript |
| `POST` | `/memories/:id/tts` | Generate TTS voice substitution audio |
| `GET` | `/memories/:id/tts-audio` | Stream TTS audio |
| `POST` | `/memories/:id/publish` | Publish memory (generates narrator intro) |
| `GET` | `/memories/:id/narrator-audio` | Stream narrator intro audio |
| `GET` | `/intro-audio` | Stream cached memory book intro audio |

### Database tables

**`memory_book_memories`**

| Column | Type | Description |
| --- | --- | --- |
| `id` | `UUID NOT NULL DEFAULT gen_random_uuid()` (PK) | Auto-generated |
| `contributor_name` | `TEXT NOT NULL` | Name from Keycloak token |
| `contributor_email` | `TEXT NOT NULL` | Email from Keycloak token |
| `contributor_branch` | `TEXT NOT NULL` (CHECK) | Family branch of the contributor |
| `honoree_name` | `TEXT NOT NULL` | Name of the person being honored |
| `honoree_branch` | `TEXT NOT NULL` (CHECK) | Family branch of the honoree |
| `title` | `TEXT` | Memory title (editable, AI-suggested) |
| `transcript` | `TEXT` | Whisper-generated transcript (editable) |
| `audio_data` | `BYTEA` | Original recorded audio |
| `audio_mime_type` | `TEXT DEFAULT 'audio/webm'` | MIME type of recorded audio |
| `tts_voice` | `TEXT` | Selected TTS voice (e.g. `nova`, `alloy`) |
| `tts_audio_data` | `BYTEA` | TTS-synthesized audio |
| `narrator_audio_data` | `BYTEA` | Narrator intro audio (generated on publish) |
| `status` | `TEXT NOT NULL DEFAULT 'draft'` | `draft` or `published` |
| `created_at` | `TIMESTAMP DEFAULT NOW()` | Creation timestamp |
| `updated_at` | `TIMESTAMP DEFAULT NOW()` | Last update timestamp |

Both `contributor_branch` and `honoree_branch` are enforced by a `CHECK` constraint to the valid family branches listed below.

**`memory_book_config`**

| Column | Type | Description |
| --- | --- | --- |
| `key` | `TEXT` (PK) | Config key (e.g. `intro_audio`) |
| `value_bytes` | `BYTEA` | Binary value (e.g. cached TTS audio) |
| `value_text` | `TEXT` | Text value (reserved) |
| `updated_at` | `TIMESTAMP DEFAULT NOW()` | Last update timestamp |

### Valid family branches

`CharlieGoodman`, `ClydeGoodman`, `CorneliusGoodman`, `JamesGoodman`, `LeeAllenGoodman`, `MalGoodman`, `MaryAliceGoodman`, `PaulGoodman`, `RosaJaneGoodman`, `StellaGoodman`, `WillieGoodman`

## Survey Tab

The Family Reunion Survey tab collects feedback on the reunion via nine multiple-choice questions (overall experience, location, timing, food, activities, communication, cost, accommodations, future attendance) plus an optional free-text suggestions field. A separate Survey Results tab, restricted to the `admin` role, shows response tallies and the collected suggestions.

The survey can also be filled out **without logging in** — the site is reachable at `https://goodmanreunion.duckdns.org/reunion?publicSurvey=1`, which renders `PublicSurveyPage` directly, bypassing the Keycloak login gate, for sharing with visitors who don't have (or don't want) an account.

### How it works

1. Logged-in users open the **Family Reunion Survey** tab (`SurveyTab.tsx`); unauthenticated visitors reach the same question set via `?publicSurvey=1` (`PublicSurveyPage.tsx`), which posts straight to the public endpoint with no bearer token.
2. Authenticated submissions go to `POST /reunion/api/survey` (Keycloak bearer token required) and are upserted keyed by the user's Keycloak `sub`, so resubmitting updates the same row.
3. Anonymous submissions go to `POST /reunion/api/survey/public` (no auth) and always insert a new row keyed by a generated `anon-<uuid>`, so each public submission is independent.
4. `GET /reunion/api/survey/mine` (authenticated) returns the signed-in user's own saved response, if any, so the tab can pre-fill previous answers.
5. `GET /reunion/api/survey/results` (authenticated, `admin` role required) returns total response count, a tally of each choice field, and the list of free-text suggestions, for the Survey Results tab.

### API routes

| Method | Path | Auth | Description |
| --- | --- | --- | --- |
| `POST` | `/survey` | Keycloak bearer token | Save/update the signed-in user's response (upsert on `user_sub`) |
| `POST` | `/survey/public` | None | Save an anonymous response (always inserts) |
| `GET` | `/survey/mine` | Keycloak bearer token | Get the signed-in user's saved response |
| `GET` | `/survey/results` | Keycloak bearer token + `admin` role | Get response tallies and suggestions |

### Kubernetes manifests

| File | Purpose |
| --- | --- |
| `k8s/survey-api.yaml` | Deployment, Service, and HTTPRoute for the survey-api (`/reunion/api/survey` → `/survey`) |
| `k8s/postgres-schema-configmap.yaml` | Defines the `reunion_survey_responses` table schema |

### Database table: `reunion_survey_responses`

| Column | Type | Description |
| --- | --- | --- |
| `user_sub` | `TEXT` (PK) | Keycloak `sub` claim, or a generated `anon-<uuid>` for public submissions |
| `user_email` | `TEXT` | Email from the Keycloak token; `NULL` for public submissions |
| `overall_experience` | `TEXT NOT NULL` | One of: Excellent, Good, Fair, Poor |
| `location_satisfaction` | `TEXT NOT NULL` | One of: Very Satisfied, Satisfied, Neutral, Dissatisfied |
| `date_timing` | `TEXT NOT NULL` | One of: Very Convenient, Convenient, Somewhat Inconvenient, Very Inconvenient |
| `food_catering` | `TEXT NOT NULL` | One of: Excellent, Good, Fair, Poor |
| `activities_entertainment` | `TEXT NOT NULL` | One of: Strongly Agree, Agree, Neutral, Disagree |
| `communication` | `TEXT NOT NULL` | One of: Yes plenty, Somewhat, Not enough, No communication received |
| `cost_value` | `TEXT NOT NULL` | One of: Definitely/Mostly/Somewhat Worth It, Not Worth It |
| `accommodations` | `TEXT NOT NULL` | One of: Very Adequate, Adequate, Barely Adequate, Inadequate, N/A – I live locally |
| `future_attendance` | `TEXT NOT NULL` | One of: Definitely/Likely Attending, Unsure, Unlikely to Attend |
| `suggestions` | `TEXT` | Optional free text, max 2 000 chars |
| `submitted_at` | `TIMESTAMPTZ NOT NULL DEFAULT NOW()` | Set on every insert/update |

## Family Tree Tab (Gramps Web)

The Family Tree tab is a self-hosted [Gramps Web](https://www.grampsweb.org/) genealogy application, deployed as its own ArgoCD-managed app (separate from `reunion-web`) and reached at `https://goodmanreunion.duckdns.org/gramps/`. It lets family members browse, search, and edit the Goodman family genealogy — ancestor charts, descendant trees, relationship graphs, and individual person records. Login uses the same Keycloak instance (`master` realm) as the rest of the site, so no separate account is needed. See [docs/gramps-web.md](docs/gramps-web.md) for the Kubernetes deployment details (ingress, secrets, Keycloak client setup).

### How Gramps' data model works

Gramps stores genealogy data as two linked object types:

- **Person** — one record per individual (name, gender, birth/death events, attributes). A person by itself has no relationships to anyone else.
- **Family** — represents a couple/partnership: a father, a mother (either can be left empty if unknown), and a list of children. Relationships only exist through Family objects — adding a Person on its own never creates a parent/child or spousal link.

Each person can be linked to:

- One or more families **as a parent** (their own partnerships)
- One or more families **as a child** — normally just one, but a person can end up with more than one (adoption, remarriage, or duplicate/incorrect data entry)

**Gotcha:** if a person has more than one "parent family" entry, the Ancestor Tree, Descendant Tree, and Relationship Graph views only follow the **first** one. A leftover second parent-family link — especially an empty stub with no father, mother, or other children — is a common cause of someone showing up disconnected/floating in a chart even though their own person page looks correct. Check for (and remove) duplicate parent-family entries before assuming a chart is buggy.

### Adding a new family member

1. Open the person you want to attach the new relative to.
2. **To add a spouse:** click **Add Spouse** on that person's card — this creates a new Family with the two of them as parents.
3. **To add a child:** open the couple's Family page and use **Add Child** — either create a brand-new person or link an existing one. This adds the child to that Family's child list and, at the same time, adds the family to the child's own list of parent families.
4. **To add parents for someone who doesn't have any yet:** from their person page, use the add-father/add-mother option — this creates a new parent Family for them.

The UI keeps both sides of a relationship in sync automatically. Direct edits against the Gramps Web REST API (occasionally used for bulk fixes) don't do this for free — a Family's child list and each child's parent-family list, or a parent's own family list and the Family's father/mother handles, have to be updated together by hand.

### Chart generation depth

Each chart view (Ancestor Tree, Descendant Tree, Hourglass Graph, Relationship Graph, Fan Chart) has its own hardcoded default for how many generations it renders, baked into the frontend's minified JS and patched at container startup in `k8s/gramps-app.yaml` (search for `nAnc`). If a chart looks like it's cutting off a real relationship, check the generation-depth setting (gear icon in the chart toolbar) before assuming the underlying data is wrong.

## Registration Welcome Email (Kafka Pipeline)

**Status:** Live — verified end-to-end. See [issue #199](https://github.com/rawhideron/goodman_reunion/issues/199) (closed), `docs/superpowers/specs/2026-06-24-kafka-greeting-pipeline-design.md`, and `docs/superpowers/plans/2026-06-24-kafka-greeting-pipeline.md` for the full design and task-by-task rollout history.

When someone registers on the site, Keycloak publishes a `REGISTER` event to Kafka instead of sending mail itself. A dedicated consumer reads the event and sends the welcome email — this decouples Keycloak from mail-sending logic and keeps the SMTP credential usage in one place.

### How it works

1. A user registers via the Keycloak-hosted registration form (`master` realm).
2. Keycloak fires a `REGISTER` event internally.
3. The `keycloak-kafka` SPI — baked into a custom Keycloak image (`keycloak-image/`) so the JAR never needs to be fetched at pod startup — acts as the **producer**: it serializes the event to JSON and publishes it to the `user-registration` Kafka topic.
4. A single-node Kafka broker (official `apache/kafka` image, KRaft mode, `reunion` namespace) holds the topic. The topic has 1 partition — registration volume is low and message ordering across users doesn't matter.
5. `greeting-consumer` (Node.js, `kafkajs`) is the **consumer** — it polls the topic, pulls `username`/`email` out of the event, and sends a welcome email via Gmail SMTP using the same App Password Keycloak already uses for verification emails.

### Diagram

```mermaid
flowchart LR
  producer["Keycloak\nkeycloak-kafka SPI\n(Producer)"]
  topic[("Kafka Broker\ntopic: user-registration\npartition 0")]
  consumer["greeting-consumer\nconsumer group: greeting-consumer\n(Consumer)"]
  gmail["Gmail SMTP\nreunion mailbox"]

  producer -->|REGISTER event JSON| topic
  topic -->|poll| consumer
  consumer -->|sendMail| gmail
```

### Kubernetes manifests

| File | Purpose |
| --- | --- |
| `k8s/kafka-app.yaml` | ArgoCD Application that syncs `k8s-kafka/` |
| `k8s-kafka/kafka.yaml` | `apache/kafka` StatefulSet (single combined controller+broker node) and the `kafka` Service |
| `keycloak-image/Dockerfile` | Custom Keycloak image with the `keycloak-kafka` SPI JAR baked in at build time |
| `k8s/keycloak-app.yaml` | Points `image.repository`/`image.tag` at the custom image; sets the `KAFKA_*` env vars the SPI reads |
| `greeting-consumer/` | Node.js Kafka consumer that formats and sends the welcome email |
| `k8s/greeting-consumer.yaml` | Deployment for the consumer (no Service/Ingress — it has no inbound traffic) |
| `k8s/sealed/greeting-smtp-secret.yaml` | SealedSecret — reuses the existing Gmail App Password from `keycloak-smtp-secret` |

## TLS (Let's Encrypt via cert-manager)

cert-manager is ArgoCD-managed (`k8s/cert-manager-app.yaml`, with Gateway API support enabled). `k8s-envoy-230/certificates.yaml` requests one certificate per hostname in `envoy-gateway-system`, and the `reunion-letsencrypt` ClusterIssuer (`k8s/cert-manager-issuer.yaml`) solves HTTP-01 through Envoy Gateway's `http` listener. Check them with `kubectl get certificate -n envoy-gateway-system`.

## Keycloak

Keycloak is ArgoCD-managed: the `keycloakx` chart with inline values in `k8s/keycloak-app.yaml` (base path `/keycloak`, hostname and proxy settings). Its route is `k8s/keycloak-httproute.yaml`. Change those files and let ArgoCD sync; don't `helm upgrade` by hand.

Its database isn't part of the chart. To rebuild it, see `docs/runbook-backup-recovery.md`, section 6.

## Vulnerability Scanning (Trivy Operator)

[Trivy](https://trivy.dev) is Aqua Security's open-source security scanner. The **Trivy Operator** runs it inside Kubernetes: it watches every workload in the cluster and scans it automatically, then stores the results as Kubernetes objects you can read with `kubectl`. It runs on the main cluster and one other cluster, installed from Aqua's `trivy-operator` Helm chart by ArgoCD (`k8s/trivy-operator-app.yaml`, `k8s/trivy-operator-178-app.yaml`, namespace `trivy-system`).

OWASP Dependency-Check in CI checks a service's npm dependencies before it's built. Trivy checks what's actually running, including images this repo doesn't build (Keycloak, Kafka, Jenkins, ArgoCD and so on).

### What it scans

| Report (`kubectl get <kind> -A`) | What it checks | Rescanned |
| --- | --- | --- |
| `vulnerabilityreports` | Known CVEs in each container image's OS packages and libraries | When the workload changes, and every 24h |
| `configauditreports` | Risky Kubernetes settings (running as root, no resource limits, privileged containers) | When the workload changes |
| `exposedsecretreports` | Passwords, keys and tokens baked into container images | With the vulnerability scan |
| `rbacassessmentreports` | Roles and ClusterRoles that grant too much | When the role changes |
| `infraassessmentreports`, `clusterinfraassessmentreports` | Control-plane and node settings, checked against the CIS Kubernetes Benchmark | When the operator starts or a node changes |
| `clustercompliancereports` | Summaries against compliance standards (CIS, NSA, Pod Security Standards) | Every 6h |

There's no UI. To see findings:

```bash
kubectl get vulnerabilityreports -A                          # CRITICAL/HIGH/... counts per container
kubectl get vulnerabilityreport -n <ns> <name> -o yaml       # each CVE, its package, and the fixed version
kubectl get configauditreports -A
```

### How it's set up

Both hosts use the same settings, chosen because memory is tight on both:

- **Built-in Trivy server.** One `trivy-server-0` pod (5Gi volume) holds the vulnerability database, and each short-lived scan job asks it for matches. Without it, every scan downloads the database again, and pods with more than one container fail to scan because their containers fight over one database lock.
- **One scan at a time** (`scanJobsConcurrentLimit: 1`). Each scan job may use up to 1Gi of memory, because it still unpacks the image itself.
- **Only fixable CVEs** (`ignoreUnfixed: true`). Each report is one Kubernetes object and has to stay under the API server's 2 MiB limit for writes to etcd. Leaving out CVEs with no fix yet keeps reports small, and keeps the ones you can act on.
- **No SBOMs**, the full per-image package lists (`sbomGenerationEnabled: false`), because they're large and live in etcd.
- **`ghcr.io/gramps-project/grampsweb` isn't scanned**: its report is too big to store even with only fixable CVEs.
- Node checks also run on the control-plane node.

### Known gaps and troubleshooting

- **The Keycloak database pod can't be scanned.** Its image, `bitnami/postgresql:17.4.0-debian-12-r4`, no longer exists on Docker Hub, and Trivy pulls images from the registry.
- **Failed scans don't always retry.** If a workload has no report and no scan job is running in `trivy-system`, delete its report (`kubectl delete vulnerabilityreport -n <ns> <name>`), or delete the operator pod, and the operator will scan again.
- Scan errors are in the operator log: `kubectl logs -n trivy-system deploy/trivy-operator | grep '"level":"error"'`. `OOMKilled` means a scan job needs more memory. `Request entity too large` or `ResourceExhausted` means the report is too big to store.

## Frontend (React)

- Source lives in `web/` and builds to a static site served by nginx.
- Runtime config is injected via `public/config/config.template.js` and environment variables in `k8s/reunion-web.yaml`.
- Keycloak settings required:
  - `KEYCLOAK_URL` (public Keycloak URL reachable by browsers)
  - `KEYCLOAK_REALM`
  - `KEYCLOAK_CLIENT_ID`

## Content & Pages

- Home: Banner image from past reunions, family quotes, quick navigation to sections, and a countdown or welcome message.
- Static content: Event details and core information.
- Dynamic content: RSVP updates and recent photos.

## Integrations

- Keycloak (OpenID Connect)
- Google Drive
- Weather service/widget
