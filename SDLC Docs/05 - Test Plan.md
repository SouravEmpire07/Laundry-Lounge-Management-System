# Test Plan

**Project:** Laundry Lounge Management System
**Version:** 0.1 (Draft) · **Date:** 30 Nov 2026

This document explains how we check that everything works before the shop starts using it.

---

## 1. How we test

1. **Automatic checks.** Every time a developer changes something, the computer re-checks prices, bills and security. If anything fails, the change is blocked.
2. **Tester checks.** Our tester tries every feature by hand at the end of each 2-week cycle.
3. **Real devices.** We test on the actual shop computer, receipt printer, delivery phone and an iPhone.
4. **Trial week at the shop.** Laundry Lounge staff use the system for a week before launch (see section 4).

## 2. What must be perfect

These are the most important things to get right. We test each one many times.

**Money**
- Every type of price (kg slab, per piece, single/double, sq ft, panel, Express) gives the right total.
- A weight exactly on a slab edge, like 5.00 kg, uses the right slab.
- Staff can't lower a price.
- Monthly plans are used correctly, and only the extra is charged.
- GST is worked out correctly.

**Bills**
- Bill numbers never skip or repeat, even when many orders close at once.
- Numbering starts again on 1 April.
- An order can't close until the full amount is paid.

**Tokens**
- Two open orders can never have the same token.
- A token can be reused once its order is closed.

**Privacy**
- A customer can't see another customer's orders or photos.
- Delivery staff only see their own jobs.
- Counter staff can't change prices or see reports.
- A blocked staff login stops working at once.

**Uncollected orders**
- Reminders go out on day 10 and 14, once each.
- The 25% storage charge is added once, after day 15.
- Orders are marked for donation on day 30.

**Everyday use**
- The slip prints fully, with nothing cut off.
- The order board updates on other screens within 3 seconds.
- The delivery app works on slow mobile data, and the camera and location work.
- Alerts arrive on Android and iPhone.

## 3. Problem levels

| Level | Meaning | Example | Must fix before launch? |
|-------|---------|---------|-------------------------|
| Critical | Money, data or privacy is wrong | Wrong bill total | Yes, same day |
| Major | Can't do a main task | Slip won't print | Yes |
| Minor | Small issue with a workaround | A filter resets | Can wait |

## 4. Trial week at the shop

- **When:** the week before launch.
- **Who:** the owner, one counter staff member, one operator and one delivery person.
- **How:** run the normal day's orders on both the new system and the current method, then compare the totals at the end of each day.
- **Finish:** the owner signs off when they are happy.

## 5. We launch only when

- all Critical and Major problems are fixed,
- every feature has passed testing,
- the owner has signed off the trial week,
- we have tested restoring a backup.

Test data is made up. Real customer data is never used for testing.
