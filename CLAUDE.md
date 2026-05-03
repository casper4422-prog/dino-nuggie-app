# Dino Nuggie Nursery — Project Brief

## Who You Are Working With
- The user has **no coding experience**. They handle creative direction and vision. You handle all technical work.
- Do not explain code unless asked. Do not use technical jargon.
- Build one piece at a time. Confirm it works before moving forward.
- The user is the admin and second-in-command of a 10,000-member ARK Survival Ascended Discord community called **Loaded Crysis**.

## What This App Is
**Dino Nuggie Nursery** — a companion web app for ARK Survival Ascended players on the Loaded Crysis cluster. It helps players manage their tribes, creatures, trades, and boss fights outside the game.

**Tech Stack:** Next.js, Supabase (Discord OAuth + PostgreSQL + Realtime), Vercel hosting, GitHub for version control.

---

## Key Terminology (always use these exact terms)
- **Creature Card** — the species entry in the Dino Vault (database info, same for everyone)
- **Tame Card** — a user's personally saved creature with their specific stats, colors, mutations, etc.
- **Species Page** — the page inside Dino Vault showing all species as browsable cards

---

## Navigation Blueprint

### Public (no login required)
- Dino Vault — browse all species as Creature Cards
- My Collection — view saved Tame Cards (stored locally if not logged in)

### Logged In
- Home Dashboard
- My Collection (full features — save, organize, manage Tame Cards)
- Tribe Hub
  - Group Vault (shared tame collection for the tribe)
  - Roster (members, ranks, permissions)
  - Tribe Settings (custom theme colors per tribe)
- Trading Post
  - Browse Listings
  - My Listings
- Boss Board
- Messages
- Notifications (bell icon in top bar)

### Profile & Account
- My Profile
- Achievements (with badge display)
- Settings
- Log Out

### Admin Only
- Admin Panel
  - Species Database Manager
  - User Management
  - Tribe Management

---

## Core User Flow
1. User logs in via Discord OAuth
2. Lands on Home Dashboard
3. Goes to Dino Vault — sees all species as selectable Creature Cards
4. Clicks a Creature Card — detail page opens with full species info from database
5. Hits "Save New Creature" — form opens to enter their specific tame's stats
6. Saved entry becomes a Tame Card and lives in My Collection
7. That Tame Card is usable across the whole app — Tribe Group Vault, Trading Post, Boss Board, etc.

---

## Achievement & Badge Systems

### Shared Formula (Boss Ready + Underdog systems)
`Base Stat + (Mutations × 2) + Domestic Levels = Total Points`

### System 1 — Boss Ready Badges
Both Health AND Melee must meet threshold:
- Gamma Ready: ≥75/75
- Beta Ready: ≥100/100
- Alpha Ready: ≥125/125
- Titan Slayer: ≥150/150

Specialized Role Badges:
- Boss Tank: Health ≥175 (Health only)
- Boss DPS: Melee ≥175 (Melee only)
- Boss Runner: Health ≥100 AND Speed ≥150
- Boss Bruiser: Health ≥125 AND Weight ≥125

Map-specific badges for every boss across all maps (Island, Scorched Earth, Aberration, Extinction, Genesis 1 & 2, Crystal Isles, Lost Island, Fjordur, Ragnarok).

Ultimate badges: Ascension Master, World Conqueror, Perfect Breeder (Titan Slayer on 10+ species).

### System 2 — Boss Underdog Badges
Same formula but only for non-meta creatures. Thresholds are higher to reflect difficulty.
- Underdog Champion: ≥90/90
- Underdog Hero: ≥115/115
- Underdog Legend: ≥140/140
- Underdog Titan: ≥160/160 (Diamond/Prismatic with lightning effects)

Meta creatures excluded: Rex, Giga, Carcharo, Theri, Deinonychus, Megatherium, Yutyrannus, Daeodon, Woolly Rhino, Shadowmane, Reaper, Rock Drake, Megalosaurus, Spino, Allosaurus, Baryonyx, Velonasaur, Managarmr.

### System 3 — Prize Bloodline Badges
Formula: `Math.min(Health, Stamina, Food, Weight, Melee)` — base stats ONLY.
All 5 stats must meet threshold or no badge (all-or-nothing).
- Bronze Bloodline: all 5 stats ≥45 (+25% trade value)
- Silver Bloodline: all 5 stats ≥50 (+50% trade value)
- Gold Bloodline: all 5 stats ≥55 (+100% trade value)
- Diamond Bloodline: all 5 stats ≥60 (priceless, auction-only, server-wide announcement)

Breeder Ranks: Apprentice → Journeyman → Expert → Master → Grandmaster → Legend → Myth

### Badge Display Rules (on Tame Cards)
- Badge icons appear directly on Tame Cards
- Progress bars show points needed for next tier
- Multi-badge creatures get special card borders
- Leaderboards per badge category
- Badge status affects trade value and visibility in Trading Post

---

## Species Database
File: `src/species-database.js` — 66,000+ lines, ~450-500 species + variants
- Known issue: emoji encoding errors in icon fields — needs fixing on import
- Each species has: base stats, stat scaling per level, taming info, abilities, roles, breeding data, environmental data
- Movement Speed stat is REMOVED from official ASA servers — do not include in stat calculations

---

## ARK Survival Ascended — Key Facts
- ASA is an Unreal Engine 5 remaster. ARK Survival Evolved (ASE) is defunct — never reference it.
- 245 unique species, 482 variants = 727 total creatures
- New to ASA: **Traits system** (passive modifiers, up to 5 per creature, NOT inherited through breeding — requires Gene Scanner DLC tool)
- Mutations in ASA add to a separate **mutated levels** counter (different from ASE)
- Mutation cap: combined counter ≥20 on source parent = 0% mutation chance
- Official server level cap: 450 (500 for X- and R-variants)
- Paid creatures exist and should be flagged in the database

### Maps Live (as of May 2026)
Island, Scorched Earth, The Center, Aberration, Extinction, Astraeos, Ragnarok, Valguero, Lost Colony

### Coming June 2026
Genesis Part 1 Ascended (free) — new creatures: Tidepup, Palaeoctopus

---

## GitHub Repo
https://github.com/casper4422-prog/dino-nuggie-app.git
Push regularly after sessions to keep work saved.
