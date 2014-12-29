# Intro
The session groups together a bunch of operations carried out by a cashier during a period of time. The main goals of the session are: 
- checking whether the cashier did well or not (cash management above all: initial/end cash counts, end session cash vs init next session cash verification, etc)
- finding out the economical result of the session

# Types of operations 
There are several types of operations that can happen during a session: 
- sales --> orders
- returns of order-items
- cash ins/outs
- session comments
- etc

# Economic result
Usually the economic result of the session will be positive since very likely there will be several sales. However, that has not to be so: it is possible that several returns occur which surpass the sales or there can be money outs adding to that result.

Can the economic results of the sessions be used to find out the economic result of the store during a period or is it better to find out directly from the tables of orders, returns, etc, etc?  Yes, since sessions make for partial results they should be fine to find out integrated results. However, it seems better the second option and to show the results disaggregated (total of orders, total of returns, total of money ins, total of money outs, etc)

