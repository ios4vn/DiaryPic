# Architecture Research — DiaryPic

## System Overview

```
┌─────────────────────────────────────────────────────────────────────────┐
│                          MOBILE APP (Flutter)                            │
│                                                                         │
│  ┌───────────┐  ┌───────────┐  ┌───────────┐  ┌───────────────────┐   │
│  │ UI Layer  │  │   BLoC/   │  │  Domain   │  │    Data Layer     │   │
│  │ (Screens, │→ │ Riverpod  │→ │  (Use     │→ │ (Repos, Sources)  │   │
│  │  Widgets) │  │ (State)   │  │  Cases)   │  │                   │   │
│  └───────────┘  └───────────┘  └───────────┘  └─────────┬─────────┘   │
│                                                           │             │
│  ┌────────────────────┐  ┌─────────────────────────────┐ │             │
│  │  Photo Scanner     │  │  Local AI Engine (on-device) │ │             │
│  │  (platform channel)│  │  (TFLite / CoreML bridge)    │ │             │
│  └────────────────────┘  └─────────────────────────────┘ │             │
│                                                           │             │
│  ┌────────────────────────────────────────────────────────┴──────────┐ │
│  │  Local Storage: SQLite (Drift) + Hive (KV) + File Cache          │ │
│  └───────────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────┬──────────────────────────────────┘
                                       │ REST/gRPC + WebSocket
                                       ▼
┌──────────────────────────────────────────────────────────────────────────┐
│                           API GATEWAY / BFF                               │
│                     (Auth, Rate Limit, Routing)                           │
└──────────┬───────────────┬───────────────┬───────────────┬───────────────┘
           │               │               │               │
           ▼               ▼               ▼               ▼
┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌──────────────────┐
│ User Service │ │ Diary Service│ │ Social Service│ │ AI Processing    │
│ (Auth, Prof) │ │ (Entries,    │ │ (Circles,    │ │ Service          │
│              │ │  Photos)     │ │  Feed, Notif)│ │ (Queue + Workers)│
└──────┬───────┘ └──────┬───────┘ └──────┬───────┘ └────────┬─────────┘
       │                 │               │                    │
       ▼                 ▼               ▼                    ▼
┌──────────────────────────────────────────────────────────────────────────┐
│                         DATA LAYER                                        │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐  ┌────────────────────┐ │
│  │ PostgreSQL │  │    S3      │  │   Redis    │  │  Message Queue     │ │
│  │ (metadata, │  │ (photos,   │  │ (cache,    │  │  (Bull/SQS/Kafka)  │ │
│  │  users,    │  │  thumbs)   │  │  sessions) │  │                    │ │
│  │  social)   │  │            │  │            │  │                    │ │
│  └────────────┘  └────────────┘  └────────────┘  └────────────────────┘ │
└──────────────────────────────────────────────────────────────────────────┘
```

## Component Responsibilities

| Component | Responsibility | Tech | Tier |
|-----------|---------------|------|------|
| **UI Layer** | Screens, widgets, navigation, theming | Flutter widgets, Material 3 | Personal |
| **State Management** | Reactive state, side effects, caching | Riverpod + freezed | Personal |
| **Domain Layer** | Business logic, entities, use cases | Pure Dart | Personal |
| **Data Layer** | Repository pattern, data sources abstraction | Drift, Dio, Hive | Personal |
| **Photo Scanner** | Read device photo library, detect new photos | photo_manager (platform channels) | Personal |
| **Local AI Engine** | On-device captioning, tagging, mood detection | tflite_flutter / Google ML Kit | Personal |
| **Local DB** | Offline diary entries, photo metadata, sync queue | Drift (SQLite) | Personal |
| **KV Store** | Settings, feature flags, small cached data | Hive / SharedPreferences | Personal |
| **Sync Engine** | Conflict resolution, delta sync, retry logic | Custom (CRDT-inspired) | Beta |
| **API Gateway** | Auth, rate limiting, request routing | Node.js (Express/Fastify) or Spring Cloud Gateway | Beta |
| **User Service** | Registration, auth, profiles, settings | Spring Boot / Node | Beta |
| **Diary Service** | CRUD entries, photo management, search | Spring Boot / Node | Beta |
| **Social Service** | Circles, feed generation, reactions, comments | Spring Boot / Node | Beta |
| **Notification Service** | Push notifications, in-app notifications | FCM + service | Beta |
| **AI Processing Service** | Cloud AI analysis, batch processing, enrichment | Python workers + queue | Beta |
| **Feed Service** | Fan-out feed generation, timeline assembly | Spring Boot / Node + Redis | Beta |
| **Storage Service** | Photo upload, thumbnail generation, CDN | S3 + CloudFront + Lambda | Beta |
| **Widget Engine** | Home screen widgets with daily photos | Flutter home_widget | Full |
| **Web App** | Browser-based diary viewing/editing | Flutter Web or Next.js | Full |

