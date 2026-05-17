# PITFALLS — DiaryPic Research

## Critical Pitfalls

### 1. Photo Library Permission Denial Loop

**What goes wrong:** App requests full photo library access, user denies or grants limited access, app becomes unusable or crashes. iOS 14+ "Select Photos" partial access breaks assumptions about having full library access.

**Why it happens:** Developers code against full access assumption. iOS `PHPhotoLibrary` authorization has 4 states (notDetermined, restricted, denied, limited). Android 14+ requires `READ_MEDIA_VISUAL_USER_SELECTED` for partial access. Most tutorials only handle granted/denied.

**How to avoid:**
- Design UX that works with 0 photos, partial access, and full access
- On iOS, handle `.limited` state with `PHPickerViewController` fallback
- On Android 14+, handle partial media permission gracefully
- Never show "app needs all photos" as blocking modal — offer incremental access
- Use `photo_manager` Flutter package which handles platform differences

**Warning signs:** QA only tests with "Allow All" permission; no UI state for limited access; crash reports from iOS users.

**Phase to address:** Phase 1 (Core foundation)

---

### 2. AI API Cost Explosion

**What goes wrong:** Processing entire photo library (thousands of photos) through Vision API on first launch. A user with 20,000 photos × $0.0015/image = $30 per user on day one. At 10K users = $300K.

**Why it happens:** Eager processing without rate limiting, no local pre-filtering, no caching layer, processing duplicates/screenshots/memes that add no diary value.

**How to avoid:**
- Process only NEW photos incrementally (not full library on first launch)
- Local pre-filter: skip screenshots, duplicates, blurry images using on-device ML (ML Kit, Core ML)
- Cache all AI results permanently (photo hash → result mapping)
- Set per-user daily processing caps (e.g., 50 photos/day free tier)
- Use on-device models for basic classification, reserve cloud API for complex captioning
- Batch processing with exponential backoff
- Process only photos from last 30 days initially, older photos on-demand

**Warning signs:** Linear cost growth with user count; no per-user cost tracking; no processing queue; API bills spike on launch day.

**Phase to address:** Phase 1 (AI pipeline design)

---

### 3. Offline-First + Social Sync Conflicts

**What goes wrong:** User edits diary entry offline, shares to circle. Another user comments. Original user comes online — conflict between local state and server state. Entries appear duplicated, comments lost, or diary order scrambled.

**Why it happens:** Offline-first architecture designed for single-user, then social bolted on. No CRDT or conflict resolution strategy. Timestamps unreliable across devices.

**How to avoid:**
- Design data model with sync in mind from day 1 (even if social comes later)
- Use vector clocks or hybrid logical clocks for ordering
- Separate personal diary data (offline-first, user is authority) from social data (server is authority)
- Social interactions (likes, comments) are server-authoritative, never cached locally as source of truth
- Use operation-based sync (log of changes) not state-based sync
- Implement "pending" states visually for unsynced social actions

**Warning signs:** Using simple `updatedAt` timestamps for conflict resolution; no offline queue for social actions; testing only with good connectivity.

**Phase to address:** Phase 1 (data model), Phase 2 (social implementation)

---

### 4. Photo Data Privacy Breach

**What goes wrong:** Photos contain EXIF GPS data, faces, private moments. Sending to cloud AI without stripping metadata. Storing unencrypted on server. Social sharing leaks location history. GDPR/CCPA violation from photo analysis without explicit consent.

**Why it happens:** EXIF stripping forgotten. AI API terms allow training on submitted images. No data residency consideration. Social sharing doesn't strip metadata from shared photos.

**How to avoid:**
- Strip EXIF before any cloud upload (keep local copy with EXIF for personal use)
- Use AI APIs with data processing agreements (no training on user data)
- Encrypt photos at rest and in transit
- Implement data deletion pipeline (GDPR right to erasure)
- Social shares must strip GPS, device info, and other metadata
- Consent flow before first AI analysis: explain what data goes where
- Store AI results (tags, captions) separately from photos — delete results when photo deleted

**Warning signs:** No privacy policy mentioning photo processing; EXIF data visible in shared photos; no data deletion API; using free-tier AI APIs with permissive ToS.

**Phase to address:** Phase 1 (architecture), ongoing compliance

---

### 5. Large Photo Library Performance Death

**What goes wrong:** Loading 50,000+ photo thumbnails causes OOM crash. Scrolling through photo grid stutters at 15fps. Initial library scan takes 5+ minutes blocking UI.

**Why it happens:** Loading full-resolution images instead of thumbnails. No pagination of photo library queries. Thumbnail generation on main thread. No image cache eviction policy.

