---
description: A delivery is known by the number it was admitted under.
dependencies: []
---

His words: “This is a string. The field tells us, the field position tells us what it is, so it shouldn't even say logical delivery, and it shouldn't have a bunch of fucking zeros.” “whatever is behind that gets redesigned properly and gets typed properly”. Of the module that held the id alone: “Shouldn't it have the rest of the code that you know it belongs to”.

```ethos sketch
Types
[ DeliveryId.Integer
  RequestId.String
  QueueEntry.{
    DeliveryId
    RequestId
    SentBy
    Delivery
    Message }
  SendAcceptance.{
    DeliveryId
    RequestId
    DeliveryState }
  DeliverySnapshot.{
    DeliveryCursor
    DeliveryId
    RequestId
    SentBy
    Faculty
    DeliveryState } ]
```

What a sender is answered, the request's short id and then the delivery's number:

```datom
SendAccepted.{ 0bds 9584 Queued }
```

| as built | becomes |
|---|---|
| `LogicalDeliveryId.String`, written `logical-delivery-00000000000000009584` | `DeliveryId.Integer`, written `9584` |
| the id made from the cursor of admission, by `format!("logical-delivery-{cursor:020}")` | the cursor of admission itself |
| `SendAcceptance.{ LogicalDeliveryId RequestId DeliveryCursor DeliveryState }`, one number written twice | `SendAcceptance.{ DeliveryId RequestId DeliveryState }` |
| the rows of the Matrix keyed by the String | keyed by the Integer |
| `Address` in a delivery | `Faculty`, as vision faculty-name 0 has it |

A caller sees the number in SendAccepted and in a debugging query, and nowhere else: the list of faculties carries no delivery, and `Queues` shows a queued message as it would land in the prompt, under its short id.

A guess, for the builder to find out: a delivery's later events take cursors of their own, which is why `DeliverySnapshot` keeps a `DeliveryCursor` beside the `DeliveryId`. If they do not, the cursor leaves it.

What points into the code: /tmp/claude-1001/s/851254749272/scratchpad/behind-metaflows-and-logical-delivery.md, and the passages in /tmp/metaflows-listed-logical-delivery-l76r.txt.
