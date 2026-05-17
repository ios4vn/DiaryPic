# DiaryPic — Technology Stack Research

> Researched: 2026-05-17
> Focus: AI-powered social photo diary (Flutter + AI Vision + Cloud Backend)

---

## Recommended Stack

| Technology | Version | Purpose | Why |
|---|---|---|---|
| **Flutter** | 3.27+ (Dart 3.6+) | Cross-platform mobile + web | Single codebase, mature ecosystem, widget-based home screen widgets support |
| **Riverpod** | 3.x | State management | Compile-time safety, built-in offline persistence, lowest boilerplate of production-ready solutions. Better than BLoC for small-medium teams |
| **photo_manager** | 3.x | Local photo library access | Full album/asset enumeration, metadata access (EXIF, GPS, date), thumbnail generation. The only serious option for reading device photo library |
| **google_ml_kit** | latest | On-device image labeling | Free, offline, fast (~50ms/image). Handles basic tagging without network. Perfect for Tier 1 (Personal/offline-first) |
| **OpenAI GPT-4o-mini** | API | Cloud AI captioning & advanced tagging | Best quality/cost ratio for image understanding. $0.15/1M input tokens (images ~1K tokens each). ~$0.00015/photo |
| **Spring Boot** | 3.3+ (Java 21) | Backend API | Team expertise (UW/Collection stack), strong typing, proven at scale. Better for complex business logic than Node |
| **PostgreSQL** | 16+ | Primary database | JSONB for flexible metadata, full-text search for tags, PostGIS for location queries, proven reliability |
| **Redis** | 7+ | Caching & real-time | Session cache, feed caching, rate limiting, pub/sub for real-time notifications |
| **AWS S3** | - | Photo storage | Cheap, durable, CDN-ready via CloudFront. Lifecycle policies for tiered storage |
| **Firebase Cloud Messaging** | latest | Push notifications | Free, cross-platform, reliable. Industry standard for mobile push |
| **google_mobile_ads** | 5.x+ | Ad monetization (AdMob) | Official Google package, supports banner/interstitial/rewarded/native ads |
| **GitHub Actions + Codemagic** | - | CI/CD | GitHub Actions for tests/lint, Codemagic for iOS/Android signing & store deployment |
| **Kafka** | 3.x | Event streaming | Async photo processing pipeline, AI job queue. Team already uses MSK |

---

## Supporting Libraries

### Flutter Packages

| Package | Purpose | Confidence |
|---|---|---|
| `flutter_riverpod` / `riverpod_annotation` | State management + code generation | HIGH |
| `photo_manager` | Device photo library enumeration | HIGH |
| `cached_network_image` | Efficient image loading/caching | HIGH |
| `go_router` | Declarative routing | HIGH |
| `dio` | HTTP client (interceptors, retry) | HIGH |
| `hive` / `isar` | Local offline database | HIGH |
| `firebase_messaging` | Push notifications | HIGH |
| `firebase_analytics` | Usage analytics | HIGH |
| `google_ml_kit_image_labeling` | On-device ML tagging | HIGH |
| `image_picker` | Camera capture | HIGH |
| `flutter_local_notifications` | Local notification display | HIGH |
| `home_widget` | iOS/Android home screen widgets | MEDIUM |
| `web_socket_channel` | Real-time circle updates | HIGH |
| `freezed` + `json_serializable` | Immutable models + JSON | HIGH |
| `share_plus` | Share photos externally | HIGH |
| `permission_handler` | Runtime permissions | HIGH |
| `google_mobile_ads` | AdMob integration | HIGH |
| `flutter_image_compress` | Compress before upload | HIGH |

### Backend Libraries (Spring Boot)

| Library | Purpose | Confidence |
|---|---|---|
| Spring WebFlux | Reactive endpoints for real-time | MEDIUM |
| Spring Data JPA | PostgreSQL ORM | HIGH |
| Spring Security + JWT | Auth | HIGH |
| AWS SDK v2 | S3 upload/download | HIGH |
| Spring Kafka | Event processing | HIGH |
| Flyway | DB migrations | HIGH |
| MapStruct | DTO mapping | HIGH |
| Springdoc OpenAPI | API documentation | HIGH |

---

## Architecture Decisions