## Recommended Project Structure

```
diarypic/
├── lib/
│   ├── main.dart
│   ├── app.dart                          # App widget, routing setup
│   ├── core/
│   │   ├── constants/                    # App-wide constants
│   │   ├── errors/                       # Failure classes, exceptions
│   │   ├── extensions/                   # Dart extensions
│   │   ├── theme/                        # ThemeData, colors, typography
│   │   ├── utils/                        # Date formatters, helpers
│   │   └── di/                           # Dependency injection (riverpod providers)
│   │
│   ├── features/
│   │   ├── diary/
│   │   │   ├── domain/
│   │   │   │   ├── entities/             # DiaryEntry, Photo, Tag
│   │   │   │   ├── repositories/         # Abstract repo interfaces
│   │   │   │   └── usecases/             # CreateEntry, GetEntries, SearchEntries
│   │   │   ├── data/
│   │   │   │   ├── models/               # DTOs, DB models (with fromJson/toEntity)
│   │   │   │   ├── datasources/          # LocalDataSource, RemoteDataSource
│   │   │   │   └── repositories/         # Repo implementations
│   │   │   └── presentation/
│   │   │       ├── screens/              # DiaryScreen, EntryDetailScreen
│   │   │       ├── widgets/              # EntryCard, PhotoGrid, MoodIndicator
│   │   │       └── providers/            # Riverpod providers for this feature
│   │   │
│   │   ├── photos/
│   │   │   ├── domain/
│   │   │   │   ├── entities/             # PhotoAsset, PhotoMetadata
│   │   │   │   ├── repositories/
│   │   │   │   └── usecases/             # ScanLibrary, ProcessPhoto
│   │   │   ├── data/
│   │   │   │   ├── datasources/          # DevicePhotoSource, CacheSource
│   │   │   │   └── repositories/
│   │   │   └── presentation/
│   │   │       ├── screens/              # PhotoPickerScreen, GalleryScreen
│   │   │       └── providers/
│   │   │
│   │   ├── ai/
│   │   │   ├── domain/
│   │   │   │   ├── entities/             # AIResult, Caption, Tags, Mood
│   │   │   │   └── usecases/             # AnalyzePhoto, GenerateCaption
│   │   │   ├── data/
│   │   │   │   ├── datasources/          # LocalAISource (TFLite), RemoteAISource (API)
│   │   │   │   └── repositories/         # Fallback: local → remote
│   │   │   └── presentation/
│   │   │       └── providers/
│   │   │
│   │   ├── social/                       # Beta tier
│   │   │   ├── domain/                   # Circle, FeedItem, Reaction
│   │   │   ├── data/
│   │   │   └── presentation/             # FeedScreen, CircleScreen
│   │   │
│   │   ├── sync/                         # Beta tier
│   │   │   ├── domain/                   # SyncStatus, ConflictResolution
│   │   │   ├── data/                     # SyncQueue, DeltaCalculator
│   │   │   └── services/                 # BackgroundSyncService
│   │   │
│   │   └── settings/
│   │       ├── domain/
│   │       ├── data/
│   │       └── presentation/
│   │
│   └── shared/
│       ├── widgets/                      # Reusable UI components
│       ├── services/                     # BackgroundService, ConnectivityService
│       └── models/                       # Shared models (Pagination, etc.)
│
├── test/
│   ├── features/
│   │   ├── diary/
│   │   │   ├── domain/usecases/
│   │   │   ├── data/repositories/
│   │   │   └── presentation/providers/
│   │   └── ...
│   ├── helpers/                          # Test utilities, mocks
│   └── fixtures/                         # Test data
│
├── integration_test/
├── assets/
│   ├── models/                           # TFLite models
│   ├── images/
│   └── fonts/
│
├── backend/                              # Monorepo backend (or separate repo)
│   ├── src/
│   │   ├── modules/
│   │   │   ├── auth/
│   │   │   ├── diary/
│   │   │   ├── social/
│   │   │   ├── ai-processing/
│   │   │   └── storage/
│   │   ├── common/
│   │   └── config/
│   ├── prisma/ or migrations/
│   └── docker-compose.yml
│
└── .planning/                            # GSD project planning
```

