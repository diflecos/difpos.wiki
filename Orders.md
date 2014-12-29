# Intro
Orders are composed of order-items. Each order-item may be: 
- a product-item
- a product-item + 1 discount/special offer at product-item level
- a service
- a service + discount/special offer at service-level
- a pack (several product-items + a discount/special offer at pack level)
- a discount/special offer at order level

# Order-items
Each order is composed of a bunch of order-items. These order-items are in charge of grouping items (if dealing with a pack), grouping items with discounts (when dealing with discounts at item, product, variant, category level)

The goal of an order-item is to encapsulate what is sold and the price at which it has been sold so that it can be easily returned. In order for this goal to be met the following requirements must be respected: 
- the order-item must hold the price paid for the item(s)/service(s) being sold in the order-item  (thus the price of the item(s)/service(s) minus the discount)
- the order-item must have a flag indicating whether it has been returned or not

# Intervinients
Each order has several intervinients (that can either be persons or companies): 
- customer
- supplier --> the company associated with the store
- carrier --> not always

# Invoice and Delivery Note
Each order has one and only one invoice (with the intervinients defined above) and one or several delivery notes