### AI Strategy (Tiered)

| Tier | AI Approach | Cost | Latency |
|---|---|---|---|
| **Tier 1 (Personal)** | On-device ML Kit only | Free | <100ms |
| **Tier 2 (Beta)** | ML Kit + GPT-4o-mini for captions | ~$0.15/1K photos | 1-3s |
| **Tier 3 (Full)** | ML Kit + GPT-4o for rich descriptions + embeddings for search | ~$0.50/1K photos | 2-5s |

### Why Spring Boot over Node.js

| Factor | Spring Boot | Node.js |
|---|---|---|
| Team expertise | ✅ Existing UW/Collection stack | ❌ Would need to learn |
| Type safety | ✅ Java strong typing | ⚠️ TypeScript helps but runtime issues |
| Complex business logic | ✅ Better for rules/workflows | ⚠️ Callback complexity |
| Real-time | ⚠️ WebFlux works but verbose | ✅ Native event loop |
| Startup time | ❌ Slower cold start | ✅ Fast |
| **Verdict** | **Use this** | Skip |

> Node.js would be better if building from scratch with a JS team. But team already knows Spring Boot deeply, and the backend has complex logic (circle permissions, AI pipeline orchestration, billing). Stick with what you know.

### Why Riverpod over BLoC

- Less boilerplate (no Event classes, no mapEventToState)
- Compile-time safety (catches errors before runtime)
- Built-in offline persistence in Riverpod 3.x
- Better for small-medium teams (1-3 devs)
- BLoC is better for large enterprise teams needing strict architecture audits

### Database Schema Strategy

```
PostgreSQL (primary):
├── users, circles, memberships (relational)
├── photos (metadata, S3 keys, JSONB tags)
├── ai_results (JSONB captions, labels, embeddings)
└── feeds, reactions, comments

Redis (cache):
├── feed:user:{id} (cached feed)
├── session:{token} (auth sessions)
└── rate_limit:{user}:{action}

S3 (storage):
├── originals/{user_id}/{photo_id}.jpg
├── thumbnails/{user_id}/{photo_id}_thumb.jpg
└── processed/{user_id}/{photo_id}_web.webp
```

---

## Alternatives Considered

| Choice | Alternative | Why Not |
|---|---|---|
| Riverpod | BLoC | More boilerplate, overkill for small team |
| Riverpod | Provider | Deprecated in favor of Riverpod by same author |
| GPT-4o-mini | Google Cloud Vision API | Less capable at captioning, pricing similar, GPT-4o-mini better at natural language descriptions |
| GPT-4o-mini | Claude 3.5 Haiku | Good but OpenAI has better image understanding track record |
| GPT-4o-mini | AWS Rekognition | Label-only (no captions), per-image pricing less flexible |
| Spring Boot | Node.js/Express | Team doesn't know it, no advantage for this use case |
| Spring Boot | Go/Gin | Fast but team has zero Go experience |
| PostgreSQL | MongoDB | Relational data (circles, memberships) fits SQL better. JSONB gives flexibility where needed |
| S3 | Google Cloud Storage | Already on AWS (ECS, RDS, MSK). Stay in ecosystem |
| Firebase | OneSignal | FCM is free and sufficient. OneSignal adds unnecessary dependency |
| Hive/Isar | SQLite (drift) | Isar is faster for simple key-value + object storage. SQLite better if complex local queries needed |
| Codemagic | Bitrise | Codemagic has better Flutter-specific tooling and pricing |

---

## What NOT to Use

| Technology | Why Not |
|---|---|
| **Provider** | Deprecated pattern. Author (Remi Rousselet) created Riverpod as replacement |
| **GetX** | Poor architecture, magic globals, hard to test, community declining |
| **Firebase Firestore** (as primary DB) | Expensive at scale for photo metadata, poor complex queries, vendor lock-in |
| **Supabase** | Good product but adds another vendor. Already have PostgreSQL + Spring Boot expertise |
| **AWS Amplify** | Opinionated, hard to customize, vendor lock-in |
| **GraphQL** | Overkill for this app. REST + WebSocket is simpler and sufficient |
| **Flutter Web for main app** | Performance not ready for image-heavy apps. Use for admin panel / web viewer only |
| **DALL-E / Stable Diffusion** | Not needed. App is about organizing real photos, not generating images |
| **TensorFlow Lite custom models** | ML Kit covers basic labeling. Custom models = maintenance burden without clear benefit |
| **Realm** | Declining Flutter support, MongoDB-owned, uncertain future |

