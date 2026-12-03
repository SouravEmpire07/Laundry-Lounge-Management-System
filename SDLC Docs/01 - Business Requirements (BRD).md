# Business Requirements (BRD)

**Project:** Laundry Lounge Management System
**Version:** 0.1 (Draft) · **Date:** 28 Nov 2026

---

## 1. What we are building

One system to run Laundry Lounge: taking orders, tracking them, billing, and pickup and delivery. It has three parts:

- **Shop app** for the owner and staff at the counter.
- **Delivery app** on the delivery staff's phones.
- **Customer website** where customers track orders and book pickups.

## 2. Problems today

- Bills are worked out by hand, so mistakes happen.
- Nobody can see at a glance where each order is.
- Customers call the shop to ask if their clothes are ready.
- Stained or damaged items are handled over the phone, with no record.
- Clothes that are never collected pile up.
- The owner can't easily see daily sales or who did what.

## 3. What we want to achieve

- Take a new order in under 2 minutes, with the bill worked out automatically.
- Find any order in seconds by token, order number or phone number.
- Let customers check their order status online instead of calling.
- Send collection reminders and add storage charges automatically.
- Give the owner a daily summary on their phone.
- Create a correct GST bill for every order.

## 4. Who will use it

- **Owner:** sees everything and controls prices, staff and settings.
- **Counter staff:** take orders, print slips and take payment.
- **Operators:** move orders through washing, drying and ironing.
- **Delivery staff:** pick up and drop off orders at customers' homes.
- **Customers:** track orders, book pickups, approve stain photos and view bills.
- **Business customers:** same as customers, but billed monthly.

## 5. What is included

1. **Taking orders:** find the customer by phone, pick services, enter weight, automatic bill, token, printed slip.
2. **Tracking orders:** order stages, stain approval, live order board, overdue alerts, collection reminders.
3. **Pickup and delivery:** delivery app, pickup at the door, payment at the door, photo proof of delivery.
4. **Customer website:** track orders, book pickups, approve stain photos, download bills, get alerts, give ratings.
5. **Billing:** GST bills; payment by cash, UPI or card.
6. **Customers and plans:** customer list, monthly plans, business accounts.
7. **Owner reports:** daily summary, sales reports, staff activity.
8. **Settings:** change prices, staff logins, "shop is full" switch, daily backup.

## 6. Extras the client can choose later

Weighing scale connection, RFID bucket tags, WhatsApp alerts, more than one branch, and working without internet. These are not in the main price. They can be added at any time.

## 7. What is not included

- Online payment on the website. Customers pay at handover.
- Part payments or advance payments for orders.
- Apps on the Play Store or App Store. The delivery app and website work in the phone's browser and can be added to the home screen.
- Stock of detergents and supplies.
- Staff salary and attendance.
- Connection to accounting software like Tally. Reports can be exported to Excel instead.

## 8. Shop rules the system will follow

1. One order gets one token and one bill, even if it has more than one service.
2. Prices come from the price list. Staff can only raise the price on "starting from" items, never lower it. Every change is recorded.
3. Two open orders can't use the same token.
4. Orders move through: Received, Washing, Drying, Ironing/Folding, Ready, Delivered.
5. Full payment at handover by cash, UPI or card.
6. If an order isn't collected after it's ready: reminders on day 10 and day 14, a 25% storage charge after day 15, and it is marked for donation on day 30.
7. Business customers don't pay at handover. They get one bill a month.
8. Customers only see their own orders.

## 9. What we are assuming

- One shop to start with.
- The shop has internet, a computer or tablet, and a receipt printer.
- Delivery staff have Android phones with a camera and GPS.
- The client gives us the full price list, GST details and logo before we start.

## 10. Things to know early

- **SMS login takes time to set up.** Customers log in with a code sent by SMS. In India, SMS needs a government registration (called DLT) that can take 1 to 3 weeks. We will start it in the first week.
- **iPhone alerts need one extra step.** iPhone users must add the website to their home screen to get alerts. Android users don't.

## 11. Questions for Laundry Lounge

1. How do kg slabs work? A fixed price for each range ("up to 5 kg = ₹300"), or a price per kg that changes with the range?
2. Do your prices include GST or not? What is your GSTIN?
3. Is the 25% storage charge added once, or again every 15 days?
4. If a customer doesn't reply about a stained item, what should we do, and after how many days?
5. How much extra is Express, and how fast is it?
6. How many days does each service normally take?
7. How are monthly plans paid for? Upfront?
8. Does unused plan weight carry over to the next month?
9. Which receipt printer do you have?
10. What pickup time slots do you offer, and how many pickups per slot?
11. Is there a delivery charge? Does it depend on distance or order value?
12. Which extras do you want now?

## 12. Sign-off

| Name | Role | Signature | Date |
|------|------|-----------|------|
| | Owner, Laundry Lounge | | |
| | Project Manager | | |