**How to avoid:**
- Use platform thumbnail APIs (`PHImageManager` requestImage with targetSize, Android `ContentResolver` with `MINI_KIND`)
- Paginate photo library queries (load 100 at a time with cursor)
- Background isolate for library scanning in Flutter
- Implement aggressive LRU cache with memory pressure callbacks
- Use `CachedNetworkImage` patterns for local images too
- Never hold more than ~200 decoded images in memory simultaneously
- Use `photo_manager` with `getAssetListPaged`

**Warning signs:** Memory usage grows linearly with scroll position; no pagination in photo queries; testing only with <100 photos; ANR reports on Android.

**Phase to address:** Phase 1 (core photo loading)

---

### 6. Notification Spam Killing Retention

**What goes wrong:** Every like, comment, new circle post generates a push notification. Users with active circles get 50+ notifications/day. They disable notifications entirely, then forget the app exists.

**Why it happens:** Implementing notifications per-event without batching or user control. No notification frequency caps. Copying social media patterns without considering diary app context.

**How to avoid:**
- Batch notifications: "3 friends posted to your circle today" not 3 separate pushes
- Daily digest option (morning: "here's what happened in your circles yesterday")
- Smart frequency cap: max 5 pushes/day regardless of activity
- Granular notification settings from day 1 (per-circle, per-type)
- "Quiet hours" respect device DND settings
- Prioritize: direct mentions > comments on your posts > circle activity > likes

**Warning signs:** No notification batching logic; no per-user frequency tracking; notification opt-out rate >30% in first week.

**Phase to address:** Phase 2 (social features)

---

### 7. Storage Cost Spiral

**What goes wrong:** Storing full-resolution photos server-side for social sharing. 10MB average × 100 photos/user × 100K users = 100TB. At $0.023/GB/month (S3) = $2,300/month just storage, plus transfer costs.

**Why it happens:** Storing originals instead of optimized versions. No storage tiering. No cleanup of orphaned files. Treating cloud storage like local storage.

**How to avoid:**
- Never store original photos server-side for social — only optimized versions (1080p max, WebP)
- Personal diary stays on-device (offline-first principle)
- Social shares: compressed copy uploaded, original stays local
- Implement storage lifecycle: move old shared photos to cold storage after 90 days
- Set per-user storage quotas (free tier: 500MB cloud)
- Use CDN with aggressive caching for frequently accessed shared photos
- Delete server copies when user leaves circle or deletes post

**Warning signs:** No image compression pipeline; storing multiple resolutions without cleanup; no storage monitoring dashboard; no per-user storage tracking.

**Phase to address:** Phase 2 (social/cloud tier)

---

### 8. Flutter Memory Leak with Image Lists

**What goes wrong:** `ListView` with thousands of photo items leaks memory. Images decoded but never disposed. Platform channels for photo access create retain cycles. App killed by OS after 10 minutes of browsing.

**Why it happens:** Flutter's `Image` widget caches decoded images in `ImageCache` with default 100MB limit that's too high for photo apps. `ListView.builder` disposes widgets but decoded image data persists in cache. Platform channel callbacks hold references.

**How to avoid:**
- Set `PaintingBinding.instance.imageCache.maximumSizeBytes` to 50MB
- Use `ResizeImage` to decode at display size, not original size
- Implement custom `ScrollAwareImageProvider` that cancels loads for off-screen items
- Use `photo_manager`'s thumbnail API with specific pixel dimensions
- Monitor memory with `dart:developer` MemoryInfo in debug builds
- Use `AutomaticKeepAlive` sparingly — most photo grid items should NOT keep alive
- Implement `didChangeDependencies` disposal in stateful image widgets

**Warning signs:** Memory grows monotonically while scrolling; no `imageCache` configuration; using `Image.file()` directly for grid items; no memory profiling in test plan.

**Phase to address:** Phase 1 (photo grid implementation)

---

### 9. Ad Integration Destroying UX

**What goes wrong:** Banner ads between diary entries break emotional flow. Interstitial ads after saving a memory feels punishing. Ad SDK initialization adds 2-3 seconds to cold start. Ads in social feed make circles feel commercial.

**Why it happens:** Treating diary app like a utility app for ad placement. No A/B testing of ad positions. Loading ad SDKs eagerly. Not considering the emotional context of a diary.

**How to avoid:**
- Ads only in non-emotional contexts: settings, photo browser (not diary view), between sections
- Never interrupt: no interstitials after save/share actions
- Lazy-load ad SDK (not on app start — load when first ad placement visible)
- Native ads styled to match app aesthetic (not jarring banners)
- Reward ads for premium features: "Watch ad to unlock AI caption for this photo"
- A/B test ad placements with retention as primary metric (not just revenue)
- Ad-free for first 7 days to build habit before monetizing