## Architectural Patterns

### 1. Offline-First with Sync Queue

```
┌─────────────────────────────────────────────────────┐
│                    WRITE PATH                         │
│                                                      │
│  User Action → Local DB Write → Sync Queue Enqueue  │
│                      │                    │          │
│                      ▼                    ▼          │
│              Immediate UI Update    Background Sync  │
│                                     (when online)    │
│                                          │          │
│                                          ▼          │
│                                    Remote API Call   │
│                                          │          │
│                                    ┌─────┴─────┐   │
│                                    │Success     │Fail│
│                                    ▼            ▼   │
│                              Dequeue      Retry w/  │
│                              + mark       backoff   │
│                              synced                  │
└─────────────────────────────────────────────────────┘
```

**Implementation pattern (Drift + Riverpod):**

```dart
// Domain entity
@freezed
class DiaryEntry with _$DiaryEntry {
  const factory DiaryEntry({
    required String id,
    required DateTime date,
    required String caption,
    required List<Photo> photos,
    required List<String> tags,
    required Mood mood,
    required SyncStatus syncStatus,
  }) = _DiaryEntry;
}

// Repository with offline-first
class DiaryRepositoryImpl implements DiaryRepository {
  final LocalDiarySource _local;
  final RemoteDiarySource _remote;
  final SyncQueue _syncQueue;

  @override
  Future<DiaryEntry> createEntry(CreateEntryParams params) async {
    // 1. Write locally first (instant)
    final entry = await _local.insertEntry(params);
    
    // 2. Enqueue for sync (non-blocking)
    await _syncQueue.enqueue(SyncOperation.create(entry));
    
    return entry;
  }

  @override
  Stream<List<DiaryEntry>> watchEntries(DateRange range) {
    // Always read from local — sync updates local in background
    return _local.watchEntries(range);
  }
}
```

### 2. Photo Processing Pipeline

```
┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
│  Scan    │ →  │  Filter  │ →  │  AI      │ →  │  Store   │ →  │  Index   │
│  Library │    │  & Dedup │    │  Analyze │    │  Results │    │  & Link  │
└──────────┘    └──────────┘    └──────────┘    └──────────┘    └──────────┘
     │               │               │               │               │
     ▼               ▼               ▼               ▼               ▼
 Read device    Compare hash    Run models:     Cache in local   Associate with
 photo lib      against known   - Caption       DB (Drift)       diary entries
 (batched,      photos, skip    - Tags/Objects                   by date/location
  paginated)    already         - Mood/Emotion
                processed       - Location context
                                - Scene type
```

**Processing states:**

