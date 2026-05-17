# FEATURES Research — DiaryPic

## Table Stakes (Must-Have for MVP)

| Feature | Why Expected | Complexity | Notes |
|---------|-------------|-----------|-------|
| Photo capture / import from library | Core function — users won't use app without it | Low | iOS PHPhotoLibrary access; need limited vs full access strategy |
| Photo timeline / gallery view | Every photo app has chronological browsing | Medium | Infinite scroll, date grouping, thumbnail caching |
| Basic photo editing (crop, rotate, filters) | Users expect minimal editing without leaving app | Medium | Can use CIFilter/GPUImage; defer to v2 if needed |
| Date/location metadata display | Photos are meaningless without context | Low | Extract from EXIF; reverse geocode for place names |
| Search by date/location | Minimum discoverability | Low | Simple query on metadata fields |
| Cloud backup / sync | Users panic about losing photos | High | Requires backend infra, conflict resolution, bandwidth management |
| Offline-first local storage | App must work without internet | Medium | Core Data / SQLite + sync queue |
| Push notifications | Expected for any social app | Low | APNs, Firebase; needed for social tier |
| Privacy controls (who sees what) | Non-negotiable for personal photos | Medium | Per-photo, per-album, per-circle visibility |
| Onboarding / photo library permission flow | iOS requires explicit permission; bad UX = instant uninstall | Low | Progressive permission (limited → full) |

## Differentiators (What Makes DiaryPic Stand Out)

| Feature | Why Differentiating | Complexity | Notes |
|---------|-------------------|-----------|-------|
| **AI auto-captioning** | No competitor does this well for personal diaries | High | On-device (Core ML) or API (GPT-4V/Claude Vision); generates diary-style captions not just labels |
| **AI auto-tagging** | Google Photos does object detection but not emotional/contextual tags | Medium | People, places, activities, moods, seasons |
| **AI smart organization** | Auto-creates "stories" from clusters of photos (trip, event, week) | High | Temporal + location clustering; narrative grouping |
| **Circle-based sharing (Locket-style)** | Intimate sharing > broadcast; no existing app combines diary + circles | Medium | Small groups (2-8 people), push photo to circle widget |
| **Daily photo prompt / nudge** | Gamifies daily journaling habit | Low | Local notification + rotating prompts |
| **Auto-generated diary entries** | AI writes a paragraph from day's photos | High | Combines captions + metadata into narrative; tone customization |
| **Mood/emotion detection from photos** | Unique diary angle — track emotional patterns over time | High | Facial expression + scene analysis → mood score |
| **"On this day" with AI commentary** | Apple/Google show memories but don't narrate them | Medium | Combine historical photos with generated reflection text |
| **Home screen widget (circle feed)** | Locket's killer feature; brings sharing to passive consumption | Medium | WidgetKit; shows latest circle photo |
| **Natural language search** | "Photos from that beach trip with Mom last summer" | High | Embedding-based search over captions + tags |
| **Privacy-first AI (on-device)** | Competitors send photos to cloud for AI; on-device = trust | High | Core ML models; smaller but private |

## Anti-Features (Deliberately NOT Building)

| Anti-Feature | Why NOT | Risk if Built |
|-------------|---------|---------------|
| Public feed / discover page | Not a social network; intimacy is the point | Becomes Instagram clone; loses diary identity |
| Follower counts / likes count | Gamification kills authentic journaling | Users optimize for engagement, not memories |
| Stories that disappear | Diary = permanent record; ephemeral contradicts core value | Confuses positioning |
| Video-first / Reels | Scope creep; photos are the medium | 10x complexity, storage costs, different UX |
| In-app camera with AR filters | Snapchat territory; we're about real moments | Dev cost, maintenance burden, not our differentiator |
| Marketplace / commerce | Completely off-brand | Dilutes trust |
| Algorithmic feed ranking | Chronological = diary; algorithm = social media | Users lose sense of time/narrative |
| Read receipts | Creates social pressure in intimate circles | Anxiety, reduces sharing frequency |
| Typing indicators | Not a messaging app | Over-engineering |
| Photo printing / physical products | Nice-to-have but massive operational complexity | Fulfillment, partnerships, support burden |
| Full social graph (friend of friend) | Circles are intentionally small and closed | Privacy erosion, network effects pressure |