**Warning signs:** Ads visible on first app open; ad SDK in main() initialization; no retention metrics per ad placement; user reviews mentioning ads.

**Phase to address:** Phase 3 (monetization)

---

### 10. Circle Management Complexity Explosion

**What goes wrong:** Users create too many circles, can't remember who's in which. Sharing becomes a chore (pick circle → confirm → wait). Circle invites via links get shared publicly. No way to gracefully leave without drama.

**Why it happens:** Copying group chat UX for a different use case. No limit on circles. No default/suggested sharing targets. Invite system too permissive.

**How to avoid:**
- Limit circles: max 5 per user (free tier), each max 10 people
- Default circle: "Close Friends" auto-suggested on first social setup
- One-tap sharing: last-used circle as default, swipe to change
- Invite codes expire after 24h and single-use
- "Mute circle" before "leave circle" — reduce social friction
- Show circle activity preview before joining (not blind accept)
- Admin controls: approve members, remove without notification drama

**Warning signs:** No circle limit; invite links never expire; no "mute" option; sharing flow requires 3+ taps; no circle activity indicators.

**Phase to address:** Phase 2 (social features design)

---

## Technical Debt Patterns

### 1. Monolithic AI Pipeline
**Pattern:** Single function that fetches photo → calls API → saves result. No separation of concerns.
**Consequence:** Can't swap AI providers, can't add local ML, can't batch efficiently.
**Prevention:** Pipeline architecture: Fetch → PreFilter → Classify (local) → Enrich (cloud) → Cache → Index.

### 2. Direct Photo Library Coupling
**Pattern:** Calling platform photo APIs directly throughout codebase instead of through abstraction.
**Consequence:** Every iOS/Android permission change requires touching dozens of files.
**Prevention:** Repository pattern for photo access. Single `PhotoRepository` interface with platform implementations.

### 3. Sync Logic Scattered Across Features
**Pattern:** Each feature (diary, circles, comments) implements its own sync logic.
**Consequence:** Inconsistent conflict resolution, duplicate sync code, impossible to reason about data flow.
**Prevention:** Centralized sync engine. Features declare data schemas, sync engine handles transport.

### 4. No Migration Strategy for Local DB
**Pattern:** SQLite/Hive schema changes without migration scripts.
**Consequence:** App update crashes for existing users, data loss.
**Prevention:** Versioned migrations from day 1. Test upgrade path from every released version.

### 5. Platform Channel Spaghetti
**Pattern:** Ad-hoc platform channels for each native feature (photo access, ML, notifications).
**Consequence:** Unmaintainable native code, inconsistent error handling across platforms.
**Prevention:** Use established packages (`photo_manager`, `firebase_ml`). Custom channels only when necessary, with typed method channel wrapper.

---

## Performance Traps

| Trap | Symptom | Root Cause | Fix |
|------|---------|------------|-----|
| Full library scan on launch | 30s+ splash screen | Querying all photos synchronously | Paginated background scan, show UI immediately |
| Thumbnail decode on main isolate | Janky scrolling | `Image.file()` decodes on UI thread | Use `compute()` or dedicated isolate for decode |
| Unbounded AI processing queue | Battery drain, API costs | No rate limiting on background processing | Max 10 photos/minute, pause on low battery |
| SQLite on main thread | UI freezes during diary save | Synchronous DB writes | Use `sqflite` with `compute()` or `drift` with isolate |
| Uncompressed photo upload | Slow sharing, high data usage | Uploading original 12MP photos | Compress to 1080p WebP before upload |
| No HTTP caching for social feed | Redundant downloads, slow feed | Missing cache headers, no local cache | ETag/Last-Modified + local image cache |
| Widget rebuild storm | Dropped frames in photo grid | `setState` at too high a level | `Selector`/`Consumer` for granular rebuilds, `const` widgets |
| Background fetch killed by OS | Stale data, missed notifications | Ignoring iOS background fetch limits (30s) | Use `workmanager` with realistic task scoping |

---

## Security Mistakes

### 1. Storing Photos Unencrypted in App Sandbox
**Risk:** Rooted/jailbroken devices can access all diary photos.
**Fix:** Encrypt sensitive photos with user-derived key. Use `flutter_secure_storage` for key material.

### 2. AI API Key in Client Bundle
**Risk:** Reverse engineering APK/IPA exposes API key. Attacker runs up your bill.
**Fix:** Proxy all AI calls through your backend. Client never holds API keys.

