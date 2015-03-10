# Intro
Orders are composed of one or many order-items and one or many order discounts (associated at special offers at order, store or brand level). 

Order-items may contain: 
- either a product-item, a service or a pack (several product-items + services)
- one or many order-item discounts associated. In that case, each of the discounts will be linked to a special offer at whatever level.

# Order-items
Each order is composed of a bunch of order-items. These order-items are in charge of grouping items (if dealing with a pack) and grouping items with discounts (when dealing with discounts at item, product, variant, category level)

The goal of an order-item is to encapsulate what is sold and the price at which it has been sold so that it can be easily returned. In order for this goal to be met the following requirements must be respected: 
- the order-item must hold the price paid for the item(s)/service(s) being sold in the order-item  (thus the price of the item(s)/service(s) minus the discount)
- the order-item must have a flag indicating whether it has been returned or not

Order-items may be created from stock items (the name, description and price will then be filled out automatically from the barcode) or they can be created by hand by the user (the user will enter name, description and price). If the order-items are created by the user then no discounts will be recorded (if there are any discounts available we will incorporate them automatically in the final order-item price)?  --> verificar porque puede ser que queramos que sea distinto el tema y que aparezca en el ticket que tal prenda lleva un descuento...

# Intervinients
Each order has several intervinients (that can either be persons or companies): 
- customer
- supplier --> the company associated with the store
- carrier --> not always

# Invoice and Delivery Note
Each order has one and only one invoice (with the intervinients defined above) and one or several delivery notes




