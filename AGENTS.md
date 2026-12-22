<!-- BEGIN:nextjs-agent-rules -->
# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` before writing any code. Heed deprecation notices.
<!-- END:nextjs-agent-rules -->

# My Merry Life — Project Sync

## Dev Commands

| Command | Description |
|---------|-------------|
| `cmd.exe /c "npm run dev"` | Start dev server |
| `cmd.exe /c "npm run build"` | Build for production (static export) |
| `npx prisma generate` | Generate Prisma client |
| `npx prisma db push` | Push schema to database |

## Project Structure

```
mymerrylife-next/
├── prisma/schema.prisma          # Database schema (13 models)
├── public/                       # Static assets, rss.xml
├── src/
│   ├── app/
│   │   ├── layout.tsx            # Root layout: Inter font, SEO metadata, Header/Footer/Toast/BackToTop
│   │   ├── page.tsx              # Homepage (Hero, FeaturedPosts, FeaturedCourses, Testimonials, FAQ, Newsletter)
│   │   ├── manifest.ts           # Removed (caused static export build error)
│   │   ├── sitemap.ts            # Sitemap with force-static, hardcoded slugs
│   │   ├── robots.ts             # Robots.txt with force-static
│   │   ├── posts/page.tsx        # Post list with mock data
│   │   ├── posts/[slug]/page.tsx # Post detail with mock data + generateStaticParams
│   │   ├── courses/page.tsx      # Course list with mock data
│   │   ├── courses/[slug]/page.tsx # Course detail with mock data + generateStaticParams
│   │   ├── category/[slug]/page.tsx # Category filtered posts
│   │   ├── tag/[slug]/page.tsx   # Tag filtered posts
│   │   ├── search/page.tsx       # Search with Suspense boundary + inline mock data
│   │   ├── search/client.tsx     # Search client component
│   │   ├── about/page.tsx        # About page
│   │   ├── faq/page.tsx          # FAQ page
│   │   ├── contact/page.tsx      # Contact form
│   │   ├── dashboard/page.tsx    # User dashboard (mock)
│   │   ├── auth/login/page.tsx   # Login page
│   │   ├── auth/register/page.tsx # Register page
│   │   ├── privacy-policy/page.tsx
│   │   └── terms/page.tsx
│   ├── components/
│   │   ├── ui/                   # Button, Badge, Card, Input, Skeleton, Toast
│   │   ├── layout/               # Header, Footer, ReadingProgress, BackToTop, Breadcrumb, Pagination
│   │   ├── sections/             # Hero, FeaturedPosts, FeaturedCourses, Testimonials, FaqSection, Newsletter
│   │   ├── shared/               # PostCard, CourseCard, SectionHeader, ShareButtons
│   │   └── forms/                # ContactForm
│   ├── lib/
│   │   ├── constants.ts          # Site config, nav items, categories, FAQs, testimonials
│   │   ├── utils.ts              # formatDate, formatDuration, absoluteUrl, cn
│   │   ├── seo.ts                # Schema.org JSON-LD generators
│   │   └── prisma.ts             # Stub (no real connection)
│   ├── types/index.ts            # TypeScript interfaces
│   └── styles/                   # Global CSS
└── next.config.ts                # Static export config (basePath: /mymerrylife)
```

## Deploy Targets (2026-10-06)

