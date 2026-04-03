# Yarplus

A simple platform for creators to share content with fans. Creators set up tiers, post updates, and fans subscribe to access exclusive stuff. Built with Next.js and Supabase.

## Tech Stack
- **Frontend:** Next.js 15, React 18, TypeScript, Tailwind CSS
- **Backend:** Supabase (Auth, Database, Storage)
- **UI:** shadcn/ui components

## Quick Start

1. Clone the repo:
   ```bash
   git clone <your-repo-url>
   cd yarplus
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Set up your `.env.local` file:
   ```env
   NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
   NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
   ```

4. Run the dev server:
   ```bash
   npm run dev
   ```

## Project Structure
```
/app          # Pages and layouts
/components   # UI components
/lib          # Utilities
/hooks        # Custom hooks
/types        # TypeScript types
```

## Database
Main tables: `profiles`, `tiers`, `posts`, `subscriptions`, `feed_messages`.
Row Level Security (RLS) is enabled.

## Features
- **Creators:** Create tiers, post gated content, manage subscribers.
- **Fans:** Subscribe, view exclusive posts, send messages.
- **Auth:** Handled by Supabase. Roles stored in profiles.

## Deployment
Push to GitHub and deploy on Vercel. Add Supabase env vars in Vercel settings.

---

# راهنمای سریع

یارپلاس پلتفرمی برای اتصال سازندگان به طرفداران است.

**کارها:**
- ساخت سطح اشتراک
- گذاشتن محتوای قفلی
- مدیریت مشترکین

**شروع:**
۱. `npm install`
۲. ساخت `.env.local` با اطلاعات Supabase
۳. `npm run dev`

**ساختار:** کدها در `app` و `components` هستند.
