# iBarter: barter marketplace and farm-direct group buying

**Swap the things you no longer use, and buy produce straight from farmers by splitting a harvest lot with other buyers.** iBarter is an Indonesian web app with two sides: a barter marketplace with offers, counter-offers and three-way trades, and *Patungan*, a group-buying flow where a producer's lot is only released once it is fully ordered.

![iBarter promo](assets/promo.gif)

**Stack:** Rust (axum, sqlx) as a single serverless function, PostgreSQL on Supabase (Auth, Storage, Realtime, RLS, pg_cron, pg_net), React 19, TypeScript, Vite, TanStack Query

**Source code:** private; available on request.

> The screenshots use local sample data (sample people, items and harvest lots), not real users or transactions.

## Features

### Patungan (group buying from producers)
- **Harvest lots.** A farmer, breeder or fish farmer opens a lot, for example 100 kg of sweet corn. The lot has a producer price per unit, a supermarket price for comparison, a minimum order and a closing date.
- **Partial orders.** Buyers order part of the lot (1 kg, 2 kg, 5 kg and so on) and can change or withdraw their order while the lot is still open.
- **Milestones.** Progress is marked at 25, 50 and 75 percent, and everyone in the lot is notified when one is passed. The buyer's own share is highlighted on the bar.
- **Lock and release.** A lot locks as soon as it is fully ordered. The producer then releases it, and every buyer receives their share and the amount they owe, for example 30 kg for Rp120,000.
- **Confirm receipt.** Buyers confirm when they have received their share.
- **Automatic expiry.** Lots that are not full by their closing date are closed by a scheduled job.
- **No money held.** Buyers pay the producer directly at pickup or delivery; iBarter does not hold any money.

### Barter
- **Browse and filter.** Search items by name, city, what you have and what you want.
- **Offer from a whole stall.** Open someone's stall and pick several of their items at once, with search and category filters. A balance scale weighs both sides, and either side can add cash to even it out.
- **Negotiate.** The other person can accept, reject or send a counter-offer. Every round is kept in a negotiation history with its balance, visible only to the people in the trade.
- **Three-way trades.** A background worker finds A gives to B, B to C, C to A loops when no two people match directly.
- **After agreement.** Chat with the other side, confirm the handover, and leave a review. Realtime notifications and handover reminders keep everyone informed.

### Engineering
- **Business rules as pure Rust.** Validation, the trade and lot life cycles, the value balance, matching, milestones and allocation have no I/O and are covered by unit tests.
- **Locking.** Every write runs in a transaction that locks rows in a fixed order, so one item cannot be accepted in two trades and a lot cannot be over-ordered.
- **Data access.** Row Level Security closes direct table access from the browser. Data goes through the Rust API; the browser uses Supabase only for sign-in, photo uploads and realtime notifications.
- **Background work.** Postgres triggers and pg_cron call the function for queued jobs and scheduled tasks.

| Patungan | Lot with milestones |
|---|---|
| ![](assets/screenshots/d-lots.png) | ![](assets/screenshots/d-lot.png) |
| **Producer: release and split** | **Open a harvest lot** |
| ![](assets/screenshots/d-producer.png) | ![](assets/screenshots/d-form.png) |
| **Offer from a whole stall** | **Negotiation history** |
| ![](assets/screenshots/d-compose.png) | ![](assets/screenshots/d-rounds.png) |
| **Browse items** | |
| ![](assets/screenshots/d-home.png) | |

## Mobile

<p>
  <img src="assets/screenshots/m-lots.png" width="200" alt="Patungan list on a phone" />
  <img src="assets/screenshots/m-lot.png" width="200" alt="Lot page on a phone" />
  <img src="assets/screenshots/m-compose.png" width="200" alt="Composing an offer on a phone" />
</p>

## Ringkasan (Bahasa Indonesia)

iBarter adalah aplikasi web untuk menukar barang dan untuk **patungan** membeli hasil panen langsung dari produsen.

**Patungan**
- Produsen membuka lot, misalnya 100 kg jagung, dengan harga produsen dan harga swalayan sebagai pembanding.
- Pembeli memesan sebagian. Kemajuan lot ditandai di 25, 50 dan 75 persen.
- Lot terkunci saat terpesan penuh. Setelah produsen mencairkannya, tiap pembeli mendapat bagian dan tagihannya.
- Lot yang tidak penuh sampai batas waktu ditutup otomatis.
- Pembayaran langsung ke produsen; iBarter tidak memegang uang.

**Barter**
- Tawar dari seluruh lapak seseorang, tambah uang bila perlu, lalu tawar-menawar.
- Riwayat tiap putaran tawar tersimpan.
- Ada barter segitiga, obrolan, ulasan, dan notifikasi realtime.

Tangkapan layar memakai data contoh lokal.

## Author

Alvin Ahmad ([@qalvinahmad](https://github.com/qalvinahmad))
