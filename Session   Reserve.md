Las reservas las consideramos como un tipo más de operación que se puede efectuar dentro de una sesión. Lo que realmente identifica a una reserva respecto a una venta formal es que el pago no está complemente saldado (si alguien compra algo, lo paga totalmente y nos pide que se lo "reservemos", eso no es una reserva como tal para el sistema!)

Para simplificar lo más fácil es que las reservas sólo se puedan hacer sobre un item concreto, no sobre un pedido. Si una persona quiere reservar varios artículos tiene que abonar una cantidad por cada uno y se le dará un ticket por cada uno con el QR para localizar cada reserva, los datos del pago efectuado y la fecha limite que tiene. La reserva actúa registrando un pago parcial del artículo y bloqueándolo para la venta hasta una fecha límite. La reserva estará asociada a un cliente. La localización del artículo reservado no se guarda en ningún sitio salvo en el propio artículo. 

La consulta de reserva tendrá varias opciones: 
- Deshacer reserva: se libera el artículo para la venta y se genera un nuevo pago por el mismo importe que el que hizo el cliente pero en sentido contrario para devolverle el dinero. La reserva se marca de alguna manera como inválida. 

- Alargar fecha limite de la reserva

- Rescatar reserva: Cuando la persona venga a rescatar el artículo se creará un order (o se le añadirá al order desde el que se haya llamado el rescate de la reserva) con ese artículo añadido al order y con el pago asociado añadido también al order. 

- Modificar datos de cliente

- Añadir commentarios

Una reserva puede tener varios estados:  Available, Redeemed, Rolledback, Cancelled (la cancelación habrá que ver cómo se implementa exactamente para todas las operaciones)

A nivel de la contabilidad de la sessión:
- el pago de la reserva deberíamos contarlo como dentro de la sesión
- cuando se formaliza la reserva, solo deberíamos contar en esa sesión el pago complementario que se ha hecho 
- lo más fácil para ver lo que se ha hecho o no durante una sesión a nivel de dinero es simplemente contabilizar los pagos (o las trx??) efectuadas durante la session...  (no está claro) en lugar de contabilizar los totales de las operaciones formalizadas durante esa session (o sea, no podemos simplemente sumar los totales de las orders de una sesión porque puede ser que una orden haya sido parcialmente pagada y contabilizada anteriormente...) --> ver todo esto en detalle en el contexto de las sesiones