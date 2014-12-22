# Orders
Orders are composed of order-items. Each order-item may be: 
- a product-item
- a product-item + 1 discount/special offer at product-item level
- a service
- a service + discount/special offer at service-level
- a pack (several product-items + a discount/special offer at pack level)
- a discount/special offer at order level

Each order has several intervinients (that can either be persons or companies): 
- customer
- seller --> the company associated with the store
- carrier --> not always

Each order has one and only one invoice (with the intervinients defined above) and one or several delivery notes

# Payments
Each order has a one or several payments associated. Each payment consists of one or several transactions (of the same or differentes types). 