### 3. Circle Invite Links as Permanent Tokens
**Risk:** Leaked invite link = anyone joins your private circle forever.
**Fix:** Expiring, single-use invite tokens. Require admin approval for new members.

### 4. No Rate Limiting on Social APIs
**Risk:** Scraping all shared photos from circles. Spam comments/likes.
**Fix:** Per-user rate limits. Exponential backoff on repeated requests. CAPTCHA on suspicious patterns.

### 5. Photo Metadata Leaking Location History
**Risk:** Shared photos reveal home address, workplace, daily routine via GPS EXIF.
**Fix:** Strip ALL EXIF on upload. Offer opt-in location tagging (city-level only, not GPS coordinates).

### 6. Insecure Local Database
**Risk:** Diary entries (text, tags, captions) readable by other apps on rooted devices.
**Fix:** Encrypt local DB with `sqlcipher`. Biometric unlock for sensitive entries.

### 7. OAuth Token Storage
**Risk:** Social login tokens stored in SharedPreferences (plaintext on Android).
**Fix:** Use `flutter_secure_storage` (Keychain on iOS, EncryptedSharedPreferences on Android).

---

## UX Pitfalls

### 1. Overwhelming First-Time Experience
**Problem:** App asks for photo access → processes 10,000 photos → shows empty diary while processing.
**Fix:** Progressive onboarding: show today's photos immediately, process backwards in background, show progress indicator.

### 2. AI Captions Feel Robotic
**Problem:** "A photo of a dog on grass" doesn't feel like a diary entry.
**Fix:** Prompt engineering for diary tone: "Your golden retriever enjoying the park sunshine." Allow user editing. Learn from edits.

### 3. Diary Feels Like Work
**Problem:** User has to organize, tag, caption every photo manually despite AI.
**Fix:** Zero-effort default: AI auto-creates daily entries. User only intervenes to edit/delete. Diary writes itself.

### 4. Social Sharing Anxiety
**Problem:** Users afraid to share because they don't know exactly who sees it.
**Fix:** Always show circle members before sharing. "Sharing with: Mom, Dad, Sister (3 people)". Preview before post.

### 5. Empty Circle Problem
**Problem:** User creates circle, invites friends, friends don't join. Circle feels dead.
**Fix:** Don't show empty circles prominently. Prompt: "Share your first memory to invite friends." Activity-based circle surfacing.

### 6. Photo Selection Paralysis
**Problem:** Too many photos to choose from when creating diary entry.
**Fix:** AI pre-selects "best" photos of the day (not blurry, not duplicates, varied). User confirms or adjusts.

### 7. Loss of Trust After AI Mistake
**Problem:** AI misidentifies person or creates inappropriate caption. User loses trust in entire AI system.
**Fix:** Always show AI suggestions as editable drafts, never auto-publish. Easy "this is wrong" feedback button. Graceful degradation.

---

## Pitfall-to-Phase Mapping

| Phase | Critical Pitfalls | Must Address Before Phase Starts |
|-------|-------------------|----------------------------------|
| **Phase 1: Personal Diary** | Photo permissions (#1), AI costs (#2), Performance (#5), Flutter memory (#8), Local DB migration | Data model designed for future sync (#3) |
| **Phase 2: Social/Circles** | Sync conflicts (#3), Privacy (#4), Notifications (#6), Storage (#7), Circle complexity (#10) | Encryption architecture, sync engine design |
| **Phase 3: Monetization** | Ad UX (#9), Storage costs at scale (#7) | Retention baselines established, ad placement A/B framework |
| **Phase 4: Scale** | All security mistakes, rate limiting, cost optimization | Load testing, cost monitoring, incident response |

### Pre-Phase Checklist

**Before Phase 1:**
- [ ] Photo permission state machine covers all OS states
- [ ] AI cost model with per-user caps defined
- [ ] Memory budget defined (max 150MB resident)
- [ ] Local DB schema versioned with migration support
- [ ] Privacy policy drafted

**Before Phase 2:**
- [ ] Sync conflict resolution strategy documented
- [ ] EXIF stripping pipeline tested
- [ ] Notification batching architecture designed
- [ ] Circle data model supports leave/mute/block
- [ ] Storage cost projections at 10K, 100K, 1M users

**Before Phase 3:**
- [ ] 30-day retention baseline measured (no ads)
- [ ] Ad SDK lazy-loading verified (no cold start impact)
- [ ] A/B testing infrastructure operational
- [ ] Revenue per user model validated

**Before Phase 4:**
- [ ] Security audit completed
- [ ] Rate limiting on all public APIs
- [ ] Cost alerts configured (per-service)
- [ ] Incident response runbook written
- [ ] Data deletion pipeline tested end-to-end
