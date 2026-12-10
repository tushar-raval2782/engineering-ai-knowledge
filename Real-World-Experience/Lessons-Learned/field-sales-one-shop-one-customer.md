---
title: "One Shop, One Customer on the Village Route"
slug: field-sales-one-shop-one-customer
status: draft
created: 2026-12-12
updated: 2026-12-12
content_category: Real-World Software Engineering
topics:
  - Odoo
  - Flutter
  - field sales
  - customer data
level: intermediate
summary: "A village tag, a weekday, and a walk order put the order, the phone call, and the past orders on one customer."
---

![A salesperson on a village lane, phone open to the route, beside a shop and a loaded three-wheeler](../../assets/images/field-sales/route-0.jpeg)

> A shop is one customer. The route is the list of those customers for today's villages, in the order of the walk. A name typed at the counter is only a label, and for a while it was how one shop became many customers.

## Introduction

The Routes tab is the last tab on the field-sales phone: Home, Cart, Orders, Routes. It opens on today's weekday. Under that day it shows village cards. Inside a village, each shop is one row. Tap the row and the cart is for that customer. Home is next, then the products, then the order. The same row can call the shop, and it can open that shop's previous orders.

Odoo already had customers. The early phone also let a salesperson create one, from whatever name they typed or spoke. This note is about that split, and about the master list that the daily walk uses now. The order queue, and the difference between a booked order and a paid bill, is the earlier note [What a Field Sales Phone Has to Do That the ERP Does Not](field-sales-phone-and-the-erp.md).

## Why it matters

In the first months, every salesperson created customers in their own words.

Some used the owner's name. Some used the shop name. Some misspelled a name they already knew. Some used the phone keyboard's voice typing at the counter. A mouth freshener was often still in the mouth, so the transcript was a different string. Some salespeople only understand Gujlish, the local language written in English letters. They do not read an English shop name or Gujarati script, so the name they saved was the Gujlish spelling they speak. Each of those strings became a new customer.

Credit, past orders, and the mobile number then sat on different records for the same physical shop. A later visit could not show one balance or one history, because the system had no single customer to open.

The expensive mistakes were:

- A second customer for a shop that already existed, because the new text did not match the old text.
- A credit balance that looked small, because the rest of it was on another name.
- A salesperson searching for a shop they visit every week, and creating it again when the search missed.
- A phone call or a "what did they take last time?" that had no single record to open, so the salesperson had to ask the office, another salesperson, or the shopkeeper.

Fuzzy match on the name does not fix this. The variants are not spellings of one canonical string. The owner's name, the board on the shop, a Gujlish spelling, and a voice transcript taken with a mouth freshener in the mouth are different sentences. The stable record is the customer that was saved once, then placed on the village and on the walk.

## How it works

The shops were entered once, with a mobile number and the name we keep. Each shop is a customer in Odoo, with a Latin name, a Gujarati name when we have it, and a phone number.

The village is a contact tag on that customer. The tag is the village name, in English and in Gujarati. Two facts make it a route:

- The weekday of the visit. One weekday per village, Monday through Sunday.
- The walk order on the shop. 1 is the first stop in that village, 2 the next. A shop that was never numbered is listed after the numbered ones.

The tag also has a company. The phone asks Odoo as the signed-in company, and the village list is only that company's tags for the selected day.

```mermaid
flowchart TD
  open[Open Routes] --> today[Today's weekday is selected]
  today --> tags[Village tags whose weekday is that day]
  tags --> shops[Active customers on that tag]
  shops --> order[Sequence 1, 2, 3, then unnumbered]
  order --> row[One row for that customer]
  row --> call[Call the saved phone]
  row --> history[Previous orders for that customer]
  row --> pick[Tap the row]
  pick --> home[Cart is that customer, Home opens]
```

The phone counts Monday as day 1 and Sunday as day 7. Odoo counts Monday as the first day, one number lower. The Routes tab resets to today each time it becomes visible, and the phone subtracts one before it asks for that day's villages. Forget the subtraction and Monday shows Tuesday's villages.

<img class="phone" src="../../assets/images/field-sales/route-1.jpeg" alt="Routes tab: Tuesday selected, village cards with shop counts" width="300">

Tuesday is selected in that shot. Each card is a village tag for that weekday, and the count is how many active customers carry the tag.

The phone asks Odoo for the villages of the selected day. Each card shows how many active customers carry that village tag for the signed-in company. Opening a village lists those customers. Numbered shops come first. Shops that were never numbered come after them, then by name. Sort the missing number as zero and those shops jump to the front, so the walk starts at a stop that was never given a place.

The village card uses the Gujarati name when the salesperson's language is Gujarati, and the English name otherwise. The shop row shows the Gujarati name and the Latin name when both exist. The Latin line is also the Gujlish line: the local language written in English letters. A salesperson who only understands Gujlish can read that row and pick the shop, without typing another spelling. When a walk order is set, that number is on the row too.

<img class="phone" src="../../assets/images/field-sales/route-2.jpeg" alt="Village shop list, with a call button and an order-history button on each row" width="300">

Two actions sit on that row, and both use the saved customer, not a name the salesperson types.