```dart
enum PhotoProcessingState {
  discovered,    // Found in library scan
  queued,        // In processing queue
  analyzing,     // AI running
  completed,     // Results cached
  failed,        // Retry later
  skipped,       // User excluded or duplicate
}
```

**Batch processing strategy:**

```dart
class PhotoProcessingService {
  static const _batchSize = 10;
  static const _delayBetweenBatches = Duration(seconds: 2);

  Stream<ProcessingProgress> processNewPhotos() async* {
    final unprocessed = await _photoRepo.getUnprocessed(limit: 100);
    
    for (final batch in unprocessed.chunked(_batchSize)) {
      final results = await Future.wait(
        batch.map((photo) => _analyzeWithFallback(photo)),
      );
      
      await _photoRepo.saveResults(results);
      yield ProcessingProgress(
        processed: results.length,
        remaining: unprocessed.length - results.length,
      );
      
      await Future.delayed(_delayBetweenBatches); // Don't hog CPU
    }
  }

  Future<AIResult> _analyzeWithFallback(Photo photo) async {
    try {
      return await _localAI.analyze(photo); // On-device first
    } catch (_) {
      if (await _connectivity.isOnline) {
        return await _remoteAI.analyze(photo); // Cloud fallback
      }
      rethrow;
    }
  }
}
```

### 3. AI Service Architecture (Backend)

```
┌─────────────────────────────────────────────────────────────┐
│                    AI PROCESSING SERVICE                      │
│                                                              │
│  ┌──────────┐     ┌──────────────┐     ┌────────────────┐  │
│  │  API     │ →   │  Job Queue   │ →   │  Workers (N)   │  │
│  │  Endpoint│     │  (Bull/SQS)  │     │                │  │
│  │          │     │              │     │  ┌───────────┐ │  │
│  │ POST     │     │ Priority:    │     │  │ Caption   │ │  │
│  │ /analyze │     │  high: user  │     │  │ Generator │ │  │
│  │          │     │  low: batch  │     │  ├───────────┤ │  │
│  └──────────┘     └──────────────┘     │  │ Tag       │ │  │
│                                         │  │ Extractor │ │  │
│  ┌──────────────────────────────────┐  │  ├───────────┤ │  │
│  │  Result Cache (Redis)            │  │  │ Mood      │ │  │
│  │  Key: photo_hash → AI results    │  │  │ Detector  │ │  │
│  │  TTL: 30 days                    │  │  └───────────┘ │  │
│  └──────────────────────────────────┘  └────────────────┘  │
│                                                              │
│  ┌──────────────────────────────────┐                       │
│  │  Model Registry                  │                       │
│  │  - OpenAI Vision API (primary)   │                       │
│  │  - Claude Vision (fallback)      │                       │
│  │  - Local CLIP (batch/offline)    │                       │
│  └──────────────────────────────────┘                       │
└─────────────────────────────────────────────────────────────┘
```

### 4. Social Feed Architecture (Fan-out on Write)

```
User posts entry to Circle
         │
         ▼
┌─────────────────┐
│ Diary Service   │ → Save entry to DB
└────────┬────────┘
         │ Event: entry.created
         ▼
┌─────────────────┐
│ Feed Service    │ → For each circle member:
└────────┬────────┘     Write to their feed (Redis sorted set)
         │
         ├──→ member_1:feed ZADD timestamp entry_id
         ├──→ member_2:feed ZADD timestamp entry_id
         └──→ member_N:feed ZADD timestamp entry_id

Read path:
  GET /feed → ZREVRANGE user:feed 0 20 → Hydrate entries from DB
```

### 5. Storage Architecture