---

## Deployment Architecture

```
┌─────────────────────────────────────────────────┐
│                    AWS Cloud                      │
├─────────────────────────────────────────────────┤
│                                                   │
│  CloudFront CDN ──→ S3 (photos)                  │
│                                                   │
│  ALB ──→ ECS Fargate (Spring Boot API)           │
│              │                                    │
│              ├──→ RDS PostgreSQL 16               │
│              ├──→ ElastiCache Redis 7             │
│              ├──→ MSK Kafka (AI pipeline)         │
│              └──→ S3 (photo storage)             │
│                                                   │
│  ECS Fargate (AI Worker)                         │
│              └──→ OpenAI API (GPT-4o-mini)       │
│                                                   │
│  Firebase (Push notifications only)              │
│                                                   │
└─────────────────────────────────────────────────┘
```

---

## Cost Estimates (MVP / 1K users)

| Service | Monthly Cost | Notes |
|---|---|---|
| ECS Fargate (API) | ~$30-50 | 0.5 vCPU, 1GB RAM |
| ECS Fargate (AI Worker) | ~$15-30 | Scales to zero when idle |
| RDS PostgreSQL | ~$30 | db.t4g.micro |
| ElastiCache Redis | ~$15 | cache.t4g.micro |
| S3 + CloudFront | ~$5-20 | Depends on photo volume |
| OpenAI API | ~$15-50 | ~100K photos/month processed |
| Firebase | Free | FCM is free tier |
| **Total** | **~$110-195/month** | |

---

## Sources & Confidence

| Claim | Source | Confidence |
|---|---|---|
| Flutter 3.27+ is latest stable | flutter.dev release notes | HIGH |
| Riverpod 3.x recommended for 2025/2026 | Multiple Flutter architecture blogs, pub.dev | HIGH |
| photo_manager is standard for library access | pub.dev (3K+ likes), GitHub activity | HIGH |
| GPT-4o-mini at $0.15/1M input tokens | OpenAI pricing page, multiple comparison sites | HIGH |
| ML Kit on-device labeling works offline | Google ML Kit docs, Flutter plugin docs | HIGH |
| Spring Boot 3.3+ with Java 21 | spring.io, team existing stack | HIGH |
| google_mobile_ads 5.x for AdMob | Google AdMob Flutter docs | HIGH |
| Codemagic best for Flutter CI/CD | Community consensus, freecodecamp tutorials | MEDIUM |
| Home screen widgets via home_widget | pub.dev package, limited production examples | MEDIUM |
| WebFlux for real-time | Spring docs, but WebSocket via plain Spring MVC also works | MEDIUM |

---

## Version Pinning (pubspec.yaml starter)

```yaml
environment:
  sdk: ">=3.6.0 <4.0.0"
  flutter: ">=3.27.0"

dependencies:
  flutter_riverpod: ^3.0.0
  riverpod_annotation: ^3.0.0
  photo_manager: ^3.6.0
  go_router: ^14.0.0
  dio: ^5.7.0
  cached_network_image: ^3.4.0
  firebase_messaging: ^15.0.0
  firebase_analytics: ^11.0.0
  google_mlkit_image_labeling: ^0.13.0
  image_picker: ^1.1.0
  hive_flutter: ^1.1.0
  freezed_annotation: ^2.4.0
  json_annotation: ^4.9.0
  share_plus: ^10.0.0
  permission_handler: ^11.3.0
  google_mobile_ads: ^5.3.0
  flutter_image_compress: ^2.3.0
  home_widget: ^0.7.0
  web_socket_channel: ^3.0.0
  flutter_local_notifications: ^18.0.0

dev_dependencies:
  riverpod_generator: ^3.0.0
  build_runner: ^2.4.0
  freezed: ^2.5.0
  json_serializable: ^6.8.0
  flutter_lints: ^5.0.0
  mockito: ^5.4.0
```

> Note: Pin exact versions in lockfile. These are minimum compatible versions as of May 2026.
