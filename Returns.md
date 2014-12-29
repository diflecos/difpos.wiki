# Intro
An item bought can be returned during a certain period of time for several reasons: 
- item damaged 
- other reasons (not liked, not needed, does not fit, etc)

In order for these returns to be made some rules must apply: 
- if the item is part of a pack the whole pack must be returned
- the return must be made during a pre-specified period of time 
- the order ticket must be presented

The general rules to apply for returns are:
- returns are carried out at order-item level --> only an order-item as a whole (with all the items and discounts that are contained) can be returned 
- the refund amount is the order-item price
- the cashier takes the responsability to check that all the items belonging to an order-item are returned, to check the condition of those items, to decide whether the item was initially damaged or not and whether to give back the money, a coupon, etc. 

# Refund amount
In general, returns give birth to a refund (either in cash or other type of transaction or a coupon). In order to find out the exact amount to be refunded several rules apply: 
- if the item is part of a pack, then the pack as a whole must be returned and the amount to refund is the pack's price
- if the item was sold with a discount/special offer, then the refund must be for the items price - discount
- if the item was part of an order with an order discount/special offer then the amount to be refunded is... the item's price (we consider the order discount as still applicable since we have always the possibility to give back that refund in coupon form... Even if the item was damaged and we refund the whole price that can be taken as a compensation for the problem...)
- if the item's price was changed by the cashier at order time then the customer has right to a refund of the same quantity that he paid for that item. 

In general, the amount to be refunded is just the order-item amount. 

The refund must be handled at the DB level as a new payment (this time it is the store who pays to the customer) with the transaction(s) associated. Thus, if a customer paid by cash something and five minutes later he comes back, returns it and we give it back the money that should be handled as two different cash trx's instead of just cancelling the first one.

# Returns at the data model level
A return will be treated as another type of operation that can happen during a session, completely different from an order. The return record will just hold (apart from the datetime, user, return reason, etc) a reference of the order-item being returned and the payment record that realizes the refund (which can consist of one or several transactions of different types).

In order to find out the total amount made during a session (or during several sessions) we will: 
1) add up all the orders' payments
2) substract each return payment occurred during the period of time
Once a session is closed the total amount made is fixed (if any of the items selled during the session is returned afterwards that will be taken into account in the session occurring). The only thing that can alter this amount is in case of a cancellation of operation (in this case everything will be done to have the same situation as if the operation cancelled had not existed)

VERY IMPORTANT: when entering a return of an order-item in the system, the first thing to do is to check out that the order-item was not already returned before! (--> either the order-item is flagged at return time or we check for an existing return affecting the order-item which seems less efficient)

Flow of events: 
1) Customer arrives with the item to be returned + sale ticket
2) POS operator scans sale ticket order, then selects by hand the order-item to be returned (up to him/her to check that all is correct, that every item of a pack is returned, etc)
3) The system checks whether the selected order-item is already returned (in that case it doesn't allow to continue the operation and allows to check the corresponding return operation)
4) A new return record is created linked to the session and linked to the order-item
5) A payment is created linked to the return record and the POS operator 
6) the item(s) returned must be made available for selling again
7) a new ticket for the order (without the returned items) must be printed out for the customer and the old ticket destroyed