The phone button dials the number stored on the customer. If the shopkeeper is not at the counter, the salesperson calls from the list and confirms, without searching chats or asking someone else for the number. A row with no usable phone leaves the button disabled.

The history button opens that customer's past orders. The salesperson sees what this shop ordered before, on the spot, without calling the office or another salesperson. A tap on one of those orders opens the lines. History is empty of meaning if the old visits were saved under other names. That is the same identity problem: the button can only show orders that were booked on this customer.

Tap the row itself and the cart customer becomes that shop. The screen returns to Home. Products and the order are for that customer. The salesperson does not type a name for a shop that is already on the route.

## Practical example

Python 3.12, standard library only. This does not call Odoo. It is the two rules the phone and the server share: which day string to send, and which shop comes next on the walk.

```python
def dart_weekday_to_odoo(dart_weekday: int) -> str:
    """Flutter DateTime.weekday is Monday=1 … Sunday=7.

    The village tag stores Monday="0" … Sunday="6".
    """
    if dart_weekday not in range(1, 8):
        raise ValueError("dart weekday must be 1..7")
    return str(dart_weekday - 1)


def walk_order(sequence: int, name: str) -> tuple[int, int, str]:
    """Sequence 0 was never numbered, so it sorts after 1, 2, 3…"""
    unnumbered = 0 if sequence > 0 else 1
    return (unnumbered, sequence if sequence > 0 else 0, name.casefold())


def main() -> None:
    assert dart_weekday_to_odoo(1) == "0"  # Monday
    assert dart_weekday_to_odoo(3) == "2"  # Wednesday

    shops = [
        {"name": "Second stop", "sequence": 2},
        {"name": "Not numbered yet", "sequence": 0},
        {"name": "First stop", "sequence": 1},
    ]
    ordered = sorted(
        shops,
        key=lambda shop: walk_order(shop["sequence"], shop["name"]),
    )
    assert [shop["name"] for shop in ordered] == [
        "First stop",
        "Second stop",
        "Not numbered yet",
    ]


if __name__ == "__main__":
    main()
```

Wednesday on the phone must request Odoo day `"2"`. The walk prints "First stop", then "Second stop", then the shop that has no number. Send `3` unchanged and the list is Thursday's villages. Sort by the integer alone and "Not numbered yet" (`0`) becomes the first door.

The same rule applies to the customer. The same shop arrived as the owner's name, the shop name, a misspelling, a Gujlish spelling, or a voice transcript. Each of those used to be a new customer. On the route they are one row, because the row is the customer that already has the village tag and a place on the walk. The text on the row is the label. The saved customer is what the order, the credit, and the history use.

## Real-world application

The daily loop is now: open Routes, leave today selected (or tap another day), open the village. If the shopkeeper is not there, call from the row. If they need last time's order, open history from the row. Then tap the shop, add products, and place the order. Call, history, and the new order are the same customer.

That is the path that keeps new sales on the customer we loaded. A shop that is genuinely absent from the list can still be created from search on the cart. That path is the exception. It still accepts a typed name, which is how the duplicates started, so it stays a deliberate create with a phone number, and it is reviewed later onto a tag and a sequence. It is not the way to begin a visit that already has a stop.

What the screen does not repair is the history already split. Customers created under the old names are still in Odoo. New orders from the route attach to the customer we kept. Folding the old credit and the old orders onto that one customer is a data cleanup. The list does not do it.

The same pattern fits any counter app in front of an ERP where the human used to invent the account name:

1. Load the shop once, with the customer and the mobile number you will trust.
2. Group those accounts by the real-world round (here, a contact tag per village, one weekday on the tag).
3. Store the order of the round as data (`1`, `2`, `3`), and sort the unset values last.
4. Make the daily screen that list. Selecting a row selects the id. Call and history on that row use the same id, so a check before the conversation does not depend on someone else remembering.
5. Keep free-text create off the main path, because a new string is a new account.

## Key takeaways

- One physical shop needs one customer. Credit, the phone call, and order history follow that customer, not the spelling used on a given morning.
- From the village list the salesperson can call the saved number when the shopkeeper is not there, and can open previous orders without asking the office or another salesperson.
- The village is a contact tag with one weekday. The stop is a number on the customer. The phone opens on today, lists those villages, then the shops in walk order.
- Monday on the phone is one number higher than Monday in Odoo. Subtract one, or the villages are for the wrong day. A shop with no walk number belongs at the end of the list.
- Voice typing at the counter, with a mouth freshener in the mouth, produced a new name and therefore a new customer. A salesperson who only understands Gujlish had the same result: a local spelling that did not match the saved name. The route removes that step for shops already on the list.
- Old duplicate customers remain until they are merged. A shop that is not on the list can still be created by name, and that create has to be rare.

## References

- [Odoo 19 Contacts](https://www.odoo.com/documentation/19.0/applications/essentials/contacts.html) — customers and contact tags, the records the route lists
- [Flutter dates and times](https://api.flutter.dev/flutter/dart-core/DateTime/weekday.html) — Monday is 1, which the phone converts before asking Odoo for the villages
- [What a Field Sales Phone Has to Do That the ERP Does Not](field-sales-phone-and-the-erp.md) — the order queue this route feeds
