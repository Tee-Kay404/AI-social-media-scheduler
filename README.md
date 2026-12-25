<div align="center">
  <a href="https://postly.ai">
    <img src="app/assets/images/logo/app_logo_with_app_name.png" alt="Postly Logo" width="260" />
  </a>

  # AI Social Media Scheduler — Postly Monoreposssssss

  **Create. Share. Earn. Grow.**  
  An enterprise-grade, AI-powered multi-channel social media scheduling, publishing, and workspace collaboration platform built with **Flutter**, **Dart**, **Serverpod**, **MongoDB**, **Redis**, and **Kubernetes**.

  🌐 **Live Platform Reference:** [**https://postly.ai**](https://postly.ai)

  [![Live Platform](https://img.shields.io/badge/Live_Platform-postly.ai-1E6BFF?style=for-the-badge&logo=googlechrome&logoColor=white)](https://postly.ai)
  [![Flutter](https://img.shields.io/badge/Flutter-Cross--Platform_(Web_%7C_iOS_%7C_Android_%7C_Desktop)-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev)
  [![Serverpod](https://img.shields.io/badge/Backend-Serverpod_&_Dart_Shelf-0175C2?style=for-the-badge&logo=dart&logoColor=white)](https://serverpod.dev)
  [![Kubernetes](https://img.shields.io/badge/Infrastructure-Docker_&_Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)](https://kubernetes.io)
</div>

---

## 📌 Project Overview & Reference

This repository showcases the full-stack **Dart & Flutter Monorepo Architecture** behind [**Postly (postly.ai)**](https://postly.ai) — an AI-driven social media management and automation platform designed for creators, agencies, and enterprise marketing teams to plan, approve, schedule, and publish content at scale across 15+ social networks from a unified dashboard.

> **Confidentiality & IP Notice:** To protect proprietary company intellectual property, business logic, credentials, and signing keys, implementation code inside source files has been replaced with confidentiality notices. The **complete monorepo directory structure, package boundaries, feature modules, social integration layers, and infrastructure layout (`1,090+` files)** are preserved to demonstrate architectural design and engineering contributions.
>
> 🔗 **Official Product Website:** [**https://postly.ai**](https://postly.ai)

---

## 🌐 Supported Social Networks & Publishing Integrations

<p align="center">
  <img src="app/assets/images/svg/logos/telegram.svg" width="38" alt="Telegram" title="Telegram Bot & Channels" />&nbsp;&nbsp;
  <img src="app/assets/images/svg/logos/instagram.svg" width="38" alt="Instagram" title="Instagram Reels, Stories & Carousels" />&nbsp;&nbsp;
  <img src="app/assets/images/svg/logos/facebook_light.svg" width="38" alt="Facebook" title="Facebook Pages & Groups" />&nbsp;&nbsp;
  <img src="app/assets/images/svg/logos/threads_dark.svg" width="38" alt="Threads" title="Meta Threads" />&nbsp;&nbsp;
  <img src="app/assets/images/svg/logos/x_dark.svg" width="38" alt="X (Twitter)" title="X / Twitter" />&nbsp;&nbsp;
  <img src="app/assets/images/svg/logos/tiktok.svg" width="38" alt="TikTok" title="TikTok Video Publishing" />&nbsp;&nbsp;
  <img src="app/assets/images/svg/logos/pinterest_light.svg" width="38" alt="Pinterest" title="Pinterest Boards & Pins" />&nbsp;&nbsp;
  <img src="app/assets/images/svg/logos/reddit.svg" width="38" alt="Reddit" title="Reddit Communities" />&nbsp;&nbsp;
  <img src="app/assets/images/svg/logos/bluesky.svg" width="38" alt="Bluesky" title="Bluesky AT Protocol" />&nbsp;&nbsp;
  <img src="app/assets/images/svg/logos/google_my_business.svg" width="38" alt="Google Business Profile" title="Google Business Profile" />&nbsp;&nbsp;
  <img src="app/assets/images/svg/logos/blogger.svg" width="38" alt="Blogger" title="Google Blogger" />&nbsp;&nbsp;
  <img src="app/assets/images/svg/logos/wordpress.svg" width="38" alt="WordPress" title="WordPress Sites" />&nbsp;&nbsp;
  <img src="app/assets/images/svg/logos/rss_feed.svg" width="38" alt="RSS" title="Automated RSS Feeds" />
</p>

| Platform Category | Integrated Channels & Capabilities |
| :--- | :--- |
| **Short-Form & Video** | **TikTok**, **YouTube** (Videos & Shorts), **Instagram** (Reels, Stories, Carousels, Feed) |
| **Microblogging & Threads** | **X (Twitter)**, **Meta Threads**, **Bluesky** (AT Protocol), **Reddit** |
| **Professional & Social** | **LinkedIn** (Personal Profiles & Company Pages), **Facebook** (Pages), **Pinterest** (Pins & Boards) |
| **Messaging & Communities** | **Telegram Bot Integration** (Automated Channel & Group Broadcasting, Webhook Verification) |
| **Local & Blog Publishing** | **Google Business Profile**, **Google Blogger**, **WordPress**, **RSS Feed Auto-Publishing** |

---

## 🏗️ Monorepo Architecture

The project is architected as a **100% full-stack Dart monorepo**, enabling end-to-end type safety, shared data transfer objects (DTOs), unified validation rules, and zero-friction serialization between the Flutter clients, the Serverpod RPC backend, and the public REST API server.

```mermaid
flowchart TD
    subgraph Clients["Cross-Platform Clients & Public API Consumers"]
        FlutterApp["📱💻 app (Flutter Web, iOS, Android, macOS, Windows, Linux)"]
        ExternalAPI["🔌 External API Integrations & Webhooks"]
    end

    subgraph SharedLayer["Shared Domain & Client SDK"]
        AppClient["📦 app_client (Generated Serverpod RPC Client)"]
        AppShared["📦 app_shared (Models, Freezed DTOs, Permissions, Pricing, Caching)"]
    end

    subgraph BackendServices["Dart Backend Microservices"]
        AppServer["⚙️ app_server (Serverpod RPC Backend, Cron Scheduler & Social Dispatchers)"]
        PublicServer["🌐 public_server (Dart Shelf Public API Server for API Customers)"]
    end

    subgraph DataAndInfra["Data Stores & Cloud Infrastructure"]
        Mongo[("🍃 MongoDB Atlas")]
        Redis[("⚡ Redis Cache & Distributed Locks")]
        Firebase["🔥 Firebase Auth & Cloud Storage"]
        SocialAPIs["🌍 15+ Social Network OAuth2 & Publishing APIs"]
    end

    FlutterApp --> AppClient
    FlutterApp --> AppShared
    AppClient --> AppServer
    ExternalAPI --> PublicServer
    AppServer --> AppShared
    PublicServer --> AppShared
    AppServer --> Mongo
    AppServer --> Redis
    AppServer --> Firebase
    AppServer --> SocialAPIs
    PublicServer --> Mongo
    PublicServer --> Redis
```

---

## 📂 Repository Directory Structure

```text
├── app/                                  # Main Cross-Platform Flutter Application (Web, Mobile, Desktop)
│   ├── assets/
│   │   ├── images/                       # Brand logos, onboarding illustrations & 15+ social SVG icons
│   │   └── lang/                         # 43 locale translation dictionaries (ar, de, en, es, fr, ja, zh, etc.)
│   ├── lib/
│   │   ├── beans/                        # UI view models & composite state objects
│   │   ├── database/                     # Client-side IndexedDB / local caching layer
│   │   ├── layouts/                      # Adaptive responsive layouts (Desktop split-view, Tablet, Mobile)
│   │   ├── pages/
│   │   │   ├── account/                  # User profile, security, active sessions & billing cards
│   │   │   ├── analytics/                # Cross-channel engagement charts & post performance metrics
│   │   │   ├── auth/                     # Password, Passwordless OTP, 2FA & OAuth2 social login flows
│   │   │   ├── calendar/                 # Interactive visual content calendar (Syncfusion Calendar)
│   │   │   ├── home/                     # Workspace dashboard, quick actions & navigation sidebar
│   │   │   ├── marketing/                # Campaigns, referral & growth tools
│   │   │   ├── media_library/            # Cloud media asset manager, video player & image editor
│   │   │   ├── notifications/            # Real-time in-app activity & approval alerts
│   │   │   ├── organization/             # Multi-organization hierarchy & seat management
│   │   │   ├── posts/                    # Published, queued, failed & draft post management
│   │   │   ├── publishing/
│   │   │   │   ├── bulk/                 # CSV bulk post importer & batch scheduler
│   │   │   │   ├── new_poll/ & poll_editor/ # Multi-platform interactive poll composer
│   │   │   │   ├── new_post/ & post_editor/ # Rich-text (Quill) post composer with AI captioning
│   │   │   │   ├── platform_post_settings/  # Per-network overrides (first comment, visibility, tags)
│   │   │   │   ├── previews/             # Live pixel-accurate post previews per social network
│   │   │   │   └── schedules/            # Recurring time-slot queues & timezone scheduling
│   │   │   ├── settings/ & workspace/    # Team members, RBAC permissions & approval workflows
│   │   │   ├── social_accounts/          # OAuth channel connection tiles, Channel Groups & Telegram Bot setup
│   │   │   └── streaming/                # Live streaming & broadcast configuration
│   │   ├── providers/ & state/           # Reactive state management (Provider)
│   │   ├── routes/                       # Declarative deep-linking & route guards (GoRouter)
│   │   ├── services/                     # Client API orchestrators & media upload pipelines
│   │   └── widgets/                      # Reusable design system components
│   └── tools/seo/                        # Static SEO page generator for web route indexing
│
├── app_server/                           # Core Backend Server (Serverpod 2.9 + Dart)
│   ├── bin/main.dart                     # Serverpod entrypoint
│   ├── lib/src/
│   │   ├── database/                     # MongoDB connection pool & schema migration helpers
│   │   ├── endpoints/                    # Modular RPC & Webhook Endpoints:
│   │   │   ├── account/ & authentication/# Session auth, 2FA (OTP), OAuth callbacks & account lifecycle
│   │   │   ├── billing/                  # Stripe subscriptions, extra seats, LTD codes & invoicing
│   │   │   ├── cslock/ & requestlimit/   # Distributed critical-section locking & rate limiting
│   │   │   ├── dashboard/ & posts/       # Analytics aggregation & post status querying
│   │   │   ├── email/                    # Transactional email dispatchers (35+ HTML email templates)
│   │   │   ├── files/                    # Cloud media upload & image processing endpoints
│   │   │   ├── invitations/ & workspace/ # Multi-tenant organization & workspace team collaboration
│   │   │   ├── labels/ & links/          # Campaign labeling & custom short-link tracking
│   │   │   ├── moderation/               # Multi-stage content approval & rejection workflows
│   │   │   ├── publishing/ & scheduling/ # Queue processor, recurring schedules & cron dispatchers
│   │   │   ├── socials/ & token/         # OAuth token vault, auto-refresh & channel connection state
│   │   │   └── verification/             # Custom domain & sender email verification
│   │   ├── socials/                      # Platform-Specific Publishing Adapters:
│   │   │   ├── bluesky/                  # Bluesky AT Protocol client
│   │   │   ├── google/                   # YouTube Data API, Google Business Profile & Blogger
│   │   │   ├── linkedin/                 # LinkedIn UGC & Organization API
│   │   │   ├── meta/                     # Facebook Graph API, Instagram Media API & Threads API
│   │   │   ├── pinterest/                # Pinterest v5 Boards & Pins API
│   │   │   ├── reddit/                   # Reddit OAuth2 & Subreddit submission adapter
│   │   │   ├── rss/                      # XML RSS/Atom feed parser & auto-poster
│   │   │   ├── telegram/                 # Telegram Bot API & webhook integration
│   │   │   ├── tiktok/                   # TikTok Content Posting API
│   │   │   ├── wordpress/                # WordPress REST API adapter
│   │   │   └── x/                        # X (Twitter) v2 OAuth2 & media chunked upload adapter
│   │   └── web/                          # Custom web routes & Telegram login templates
│   └── web/static/emails/                # 35+ transactional HTML email templates (trials, approvals, billing)
│
├── app_shared/                           # Shared Domain Package (Pure Dart)
│   └── lib/src/
│       ├── auth/ & constants/            # Shared permission matrices (`member_permissions.dart`)
│       ├── caching/                      # Redis & in-memory caching abstractions (`memcache.dart`)
│       ├── dtos/ & models/               # Freezed, JSON-serializable & MongoDB document models
│       ├── pricing/                      # Plan tiers, quotas & feature entitlement definitions
│       └── services/ & utils/            # Cron scheduling utilities, timezone helpers & cryptography
│
├── app_client/                           # Generated Serverpod Client SDK for Flutter
│
├── public_server/                        # Public REST API Server for External Customers (Dart Shelf)
│   └── lib/src/controllers/              # Public API controllers, rate-limiting & OpenAPI spec
│
├── Dockerfiles/                          # Multi-stage production & staging Dockerfiles (Web, Server, Public API)
├── k8s/                                  # Kubernetes manifests (Deployments, HPA autoscalers, HTTPRoutes, ServiceMonitors)
└── scripts/                              # Automated CI/CD & zero-downtime rollout scripts
```

---

## ✨ Key Engineering Highlights

1. **Multi-Channel Publishing & OAuth2 Token Vault (`app_server/lib/src/socials/` & `endpoints/token/`):**
   - Engineered resilient platform adapters for **15+ social networks**, handling platform-specific media constraints (chunked video uploads, aspect-ratio validation, carousel containers, thread chaining, and first-comment scheduling).
   - Implemented **Telegram Bot Integration** (`app/lib/pages/social_accounts/telegram/` & `app_server/lib/src/socials/telegram/`), enabling users to connect Telegram channels/groups via bot tokens and verify chat administration seamlessly.
   - Built an automated OAuth2 token lifecycle service with proactive token refresh, encrypted storage, and automatic disconnection notifications.

2. **Distributed Scheduling & Concurrency Control (`endpoints/scheduling/`, `cslock/`, `Redis`):**
   - Designed a distributed lock mechanism (`cslock`) backed by **Redis** to ensure idempotent post execution across horizontally scaled Kubernetes pods (`hpa.yaml`) without duplicate publishing.
   - Supports one-time scheduled posts, recurring evergreen queues, CSV bulk imports (`publishing/bulk/`), and timezone-aware publishing slots.

3. **Multi-Tenant Organizations, Workspaces & Approval Workflows (`workspace/`, `moderation/`):**
   - Hierarchical **Organization → Workspace → Channel Group** architecture with granular Role-Based Access Control (`member_permissions.dart`).
   - Built-in multi-step content moderation and approval pipelines (`pending_approval`, `approved`, `rejected`) with automated email notifications.

4. **Cross-Platform Flutter UI with Live Network Previews (`app/lib/pages/publishing/`):**
   - Rich-text post composer powered by `flutter_quill`, emoji pickers, hashtag autocomplete, and interactive poll builders.
   - Real-time, pixel-accurate platform previews (`publishing/previews/`) showing exactly how a post will render on Instagram, X, LinkedIn, TikTok, Facebook, Threads, Telegram, and Pinterest before publishing.
   - Full localization support across **43 languages** (`easy_localization`) and interactive visual analytics (`syncfusion_flutter_charts` & `syncfusion_flutter_calendar`).

5. **Cloud-Native Kubernetes Infrastructure (`k8s/` & `Dockerfiles/`):**
   - Production Kubernetes manifests featuring **HorizontalPodAutoscalers (`hpa.yaml`)**, Gateway API **HTTPRoutes (`httproute.yaml`)**, and Prometheus **ServiceMonitors (`servicemonitor.yaml`)** across `server`, `public-server`, and `web` workloads.

---

## 🛠️ Technology Stack

| Layer | Technologies Used |
| :--- | :--- |
| **Frontend (Web, Mobile, Desktop)** | Flutter (`SDK ^3.7.0`), Provider, GoRouter, Flutter Quill, Syncfusion Charts & Calendar, Easy Localization (43 locales), IndexedDB |
| **Core RPC Backend (`app_server`)** | Dart, Serverpod `2.9.1`, Dio, OAuth2, Google APIs, Bluesky AT Protocol, Freezed, JSON Serializable, OTP (2FA) |
| **Public API Server (`public_server`)** | Dart Shelf (`shelf`, `shelf_router`, `shelf_multipart`), OpenAPI, JWT (`dart_jsonwebtoken`, `jose`) |
| **Databases & Caching** | MongoDB (`mongo_dart`, `mongo_document_annotation`), Redis (`redis ^4.0.0`), Firebase Auth & Cloud Storage |
| **DevOps & Infrastructure** | Docker, Kubernetes (Deployments, HPA, Gateway HTTPRoute, Prometheus ServiceMonitor), Nginx, GitHub Actions CI/CD |

---

## 🔗 Reference

- **Live Product:** [**https://postly.ai**](https://postly.ai)
