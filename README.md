# Chata Alexandra | Mountain chalet in Hřebečná near Abertamy

![Alexandra Abertamy website mockup](/public/images/content/ab-redesign-mockup.png)

> 🌐 Website preview - modern, responsive, built with **Next.js**  

[🚀 Open website](/)

> 🏔️ Website redesign, custom CMS and booking system for a private mountain chalet in the Ore Mountains - built with **Next.js 16** (App Router) + **TypeScript**.

---

## About the project

Chata Alexandra has stood in Hřebečná near Abertamy since **1927**. It is not a hotel rented by the room - the **whole chalet is rented as one unit** (min. 8 adults, up to 15 guests, 5 rooms). This project replaces the original one-page website without real booking with:

- 🌐 a new marketing website (Home | Accommodation | Booking & prices | Events & blog | Contact),
- 📅 a custom **booking system** (request-to-book, availability calendar, automatic price calculation, iCal sync with Booking.com),
- 🛠️ a simple **CMS** for managing bookings, events, the blog and the price list, protected by Supabase Auth.

---

## Tech stack

| Layer | Technology |
|---|---|
| Framework | Next.js 16 (App Router), TypeScript (strict) |
| Styling | Tailwind CSS v4 (`@theme`, design tokens), `tailwind-merge` |
| Animations | GSAP + `@gsap/react`, Lenis (smooth scroll) |
| DB / Auth / Storage | Supabase (Postgres, Auth, Storage) |
| Calendar and dates | `react-day-picker`, `date-fns` |
| Icons | `@phosphor-icons/react` |
| Emails | Resend |
| Cron (iCal sync) | Supabase scheduled Edge Functions / `pg_cron` |

---

## Running the project

```bash
npm install
npm run dev        # dev server (http://localhost:3000)
npm run build       # production build
npm run start       # run the build
npm run lint        # eslint
```

---

## Structure

```
app/                # routes (App Router)
components/
  buttons/          # shared UI components (Button with primary/secondary/tertiary/danger/light variants)
  layout/           # Navbar, HeroSection, wrappers (PageWrapper, RevealSection)
  animations/        # reusable animation hooks (useRevealAnimation with GSAP)
public/images/      # static images
```

---

## License

The software was custom-built for and is fully owned by the client, Alexandra, who has **unlimited rights** to use, modify and distribute it, including commercial and production use.

Without the client's explicit written consent, this software may not be redistributed, copied or used by third parties.

See the [LICENSE](LICENSE.txt) file for details.

---

**Author:** Bob Čermák 🛠️

> ⚡ The visual style is based on a warm "mountain lodge" aesthetic - wood, leather, pine needles, lots of cream space and large nature photos, with no stock photos of people.
