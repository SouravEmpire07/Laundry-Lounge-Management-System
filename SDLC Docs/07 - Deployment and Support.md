# Deployment and Support

**Project:** Laundry Lounge Management System
**Version:** 0.1 (Draft) · **Date:** 1 Dec 2026

This document explains how we launch the system and look after it afterwards.

---

## 1. Before launch

- [ ] Owner has signed off the trial week
- [ ] Website name and security padlock set up
- [ ] SMS login codes tested on real phone numbers
- [ ] Price list, GST details and shop details entered
- [ ] Staff logins created
- [ ] Backups running, and a restore tested
- [ ] Shop computer set up to print slips straight away
- [ ] Delivery app installed on delivery phones, with camera and location allowed

## 2. Launch day

- [ ] Add existing customers, if there are any
- [ ] Remove all test data
- [ ] Set the shop to "Accepting orders"
- [ ] Take the first real order together, start to finish
- [ ] Our team is on call all day

Orders taken on paper before launch are finished on paper. Only new orders go into the system.

## 3. Training

| Who | How long | What they learn |
|-----|----------|-----------------|
| Owner | 2 hours | Everything, including prices, staff, reports and business accounts |
| Counter staff | 1 hour | Taking orders, printing slips, handover and search |
| Operators | 30 minutes | Order board, moving orders, stain photos |
| Delivery staff | 45 minutes | Jobs, pickups, payment at the door, photo proof |

Each role also gets a one-page printed guide to keep at the counter.

## 4. Updates after launch

- Every change is checked on the test system before it goes live.
- Updates go live after shop hours, never on weekends.
- If an update causes a problem, we can switch back to the previous version in under a minute.
- The owner gets a short note listing what changed.

## 5. Keeping an eye on things

- We are alerted straight away if the site goes down or something breaks.
- We check every morning that the daily jobs ran: reminders, storage charges and backups.

## 6. If something goes badly wrong

- Data is backed up every night (see the Technical Specification).
- If we have to restore, we aim to have the system running again within 4 hours, with at most one day of data lost.
- We practise a restore every 3 months.

## 7. Support

**First 2 weeks after launch:** a 10-minute call with the shop every day, and quick fixes.

**After that:**

| Problem | Example | We reply within | We fix within |
|---------|---------|-----------------|---------------|
| Shop can't work | Site down, can't take orders | 1 hour | Same day |
| Main feature broken | Alerts not sending | 4 hours | 2 working days |
| Small issue | A report shows the wrong filter | 1 working day | Next update |
| New request | A new report | 2 working days | Planned as a change |

Support hours: Monday to Saturday, 9 am to 8 pm. To be confirmed in the support contract.

To report a problem, send a WhatsApp message or email with a screenshot, the token or order number, and the time.

## 8. What Laundry Lounge owns

These are set up in Laundry Lounge's name:

- the website name,
- the database and hosting accounts (we are added as helpers),
- the backup storage,
- the SMS registration,
- the source code.

At the end of the contract, Laundry Lounge gets the code, all passwords, these documents and a full copy of their data.

## 9. Regular upkeep

- **Monthly:** software and security updates, check running costs.
- **Every 3 months:** check backups and practise a restore.
- **Every 1 April:** check the new financial year's bill numbers started correctly.
- **Yearly:** change secret keys, or sooner if someone with access leaves.
