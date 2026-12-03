# Screens and User Flows

**Project:** Laundry Lounge Management System
**Version:** 0.1 (Draft) · **Date:** 28 Nov 2026

These are rough sketches to agree on before design starts. Final colours and logo come from Laundry Lounge.

---

## 1. List of screens

**Shop app (owner and staff)**
1. Login
2. New order
3. Order board
4. Order details
5. Put on hold
6. Mark ready
7. Handover and payment
8. Search
9. Late and uncollected orders
10. Pickup requests and delivery jobs
11. Customers
12. Business accounts
13. Owner dashboard and reports
14. Staff activity
15. Ratings
16. Price list
17. Staff logins
18. Settings

**Delivery app**
1. Login
2. Today's jobs
3. New pickup
4. Drop-off and payment
5. My cash today

**Customer website**
1. Home page (services, prices, shop open or full)
2. Login
3. My orders
4. Order details and stain approval
5. Book a pickup
6. Bills
7. Alerts
8. Rate us
9. My profile and addresses

---

## 2. Sketches

### New order (shop)

```
+-------------------------------------------------------------+
| NEW ORDER                                     Shop: OPEN    |
+-------------------------------------------------------------+
| Phone: 98450 12345      Ravi Kumar, 12 orders               |
|                         Note: no starch                     |
+-------------------------------------------------------------+
| Wash & Fold    Weight: 4.35 kg                   Rs 300     |
| Steam Press    Shirt x 3                         Rs  45     |
| Dry Clean      Blazer x 1 (from Rs 250)          Rs 350     |
|                                     [+ Add item]            |
+-------------------------------------------------------------+
| Token: 17        Due: Thu 4 Dec        Total: Rs 820        |
|                                    [ SAVE & PRINT ]         |
+-------------------------------------------------------------+
```

### Order board (shop)

```
+------------+------------+------------+------------+------------+
| RECEIVED   | WASHING    | DRYING     | IRONING    | READY      |
+------------+------------+------------+------------+------------+
| Token 17   | Token 4    | Token 22   | Token 9    | Token 31   |
| Ravi       | Anu        | Sam        | Priya      | Kiran      |
| Due 4 Dec  | Due today  | Due 3 Dec  | LATE       | Day 12     |
| [Next]     | [Next]     | [Next]     | [Next]     |            |
+------------+------------+------------+------------+------------+
```

### Handover (shop)

```
+------------------------------------------+
| HANDOVER              Token: 31  [Find]  |
+------------------------------------------+
| Kiran S - Ready 12 days                  |
| Wash & Fold 6.2 kg              Rs 360   |
| GST                             Rs  65   |
| Total                           Rs 425   |
|                                          |
| Pay by:  (o) Cash  ( ) UPI  ( ) Card     |
|                                          |
|        [ CONFIRM PAYMENT ]               |
+------------------------------------------+
```

### New pickup (delivery phone)

```
+------------------------+
| NEW PICKUP             |
+------------------------+
| Phone: 9845012345      |
| Ravi Kumar             |
| 12, 4th Cross, HSR     |
|                        |
| Load: Small [Medium]   |
| Weight: 5.1 kg         |
| [x] Wash & Fold        |
| [ ] Steam Press        |
| [ ] Dry Clean          |
| Token: 42              |
| Location: saved        |
|                        |
|    [ SAVE PICKUP ]     |
+------------------------+
```

### My order (customer phone)

```
+------------------------+
| Order LL-2612-0042     |
| Token 17 - Due 4 Dec   |
+------------------------+
| Done:  Received        |
| Done:  Washing         |
| NOW:   On hold         |
| Next:  Ironing         |
| Next:  Ready           |
+------------------------+
| We found a stain on    |
| your white shirt.      |
| [photo] [photo]        |
|                        |
| [ CLEAN ANYWAY ]       |
| [ RETURN AS IS ]       |
+------------------------+
```

---

## 3. How people use it

**Walk-in customer**
1. Customer brings clothes. Staff enter the order and print the slip.
2. Operators move the order through each stage.
3. Staff mark it Ready. The customer gets an alert.
4. Customer comes back. Staff type the token, take payment and close the order.

**Pickup and delivery**
1. Customer books a pickup on the website.
2. Shop assigns it to a delivery person.
3. Delivery person collects the clothes and enters the order at the door.
4. Shop washes and marks it Ready for delivery.
5. Delivery person drops it off, takes payment and a photo.
6. Customer rates the service.

**Stained item**
1. Operator puts the order on hold and takes photos.
2. Customer sees the photos and chooses what to do.
3. Order continues.

**Clothes not collected**
1. Reminder on day 10 and day 14.
2. 25% storage charge after day 15.
3. Marked for donation on day 30. The owner decides.

---

## 4. Design rules

- Big buttons that are easy to tap.
- The token box is ready to type in as soon as the screen opens.
- Red means late, amber means on hold, green means ready. Each colour also has a word, so it's clear without colour.
- Amounts in Indian format (₹1,25,000). Dates like "4 Dec".
- Cancelling or removing a charge always asks for a reason.
