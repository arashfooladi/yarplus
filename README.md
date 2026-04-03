# Yarplus (FarsiFanConnect)

A full-stack creator economy platform enabling recurring revenue through tiered memberships. Built with Next.js 15, React 18, TypeScript, Tailwind CSS, and Supabase backend.

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Database Schema](#database-schema)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Available Scripts](#available-scripts)
- [Authentication & Roles](#authentication--roles)
- [Content Gating System](#content-gating-system)
- [API Routes](#api-routes)
- [Deployment](#deployment)

---

## Overview

Yarplus (originally named FarsiFanConnect) is a subscription-based membership platform designed for the Persian-speaking creator economy. The platform allows creators to monetize their content through tiered subscriptions while providing fans with exclusive access to premium content.

The application features a bilingual interface (Farsi/English), dark-themed UI, and real-time content delivery with proper access control based on subscription tiers.

---

## Features

### For Creators

- **Profile Management**: Customizable profiles with avatar, banner image, bio, and feed visibility settings
- **Tier System**: Create up to 4 subscription tiers (Level 0-3, where 0 is public)
- **Content Publishing**: Post text and image content with tier-based access control
- **Subscriber Analytics**: View subscriber list and manage subscription tiers
- **Live Feed**: Real-time feed messages with visibility controls
- **Direct Messaging**: Communicate with subscribers via private messages

### For Fans/Subscribers

- **Creator Discovery**: Browse and explore creator profiles
- **Subscription Management**: Subscribe to creators at different tier levels
- **Gated Content Access**: Access exclusive content based on subscription tier
- **Real-time Feed**: View live updates from subscribed creators
- **Profile Customization**: Manage personal profile and subscription preferences

### Platform Features

- **Role-based Access Control**: Separate dashboards for creators and fans
- **Row Level Security (RLS)**: Database-level security policies for data protection
- **Image Upload**: Support for profile assets and post images via Supabase Storage
- **Responsive Design**: Mobile-first UI with Tailwind CSS
- **Type Safety**: Full TypeScript implementation

---

## Tech Stack

### Frontend

- **Framework**: Next.js 15.3.3 (App Router)
- **Language**: TypeScript 5.x
- **Styling**: Tailwind CSS 3.4.1
- **UI Components**: Radix UI primitives
- **Forms**: React Hook Form with Zod validation
- **Charts**: Recharts
- **Icons**: Lucide React
- **Date Handling**: date-fns

### Backend

- **Database**: Supabase (PostgreSQL)
- **Authentication**: Supabase Auth
- **Storage**: Supabase Storage buckets
- **AI Integration**: Genkit with Google Generative AI

### Development Tools

- **Build Tool**: Turbopack
- **CSS Processing**: PostCSS
- **Type Checking**: TypeScript compiler

---

## Project Structure

```
/workspace
├── src/
│   ├── app/                      # Next.js App Router
│   │   ├── (dashboard)/          # User dashboard routes
│   │   │   ├── dashboard/        # Fan dashboard
│   │   │   ├── explore/          # Creator exploration
│   │   │   ├── messages/         # Direct messaging
│   │   │   └── settings/         # User settings
│   │   ├── (creator_dashboard)/  # Creator-specific routes
│   │   │   └── dashboard/        # Creator analytics & management
│   │   ├── api/                  # API routes
│   │   ├── auth/                 # Authentication pages
│   │   ├── creators/             # Public creator profiles
│   │   ├── layout.tsx            # Root layout
│   │   ├── page.tsx              # Landing page
│   │   └── globals.css           # Global styles
│   ├── ai/                       # Genkit AI configurations
│   ├── components/               # React components
│   │   ├── ui/                   # Base UI components (Radix)
│   │   ├── auth-modal.tsx        # Authentication modal
│   │   ├── brand-logo.tsx        # Logo component
│   │   ├── creator-sidebar.tsx   # Creator navigation
│   │   ├── feed-composer.tsx     # Feed post composer
│   │   ├── post-card.tsx         # Post display card
│   │   ├── sidebar.tsx           # User navigation
│   │   └── ...
│   ├── hooks/                    # Custom React hooks
│   └── lib/
│       ├── supabase/
│       │   ├── service.ts        # Supabase client functions
│       │   └── types.ts          # TypeScript type definitions
│       ├── supabase.ts           # Supabase client initialization
│       └── utils.ts              # Utility functions
├── supabase/
│   ├── migrations/               # Database migrations
│   ├── schema.sql                # Complete database schema
│   └── config.toml               # Supabase configuration
├── public/                       # Static assets
├── docs/                         # Documentation
├── package.json                  # Dependencies and scripts
├── tsconfig.json                 # TypeScript configuration
├── tailwind.config.ts            # Tailwind configuration
└── postcss.config.mjs            # PostCSS configuration
```

---

## Database Schema

### Tables

#### profiles
User profile information with role assignment.

| Column | Type | Description |
|--------|------|-------------|
| id | uuid | Primary key, references auth.users |
| email | text | User email |
| full_name | text | Display name |
| role | text | 'fan' or 'creator' |
| avatar_url | text | Profile picture URL |
| profile_image_url | text | Additional profile image |
| banner_image_url | text | Profile banner |
| bio | text | User biography |
| feed_min_tier | int | Minimum tier to view feed (0-3) |
| created_at | timestamptz | Profile creation timestamp |

#### tiers
Subscription tier definitions for creators.

| Column | Type | Description |
|--------|------|-------------|
| id | uuid | Primary key |
| creator_id | uuid | Reference to profiles |
| level | int | Tier level (0-3) |
| name | text | Tier name |
| description | text | Tier description |
| price_cents | int | Price in cents |
| created_at | timestamptz | Creation timestamp |

#### posts
Content posts with tier-based access.

| Column | Type | Description |
|--------|------|-------------|
| id | uuid | Primary key |
| creator_id | uuid | Reference to profiles |
| slug | text | Unique post identifier |
| title | text | Post title |
| content | text | Post body |
| image_url | text | Post image URL |
| required_tier_level | int | Minimum tier to access (0-3) |
| created_at | timestamptz | Creation timestamp |

#### subscriptions
Active subscriptions between fans and creators.

| Column | Type | Description |
|--------|------|-------------|
| subscriber_id | uuid | Fan user ID |
| creator_id | uuid | Creator user ID |
| tier_level | int | Subscribed tier (1-3) |
| subscribed_at | timestamptz | Subscription start |
| expires_at | timestamptz | Subscription expiration |

#### feed_messages
Real-time feed messages from creators.

| Column | Type | Description |
|--------|------|-------------|
| id | uuid | Primary key |
| creator_id | uuid | Creator who posted |
| author_id | uuid | Message author |
| body | text | Message content |
| image_url | text | Optional image |
| visibility_min_tier | int | Minimum tier to view |
| created_at | timestamptz | Creation timestamp |

### Storage Buckets

- **profile-assets**: Public bucket for profile and banner images
- **post-assets**: Public bucket for post images

---

## Getting Started

### Prerequisites

- Node.js 18+ 
- npm or yarn
- Supabase account and project

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd yarplus
```

2. Install dependencies:
```bash
npm install
```

3. Set up environment variables (see below)

4. Run database migrations:
```bash
# Apply the schema to your Supabase project
# This can be done via Supabase CLI or dashboard
```

5. Start development server:
```bash
npm run dev
```

6. Open http://localhost:3000 in your browser

---

## Environment Variables

Create a `.env.local` file in the root directory:

```env
# Supabase Configuration
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_supabase_service_role_key

# Application
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

---

## Available Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start development server with Turbopack |
| `npm run build` | Build production bundle |
| `npm run start` | Start production server |
| `npm run lint` | Run ESLint |
| `npm run typecheck` | Run TypeScript type checking |
| `npm run genkit:dev` | Start Genkit AI development server |
| `npm run genkit:watch` | Start Genkit with watch mode |

---

## Authentication & Roles

### User Registration

Users can register as either:
- **Fan**: Can subscribe to creators and access gated content
- **Creator**: Can publish content, manage tiers, and view analytics

### Role Assignment

Roles are stored in the `profiles` table and determined during signup. The application uses Supabase Auth for authentication and Firestore-style role handling in the database.

### Session Management

- Sessions are managed by Supabase Auth
- Protected routes check authentication status
- Role-based routing directs users to appropriate dashboards

---

## Content Gating System

### Tier Levels

| Level | Name | Access |
|-------|------|--------|
| 0 | Public | Visible to everyone |
| 1 | Tier 1 | Basic subscribers |
| 2 | Tier 2 | Premium subscribers |
| 3 | Tier 3 | VIP subscribers |

### Access Control Logic

Content access is enforced through:

1. **Database RLS Policies**: Row-level security ensures users can only query content they have access to
2. **Component-level Checks**: UI components verify subscription status before rendering
3. **API Route Protection**: Server-side validation of access rights

### Subscription Expiration

Subscriptions automatically expire after 30 days. Expired subscriptions lose access to gated content until renewed.

---

## API Routes

### Authentication

- `POST /api/auth/signup` - User registration
- `POST /api/auth/login` - User login
- `POST /api/auth/logout` - User logout

### Profiles

- `GET /api/profiles` - List all creators
- `GET /api/profiles/[id]` - Get profile by ID
- `PUT /api/profiles` - Update current user profile

### Posts

- `GET /api/posts` - List posts (filtered by access)
- `GET /api/posts/[id]` - Get single post
- `POST /api/posts` - Create new post (creators only)
- `PUT /api/posts/[id]` - Update post (creators only)
- `DELETE /api/posts/[id]` - Delete post (creators only)

### Subscriptions

- `GET /api/subscriptions` - Get user subscriptions
- `POST /api/subscriptions` - Create subscription
- `DELETE /api/subscriptions` - Cancel subscription

---

## Deployment

### Vercel Deployment

This project is optimized for Vercel deployment:

1. Push code to Git repository
2. Import project in Vercel dashboard
3. Configure environment variables
4. Deploy

Live URL: https://yarplus.vercel.app

### Build Configuration

- Uses Next.js static generation where possible
- Dynamic routes rendered server-side
- Images optimized via Next.js Image component

---

## Security Considerations

### Row Level Security (RLS)

All tables have RLS enabled with policies for:

- **profiles**: Users can view own profile; creators visible to all
- **tiers**: Public read; creator write
- **posts**: Public read for level 0; subscriber read for gated content
- **subscriptions**: Subscriber management; creator view access
- **feed_messages**: Tier-based visibility; creator write access

### Storage Policies

- Authenticated users can upload to storage buckets
- Public read access for asset delivery
- Folder-level restrictions available for future implementation

---

## Contributing

1. Fork the repository
2. Create feature branch
3. Commit changes
4. Push to branch
5. Open pull request

---

## License

All rights reserved.

---

## Contact

For support and inquiries, please contact the development team.

---

================================================================================

# یارپلاس (فارسی‌فن‌کانکت)

یک پلتفرم کامل اشتراک‌محور برای اقتصاد خالقان محتوا، امکان‌ساز درآمد مکرر از طریق عضویت‌های سطح‌بندی شده. ساخته شده با Next.js 15، React 18، TypeScript، Tailwind CSS و بک‌اند Supabase.

## فهرست مطالب

- [بررسی کلی](#بررسی-کلی)
- [ویژگی‌ها](#ویژگی‌ها)
- [پشته فناوری](#پشته-فناوری)
- [ساختار پروژه](#ساختار-پروژه)
- [طرح پایگاه داده](#طرح-پایگاه-داده)
- [شروع به کار](#شروع-به-کار)
- [متغیرهای محیطی](#متغیرهای-محیطی)
- [اسکریپت‌های موجود](#اسکریپت‌های-موجود)
- [احراز هویت و نقش‌ها](#احراز-هویت-و-نقش‌ها)
- [سیستم محدودسازی محتوا](#سیستم-محدودسازی-محتوا)
- [مسیرهای API](#مسیرهای-api)
- [استقرار](#استقرار)

---

## بررسی کلی

یارپلاس (که در اصل فارسی‌فن‌کانکت نام داشت) یک پلتفرم عضویت مبتنی بر اشتراک است که برای اقتصاد خالقان محتوای فارسی‌زبان طراحی شده است. این پلتفرم به خالقان محتوا اجازه می‌دهد محتوای خود را از طریق اشتراک‌های سطح‌بندی شده درآمدزا کنند و همزمان به طرفداران دسترسی انحصاری به محتوای پریمیوم ارائه دهند.

این برنامه دارای رابط کاربری دوزبانه (فارسی/انگلیسی)، تم تاریک، و تحویل محتوای بلادرنگ با کنترل دسترسی مناسب بر اساس سطوح اشتراک است.

---

## ویژگی‌ها

### برای خالقان محتوا

- **مدیریت پروفایل**: پروفایل‌های قابل سفارشی‌سازی با آواتار، تصویر بنر، بیوگرافی و تنظیمات قابلیت مشاهده فید
- **سیستم سطح‌بندی**: ایجاد تا ۴ سطح اشتراک (سطح ۰-۳، که ۰ عمومی است)
- **انتشار محتوا**: ارسال محتوای متنی و تصویری با کنترل دسترسی مبتنی بر سطح
- **تحلیل مشترکین**: مشاهده لیست مشترکین و مدیریت سطوح اشتراک
- **فید زنده**: پیام‌های فید بلادرنگ با کنترل‌های قابلیت مشاهده
- **پیام‌رسانی مستقیم**: ارتباط با مشترکین از طریق پیام‌های خصوصی

### برای طرفداران/مشترکین

- **کشف خالقان**: مرور و کاوش پروفایل‌های خالقان محتوا
- **مدیریت اشتراک**: اشتراک به خالقان در سطوح مختلف
- **دسترسی به محتوای محدود شده**: دسترسی به محتوای انحصاری بر اساس سطح اشتراک
- **فید بلادرنگ**: مشاهده به‌روزرسانی‌های لحظه‌ای از خالقان مشترک شده
- **سفارشی‌سازی پروفایل**: مدیریت پروفایل شخصی و ترجیحات اشتراک

### ویژگی‌های پلتفرم

- **کنترل دسترسی مبتنی بر نقش**: داشبوردهای جداگانه برای خالقان و طرفداران
- **امنیت سطح سطر (RLS)**: سیاست‌های امنیتی سطح پایگاه داده برای محافظت از داده‌ها
- **آپلود تصویر**: پشتیبانی از تصاویر پروفایل و پست‌ها از طریق Supabase Storage
- **طراحی واکنش‌گرا**: رابط کاربری موبایل-اول با Tailwind CSS
- **امنیت نوع**: پیاده‌سازی کامل TypeScript

---

## پشته فناوری

### فرانت‌اند

- **فریم‌ورک**: Next.js 15.3.3 (App Router)
- **زبان**: TypeScript 5.x
- **استایل‌دهی**: Tailwind CSS 3.4.1
- **کامپوننت‌های UI**: پریمریوهای Radix UI
- **فرم‌ها**: React Hook Form با اعتبارسنجی Zod
- **نمودارها**: Recharts
- **آیکون‌ها**: Lucide React
- **مدیریت تاریخ**: date-fns

### بک‌اند

- **پایگاه داده**: Supabase (PostgreSQL)
- **احراز هویت**: Supabase Auth
- **ذخیره‌سازی**: باکت‌های Supabase Storage
- **ادغام هوش مصنوعی**: Genkit با Google Generative AI

### ابزارهای توسعه

- **ابزار ساخت**: Turbopack
- **پردازش CSS**: PostCSS
- **بررسی نوع**: کامپایلر TypeScript

---

## ساختار پروژه

```
/workspace
├── src/
│   ├── app/                      # مسیریاب اپ Next.js
│   │   ├── (dashboard)/          # مسیرهای داشبورد کاربر
│   │   │   ├── dashboard/        # داشبورد طرفدار
│   │   │   ├── explore/          # کاوش خالقان
│   │   │   ├── messages/         # پیام‌رسانی مستقیم
│   │   │   └── settings/         # تنظیمات کاربر
│   │   ├── (creator_dashboard)/  # مسیرهای مخصوص خالقان
│   │   │   └── dashboard/        # تحلیل و مدیریت خالقان
│   │   ├── api/                  # مسیرهای API
│   │   ├── auth/                 # صفحات احراز هویت
│   │   ├── creators/             # پروفایل‌های عمومی خالقان
│   │   ├── layout.tsx            # چیدمان ریشه
│   │   ├── page.tsx              # صفحه فرود
│   │   └── globals.css           # استایل‌های سراسری
│   ├── ai/                       # پیکربندی‌های Genkit AI
│   ├── components/               # کامپوننت‌های React
│   │   ├── ui/                   # کامپوننت‌های پایه UI (Radix)
│   │   ├── auth-modal.tsx        # مودال احراز هویت
│   │   ├── brand-logo.tsx        # کامپوننت لوگو
│   │   ├── creator-sidebar.tsx   # ناوبری خالقان
│   │   ├── feed-composer.tsx     # نویسنده پست فید
│   │   ├── post-card.tsx         # کارت نمایش پست
│   │   ├── sidebar.tsx           # ناوبری کاربر
│   │   └── ...
│   ├── hooks/                    # هوک‌های سفارشی React
│   └── lib/
│       ├── supabase/
│       │   ├── service.ts        # توابع کلاینت Supabase
│       │   └── types.ts          # تعاریف نوع TypeScript
│       ├── supabase.ts           # مقداردهی اولیه کلاینت Supabase
│       └── utils.ts              # توابع کمکی
├── supabase/
│   ├── migrations/               # مهاجرت‌های پایگاه داده
│   ├── schema.sql                # طرح کامل پایگاه داده
│   └── config.toml               # پیکربندی Supabase
├── public/                       # دارایی‌های استاتیک
├── docs/                         # مستندات
├── package.json                  # وابستگی‌ها و اسکریپت‌ها
├── tsconfig.json                 # پیکربندی TypeScript
├── tailwind.config.ts            # پیکربندی Tailwind
└── postcss.config.mjs            # پیکربندی PostCSS
```

---

## طرح پایگاه داده

### جداول

#### profiles
اطلاعات پروفایل کاربر با تخصیص نقش.

| ستون | نوع | توضیحات |
|------|-----|---------|
| id | uuid | کلید اصلی، ارجاع به auth.users |
| email | text | ایمیل کاربر |
| full_name | text | نام نمایشی |
| role | text | 'fan' یا 'creator' |
| avatar_url | text | URL تصویر پروفایل |
| profile_image_url | text | تصویر اضافی پروفایل |
| banner_image_url | text | بنر پروفایل |
| bio | text | بیوگرافی کاربر |
| feed_min_tier | int | حداقل سطح برای مشاهده فید (۰-۳) |
| created_at | timestamptz | زمان ایجاد پروفایل |

#### tiers
تعاریف سطح اشتراک برای خالقان.

| ستون | نوع | توضیحات |
|------|-----|---------|
| id | uuid | کلید اصلی |
| creator_id | uuid | ارجاع به profiles |
| level | int | سطح سطح (۰-۳) |
| name | text | نام سطح |
| description | text | توضیحات سطح |
| price_cents | int | قیمت به سنت |
| created_at | timestamptz | زمان ایجاد |

#### posts
پست‌های محتوا با دسترسی مبتنی بر سطح.

| ستون | نوع | توضیحات |
|------|-----|---------|
| id | uuid | کلید اصلی |
| creator_id | uuid | ارجاع به profiles |
| slug | text | شناسه منحصر به فرد پست |
| title | text | عنوان پست |
| content | text | متن پست |
| image_url | text | URL تصویر پست |
| required_tier_level | int | حداقل سطح برای دسترسی (۰-۳) |
| created_at | timestamptz | زمان ایجاد |

#### subscriptions
اشتراک‌های فعال بین طرفداران و خالقان.

| ستون | نوع | توضیحات |
|------|-----|---------|
| subscriber_id | uuid | شناسه کاربر طرفدار |
| creator_id | uuid | شناسه کاربر خالق |
| tier_level | int | سطح اشتراک (۱-۳) |
| subscribed_at | timestamptz | شروع اشتراک |
| expires_at | timestamptz | انقضای اشتراک |

#### feed_messages
پیام‌های فید بلادرنگ از خالقان.

| ستون | نوع | توضیحات |
|------|-----|---------|
| id | uuid | کلید اصلی |
| creator_id | uuid | خالق ارسال‌کننده |
| author_id | uuid | نویسنده پیام |
| body | text | محتوای پیام |
| image_url | text | تصویر اختیاری |
| visibility_min_tier | int | حداقل سطح برای مشاهده |
| created_at | timestamptz | زمان ایجاد |

### باکت‌های ذخیره‌سازی

- **profile-assets**: باکت عمومی برای تصاویر پروفایل و بنر
- **post-assets**: باکت عمومی برای تصاویر پست

---

## شروع به کار

### پیش‌نیازها

- Node.js 18+
- npm یا yarn
- حساب Supabase و پروژه

### نصب

1. کلون کردن مخزن:
```bash
git clone <url-makhzan>
cd yarplus
```

2. نصب وابستگی‌ها:
```bash
npm install
```

3. تنظیم متغیرهای محیطی (پایین را ببینید)

4. اجرای مهاجرت‌های پایگاه داده:
```bash
# اعمال طرح به پروژه Supabase شما
# این می‌تواند از طریق Supabase CLI یا داشبورد انجام شود
```

5. شروع سرور توسعه:
```bash
npm run dev
```

6. باز کردن http://localhost:3000 در مرورگر خود

---

## متغیرهای محیطی

یک فایل `.env.local` در پوشه ریشه ایجاد کنید:

```env
# پیکربندی Supabase
NEXT_PUBLIC_SUPABASE_URL=url_project_supabase_shoma
NEXT_PUBLIC_SUPABASE_ANON_KEY=key_anon_supabase_shoma
SUPABASE_SERVICE_ROLE_KEY=key_service_role_supabase_shoma

# برنامه
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

---

## اسکریپت‌های موجود

| دستور | توضیحات |
|-------|---------|
| `npm run dev` | شروع سرور توسعه با Turbopack |
| `npm run build` | ساخت بسته تولید |
| `npm run start` | شروع سرور تولید |
| `npm run lint` | اجرای ESLint |
| `npm run typecheck` | اجرای بررسی نوع TypeScript |
| `npm run genkit:dev` | شروع سرور توسعه Genkit AI |
| `npm run genkit:watch` | شروع Genkit با حالت watch |

---

## احراز هویت و نقش‌ها

### ثبت‌نام کاربر

کاربران می‌توانند به عنوان یکی از موارد زیر ثبت‌نام کنند:
- **طرفدار (Fan)**: می‌تواند به خالقان اشتراک دهد و به محتوای محدود شده دسترسی داشته باشد
- **خالق (Creator)**: می‌تواند محتوا منتشر کند، سطوح را مدیریت کند و تحلیل‌ها را مشاهده کند

### تخصیص نقش

نقش‌ها در جدول `profiles` ذخیره می‌شوند و هنگام ثبت‌نام تعیین می‌شوند. برنامه از Supabase Auth برای احراز هویت و مدیریت نقش به سبک Firestore در پایگاه داده استفاده می‌کند.

### مدیریت نشست

- نشست‌ها توسط Supabase Auth مدیریت می‌شوند
- مسیرهای محافظت شده وضعیت احراز هویت را بررسی می‌کنند
- مسیریابی مبتنی بر نقش کاربران را به داشبوردهای مناسب هدایت می‌کند

---

## سیستم محدودسازی محتوا

### سطوح سطح

| سطح | نام | دسترسی |
|-----|-----|--------|
| 0 | عمومی | قابل مشاهده برای همه |
| 1 | سطح ۱ | مشترکین پایه |
| ۲ | سطح ۲ | مشترکین پریمیوم |
| ۳ | سطح ۳ | مشترکین VIP |

### منطق کنترل دسترسی

دسترسی به محتوا از طریق موارد زیر اعمال می‌شود:

1. **سیاست‌های RLS پایگاه داده**: امنیت سطح سطر اطمینان می‌دهد که کاربران فقط می‌توانند محتوایی را که به آن دسترسی دارند کوئری کنند
2. **بررسی‌های سطح کامپوننت**: کامپوننت‌های UI وضعیت اشتراک را قبل از رندر تأیید می‌کنند
3. **محافظت از مسیر API**: اعتبارسنجی سمت سرور حقوق دسترسی

### انقضای اشتراک

اشتراک‌ها به طور خودکار پس از ۳۰ روز منقضی می‌شوند. اشتراک‌های منقضی شده دسترسی به محتوای محدود شده را تا زمان تمدید از دست می‌دهند.

---

## مسیرهای API

### احراز هویت

- `POST /api/auth/signup` - ثبت‌نام کاربر
- `POST /api/auth/login` - ورود کاربر
- `POST /api/auth/logout` - خروج کاربر

### پروفایل‌ها

- `GET /api/profiles` - لیست همه خالقان
- `GET /api/profiles/[id]` - دریافت پروفایل بر اساس شناسه
- `PUT /api/profiles` - به‌روزرسانی پروفایل کاربر فعلی

### پست‌ها

- `GET /api/posts` - لیست پست‌ها (فیلتر شده بر اساس دسترسی)
- `GET /api/posts/[id]` - دریافت پست تکی
- `POST /api/posts` - ایجاد پست جدید (فقط خالقان)
- `PUT /api/posts/[id]` - به‌روزرسانی پست (فقط خالقان)
- `DELETE /api/posts/[id]` - حذف پست (فقط خالقان)

### اشتراک‌ها

- `GET /api/subscriptions` - دریافت اشتراک‌های کاربر
- `POST /api/subscriptions` - ایجاد اشتراک
- `DELETE /api/subscriptions` - لغو اشتراک

---

## استقرار

### استقرار در Vercel

این پروژه برای استقرار در Vercel بهینه شده است:

1. کد را به مخزن Git پوش کنید
2. پروژه را در داشبورد Vercel وارد کنید
3. متغیرهای محیطی را پیکربندی کنید
4. استقرار دهید

URL زنده: https://yarplus.vercel.app

### پیکربندی ساخت

- از تولید استاتیک Next.js در صورت امکان استفاده می‌کند
- مسیرهای پویا سمت سرور رندر می‌شوند
- تصاویر از طریق کامپوننت Image Next.js بهینه می‌شوند

---

## ملاحظات امنیتی

### امنیت سطح سطر (RLS)

تمام جداول RLS فعال دارند با سیاست‌هایی برای:

- **profiles**: کاربران می‌توانند پروفایل خود را مشاهده کنند؛ خالقان برای همه قابل مشاهده هستند
- **tiers**: خواندن عمومی؛ نوشتن خالق
- **posts**: خواندن عمومی برای سطح ۰؛ خواندن مشترک برای محتوای محدود شده
- **subscriptions**: مدیریت مشترک؛ دسترسی مشاهده خالق
- **feed_messages**: قابلیت مشاهده مبتنی بر سطح؛ نوشتن خالق

### سیاست‌های ذخیره‌سازی

- کاربران احراز هویت شده می‌توانند در باکت‌های ذخیره‌سازی آپلود کنند
- دسترسی خواندن عمومی برای تحویل دارایی
- محدودیت‌های سطح پوشه برای پیاده‌سازی آینده موجود است

---

## مشارکت

1. فورک کردن مخزن
2. ایجاد شاخه ویژگی
3. ثبت تغییرات
4. پوش به شاخه
5. باز کردن درخواست کشش

---

## مجوز

تمام حقوق محفوظ است.

---

## تماس

برای پشتیبانی و پرسش‌ها، لطفاً با تیم توسعه تماس بگیرید.