```
┌─────────────────────────────────────────────────────────┐
│                   PHOTO STORAGE                           │
│                                                          │
│  Upload Flow:                                            │
│  ┌────────┐   ┌──────────┐   ┌─────────────────────┐   │
│  │ Client │ → │ Presigned│ → │ S3 Direct Upload    │   │
│  │        │   │ URL API  │   │ (bypass server)     │   │
│  └────────┘   └──────────┘   └──────────┬──────────┘   │
│                                          │              │
│                               S3 Event Trigger          │
│                                          │              │
│                                          ▼              │
│                              ┌────────────────────┐     │
│                              │ Lambda: Process    │     │
│                              │ - Generate thumbs  │     │
│                              │   (150px, 400px,   │     │
│                              │    800px, original)│     │
│                              │ - Extract EXIF     │     │
│                              │ - Strip GPS if     │     │
│                              │   privacy enabled  │     │
│                              └────────────────────┘     │
│                                                          │
│  Bucket Structure:                                       │
│  s3://diarypic-photos/                                   │
│    ├── {user_id}/original/{photo_id}.jpg                │
│    ├── {user_id}/thumb_150/{photo_id}.jpg               │
│    ├── {user_id}/thumb_400/{photo_id}.jpg               │
│    └── {user_id}/thumb_800/{photo_id}.jpg               │
│                                                          │
│  CDN: CloudFront → S3 (cache thumbs aggressively)      │
└─────────────────────────────────────────────────────────┘
```

### 6. Conflict Resolution Strategy (CRDT-inspired)

```dart
/// Last-Writer-Wins with field-level granularity
class ConflictResolver {
  DiaryEntry resolve(DiaryEntry local, DiaryEntry remote) {
    // Compare field-level timestamps
    return DiaryEntry(
      id: local.id,
      caption: _newer(local.captionUpdatedAt, remote.captionUpdatedAt)
          ? local.caption : remote.caption,
      tags: _mergeSets(local.tags, remote.tags), // Union for sets
      photos: _mergePhotos(local.photos, remote.photos), // Add-wins
      mood: _newer(local.moodUpdatedAt, remote.moodUpdatedAt)
          ? local.mood : remote.mood,
    );
  }
}
```

## Data Flow Diagrams

### Personal Tier: Photo → Diary Entry

```
1. Background scan (periodic / on app open)
   photo_manager.getAssets(since: lastScanDate)
        │
        ▼
2. New photos detected → insert into local DB as "discovered"
        │
        ▼
3. AI Processing (batched, respects battery/thermal)
   For each photo:
     a. Load thumbnail (300px) for AI
     b. Run on-device model (TFLite):
        - Image captioning → "A sunset over the beach"
        - Object detection → ["beach", "sunset", "ocean"]
        - Mood classification → "peaceful"
        - Scene type → "outdoor/nature"
     c. Save results to local DB
        │
        ▼
4. Auto-group by date + location → suggest diary entries
   "May 17: Beach day (12 photos, mood: peaceful)"
        │
        ▼
5. User reviews/edits → finalize entry
        │
        ▼
6. Entry saved locally (immediately available offline)
```

### Beta Tier: Sync + Social

```
1. Entry created/updated locally
        │
        ▼
2. Sync queue picks up change (background isolate)
        │
        ▼
3. Upload photos (presigned URL → S3 direct)
        │
        ▼
4. POST /api/entries (with S3 keys, metadata)
        │
        ▼
5. Server processes:
   a. Save to PostgreSQL
   b. If shared to circle → fan-out to feed
   c. Trigger cloud AI enrichment (if local AI was basic)
   d. Send push notifications to circle members
        │
        ▼
6. Other users' apps:
   a. Receive push / periodic poll
   b. Fetch new feed items
   c. Display in social feed
```

## Scaling Considerations

| User Count | Architecture | Key Decisions |
|-----------|-------------|---------------|
| **1-100** (Personal/Alpha) | Single server, SQLite local only | No backend needed. All processing on-device. Focus on app quality. |
| **100-1K** (Beta) | Single Node/Spring instance + managed PostgreSQL + S3 | Add basic sync. Single DB is fine. Redis for sessions/cache. |
| **1K-10K** | Separate services (auth, diary, social) + job queue | Split AI processing to async workers. Add CDN for photos. Feed fan-out with Redis. |
| **10K-100K** | Microservices + read replicas + sharded feeds | Shard feed storage by user. Read replicas for queries. Dedicated AI worker pool. Event-driven architecture. |
| **100K+** | Full microservices + CQRS + event sourcing | Separate read/write models. Kafka for events. Multi-region. Dedicated ML infrastructure. |

