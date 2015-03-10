# Payments
Each order/reservation/etc has a payment associated. When the amount of the payment is equal to the amount of the sale/reservation/etc then we flag the sale as paid=TRUE. Each payment consists of one or several transactions (of the same or differentes types: cash, credit card, bank transfer, direct debit, etc, etc). 

El payment simplemente actúa como agrupador de varias trx y como enlace con el order o reserve al que están asociados.

# Transactions (trx)
A trx is a movement of money from one intervinient to another. It can be of several types (paypal, bank transfer, cash, etc). All the transations present the following common fields and some extra fields that will only be filled out depending on the trx type: 
- payment_id --> the payment to which it is linked
- trx_type --> enum(paypal, cash, direct debit, etc)
- flow_direction --> in/out  (to be codified either with the intervinients or with the sign of the amount)
- amount and currency_id
- effective_on
- rejected flag + reject_reason

Depending on the value of trx_type we can have other fields filled out: 
- trx_nbr (for credit cards, bank transfers, direct_debits, etc)
- card_id (for credit cards)
- identifiant (for electronic payments)
- electronic_payment_type (for electronic payments)
- coupon_id --> este igual ya no, ya que lo vamos a considerar como un descuento aplicable a una persona
- check_id and bank (for cheques)
- etc, etc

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
