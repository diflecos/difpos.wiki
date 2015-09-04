# Intro
The session groups together a bunch of operations carried out by a cashier during a period of time. The main goals of the session are: 
- checking whether the cashier did well or not (cash management above all: initial/end cash counts, end session cash vs init next session cash verification, etc)
- finding out the economical result of the session

# Types of operations 
There are several types of operations that can happen during a session: 
- sales --> orders
- returns of order-items
- reservations
- cash ins/outs

Session comments, cash checks at any time (begin/end for example), etc are explicitly not considered as operations! Even though they may be used to check the economic result of the session they do not share the same fields in database. 


# Economic result
Usually the economic result of the session will be positive since very likely there will be several sales. However, that has not to be so: it is possible that several returns occur which surpass the sales or there can be money outs adding to that result.

Can the economic results of the sessions be used to find out the economic result of the store during a period or is it better to find out directly from the tables of orders, returns, etc, etc?  Yes, since sessions make for partial results they should be fine to find out integrated results. However, it seems better the second option and to show the results disaggregated (total of orders, total of returns, total of money ins, total of money outs, etc)

# Cancellation of session operations
Each type of operation that can happen in a session can be cancelled afterwards. The meaning of this cancellation is that it was recorded on error for whatever reason, so the result of cancelling the operation should be as if it never existed. That means that in the event of a cancellation we must tweak everything to undo the changes introduced initially by the operation. For example: 
- if a sale is cancelled the economical result of the session must be changed to reflect it. The items of the sale that were marked down as *sold* must now be left as *unsold*, the payment and the trx's linked to it must now be invalidated, etc, etc
- if a reservation is cancelled the associated items must now be made again available for sale, the reservation payment undone, etc, etc

Who can cancel an operation? A user can cancel an operation realized during the session. In any other case it must be an admin -->  puede que un responsable de tienda también debiera poder hacerlo...

What does it involve at DB level to make a cancellation? The operation (sale, reservation, return, etc) and the payment must have a cancelled flag that will be activated

Can a cancellation be undone? Yes, if a user can cancel he/she should be able to undo the cancellation

La cancellation de una operación implica la modificación del resultado de una sesión? En ppio SÍ. Si no lo modificamos el resultado de la sesión no será coherente con la realidad, y por lo tanto no podremos utilizar las sesiones para encontrar el resultado económico durante un período. En cambio si lo modificamos los resultados de las sesiones variarán durante el tiempo (es decir, el resultado de una sesión puede ser diferente si lo consultamos justo al cierre o 2 meses más tarde, habiendo habido cancelaciones entre medias). En este segundo caso, si se hubieran tomado decisiones basadas en ese resultado (por ejemplo para dar una prima a una empleada) puede que éstas hayan sido erróneas finalmente. Igualmente si se hubieran usado esos datos para calcular datos también podrían ser erróneos --> esto implica por ejemplo que para sacar estadísticas y demás siempre deberíamos hacer el cálculo en el momento y aún más, habría que aceptar que una determinada estadística en un momento dado puede arrojar un dato y un tiempo más tarde otro diferente. Estas diferencias en ppio no deberían ser muy grandes, ya que las cancelaciones son errores gordos en las operaciones y no deberían de haber muchos.