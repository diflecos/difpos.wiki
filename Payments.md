# Transactions (trx)
Each order has a payment associated. Each payment consists of one or several transactions (of the same or differentes types: cash, credit card, bank transfer, direct debit, etc, etc). 

A transaction may be rejected for several reasons: 
- a credit card or a direct debit trx's both can be rejected by the user 30 days after the payment
- a cheque might out of funds when cashed
- a Paypal trx may also be rejected
- a cash payment can be rejected because the bill is found out to be false afterwards
- etc, etc

When a trx is rejected (only admin or store manager)
1) the rejected flag must be set to TRUE
2) a rejection reason must be filled out 
3) the payment to which is linked should be decremented by the amount of the trx
4) the order/reservation linked to the payment should be marked as not payed  -->   in case of return/refund/etc the system should warn or even inhibit the operation
5) the session linked to the order must be marked as KO
