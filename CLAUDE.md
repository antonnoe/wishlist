@AGENTS.md

# CLAUDE.md

Repo: wishlist

## Wat dit is
Wishlist en upvote-tool voor Communities Abroad: ideeën indienen, stemmen en volgen, plus een beheerdeel (README.md).

## Live adres
Niet in de repo vastgelegd.

## Opbouw
- src/app: pagina's (/, ideeen, idee-indienen, innovaties, innovaties/[id], admin) en API-routes (api/wishlist, api/wishlist/count, api/wishlist/sentiment, api/wishlist/satisfaction, api/platforms)
- src/components: o.a. NingAuthProvider, FrameOnlyRedirect, LoginRequiredBanner, SiteHeader, PlatformDropdown, PhaseTracker
- src/lib: supabase.ts, types.ts
- supabase-functions.sql, supabase-sentiments.sql, supabase-v2-forum-url.sql, supabase-v2-track-split.sql: SQL voor de database (tabel wishlist_sentiments, de functies increment/decrement voor upvotes en sentiment)
- NING_SETUP.md: installatie van de Ning-koppeling

## Techniek
Next.js 16 (App Router), React 19, TypeScript, Tailwind 4, @supabase/supabase-js, react-markdown. Scripts: dev, build, start, lint.

## Externe diensten en namen van omgevingsvariabelen
- Supabase: NEXT_PUBLIC_SUPABASE_URL, NEXT_PUBLIC_SUPABASE_ANON_KEY, SUPABASE_SERVICE_ROLE_KEY
- Beheer en API-toegang: ADMIN_KEY, CLAUDE_API_KEY
- Ning-gate (alleen leden): NEXT_PUBLIC_NING_GATE (zie NING_SETUP.md)

## Hoe het live gaat
Vercel (volgens README.md en NING_SETUP.md), getoond in een iframe op Ning. Geen vercel.json in de repo.

## Regels en besluiten
Zie AGENTS.md (bovenaan ingevoegd): Next.js wijkt af van wat bekend is, lees eerst de gids in node_modules/next/dist/docs/ voordat je code schrijft.

Laatst nagelopen: 5 november 2026