### Key Scaling Inflection Points

1. **Photo storage costs** — Grows linearly. Use aggressive thumbnail caching, lazy-load originals, offer "cloud-lite" tier.
2. **AI processing** — Most expensive. Cache aggressively (same photo hash = same result). Batch during off-peak.
3. **Feed generation** — Fan-out on write works until circles get large (>500 members). Then switch to fan-out on read with caching.
4. **Sync conflicts** — Increase with concurrent users. Field-level CRDT keeps conflicts manageable.

## Anti-Patterns to Avoid

| Anti-Pattern | Why It's Bad | Do This Instead |
|-------------|-------------|-----------------|
| **Processing photos on main isolate** | Blocks UI, causes jank, ANR on Android | Use `Isolate.run()` or background service for all AI/image work |
| **Uploading full-res photos for AI** | Wastes bandwidth, slow, expensive | Resize to 800px max before AI analysis; upload original separately |
| **Sync on every change** | Battery drain, API spam, conflicts | Batch sync: debounce 30s, then sync all pending changes |
| **Storing AI results only on server** | App unusable offline, defeats offline-first | Always cache AI results locally; server is source of truth but not sole source |
| **Single monolithic state** | Rebuilds entire UI on any change | Feature-scoped providers; only rebuild affected widgets |
| **Eager photo loading** | OOM on devices with 50K+ photos | Paginate library access (50-100 at a time), use thumbnails in lists |
| **Polling for feed updates** | Battery drain, unnecessary requests | WebSocket for real-time + periodic background fetch (15min) |
| **God repository** | Mixes concerns, untestable | One repository per aggregate root (DiaryRepo, PhotoRepo, CircleRepo) |
| **Skipping local DB for "simple" data** | Loses offline capability, forces network | Everything goes through local DB first, even if it seems simple |
| **Tight coupling to specific AI provider** | Vendor lock-in, can't switch models | Abstract behind `AIAnalyzer` interface; swap implementations freely |
| **No processing state machine** | Lost progress on app kill, duplicate processing | Track each photo's state (discovered → queued → processing → done) |
| **Syncing deleted photos** | Privacy violation, wastes storage | Hard-delete locally, soft-delete remotely with 30-day purge |

## Technology Recommendations

| Layer | Recommended | Rationale |
|-------|------------|-----------|
| State Management | **Riverpod** + freezed | Compile-safe, testable, no context dependency |
| Local DB | **Drift** (SQLite) | Type-safe, reactive streams, migrations, complex queries |
| KV Storage | **Hive** | Fast for settings/flags, no schema needed |
| Networking | **Dio** + retrofit | Interceptors, retry, cancel tokens |
| Photo Access | **photo_manager** | Full library access, pagination, platform channels |
| On-device AI | **google_mlkit** + tflite_flutter | Good model support, hardware acceleration |
| Background Work | **workmanager** + flutter_isolate | Reliable background execution across platforms |
| Image Caching | **cached_network_image** + custom file cache | Thumbnail pipeline with memory + disk cache |
| DI | Riverpod (built-in) | No separate DI framework needed |
| Navigation | **go_router** | Declarative, deep links, type-safe |
| Backend | **Node.js** (Fastify) or **Spring Boot** | Node for speed-to-market; Spring for enterprise patterns |
| Queue | **BullMQ** (Node) or **SQS** (AWS) | Reliable job processing with retry |
| Search | **PostgreSQL full-text** → **Elasticsearch** (at scale) | Start simple, migrate when needed |
