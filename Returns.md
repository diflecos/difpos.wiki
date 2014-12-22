# Intro
An item bought can be returned during a certain period of time for several reasons: 
- item damaged 
- other reasons (not liked, not needed, does not fit, etc)

In order for these returns to be made some rules must apply: 
- if the item is part of a pack the whole pack must be returned
- the return must be made during a pre-specified period of time 
- the order ticket must be presented

# Refund amount
In general, returns give birth to a refund (either in cash or other type of transaction or a coupon). In order to find out the exact amount to be refunded several rules apply: 
- if the item is part of a pack, then the pack as a whole must be returned and the amount to refund is the pack's price
- if the item was sold with a discount/special offer, then the refund must be for the items price - discount
- if the item was part of an order with an order discount/special offer then the amount to be refunded is... the item's price (we consider the order discount as still applicable since we have always the possibility to give back that refund in coupon form... Even if the item was damaged and we refund the whole price that can be taken as a compensation for the problem...)
- if the item's price was changed by the cashier at order time then the customer has right to a refund of the same quantity that he paid for that item. 

In general, the amount to be refunded is just the order-item amount. 

# Returns at the data model level
A return will be traited as another type of operation that can happen during a session, completely different from an order. The return record will just hold a reference of the order-item being returned and the payment record that realizes the refund (which consists of one or several transactions)
