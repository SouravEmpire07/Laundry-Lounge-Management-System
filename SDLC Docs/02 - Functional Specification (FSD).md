# Functional Specification (FSD)

**Project:** Laundry Lounge Management System
**Version:** 0.1 (Draft) · **Date:** 28 Nov 2026

This document explains how each part of the system works, in simple steps.

---

## 1. The life of an order

Every order moves through these stages:

1. **Received:** the clothes are taken in.
2. **Washing**
3. **Drying**
4. **Ironing / Folding**
5. **Ready:** waiting for pickup or delivery.
6. **Delivered:** handed over and paid. The order is closed.

Some stages are skipped when they don't apply. For example, Steam Press goes straight from Received to Ironing.

An order can be put **On Hold** at any stage before Ready if an item is stained or damaged. Once the customer decides, it goes back to the stage it was in.

Only the owner can cancel an order, and must give a reason.

---

## 2. Taking an order

1. Staff type the customer's phone number.
   - If the customer has been before, their name, address and any open orders appear.
   - If not, staff add their name and address.
2. Staff choose the services: Wash & Fold, Steam Press or Dry Clean. One order can have all three.
3. Staff add the items:
   - For Wash & Fold, they type the weight. The system picks the right kg slab.
   - For other items, they pick the item and the quantity.
4. The bill is worked out automatically from the price list. It handles kg slabs, per piece, single/double, per sq ft, per panel and Express.
5. For "starting from" items like blazers or boots, staff can raise the price and must give a reason. They can't lower it.
6. Staff type the token number from the tag or bucket. If another open order is already using that token, the system says so.
7. Staff save the order and the slip prints.

**The slip shows:** order number, token, date, due date, customer name, items, weight or pieces, amount, and a link to track the order online.

---

## 3. Tracking orders

**Order board.** One screen shows every open order, sorted into columns by stage. It updates on its own when anyone changes an order. Late orders show in red. Orders on hold show in amber.

**Moving an order.** Staff tap "Next" on the board, or type the token, to move an order to the next stage. The system records who did it and when.

**Stained or damaged items:**
1. The operator taps "Put on hold", picks the reason (stain, tear, colour bleed, other) and takes up to 5 photos.
2. The customer gets an alert and sees the photos on the website.
3. The customer chooses "Clean anyway" or "Return as is".
4. The order goes back to where it was. If the customer doesn't reply in time, the order shows on the late list so staff can call them.

**Marking ready.** Staff type the token and tap "Ready for pickup" or "Ready for delivery". The customer gets an alert. For delivery, a drop-off job is sent to the delivery staff.

**Handover at the shop:**
1. Staff type the token.
2. The bill appears, including any storage charge.
3. The customer pays by cash, UPI or card.
4. Staff confirm the payment. The order closes, the GST bill is created and the token is free to reuse.

**Search.** One search box finds orders by order number, token or phone number.

**Late orders list** shows:
- orders past their due date that aren't ready,
- orders ready but not collected for more than 3 days,
- orders on hold where the customer hasn't replied.

**Uncollected orders.** The system checks every morning and counts days from the day the order was marked Ready:

| Day | What happens |
|-----|--------------|
| 10 | Reminder sent to the customer |
| 14 | Final reminder: "storage charge starts tomorrow" |
| After 15 | 25% storage charge added to the bill |
| 30 | Order marked for donation. The owner decides what to do. |

The owner can remove a storage charge, but must give a reason.

---

## 4. Pickup and delivery

**The delivery app** shows each delivery person their own jobs for the day, split into Pickups and Drop-offs. Each job shows the customer's name, phone number (tap to call), address, map link and time slot. The owner or counter staff assign the jobs.

**Pickup at the door:**
1. The delivery person types the customer's phone number. The saved address comes up. If there isn't one, they add it.
2. They enter the load size, weight, services and token number.
3. The phone records the location automatically.
4. They save. The order appears on the shop's board as Received.

**Drop-off at the door:**
1. They type the token. The bill appears.
2. They collect cash or UPI.
3. They take a photo of the handed-over bag, or note that the customer confirmed.
4. They confirm. The order closes.

At the end of the day, the owner sees how much cash each delivery person collected.

---

## 5. Customer website

- **Login:** the customer types their phone number and gets a code by SMS. They stay logged in for 30 days.
- **My orders:** shows each order's current stage and due date, and whether the shop is taking new orders or is full.
- **Book a pickup:** choose an address, services, load size and time slot. Bookings are blocked when the shop is marked full.
- **Stain approval:** see the photos and choose "Clean anyway" or "Return as is".
- **Bills:** see past orders and download GST bills.
- **Alerts:** the customer is notified when an order is received, put on hold, ready, delivered, and before storage charges start.
- **Ratings:** after delivery, the customer gives 1 to 5 stars and an optional comment. The owner can reply.

---

## 6. Billing

**GST bill.** Created automatically when an order closes. It can be downloaded or shared on WhatsApp. It shows the shop's GSTIN, the bill number, items, tax and total.

Bill numbers run in order with no gaps, starting again each financial year, for example LL/26-27/00001. This is required for GST. A bill can't be edited once it's made. Mistakes are fixed with a credit note, by the owner only.

**Payment.** Cash, UPI or card, full amount at handover. For UPI, staff can show the shop's QR code on screen. Card payments use the shop's existing card machine.

---

## 7. Customers and plans

**Customer list.** Every customer's details, addresses, order history, total spent and preferences (like "no starch"). Preferences print on the slip. The owner can export the list to Excel.

**Monthly plans.** The owner creates plans such as:
- 30 kg Wash & Fold a month,
- 40 pieces of Steam Press a month,
- a lower per-kg rate for regular customers.

The plan is used up automatically at handover. Anything over the plan is charged at the normal price. Customers can see what's left on the website.

**Business accounts.** For hotels, PGs and hostels. Orders are not paid at handover. At the end of each month the system makes one bill for the whole month. The owner records payments and sees what is still owed.

---

## 8. Owner reports

- **Daily summary:** today's kg washed, orders in and out, sales, and money collected by cash, UPI and card.
- **Sales reports:** sales by service, busiest days and hours, how long orders take, uncollected clothes, top customers, how often items are put on hold, and average rating.
- **Staff activity:** who took in, weighed, priced, moved, delivered and handed over each order, and when.
- **Phone access:** all of this works on the owner's phone.

---

## 9. Settings (owner only)

- **Price list:** add or change services, items, slabs and prices at any time. New prices apply to new orders only.
- **Staff logins:** add or remove staff and choose what each person can do.
- **Shop full switch:** mark the shop as "Accepting orders" or "Full". Customers see it straight away, and online pickups are paused. Walk-in orders still work.
- **Daily backup:** all data is copied every day and kept for 30 days.

### Who can do what

| Task | Owner | Counter staff | Operator | Delivery staff |
|------|:-----:|:-------------:|:--------:|:--------------:|
| Take orders | Yes | Yes | | Yes |
| Move orders, put on hold | Yes | Yes | Yes | |
| Take payment | Yes | Yes | | Yes |
| Raise prices on "starting from" items | Yes | Yes | | |
| Cancel orders, remove storage charges | Yes | | | |
| Change prices, staff and settings | Yes | | | |
| See reports | Yes | | | |

---

## 10. Basic standards

- Pages open in under 2 seconds on mobile data.
- A change on one screen shows on other screens within 3 seconds.
- Works in Chrome on computers and Android phones, and Safari on iPhones.
- All data is stored in India and backed up daily.
- Built for up to 300 orders a day.
