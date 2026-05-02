---
name: Dino Nuggie App — Project Overview
description: Full blueprint and context for the Ark Survival Ascended companion app
type: project
originSessionId: afa00a6b-84cc-41e8-b828-561f064a1bd0
---
## App Identity
- **Name:** Dino Nuggie Nursery (branding: "Dino Nuggie" is firm, "Nursery" part is flexible)
- **Purpose:** ARK Survival Ascended companion app for tribe/dino management
- **Community:** Discord group ~10k subscribers, user is admin

## Accounts & Infrastructure
- **GitHub** — existing account, old repos deleted, clean slate. Use GitHub Desktop for syncing between work and home PC
- **Vercel** — needs account created (free)
- **Supabase** — needs account created (free)
- **Discord Developer Portal** — log in with existing Discord account

## Tech Stack (decided)
- **Frontend:** Next.js (React) — works on mobile browser and PC
- **Auth:** Discord OAuth via Supabase
- **Database:** Supabase (PostgreSQL)
- **Real-time:** Supabase Realtime (tribe data, chat, alerts)
- **Hosting:** Vercel

## Features (blueprint)
1. **Dino Vault** — Species Page (creature cards) → Species Detail → Tame Cards
2. **Tribe Hub** — shared tribe space, real-time dino/member data
3. **Trading Post** — users post trade listings, others search and find, trade facilitated in-game
4. **Boss Board** — boss fight scheduling, user invites, alerts, in-page chat per event
5. **Home Dashboard** — personal + tribe-wide view (toggle), shows active trades, messages, upcoming boss fights
6. **Admin Panel** — species database management (add/edit creatures, update stats after patches)
7. **Messaging** — user-to-user and tribe chat

## Dino Vault Structure
- **Species Page:** grid of all creatures, searchable/filterable, paginated (load 20-30 at a time)
- **Creature Card:** species name, image, key stats preview
- **Species Detail:** full lore, base stats, taming info, breeding info, spawn locations (from database)
- **Tame Card (user data):** name, level, gender, actual stats (wild/tamed/imprint points), mutations, traits, imprint %, colors per region, parents (breedline links), server/tribe, status (alive/cryopodded/dead), available for breeding/trade toggles, notes

## Species Database
- JS format: `const SPECIES_DATABASE = { 'SpeciesName': { ... } }`
- 66k+ lines, needs new creatures added and stat updates after patches
- Structure confirmed from Achatina example — consistent across all entries
- Emoji icons have encoding issues (e.g. `ðŸŒ` instead of 🐌) — fix on import
- Species count: 450–500 unique species

## Community Context
- App is for the **Loaded Crysis cluster** community — a large ARK cluster run by YouTuber "Dom" (Loaded Crysis)
- User is 2nd in command: in-game admin, Discord admin/mod, long-time trusted community member
- This is a labor of love for the community, not a commercial venture
- Potential user base is the full cluster — could be thousands of users
- Branding question: "Dino Nuggie" is the user's tribe name — whether the app keeps that name for the full community is TBD (worth discussing with Dom)
- Tame Cards do NOT need to track which server/map a tame lives on — that's the user's responsibility

## Badge/Achievement System (auto-calculated from Tame Card data)
1. **Prized Bloodline** — all 5 core stats (HP/Stam/Food/Weight/Melee) meet threshold. Badge Level = Math.min of all 5. Tiers: Bronze ≥45, Silver ≥50, Gold ≥55, Diamond ≥60
2. **Boss Ready** — combat viability. Formula: Base + (Mutations×2) + Domestic Levels. Tiers: Gamma≥75, Beta≥100, Alpha≥125, Titan Slayer≥150. Specialized: Tank, DPS, Runner, Bruiser. Map-specific specialist badges.
3. **Underdog** — same as Boss Ready but for non-meta creatures, higher thresholds. Meta creatures ineligible. Tiers: Champion≥90, Hero≥115, Legend≥140, Titan≥160
4. **Utility & Harvester** — 5 sub-categories: Yield Harvesters, Specialized Gatherers, Cargo Transport, Mobile Refineries, Gemstone Specialists. Each has eligible creatures, formula, and Bronze/Silver/Gold/Diamond tiers.
- More badge sections exist — user will share from home PC
- Badges display on Tame Cards and user profile
- Community-wide leaderboard planned (most Diamond Bloodlines, highest Boss Ready, top trader, most Underdog badges, most species tamed, etc.)

## Key Architectural Decisions
- Build foundation first: auth, user profiles, tribe membership, dino vault schema
- Species page uses pagination — cannot load all cards at once
- Admin panel lets user manage database without touching code
- Home dashboard is built LAST (pulls from all other features)
- Real-time tribe data: tribe mates see updates without refreshing

## Why: 
Previous ChatGPT attempts failed — too much code written at once without a solid foundation. Building hallways (shared foundation) before rooms (features). Each feature confirmed working before moving to next.
