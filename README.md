# Kedirose Beauty & Aesthetic Clinic
## Website Design & Development Specification
### Version 1.1 — kedirose.co.za | Next.js 14 (App Router)

---

> **"Unlock Your Natural Beauty"**
> *Premier Beauty & Aesthetic Clinic — Norkem Park, Kempton Park*

---

## Table of Contents

1. [Brand Identity & Visual System](#1-brand-identity--visual-system)
2. [Typography System](#2-typography-system)
3. [Design Principles](#3-design-principles)
4. [Site Architecture — 15 Pages](#4-site-architecture--15-pages)
5. [Page-by-Page Content Specifications](#5-page-by-page-content-specifications)
6. [SEO Strategy](#6-seo-strategy)
7. [Key Features & Functionality](#7-key-features--functionality)
8. [Google Reviews Integration](#8-google-reviews-integration)
9. [Booking System Integration](#9-booking-system-integration)
10. [Social Media Integration](#10-social-media-integration)
11. [Component Library](#11-component-library)
12. [Mobile & Performance Rules](#12-mobile--performance-rules)
13. [v0 Build Instructions](#13-v0-build-instructions)

---

## 1. Brand Identity & Visual System

### 1.1 Brand Essence
Kedirose Beauty & Aesthetic Clinic is a **premier, science-backed beauty destination** in Kempton Park. The brand is warm, empowering, professional and transformative. Every design decision must communicate **luxury accessibility** — high-end aesthetics that feel welcoming, not intimidating.

### 1.2 Colour Palette

| Token | Hex | Usage |
|---|---|---|
| `--kedi-hot-pink` | `#E91E8C` | Primary CTAs, headings, active states |
| `--kedi-purple` | `#7B3FA0` | Secondary headings, figure elements, logo body |
| `--kedi-teal` | `#00B4D8` | Accents, hover states, lower wings of logo |
| `--kedi-gold` | `#C9A84C` | Premium badges, borders, shine effects |
| `--kedi-cream` | `#FDF8F5` | Page background, card backgrounds |
| `--kedi-charcoal` | `#1E1A2E` | Body text, dark sections |
| `--kedi-blush` | `#FCEEF6` | Section tints, form backgrounds |
| `--kedi-white` | `#FFFFFF` | Cards, nav, clean surfaces |

**Gradient — Hero & CTAs:**
```css
background: linear-gradient(135deg, #E91E8C 0%, #7B3FA0 50%, #00B4D8 100%);
```

**Gold Shimmer (Premium Sections):**
```css
background: linear-gradient(90deg, #C9A84C, #F5D98B, #C9A84C);
```

### 1.3 Logo Usage Rules

- **Logo 1** (Purple Side — horizontal): Use in navigation header, email footer, watermarks
- **Logo 2** (Skin Round — circular): Use for social avatars, circular profile placements, about section, favicon crop
- Minimum logo clear space: equal to the height of the "K" in Kedirose on all sides
- Never recolour, stretch or place on busy backgrounds without a white container
- Butterfly motif may be used decoratively at reduced opacity (8–15%) as background watermark

---

## 2. Typography System

### 2.1 Font Pairing

| Role | Font | Weight | Notes |
|---|---|---|---|
| Display / Hero | **Cormorant Garamond** | 300, 600, 700 | Elegant, feminine, luxury feel |
| Brand Name | **Playfair Display** | 700 Italic | For "Kedirose" in headings |
| Body | **DM Sans** | 400, 500 | Clean, highly readable |
| Accent / Labels | **Josefin Sans** | 400 Letter-spaced | Category tags, form labels |
| CTA Buttons | **Montserrat** | 600 | Bold, confident |

> Import from Google Fonts. All fonts must load with `font-display: swap` for SEO performance.

### 2.2 Type Scale

```
--text-xs:   0.75rem   (12px) — Fine print, disclaimers
--text-sm:   0.875rem  (14px) — Labels, captions
--text-base: 1rem      (16px) — Body copy
--text-lg:   1.125rem  (18px) — Intro paragraphs
--text-xl:   1.25rem   (20px) — Card titles
--text-2xl:  1.5rem    (24px) — Section subheadings
--text-3xl:  1.875rem  (30px) — Section headings
--text-4xl:  2.25rem   (36px) — Page titles
--text-5xl:  3rem      (48px) — Hero text mobile
--text-6xl:  3.75rem   (60px) — Hero text desktop
--text-7xl:  4.5rem    (72px) — Display hero
```

---

## 3. Design Principles

### 3.1 Core Philosophy: "Luxe Warmth"
The site must feel like walking into a high-end clinic where you immediately feel safe, beautiful and excited. Combine the clinical precision of a medical aesthetic brand with the warmth and passion of a South African beauty community.

### 3.2 The 7 Design Rules

1. **Pink leads, purple supports, teal accents.** Never reverse this hierarchy.
2. **Gold = Premium.** Use gold sparingly to mark VIP services, featured reviews and trust badges.
3. **Every section must have a clear Call to Action.** No dead-end pages.
4. **Butterfly motif is sacred.** Use it as decorative watermarks, dividers, and section markers — never as clip art.
5. **White space is luxury.** Generous padding on all sections (min 80px vertical). Never crowd content.
6. **Real images beat stock.** Placeholder silhouettes with the brand gradient until real clinic photos are uploaded. Add image upload instructions for the client.
7. **Mobile is primary.** 65%+ of South African beauty clinic traffic comes from mobile. Design mobile-first.

### 3.3 Imagery Style Guide
- Skin-tone inclusive — show diverse South African women (and men for body treatments)
- Soft, natural lighting — warm tones, glowing skin
- Clean, clinical backdrops for treatment shots
- Before/after imagery: use tasteful side-by-side with consent watermark
- No harsh filters — soft, radiant editing style

### 3.4 Animation & Motion
- Hero: Soft fade-in with upward slide (0.6s ease-out), staggered text reveal
- Cards: Gentle hover lift with pink shadow (`box-shadow: 0 8px 32px rgba(233, 30, 140, 0.18)`)
- Scroll: Fade-in-up for sections (Intersection Observer, 0.4s)
- Butterfly watermarks: Very slow drift animation (20s ease-in-out infinite)
- Page transitions: Smooth fade (no jarring jumps)
- Loading: Butterfly logo spinner in brand gradient

---

## 4. Site Architecture — 15 Pages

```
kedirose.co.za/
│
├── / ................................. 01. HOME
├── /about ............................ 02. ABOUT US
├── /services ......................... 03. SERVICES OVERVIEW
│   ├── /services/skin-treatments ..... 04. SKIN TREATMENTS
│   ├── /services/laser-aesthetics .... 05. LASER & AESTHETICS
│   ├── /services/body-contouring ..... 06. BODY CONTOURING & FAT LOSS
│   ├── /services/nails-lashes-brows .. 07. NAILS, LASHES & BROWS
│   └── /services/wellness ............ 08. WELLNESS & IV DRIPS
├── /shop ............................. 09. SKINCARE PRODUCTS SHOP
├── /book ............................. 10. BOOK AN APPOINTMENT
├── /reviews .......................... 11. REVIEWS & TESTIMONIALS
├── /gallery .......................... 12. BEFORE & AFTER GALLERY
├── /blog ............................. 13. BEAUTY BLOG & TIPS
├── /contact .......................... 14. CONTACT & FIND US
└── /specials ......................... 15. SPECIALS & PACKAGES
```

**Navigation priority (main menu):** Home | Services ▾ | Shop | Book Now | Reviews | Blog | Contact

---

## 5. Page-by-Page Content Specifications

---

### PAGE 01 — HOME (`/`)

**SEO Title:** Kedirose Beauty & Aesthetic Clinic | Kempton Park | Skin, Laser & Wellness
**Meta Description:** Premier beauty & aesthetic clinic in Norkem Park, Kempton Park. Laser treatments, fat loss, skin rejuvenation, microneedling, IV drips & more. Book online today!

#### Sections (in order):

**A. HERO SECTION**
- Full-width, 100vh
- Background: Soft gradient mesh (cream to blush) + large faded butterfly watermark right side
- Headline (Playfair Display 700): *"Your Skin Deserves the Best"*
- Sub-headline (Cormorant Garamond 300): *"Non-invasive laser treatments, skin rejuvenation & advanced aesthetics in Kempton Park"*
- Two CTAs: `[Book Your Appointment →]` (hot pink filled) + `[Explore Services]` (outlined teal)
- Trust bar below hero: ★★★★★ Google Rated | Est. 2022 | 500+ Clients Treated | Kempton Park's #1 Aesthetic Clinic

**B. SERVICES SNAPSHOT**
- 6-card grid, icon + title + brief description + "Learn More" link
- Skin Treatments | Laser & Aesthetics | Body Contouring | Nails & Brows | Wellness & IV Drips | Skincare Shop
- Cards: white bg, pink hover border, purple icon

**C. WHY CHOOSE KEDIROSE**
- Split layout: image left (clinic interior or treatment photo), content right
- 4 bullet points with gold check icons: Expert Therapists | Non-Invasive Treatments | Personalised Care | Kempton Park's Trusted Clinic

**D. GOOGLE REVIEWS STRIP** *(see Section 8)*
- Auto-scrolling carousel of Google reviews
- 5-star rating display, reviewer name, review snippet
- "See All Reviews on Google" link

**E. FEATURED TREATMENTS**
- 3 horizontal feature cards with image, treatment name, tagline, price range, "Book Now" button
- Featured: Hydrafacial | Laser Hair Removal | Fat Loss Package

**F. BEFORE & AFTER TEASER**
- 2–3 before/after sliders
- CTA: "See Full Gallery →"

**G. MEET THE CLINIC**
- Brief brand story (2 paragraphs max)
- Warm, personal tone
- CTA: "Read Our Story →"

**H. INSTAGRAM FEED**
- Live feed widget from @kedirose_beauty_clinic (6 most recent posts)
- "Follow us on Instagram" button

**I. BOOKING CTA BANNER**
- Full-width pink-to-purple gradient
- Headline: *"Ready to Glow?"*
- Sub: *"Book your treatment online — appointments available 7 days a week"*
- CTA: `[Book Online Now →]`

**J. FOOTER** *(see Component Library)*

---

### PAGE 02 — ABOUT US (`/about`)

**SEO Title:** About Kedirose Beauty Clinic | Our Story | Kempton Park Aesthetics
**Meta Description:** Meet the team behind Kedirose Beauty & Aesthetic Clinic. Dedicated to transforming skin & confidence in Kempton Park since 2022.

#### Sections:
- Hero with clinic image + brand tagline
- Our Story (founded 2022, mission, values)
- Our Commitment (non-invasive, science-backed, personalised)
- Meet the Team (therapist cards with name, title, specialisation)
- Our Clinic (photos of interior, treatment rooms)
- Certifications & Memberships
- CTA: Book a Consultation

---

### PAGE 03 — SERVICES OVERVIEW (`/services`)

**SEO Title:** All Beauty & Aesthetic Services | Kedirose Clinic Kempton Park
**Meta Description:** Browse all laser, skin, body & wellness treatments at Kedirose Beauty Clinic in Kempton Park. Non-invasive aesthetics, facials, nails & more.

#### Sections:
- Hero + intro paragraph
- 6 large service category cards (with image, list of sub-treatments, Book CTA)
- FAQ accordion (top 8 most asked questions)
- Pricing Note (transparent pricing ethos, link to individual service pages)
- Booking Policy (50% deposit, WhatsApp proof, FNB account details formatted beautifully)

---

### PAGE 04 — SKIN TREATMENTS (`/services/skin-treatments`)

**SEO Title:** Skin Treatments Kempton Park | Facials, Peels, Microneedling | Kedirose
**Meta Description:** Expert skin treatments in Kempton Park. Chemical peels, HydraFacial, microneedling, dermaplaning, acne & pigmentation treatments at Kedirose Beauty.

#### Treatments to feature:
- HydraFacial Treatment
- Microneedling
- Chemical Peel
- Dermaplaning
- Facial Acne Treatment
- Pigmentation Treatment
- Skin Glowing & Whitening
- Skin Rejuvenation
- Skin Tags Removal

#### Sections:
- Hero + intro
- Treatment cards (image, description, benefits, duration, price range, Book button)
- How it Works (3-step process: Consult → Treat → Glow)
- Before & After images
- Reviews specific to skin treatments
- FAQ
- Book CTA

---

### PAGE 05 — LASER & AESTHETICS (`/services/laser-aesthetics`)

**SEO Title:** Laser Hair Removal & Aesthetic Treatments Kempton Park | Kedirose
**Meta Description:** Painless laser hair removal, tattoo removal, skin tightening & advanced aesthetics at Kedirose Beauty Clinic, Kempton Park.

#### Treatments to feature:
- Painless Laser Hair Removal
- Skin Tightening (Laser)
- Tattoo Removal
- Advanced Aesthetics
- Bedroom Vitality
- Scar Removal

---

### PAGE 06 — BODY CONTOURING & FAT LOSS (`/services/body-contouring`)

**SEO Title:** Body Contouring & Fat Loss Kempton Park | Cavitation, Lipo Laser | Kedirose
**Meta Description:** Non-surgical body contouring & fat loss at Kedirose Clinic. Cavitation, Lipo Laser, RF skin tightening, slimming injections & fat freezing in Kempton Park.

#### Treatments to feature:
- Cavitation
- Lipo Laser (Laser Lipo)
- Radio Frequency (RF Vacuum & Skin Tightening)
- EMS (Electromagnetic Stimulation)
- Calories Burner Therapy
- Slimming Injections
- Fat Freezing
- Butt, Breast & Hip Enhancement
- Fat Loss Packages (5-session combos)

#### Unique Section — Package Builder:
Visual package builder widget showing what's included in the popular 5x combo package (Cavitation + Lipo Laser + RF + EMS + Calories Burner)

---

### PAGE 07 — NAILS, LASHES & BROWS (`/services/nails-lashes-brows`)

**SEO Title:** Nails, Eyelashes & Microblading Kempton Park | Kedirose Beauty
**Meta Description:** Professional nails, individual eyelashes, microblading & brow services at Kedirose Beauty Clinic in Norkem Park, Kempton Park.

#### Treatments to feature:
- Nails (Gel, Acrylic, Nail Art)
- Individual Eyelashes
- Microblading
- Brow Tint
- Lash Extensions (classic, YY)
- Ombre Brows
- Brow Shaping
- Foot Scrubbing & Pedicure

---

### PAGE 08 — WELLNESS & IV DRIPS (`/services/wellness`)

**SEO Title:** IV Drip Therapy & Wellness Treatments Kempton Park | Kedirose
**Meta Description:** Revitalise with IV drip therapy for glowing skin, body massages & wellness treatments at Kedirose Beauty Clinic in Kempton Park.

#### Treatments to feature:
- IV Drips (Skin Glow, Vitamin Boost, Immune Support)
- Body Massages (Swedish, Deep Tissue)
- Bedroom Vitality
- Health & Beauty packages

---

### PAGE 09 — SKINCARE SHOP (`/shop`)

**SEO Title:** Buy Skincare Products Online | Kedirose Beauty Shop | Kempton Park
**Meta Description:** Shop professional skincare products at Kedirose Beauty online store. Recommended by our expert therapists for glowing, healthy skin.

#### Sections:
- Hero: "Shop Like a Pro — Products Our Therapists Actually Use"
- Product grid (categories: Cleansers, Serums, Moisturisers, SPF, Treatments)
- Featured / Bestseller products
- "Bundle & Save" section
- "Skin Type Finder" quiz CTA
- Add to cart, WhatsApp to order option

---

### PAGE 10 — BOOK AN APPOINTMENT (`/book`)

**SEO Title:** Book a Beauty Treatment Online | Kedirose Clinic Kempton Park
**Meta Description:** Book your appointment at Kedirose Beauty & Aesthetic Clinic online. Fast, easy booking available 7 days a week in Norkem Park, Kempton Park.

#### Sections:
- Hero: "Your Glow Is One Click Away"
- Embedded SalonBridge booking widget (iframe: `kedirosebeautyandaestheticclinic.salonbridge.website`)
- Booking policy (50% deposit required, WhatsApp: 073 586 8652)
- Payment details displayed cleanly:
  - Bank: FNB
  - Account: Kedirose Beauty & Aesthetic Clinic
  - Account No: 63006713548
  - Type: Cheque
- Alternative: WhatsApp Book button (`https://wa.me/27735868652`)
- Operating Hours:
  - Mon–Fri: 09:00–17:00
  - Saturday: 09:00–17:00
  - Sunday: 09:00–15:00

---

### PAGE 11 — REVIEWS & TESTIMONIALS (`/reviews`)

**SEO Title:** Client Reviews | Kedirose Beauty Clinic Kempton Park ★★★★★
**Meta Description:** Read real client reviews for Kedirose Beauty & Aesthetic Clinic, Kempton Park. See why our clients keep coming back for their beauty treatments.

#### Sections:
- Hero: Rating summary (stars, total review count)
- Google Reviews carousel (embedded/fetched from GMB)
- Video testimonials section (placeholder for future client video uploads)
- Written testimonials with client photo, name, treatment received, star rating
- "Leave a Review" CTA button → GMB link
- Trust badges: Google Verified | 5-Star Rating

---

### PAGE 12 — GALLERY (`/gallery`)

**SEO Title:** Before & After Gallery | Kedirose Beauty Clinic Kempton Park
**Meta Description:** View before and after results from Kedirose Beauty & Aesthetic Clinic. Real results from skin, laser, body contouring & aesthetic treatments.

#### Sections:
- Filterable gallery (All | Skin | Laser | Body | Nails & Brows)
- Before/after slider cards
- Instagram integration (latest @kedirose_beauty_clinic posts)
- "Book Your Transformation" CTA

---

### PAGE 13 — BEAUTY BLOG (`/blog`)

**SEO Title:** Beauty Blog & Skin Tips | Kedirose Beauty Clinic Kempton Park
**Meta Description:** Read expert beauty tips, skincare advice & treatment guides from Kedirose Beauty & Aesthetic Clinic in Kempton Park.

#### Suggested launch articles (15 for SEO):
1. "What is HydraFacial and Why Everyone is Obsessed"
2. "Painless Laser Hair Removal: What to Expect"
3. "Top 5 Benefits of Microneedling for South African Skin Tones"
4. "How IV Drips Help Your Skin Glow from the Inside"
5. "Cavitation vs Fat Freezing: Which Is Right for You?"
6. "How to Care for Your Skin After a Chemical Peel"
7. "Microblading vs Brow Tint: What's the Difference?"
8. "The Truth About Non-Surgical Skin Tightening"
9. "Understanding Pigmentation: Causes & Treatments"
10. "Why Dermaplaning Should Be Part of Your Skincare Routine"
11. "Bedroom Vitality Treatments: What They Are & Who They're For"
12. "How to Prepare for Your First Aesthetic Treatment"
13. "Skincare Routine for Glowing Skin: Tips from Our Therapists"
14. "What Are Slimming Injections and Are They Safe?"
15. "How Tattoo Removal Works: A Step-by-Step Guide"

---

### PAGE 14 — CONTACT (`/contact`)

**SEO Title:** Contact Kedirose Beauty Clinic | Norkem Park, Kempton Park
**Meta Description:** Contact Kedirose Beauty & Aesthetic Clinic. Visit us at 4 Caledon Dr, Norkem Park, Kempton Park. Call 073 586 8652 or book online.

#### Sections:
- Contact card with all details:
  - 📍 4 Caledon Dr, Norkem Park, Kempton Park, 1618
  - 📞 073 586 8652
  - 📧 info@kedirose.co.za
  - 🌐 www.kedirose.co.za
- Embedded Google Maps (iframe with location pin)
- Contact form (Name, Email, Phone, Treatment of Interest, Message)
- WhatsApp floating button
- Operating hours table
- Social links: Facebook | Instagram | TikTok

---

### PAGE 15 — SPECIALS & PACKAGES (`/specials`)

**SEO Title:** Beauty Specials & Treatment Packages | Kedirose Clinic Kempton Park
**Meta Description:** Exclusive beauty specials and treatment packages at Kedirose Beauty Clinic in Kempton Park. Limited time offers on laser, skin & body treatments.

#### Sections:
- Hero: "Glow for Less — Our Latest Specials"
- Featured package cards (gold border, "Best Value" badge)
- Popular combos (e.g., 5x Body Contouring Package)
- Seasonal specials banner
- Gift voucher section ("Give the Gift of Glow")
- CTA: Book your package

---

## 6. SEO Strategy

### 6.1 Primary Keywords (target from Day 1)

| Keyword | Page |
|---|---|
| Aesthetic clinic Kempton Park | Home, About |
| Laser hair removal Kempton Park | Laser Services |
| Skin rejuvenation Kempton Park | Skin Treatments |
| Microneedling Kempton Park | Skin Treatments |
| HydraFacial Kempton Park | Skin Treatments |
| Body contouring Kempton Park | Body Contouring |
| Fat loss treatment Kempton Park | Body Contouring |
| IV drip therapy Kempton Park | Wellness |
| Microblading Kempton Park | Nails & Brows |
| Tattoo removal Kempton Park | Laser Services |
| Chemical peel Kempton Park | Skin Treatments |
| Beauty clinic Norkem Park | Home, Contact |
| Kedirose Beauty | All pages (brand) |

### 6.2 Technical SEO Requirements

- **Schema Markup:** LocalBusiness, MedicalClinic, Review, FAQPage, BreadcrumbList
- **Open Graph tags** on every page (for social sharing)
- **Canonical URLs** on all pages
- **Sitemap.xml** auto-generated, submitted to Google Search Console
- **robots.txt** configured correctly
- **Core Web Vitals:** LCP < 2.5s | FID < 100ms | CLS < 0.1
- **Image alt text:** Every image must have descriptive alt text including location keyword where relevant
- **Internal linking:** Every service page links to Book page + 2 related services
- **Heading hierarchy:** Only one `<h1>` per page; proper H2/H3 nesting

### 6.3 Local SEO

- NAP (Name, Address, Phone) must be **identical** across website, GMB, Facebook, directories
- Embed Google Map on Contact page
- Add LocalBusiness schema with opening hours
- Link to GMB review page from Reviews page and footer
- Address in footer of every page

---

## 7. Key Features & Functionality

### 7.1 Must-Have Features

| Feature | Priority | Notes |
|---|---|---|
| Online booking (SalonBridge iframe) | 🔴 Critical | Embed on `/book` page + sticky CTA bar |
| Google Reviews feed | 🔴 Critical | Auto-fetch from GMB, carousel display |
| WhatsApp floating button | 🔴 Critical | Fixed bottom-right, all pages |
| Mobile-first responsive design | 🔴 Critical | Test on Android (primary SA market) |
| Before & After Gallery | 🔴 Critical | Filterable, slider comparison |
| Service pages with SEO content | 🔴 Critical | 5 sub-service pages minimum |
| Contact form | 🟡 High | Email to info@kedirose.co.za |
| Instagram feed widget | 🟡 High | Last 6 posts from @kedirose_beauty_clinic |
| Blog/Articles | 🟡 High | 15 posts for SEO traction |
| Skincare Shop | 🟡 High | Product grid, WhatsApp to order |
| Newsletter signup | 🟡 High | MailChimp or similar |
| Gift voucher section | 🟢 Medium | Enquire via WhatsApp |
| FAQ pages | 🟢 Medium | With schema markup |
| Specials countdown timer | 🟢 Medium | For limited-time offers |
| TikTok video embed | 🟢 Medium | Embed from @kedirosebeautyclinic |
| Skin type quiz | 🟢 Medium | Funnel → product/treatment recommendation |
| Cookie consent banner | 🟢 Medium | POPIA compliance |

### 7.2 Suggested Future Features (Phase 2)

- Client portal / loyalty points system
- Before/after photo submission form (with consent)
- Live chat widget
- Treatment results tracker
- WhatsApp chatbot for booking queries
- Affiliate/referral programme page

---

## 8. Google Reviews Integration

This is a **unique trust-builder** and must be done prominently.

### 8.1 Implementation Options

**Option A — Google Places API (Recommended)**
- Fetch reviews dynamically via Google Places API
- Display: Star rating | Review text | Reviewer name | Date
- Update automatically as new reviews come in

**Option B — Embed Widget (Quick Start)**
- Use a third-party widget (e.g., EmbedSocial, Elfsight, Widget for Google Reviews)
- Embed JavaScript snippet on Reviews page and Home page
- Copy from GMB share link: `https://share.google/MWz9g75eNtmPj22Am`

### 8.2 Display Specifications

- **Home page:** Auto-scrolling horizontal carousel (3 visible at once on desktop, 1 on mobile)
- **Reviews page:** Full masonry grid of all reviews, sortable by rating/date
- **Each review card must show:**
  - Reviewer name + Google avatar
  - Star rating (visual stars in gold)
  - Review date
  - Review text (truncated with "Read more" expand)
  - "Verified Google Review" badge

### 8.3 Review CTA

Place prominently on Thank You pages, booking confirmation, and footer:
> ⭐ "Loved your experience? [Leave us a Google Review →]"
> Link: `https://share.google/MWz9g75eNtmPj22Am`

---

## 9. Booking System Integration

### 9.1 SalonBridge Embed
- URL: `https://kedirosebeautyandaestheticclinic.salonbridge.website/`
- Embed as `<iframe>` on `/book` page
- Style iframe container with brand border and heading: *"Book Your Treatment Below"*
- Fallback: WhatsApp booking button if iframe fails to load

### 9.2 Sticky Book Button
- Fixed bottom bar on mobile: `[📅 Book Now]` (hot pink, full width)
- Fixed right-side CTA on desktop (subtle, appears after scroll past hero)

### 9.3 Booking Policy Display
Show booking policy clearly on both `/book` and `/services` pages:

```
📋 BOOKING POLICY
• Online booked appointments are prioritised over walk-ins
• 50% booking fee required to confirm your appointment
• Send proof of payment via WhatsApp: 073 586 8652

🏦 PAYMENT DETAILS
Bank: FNB
Account Name: Kedirose Beauty & Aesthetic Clinic
Account Number: 63006713548
Account Type: Cheque
```

---

## 10. Social Media Integration

### 10.1 Social Links (all pages — footer + contact)

| Platform | URL | Icon |
|---|---|---|
| Facebook | `https://www.facebook.com/kedirosebeautyclinic/` | Meta icon |
| Instagram | `https://www.instagram.com/kedirose_beauty_clinic/` | IG icon |
| TikTok | `https://www.tiktok.com/@kedirosebeautyclinic` | TikTok icon |

### 10.2 Instagram Feed
- Embed live IG feed on Home page and Gallery page
- Use widget (e.g., Elfsight Instagram Feed, Curator.io)
- Show 6–9 most recent posts in grid

### 10.3 TikTok Embeds
- Blog posts and Gallery page: Embed relevant TikTok videos
- "Watch us on TikTok" section with 3 featured videos

### 10.4 Social Share Buttons
- Blog posts: Share to Facebook, WhatsApp, Instagram Story
- WhatsApp share is highest priority (dominant in South Africa)

---

## 11. Component Library

### 11.1 Navigation (Desktop)
```
[LOGO] | Home | Services ▾ | Shop | Blog | Reviews | Contact | [Book Now →]
```
- Sticky on scroll, white background with pink bottom border
- Services dropdown: 5 service sub-pages listed
- "Book Now" button: hot pink, Montserrat 600, pill-shaped

### 11.2 Navigation (Mobile)
- Hamburger menu (animated to X)
- Full-screen overlay in deep purple/charcoal
- Large touch targets (min 48px)
- "Book Now" CTA always visible at top right even when menu closed

### 11.3 Footer (All Pages)
```
[LOGO — circular version]
[Tagline: "Unlock Your Natural Beauty"]

SERVICES          COMPANY          CONTACT
Skin Treatments   About Us         4 Caledon Dr
Laser & Aesthetics Blog            Norkem Park, Kempton Park
Body Contouring   Reviews          073 586 8652
Nails & Brows     Specials         info@kedirose.co.za
Wellness          Contact
Shop

[Facebook] [Instagram] [TikTok] [WhatsApp]

[Google Reviews Badge] ★★★★★

Operating Hours:
Mon–Fri: 09:00–17:00 | Sat: 09:00–17:00 | Sun: 09:00–15:00

© 2024 Kedirose Beauty & Aesthetic Clinic. All Rights Reserved.
4 Caledon Dr, Norkem Park, Kempton Park, 1618 | Reg: K2022526947
[Privacy Policy] [Terms & Conditions] [POPIA Compliance]
```

### 11.4 Service Card Component
```
┌─────────────────────────────┐
│   [Treatment Image]          │
│   ────────────────────────── │
│   CATEGORY TAG (Josefin Sans)│
│   Treatment Name (Playfair)  │
│   Short description (DM Sans)│
│   Duration | Price from RX   │
│   [Book This Treatment →]    │
└─────────────────────────────┘
```
- Border-radius: 16px
- Hover: lift + pink shadow
- Image: 16:9 ratio, object-fit: cover

### 11.5 Review Card Component
```
┌─────────────────────────────┐
│ ★★★★★  Google Review         │
│ "Wonderful experience..."    │
│ [Read more]                  │
│ — Thandi M.  •  March 2025  │
│ ✓ Verified Google Review     │
└─────────────────────────────┘
```

### 11.6 CTA Button Variants
```css
/* Primary */
.btn-primary {
  background: #E91E8C;
  color: white;
  font-family: 'Montserrat', sans-serif;
  font-weight: 600;
  border-radius: 50px;
  padding: 14px 32px;
  transition: all 0.3s ease;
}
.btn-primary:hover {
  background: #C2187A;
  box-shadow: 0 8px 24px rgba(233, 30, 140, 0.4);
  transform: translateY(-2px);
}

/* Secondary */
.btn-secondary {
  background: transparent;
  border: 2px solid #00B4D8;
  color: #00B4D8;
  border-radius: 50px;
  padding: 12px 30px;
}

/* Gold / Premium */
.btn-gold {
  background: linear-gradient(90deg, #C9A84C, #F5D98B, #C9A84C);
  color: #1E1A2E;
  border-radius: 50px;
  font-weight: 700;
}
```

### 11.7 WhatsApp Floating Button
```
Fixed: bottom: 24px; right: 24px
Background: #25D366
Icon: WhatsApp SVG (white)
Pulse animation: every 3s
Tooltip: "Chat with us on WhatsApp"
```

---

## 12. Mobile & Performance Rules

### 12.1 Mobile Specifications
- Breakpoints: 375px (small mobile) | 768px (tablet) | 1024px (desktop) | 1440px (large)
- Touch targets: minimum 48×48px
- Font sizes: minimum 16px body on mobile (prevents iOS auto-zoom)
- Sticky "Book Now" bar: fixed bottom, full-width, 56px height
- Images: WebP format, lazy-loaded, responsive srcset

### 12.2 Performance Budget
- Page load: < 3 seconds on 3G (South African mobile network reality)
- Images: compress to < 200KB each, use WebP
- Google Fonts: preconnect + preload critical fonts
- Hero image: preload with `<link rel="preload">`
- No blocking JavaScript in `<head>`

### 12.3 Accessibility
- Colour contrast: minimum AA rating (WCAG 2.1)
- All images: descriptive alt text
- Form inputs: proper `<label>` associations
- Keyboard navigable
- Skip to main content link

---

## 13. v0 Build Instructions (Next.js 14 — App Router)

### 13.1 Tech Stack
| Layer | Choice | Reason |
|---|---|---|
| Framework | **Next.js 14 (App Router)** | SSR/SSG for SEO, file-based routing, Image optimisation |
| Styling | **Tailwind CSS** | Utility-first, fast builds, easy responsive design |
| Fonts | **next/font/google** | Zero layout shift, self-hosted automatically |
| Images | **next/image** | WebP auto-conversion, lazy loading, responsive srcset |
| SEO | **next/metadata API** | Per-page metadata, OpenGraph, structured data |
| Animations | **Framer Motion** | Scroll reveal, page transitions, hover states |
| Forms | **React Hook Form + Resend** | Contact form with email delivery |
| Maps | **Google Maps Embed API** | No SDK bloat, simple iframe approach |
| Reviews | **Google Places API** or **Elfsight widget** | Dynamic review fetching |

---

### 13.2 Project Folder Structure (App Router)

```
kedirose/
├── app/
│   ├── layout.tsx              ← Root layout (Nav + Footer + WhatsApp button)
│   ├── page.tsx                ← Home (/)
│   ├── about/
│   │   └── page.tsx            ← About Us
│   ├── services/
│   │   ├── page.tsx            ← Services Overview
│   │   ├── skin-treatments/page.tsx
│   │   ├── laser-aesthetics/page.tsx
│   │   ├── body-contouring/page.tsx
│   │   ├── nails-lashes-brows/page.tsx
│   │   └── wellness/page.tsx
│   ├── shop/page.tsx
│   ├── book/page.tsx
│   ├── reviews/page.tsx
│   ├── gallery/page.tsx
│   ├── blog/
│   │   ├── page.tsx            ← Blog listing
│   │   └── [slug]/page.tsx     ← Individual blog post (dynamic route)
│   ├── contact/page.tsx
│   ├── specials/page.tsx
│   └── api/
│       ├── contact/route.ts    ← Contact form API route
│       └── reviews/route.ts    ← Google Places API proxy
├── components/
│   ├── layout/
│   │   ├── Navbar.tsx
│   │   ├── Footer.tsx
│   │   └── WhatsAppButton.tsx
│   ├── ui/
│   │   ├── Button.tsx
│   │   ├── ServiceCard.tsx
│   │   ├── ReviewCard.tsx
│   │   ├── BeforeAfterSlider.tsx
│   │   └── BookingBanner.tsx
│   └── sections/
│       ├── HeroSection.tsx
│       ├── ServicesGrid.tsx
│       ├── ReviewsCarousel.tsx
│       └── InstagramFeed.tsx
├── lib/
│   ├── google-reviews.ts       ← Google Places API helper
│   └── metadata.ts             ← Shared metadata builder
├── public/
│   ├── images/
│   │   ├── logo-purple.jpg
│   │   └── logo-skin-round.jpg
│   └── favicon.ico
├── styles/
│   └── globals.css             ← CSS variables + Tailwind base
├── next.config.js
├── tailwind.config.ts
└── tsconfig.json
```

---

### 13.3 CSS Variables Setup (`styles/globals.css`)

```css
@tailwind base;
@tailwind components;
@tailwind utilities;

:root {
  --kedi-hot-pink:  #E91E8C;
  --kedi-purple:    #7B3FA0;
  --kedi-teal:      #00B4D8;
  --kedi-gold:      #C9A84C;
  --kedi-cream:     #FDF8F5;
  --kedi-charcoal:  #1E1A2E;
  --kedi-blush:     #FCEEF6;
  --kedi-white:     #FFFFFF;
}

body {
  background-color: var(--kedi-cream);
  color: var(--kedi-charcoal);
}
```

### 13.4 Tailwind Config (`tailwind.config.ts`)

```ts
import type { Config } from 'tailwindcss'

const config: Config = {
  content: ['./app/**/*.{ts,tsx}', './components/**/*.{ts,tsx}'],
  theme: {
    extend: {
      colors: {
        'kedi-pink':    '#E91E8C',
        'kedi-purple':  '#7B3FA0',
        'kedi-teal':    '#00B4D8',
        'kedi-gold':    '#C9A84C',
        'kedi-cream':   '#FDF8F5',
        'kedi-charcoal':'#1E1A2E',
        'kedi-blush':   '#FCEEF6',
      },
      fontFamily: {
        playfair: ['var(--font-playfair)', 'serif'],
        cormorant: ['var(--font-cormorant)', 'serif'],
        dm:        ['var(--font-dm-sans)', 'sans-serif'],
        montserrat:['var(--font-montserrat)', 'sans-serif'],
        josefin:   ['var(--font-josefin)', 'sans-serif'],
      },
    },
  },
  plugins: [],
}
export default config
```

---

### 13.5 Font Setup (`app/layout.tsx`)

```tsx
import {
  Playfair_Display,
  Cormorant_Garamond,
  DM_Sans,
  Montserrat,
  Josefin_Sans,
} from 'next/font/google'

const playfair = Playfair_Display({
  subsets: ['latin'],
  variable: '--font-playfair',
  display: 'swap',
})
const cormorant = Cormorant_Garamond({
  subsets: ['latin'],
  weight: ['300', '600', '700'],
  variable: '--font-cormorant',
  display: 'swap',
})
const dmSans = DM_Sans({
  subsets: ['latin'],
  variable: '--font-dm-sans',
  display: 'swap',
})
const montserrat = Montserrat({
  subsets: ['latin'],
  weight: ['600', '700'],
  variable: '--font-montserrat',
  display: 'swap',
})
const josefin = Josefin_Sans({
  subsets: ['latin'],
  variable: '--font-josefin',
  display: 'swap',
})

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en" className={`
      ${playfair.variable}
      ${cormorant.variable}
      ${dmSans.variable}
      ${montserrat.variable}
      ${josefin.variable}
    `}>
      <body className="font-dm bg-kedi-cream text-kedi-charcoal">
        <Navbar />
        <main>{children}</main>
        <Footer />
        <WhatsAppButton />
      </body>
    </html>
  )
}
```

---

### 13.6 SEO — Metadata API (per page example)

```tsx
// app/services/skin-treatments/page.tsx
import type { Metadata } from 'next'

export const metadata: Metadata = {
  title: 'Skin Treatments Kempton Park | Facials, Peels, Microneedling | Kedirose',
  description: 'Expert skin treatments in Kempton Park. Chemical peels, HydraFacial, microneedling, dermaplaning, acne & pigmentation treatments at Kedirose Beauty.',
  openGraph: {
    title: 'Skin Treatments | Kedirose Beauty Clinic',
    description: 'Glow-up with our expert skin treatments in Kempton Park.',
    url: 'https://www.kedirose.co.za/services/skin-treatments',
    siteName: 'Kedirose Beauty & Aesthetic Clinic',
    images: [{ url: '/images/og-skin-treatments.jpg', width: 1200, height: 630 }],
    locale: 'en_ZA',
    type: 'website',
  },
  alternates: {
    canonical: 'https://www.kedirose.co.za/services/skin-treatments',
  },
}
```

> **Add this pattern to every page** — swap out title, description, URL, and OG image per page.

---

### 13.7 LocalBusiness Schema (add to `app/layout.tsx`)

```tsx
// In your root layout <head>
<script
  type="application/ld+json"
  dangerouslySetInnerHTML={{
    __html: JSON.stringify({
      "@context": "https://schema.org",
      "@type": "BeautySalon",
      "name": "Kedirose Beauty & Aesthetic Clinic",
      "image": "https://www.kedirose.co.za/images/logo-skin-round.jpg",
      "url": "https://www.kedirose.co.za",
      "telephone": "+27735868652",
      "address": {
        "@type": "PostalAddress",
        "streetAddress": "4 Caledon Dr",
        "addressLocality": "Norkem Park, Kempton Park",
        "postalCode": "1618",
        "addressCountry": "ZA"
      },
      "openingHoursSpecification": [
        { "@type": "OpeningHoursSpecification", "dayOfWeek": ["Monday","Tuesday","Wednesday","Thursday","Friday"], "opens": "09:00", "closes": "17:00" },
        { "@type": "OpeningHoursSpecification", "dayOfWeek": "Saturday", "opens": "09:00", "closes": "17:00" },
        { "@type": "OpeningHoursSpecification", "dayOfWeek": "Sunday", "opens": "09:00", "closes": "15:00" }
      ],
      "sameAs": [
        "https://www.facebook.com/kedirosebeautyclinic/",
        "https://www.instagram.com/kedirose_beauty_clinic/",
        "https://www.tiktok.com/@kedirosebeautyclinic"
      ]
    })
  }}
/>
```

---

### 13.8 Next.js Image Component Usage

Always use `next/image` — never a plain `<img>` tag:

```tsx
import Image from 'next/image'

<Image
  src="/images/hydrafacial-treatment.jpg"
  alt="HydraFacial treatment at Kedirose Beauty Clinic Kempton Park"
  width={800}
  height={600}
  className="rounded-2xl object-cover"
  priority  // ← add this ONLY on above-the-fold hero images
/>
```

**Add allowed domains to `next.config.js`:**
```js
/** @type {import('next').NextConfig} */
const nextConfig = {
  images: {
    remotePatterns: [
      { protocol: 'https', hostname: 'lh3.googleusercontent.com' }, // Google avatars
      { protocol: 'https', hostname: 'maps.googleapis.com' },
    ],
  },
}
module.exports = nextConfig
```

---

### 13.9 SalonBridge Booking Embed

Because the SalonBridge widget is an `<iframe>`, wrap it in a Client Component:

```tsx
// components/ui/BookingWidget.tsx
'use client'

export default function BookingWidget() {
  return (
    <div className="w-full rounded-2xl overflow-hidden border-2 border-kedi-pink">
      <iframe
        src="https://kedirosebeautyandaestheticclinic.salonbridge.website/"
        width="100%"
        height="800"
        title="Book your appointment at Kedirose Beauty & Aesthetic Clinic"
        loading="lazy"
        style={{ border: 'none' }}
      />
    </div>
  )
}
```

---

### 13.10 Google Maps Embed

```tsx
// components/ui/ClinicMap.tsx
export default function ClinicMap() {
  return (
    <iframe
      src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3582.4!2d28.2!3d-26.0!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x0%3A0x0!2sKedirose+Beauty+%26+Aesthetic+Clinic!5e0!3m2!1sen!2sza!4v1"
      width="100%"
      height="450"
      className="rounded-xl border-0"
      allowFullScreen
      loading="lazy"
      referrerPolicy="no-referrer-when-downgrade"
      title="Kedirose Beauty Clinic — 4 Caledon Dr, Norkem Park, Kempton Park"
    />
  )
}
```

> ⚠️ Replace the `src` URL with the actual embed link from your Google Maps listing (Maps → Share → Embed a map → Copy HTML).

---

### 13.11 Prompt Template for v0 (Next.js)

```
Build a Next.js 14 App Router page for Kedirose Beauty & Aesthetic Clinic.

Tech: Next.js 14, TypeScript, Tailwind CSS, Framer Motion, next/image, next/font

Brand colours (use as Tailwind custom colours):
- kedi-pink: #E91E8C (primary CTAs)
- kedi-purple: #7B3FA0 (secondary headings)
- kedi-teal: #00B4D8 (accents)
- kedi-gold: #C9A84C (premium elements)
- kedi-cream: #FDF8F5 (page background)
- kedi-charcoal: #1E1A2E (body text)

Fonts (via next/font/google):
- Playfair Display — display headings
- DM Sans — body text
- Montserrat 600 — buttons

Design: Luxe warmth — elegant, feminine, South African beauty clinic. Mobile-first.
Animations: Framer Motion scroll-reveal (fadeInUp), hover lift on cards.

Page/Section to build: [DESCRIBE HERE]

Export as a default Server Component unless it needs interactivity,
then mark 'use client' only on that specific component.
```

---

### 13.12 Component Build Order (Next.js)

1. `tailwind.config.ts` — brand colours & fonts
2. `styles/globals.css` — CSS variables
3. `app/layout.tsx` — fonts, Navbar, Footer, WhatsApp button, Schema JSON-LD
4. `components/layout/Navbar.tsx` — sticky nav with mobile hamburger
5. `components/layout/Footer.tsx` — full footer
6. `components/layout/WhatsAppButton.tsx` — fixed float button
7. `app/page.tsx` — Home page (all sections)
8. `app/services/page.tsx` — Services overview
9. `app/services/[service]/page.tsx` — Dynamic service sub-pages
10. `app/book/page.tsx` — BookingWidget + policy
11. `app/reviews/page.tsx` — Google reviews grid
12. `app/gallery/page.tsx` — Filterable before/after gallery
13. `app/blog/page.tsx` + `app/blog/[slug]/page.tsx` — Blog
14. `app/shop/page.tsx` — Product grid
15. `app/contact/page.tsx` — Map + form
16. `app/about/page.tsx` — Story + team
17. `app/specials/page.tsx` — Packages + countdown

---

## Quick Reference Card

```
BUSINESS DETAILS (use consistently across all pages & meta)
────────────────────────────────────────────────────────────
Name:      Kedirose Beauty & Aesthetic Clinic
Address:   4 Caledon Dr, Norkem Park, Kempton Park, 1618
Phone:     073 586 8652 (also +27 72 126 0816)
Email:     info@kedirose.co.za
Website:   www.kedirose.co.za
Hours:     Mon–Fri 09:00–17:00 | Sat 09:00–17:00 | Sun 09:00–15:00
Reg:       K2022526947 (est. June 2022)

SOCIAL & BOOKING LINKS
────────────────────────────────────────────────────────────
Facebook:  https://www.facebook.com/kedirosebeautyclinic/
Instagram: https://www.instagram.com/kedirose_beauty_clinic/
TikTok:    https://www.tiktok.com/@kedirosebeautyclinic
Booking:   https://kedirosebeautyandaestheticclinic.salonbridge.website/
WhatsApp:  https://wa.me/27735868652
Reviews:   https://share.google/MWz9g75eNtmPj22Am

PAYMENT (display on booking page)
────────────────────────────────────────────────────────────
Bank:      FNB
Account:   Kedirose Beauty & Aesthetic Clinic
Acc No:    63006713548
Type:      Cheque
Deposit:   50% required to confirm booking
```

---

*Document prepared for Kedirose Beauty & Aesthetic Clinic — kedirose.co.za*
*Version 1.1 | Next.js 14 (App Router) | March 2026*