## Feature Dependencies

```
┌─────────────────────────────────────────────────────────────┐
│                    FOUNDATION LAYER                          │
│                                                             │
│  Photo Library Access → Local Storage → Timeline View       │
│         │                    │                              │
│         ▼                    ▼                              │
│  EXIF Extraction      Offline-First DB                     │
│    (date, GPS)          (SQLite/CD)                        │
│         │                    │                              │
└─────────┼────────────────────┼──────────────────────────────┘
          │                    │
          ▼                    ▼
┌─────────────────────────────────────────────────────────────┐
│                    AI LAYER                                  │
│                                                             │
│  Photo Library ──→ AI Auto-Tag ──→ Smart Albums             │
│       │                │                                    │
│       ▼                ▼                                    │
│  AI Auto-Caption ──→ Auto Diary Entry                      │
│       │                                                     │
│       ▼                                                     │
│  Natural Language Search (requires tags + captions)         │
│                                                             │
│  Mood Detection ──→ Mood Timeline / Insights               │
│                                                             │
└─────────────────────────────────────────────────────────────┘
          │
          ▼
┌─────────────────────────────────────────────────────────────┐
│                    SOCIAL LAYER                              │
│                                                             │
│  User Auth ──→ Circle Creation ──→ Circle Sharing          │
│                      │                    │                  │
│                      ▼                    ▼                  │
│              Push Notifications    Home Widget               │
│                      │                                      │
│                      ▼                                      │
│              Reactions (emoji)                               │
│                                                             │
└─────────────────────────────────────────────────────────────┘
          │
          ▼
┌─────────────────────────────────────────────────────────────┐
│                    SYNC LAYER                                │
│                                                             │
│  Local DB ──→ Sync Engine ──→ Cloud Storage                │
│                    │                                        │
│                    ▼                                        │
│           Conflict Resolution                               │
│                    │                                        │
│                    ▼                                        │
│           Multi-device Support                              │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Key Dependency Chains

1. **AI features require**: Photo library access → local storage → EXIF extraction → ML model inference
2. **Social features require**: User auth → profile → circles → sharing permissions → push notifications
3. **Sync requires**: Local-first DB → conflict resolution strategy → cloud infra → auth
4. **Widget requires**: Social layer + WidgetKit + background refresh entitlement
5. **Natural language search requires**: AI tagging + captioning populated first (cold start problem)

## MVP Recommendation

### Tier 1: Personal (Offline-First) — Week 1-4

**Core**: Photo import → Timeline → AI auto-tag → AI auto-caption → Search → Daily prompt

| Priority | Feature | Rationale |
|----------|---------|-----------|
| P0 | Photo library import (limited access) | Can't function without photos |
| P0 | Local timeline view (date-grouped) | Core browsing experience |
| P0 | Offline-first SQLite storage | Must work without internet |
| P1 | AI auto-tagging (on-device Core ML) | Key differentiator; enables search |
| P1 | AI auto-captioning (API-based initially) | Key differentiator; diary magic |
| P1 | Basic search (date + location + tags) | Usability requirement |
| P2 | Daily photo prompt notification | Habit formation |
| P2 | "On this day" memories | Engagement / retention |

### Tier 2: Beta (Social) — Week 5-8

**Add**: Auth → Circles → Sharing → Widget → Reactions

| Priority | Feature | Rationale |
|----------|---------|-----------|
| P0 | User authentication (Apple Sign-In) | Required for any social feature |
| P0 | Circle creation (invite via link/contact) | Core social mechanic |
| P0 | Share photo to circle | The social action |
| P1 | Push notifications (new photo in circle) | Engagement driver |
| P1 | Home screen widget (latest circle photo) | Locket's proven mechanic |
| P2 | Emoji reactions on shared photos | Lightweight interaction |
| P2 | Cloud sync (photos + metadata) | Multi-device, backup |

### Tier 3: Full — Week 9+

**Add**: Advanced AI, insights, polish

| Priority | Feature | Rationale |
|----------|---------|-----------|
| P1 | Natural language search | "Show me beach photos from last summer" |
| P1 | Auto-generated diary entries | AI narrative from day's photos |
| P2 | Mood detection + mood timeline | Emotional insights over time |
| P2 | Smart albums (auto-organized) | AI clusters → stories |
| P3 | Export (PDF diary book) | Monetization + delight |

## Competitor Feature Analysis

### Locket Widget

| Aspect | What They Do | DiaryPic Opportunity |
|--------|-------------|---------------------|
| Core mechanic | Send photo → appears on friend's home screen widget | Same mechanic but diary-contextualized |
| Sharing model | 1:1 or small group | Circles (2-8 people) with diary context |
| AI | None | Our key differentiator |
| Content | Live photos only (camera capture) | Library photos + camera = richer content |
| Journaling | None | Our core identity |
| Monetization | Locket Gold ($4.99/mo) — themes, reactions | AI features as premium tier |
| Weakness | No organization, no history, no search | We solve all of these |

### Google Photos

| Aspect | What They Do | DiaryPic Opportunity |
|--------|-------------|---------------------|
| AI | Best-in-class object/face recognition, search | We add emotional/narrative layer they don't |
| Organization | Auto-albums, memories, map view | We add diary narrative, not just clustering |
| Sharing | Shared albums, partner sharing | Too broad; we're intimate circles |
| Journaling | None | Completely absent — our lane |
| Social | Minimal (comments on shared albums) | Widget + circles = more engaging |
| Weakness | Utility tool, not emotional/personal | We're the emotional layer on top of photo storage |
| Privacy | All photos go to Google cloud | On-device AI = privacy advantage |

### Day One (Journal App)

| Aspect | What They Do | DiaryPic Opportunity |
|--------|-------------|---------------------|
| Core | Text-first journaling with photo attachments | Photo-first with AI-generated text |
| AI | Basic templates, no auto-generation | Full AI captioning + diary generation |
| Photos | Attached to entries, not primary | Photos ARE the entries |
| Social | None (purely personal) | Circles add sharing dimension |
| Organization | Tags, calendar, map | AI auto-organization |
| Monetization | Premium $4.99/mo (sync, templates) | Similar tier structure |
| Weakness | Requires effort to write; photos are secondary | Zero-effort diary via AI; photos are primary |

### Apple Photos (Memories)

| Aspect | What They Do | DiaryPic Opportunity |
|--------|-------------|---------------------|
| AI | On-device ML, face/object/scene recognition | We add narrative + emotional layer |
| Memories | Auto-generated slideshows with music | We generate written diary, not video |
| Privacy | On-device processing, iCloud optional | Aligned philosophy; we extend it |
| Social | Shared albums, iCloud shared library | Too basic; circles are more intentional |
| Weakness | Passive — users don't engage with Memories often | Active daily engagement via prompts + circles |

### Journey (Diary App)

| Aspect | What They Do | DiaryPic Opportunity |
|--------|-------------|---------------------|
| Core | Multi-media journaling (text, photo, video, audio) | Focused on photos only = simpler, better |
| AI | Coach feature, templates | We do auto-generation, not templates |
| Social | None | Circles |
| Weakness | Jack of all trades; complex UI | We're opinionated: photos + AI + circles |

## Key Insights

1. **No one combines photo diary + AI generation + intimate sharing** — this is the whitespace
2. **On-device AI is a trust differentiator** — Google/cloud competitors can't claim this
3. **Zero-effort journaling** is the killer value prop — Day One requires writing; we generate it
4. **Locket proved widget-based sharing works** — but has no depth (no history, no AI, no diary)
5. **Cold start problem**: AI features need photos to be useful → import flow is critical
6. **Privacy-first positioning** attracts the anti-Big-Tech segment that's growing rapidly
7. **Daily prompt + widget = two habit loops** — one for creating, one for consuming
