# LeadFlow Emlak

**The real-estate edition of [LeadFlow](https://github.com/zekotha444/leadflow-showcase): a CRM built for Turkish estate agencies.**
Listings, buyers, owners, showings and commissions in one place, with matching, WhatsApp sharing and portal integration.

> 🔒 The source code is private. This repository is a showcase of the product. Code walkthroughs are available on request.

## Promo video

[![Watch the promo video](screenshots/overview.jpg)](https://zekotha444.github.io/leadflow-emlak-showcase/video/LeadFlow-Emlak-Tanitim.mp4)

▶ [Watch the video](https://zekotha444.github.io/leadflow-emlak-showcase/video/LeadFlow-Emlak-Tanitim.mp4) (2 min 43 s, Turkish) · [Download](video/LeadFlow-Emlak-Tanitim.mp4)

## What it does

- **Portfolio:** listings for sale and rent with price history, deed and authorization details, up to 30 photos and a map pin.
- **Buyer matching:** each customer's search criteria are matched against the portfolio with a 0–100 score. New or cheaper listings alert the buyer's agent.
- **Showings:** scheduled visits with reminders, interest rating, and a digital showing document signed on screen.
- **Sharing:** ready WhatsApp and e-mail texts, a public listing page, and a personal selection link where the customer likes or rejects listings.
- **Portal messages:** inquiries from Sahibinden, Hepsiemlak, Emlakjet and Zingat become customers automatically, linked to the listing and its agent.
- **Price analysis:** asking price per m² compared with the office's own comparable listings and closed deals.
- **Owner report:** days on market, views, likes and showings, printable to PDF and e-mailed monthly.
- **Commissions:** deal records with agent/office split, VAT and withholding, collections, office expenses and net profit.
- **Authorization tracking:** reminders 30 and 7 days before an authorization ends, with a renewal message for the owner.
- **Office pool and mobile:** shared listings for the whole office, and every page works on a phone.

## Screenshots

| Dashboard | Price analysis |
|---|---|
| ![Dashboard](screenshots/dashboard.jpg) | ![Price analysis](screenshots/price-analysis.jpg) |
| **Sharing and map** | **Customer card** |
| ![Sharing](screenshots/sharing.jpg) | ![Customer](screenshots/customer.jpg) |
| **Commissions** | **Showing document** |
| ![Commissions](screenshots/commissions.jpg) | ![Showing document](screenshots/showing-document.jpg) |
| **Owner report** | **Mobile** |
| ![Owner report](screenshots/owner-report.jpg) | ![Mobile](screenshots/mobile.jpg) |

## How it is built

LeadFlow Emlak is not a fork. It is the same LeadFlow codebase with the real-estate module switched on, a real-estate seed package (Turkish pipeline stages, portal sources, tags and fields) and its own branding. Other sectors can follow the same way.

| Layer | Technology |
|---|---|
| Backend | ASP.NET Core (.NET 10), clean architecture |
| Database | PostgreSQL 17, EF Core migrations |
| Frontend | React 19, TypeScript, Tailwind CSS 4, Vite |
| Maps | OpenStreetMap tiles |
| Deployment | Docker Compose: Caddy (HTTPS), API, PostgreSQL, scheduled backups |

See the [LeadFlow showcase](https://github.com/zekotha444/leadflow-showcase) for the core CRM, architecture and operations.

---

*All data in the video and screenshots is sample data.*