- **Hostinger (正式站 https://mymerrylife.com)**: domain-root 部署。本地 `npm run build`（不設 env，預設 `NEXT_PUBLIC_BASE_PATH=""`、`SITE_URL=https://mymerrylife.com`），上傳 `out/` 到 `public_html`。`public/.htaccess` 會自動帶入 `out/`（27 條舊 WP 文章 301＋`/feed`→`/rss.xml`＋自訂 404）。
- **GitHub Pages (測試站)**: `deploy.yml` 會帶 `NEXT_PUBLIC_BASE_PATH=/mymerrylife`＋github.io 網址自動建置，不需手動處理。

## Build Status

✅ Build passes with `npm run build` — **83 pages** generated as static HTML.
- All dynamic routes use `generateStaticParams` with mock data arrays.
- API routes removed (incompatible with static export).
- Sitemap and robots.txt use `force-static` for static export compatibility.
- Search page wrapped in `<Suspense>` for `useSearchParams()`.
- Share buttons use inline SVG icons (lucide-react no longer exports Facebook/Twitter).
- **34 articles** integrated (removed 3: WordPress 基礎設定完整指南, 如何選擇適合的網域名稱, WooCommerce 購物車設定教學)
- **1532 images** in `public/images/articles/` — all mymerrylife.com WP images downloaded locally
- **Post/page count**: 34 post pages, 4 course pages, 4+ category/tag pages — **83 pages total**
- **Broken images (confirmed dead)**: 5 imonline.gowp.space images removed (dead domain), 1 tracking pixel removed
- **Article thumbnails**: original WordPress featured images downloaded to `public/images/posts/`; all 34 article cards have local thumbnails
- **Article media**: all local image paths include `/mymerrylife`; blocked AWeber/Gigacircle images use local fallback SVGs instead of broken remote URLs
- **Course media**: 61 lesson files normalized to flattened local assets with encoded filenames, base path, valid `srcset`, and 5 YouTube iframes with explicit `src`
- **Course lesson counts**: ecommerce 18 lessons and online-course-platform 25 lessons now match the content registry
- **Client features**: Comments, bookmarks, lesson progress, Supabase Auth
- **Backend integration**: Supabase CRUD for comments/bookmarks/progress with localStorage fallback
  - `storage.ts`: Dual-mode (Supabase → localStorage) for all interactive features
  - Comments require auth (shows login prompt for unauthenticated users)
  - Lesson progress syncs across devices when logged in
  - Dashboard shows real bookmark count and enrollment count
- **Supabase schema**: 13 tables (profiles, posts, courses, lessons, comments, bookmarks, progress, enrollments, reviews, newsletters, contacts, categories, tags) with RLS policies
- **Supabase migration**: `supabase/migrations/00001_init.sql` (300 lines, includes schema + RLS + triggers)
- **Supabase grants**: `supabase/migrations/00002_grants.sql` — explicit `GRANT`s + `alter default privileges` for Data API access. Required because Supabase stopped auto-granting new public tables on 2026-10-30; any future table must still get a `GRANT` in its own migration.
- **SEO (2026-09-15)**: sitemap dead slugs removed; canonical on all indexable pages; OG images site-wide + per-post/per-course; stale covers deleted
- ✅ **Supabase backend live (verified 2026-09-22)**: `.env.production` committed, Pages bundle inlines real endpoint, project restored, GRANTs applied, `seed-app-data.sql` loaded (34 posts / 4 courses / 61 lessons). Full loop verified live: register → email confirm → login → dashboard → comment write+persist → bookmark persist → logout → contact form writes to `contacts` (201), 0 console errors. No test accounts created.
- ✅ **Comment email alerts (verified 2026-09-28)**: `notify-comment` edge function + `comments_notify` trigger; test comment produced email + invocation log. Test rows pending user cleanup via Table Editor.
- ✅ **Course UX fixes (verified 2026-09-23)**: lesson progress shared via zustand store (sidebar bar syncs on toggle); StartLearningButton scrolls to outline and opens first incomplete lesson; fixed nested-button hydration risk; fixed PostgREST reserved-word `order` filter (match client-side).

## Supabase Keep-Alive (2026-12-22)

- `keep-alive.yml` 每天 03:00 UTC 呼叫 Supabase REST API，避免免費專案 7 天無活動被暫停。
- 同一支 workflow 會把時間戳 push 到 `keepalive` 分支（永遠單一 commit，`--force` 覆寫）。
  這是為了繞過 GitHub 規則：公開 repo 連續 60 天沒有 push，就會自動停用所有 schedule workflow。
- `keepalive` 分支**不要刪除**，也不要設成受保護分支，否則每天 03:00 的 push 會失敗。
- 若之後又收到 "workflow will be disabled soon" 信件：先看 Actions 是否紅字（push 失敗），
  或改用外部 cron（cron-job.org / Cloudflare Workers）接手。
