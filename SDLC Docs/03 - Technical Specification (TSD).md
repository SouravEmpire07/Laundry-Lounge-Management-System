# Technical Specification (TSD)

**Project:** Laundry Lounge Management System
**Version:** 0.1 (Draft) · **Date:** 30 Nov 2026

This document explains how the system is built, in plain words.

---

## 1. The big picture

Everything runs online. The shop computer, delivery phones and customer phones all open the same system in a web browser. All information is stored in one secure database, hosted in Mumbai.

```
Shop computer  ─┐
Delivery phone ─┼──>  Laundry Lounge system  ──>  Secure database (Mumbai)
Customer phone ─┘     (one website, 3 parts)
```

There is nothing to install from an app store. Delivery staff and customers can add the website to their phone's home screen, and it works like an app.

## 2. Tools we will use

| Tool | What it does |
|------|--------------|
| **Next.js** | Builds the screens: shop app, delivery app and customer website, all in one |
| **Supabase** | Stores all the data, handles logins, stores photos, and updates screens live |
| **Vercel** | Hosts the website so people can open it |
| **MSG91** | Sends the SMS login codes to customers |
| **Sentry** | Tells us straight away if something breaks |

**Why these tools:** they are widely used, quick to build with, and cheap to run. One set of code covers all three parts, so changes are faster and cost less.

**What we decided against:**
- **Building our own server:** more work to set up and look after, and costs more.
- **Separate Play Store and App Store apps:** slower to build and update. The web version does everything needed.

## 3. What information we store

- **Customers:** name, phone number, addresses, preferences.
- **Price list:** services, items, kg slabs and prices.
- **Orders:** items, weight, prices, token, stage, due date.
- **Order history:** every change to an order, who made it and when.
- **Stain photos and delivery photos.**
- **Payments and GST bills.**
- **Delivery jobs:** who is picking up or dropping off what, and when.
- **Monthly plans and business accounts.**
- **Alerts and ratings.**
- **Staff logins and settings.**

## 4. How we stop mistakes

These rules are built into the database itself, so they can't be skipped by mistake:

- **No token clashes.** The database won't save two open orders with the same token, even if two staff save at the same moment.
- **Prices can only go up.** A price lower than the price list is rejected.
- **The system checks every bill.** The bill shown on screen is worked out again by the system before saving. That is the amount that counts.
- **Old orders keep their prices.** Each order stores the price at the time it was taken. Changing the price list later doesn't change old bills.
- **Bill numbers never skip.** Only one bill number is handed out at a time. If anything fails, the number isn't used, so there are no gaps and no repeats.
- **Order history can't be edited.** Every price change, stage change, payment and cancellation is recorded and can't be changed or deleted.
- **Storage charges are added only once,** even if the daily check runs twice.

## 5. Logins and who sees what

- **Customers** log in with their phone number and an SMS code.
- **Staff** log in with their phone number and a password. Only the owner can create staff logins.
- Staff are logged out after 12 hours. Customers stay logged in for 30 days.
- After 5 wrong codes, login is blocked for 15 minutes.
- The owner can block a staff login instantly. That person is logged out on every device.

The database itself checks who is asking before it shows anything. A customer can never see another customer's orders or photos, even by changing the web address. Delivery staff only see their own jobs.

## 6. Alerts

- Customers allow alerts once, and they then appear on their phone like app alerts.
- Every alert is also saved in a list on the website, in case the phone alert doesn't arrive.
- If an alert fails to send, the system tries again up to 3 times.
- WhatsApp alerts can be added later without changing anything else.

## 7. Printing slips

The slip is sized for the shop's receipt printer and prints straight away when an order is saved. No special software is needed. We set up the shop computer once so it prints without asking each time.

## 8. Photos and location

- Photos are taken with the phone camera and made smaller before upload, so they work on slow mobile data.
- Photos are private. Each photo link stops working after 10 minutes.
- The delivery phone records the location at each pickup and drop-off. If location is turned off, the order still saves.

## 9. Security

- All connections are encrypted (the padlock in the browser).
- Every person only sees what their role allows.
- Secret keys are kept on the server, never on phones or browsers.
- Too many login attempts are blocked.
- Software updates are checked monthly.
- Customer privacy follows India's data protection law (DPDP Act 2023). Customers agree to a privacy notice when they sign up, and data is stored in India.

## 10. Backups

- The database is backed up every day by Supabase and kept for 7 days.
- We also make our own copy every night, with all photos and bills, saved in Laundry Lounge's own cloud storage and kept for 30 days.
- Because the copy is in Laundry Lounge's own account, the data belongs to them, even if they change vendors.
- We test restoring a backup before launch and every 3 months.

## 11. Three copies of the system

| Copy | What it is for |
|------|----------------|
| **Development** | Where developers build and try things |
| **Testing** | Where our tester and the client check new features |
| **Live** | The real system used by the shop and customers |

Changes always go through Testing before they reach Live.

## 12. Monthly running cost (estimate)

| Item | Approx. cost |
|------|--------------|
| Supabase (database) | USD 25 a month |
| Vercel (hosting) | USD 20 a month |
| SMS login codes | About ₹0.20 per SMS |
| Website name (domain) | About ₹1,000 a year |
| Backup storage | Under USD 5 a month |

Prices change, so we will confirm them before launch.

## 13. Extras, if chosen later

- **Weighing scale:** the scale connects to the shop computer by cable, and the weight fills in by itself.
- **RFID tags:** a reader at the counter reads the bucket tag instead of staff typing the token.
- **WhatsApp alerts:** sent through an approved WhatsApp provider.
- **More branches:** we will prepare for this from day one, so adding a branch later is simple.
- **Working offline:** orders are saved on the device and sent when the internet comes back.

---

## For developers

- Stack: Next.js (App Router, TypeScript), Tailwind + shadcn/ui, Supabase (Postgres, Auth, Storage, Realtime, pg_cron, Edge Functions), Vercel, region Mumbai.
- Row Level Security on every table. Role is added to the login token with a Custom Access Token Hook.
- Token rule: partial unique index on `orders(token)` where status is open.
- Bill numbers: a counter row per financial year, locked inside the close-order transaction.
- Price is calculated in a shared TypeScript module, in the browser for preview and on the server before saving.
- Order history (`order_events`), invoices and audit log are append-only.
- Daily jobs (collection policy, B2B statements) run with pg_cron at 07:00 IST and are safe to run twice.
- Add a `branch_id` column to main tables from the start.
- Tests: Vitest (pricing), pgTAP (database security), Playwright (end-to-end).
- A full database design and API list will be written in sprint 1.
