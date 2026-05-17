# DiaryPic

## Vision

A social photo diary that uses AI to automatically organize, tag, and caption photos from your phone — turning your messy gallery into a beautiful, meaningful daily journal. Share moments with close friends through intimate circles, Locket-style.

## Core Value

**Zero-effort diary** — User chỉ cần sống và chụp ảnh, AI lo phần còn lại.

## Problem

- Photo galleries are chaotic — thousands of photos with no meaning attached
- Manual journaling requires discipline most people don't have
- Existing photo apps organize by date/location but don't tell your story
- Locket is fun but shallow — no memory keeping, no AI intelligence

## Solution

An AI-powered photo diary that:
1. Reads your photo library automatically (no upload needed for personal use)
2. Recognizes content (food, selfie, travel, bill, people...)
3. Generates captions and tags
4. Organizes into daily diary entries
5. Lets you share selected moments with friend circles

## Target Users

- Young adults (18-35) who take lots of photos but never organize them
- People who want to journal but find writing too much effort
- Friend groups who want to share daily moments (Locket users)

## Product Tiers

### Tier 1: Personal (Offline-first)
- App reads photo library locally
- AI processes and creates diary automatically
- No account needed, no server, zero friction
- Install → instant diary from existing photos

### Tier 2: Beta (Social)
- Account & cloud sync
- Friend circles (add friends, create groups)
- Share diary moments to circles
- Feed of friends' shared moments
- Push notifications

### Tier 3: Full
- Home screen widget (Locket-style)
- AI daily stories
- Reactions & comments
- Memory/Throwback ("1 year ago today...")
- Web app
- Smart natural language search
- Multiple circles
- Export (PDF/photobook)
- Mood tracking & analytics

## Tech Stack (Planned)

- **Mobile:** Flutter (iOS + Android)
- **AI:** OpenAI Vision API (or similar) for recognition/captioning
- **Backend (Tier 2+):** Spring Boot / Node.js
- **Database:** PostgreSQL
- **Storage:** S3-compatible
- **Push:** Firebase Cloud Messaging

## Business Model

- Free + Ads (banner, native)
- Free tier: limited AI processing/month
- Revenue from ads scales with DAU

## Constraints

- AI API costs per photo — need to optimize (batch, cache, on-device where possible)
- Photo library access requires user permission (iOS/Android privacy)
- Offline-first means local storage management is critical
- Social features require server infrastructure (Tier 2+)

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Offline-first for Tier 1 | Zero friction onboarding, no server cost, validate concept cheap | Pending |
| Circle-based social (not public feed) | Intimate sharing like Locket, higher engagement, less moderation | Pending |
| Flutter cross-platform | Single codebase iOS+Android, faster iteration | Pending |
| AI API vs on-device | Start with API (better quality), migrate to on-device later for cost | Pending |
| Free + Ads (no subscription) | Lower barrier, maximize user base first | Pending |

## Requirements

### Validated

(None yet — ship to validate)

### Active

- [ ] AI auto-tag photos by category
- [ ] AI auto-generate captions
- [ ] Auto-organize photos into daily diary
- [ ] Read from device photo library
- [ ] Browse diary by day/week/month
- [ ] Search by tag/category
- [ ] Friend circles (add/invite)
- [ ] Share moments to circle
- [ ] Feed of circle activity
- [ ] Push notifications

### Out of Scope (for now)

- Public feed / discover — intimate circles only
- Video support — photos only for MVP
- E-commerce / marketplace — not a shopping app
- Professional photography tools — consumer diary only

---
*Last updated: 2026-05-17 after initialization*
