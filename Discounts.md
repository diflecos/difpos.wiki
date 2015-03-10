hay que distinguir entre:
- "ofertas", predefinidas en el sistema (por ejemplo camisas al 25%)
- "descuentos", es la rebaja concreta que resulta de aplicar una oferta concreta sobre un artículo/pedido concreto (rebaja de 5eur en una camisa de 20eur). Los descuentos no están predefinidos, sino que se calculan en el momento de hacer un pedido en base a una oferta que le aplica el vendedor o que éste introduce directamente el descuento concreto que le va a aplicar.

La oferta o promoción es el gancho que se utiliza para que el cliente compre algo y el descuento es la bajada de precio concreta en la que se traduce la oferta. Las ofertas deben tener asociado por un lado el nivel al que se aplican y por otro el tipo de descuento que llevan asociado (puede ser un descuento unitario, sea en cantidad o en % o un descuento por volumen también en cantidad o %. además en los descuentos por volumen pueden existir tramos)

Las ofertas pueden existir a varios niveles: 
- variant (los ipods de color verde 5eur más baratos)
- product (ipods al 10%)
- categoría (todos los gadgets 5eur de oferta)
- order (cualquier pedido superior a 50eur le aplicamos un 10%)
- tienda (dia de la madre, todo con un 5% o liquidacion, todo al 50%)
- brand (black friday, todo a 25%)
- persona --> en este caso estaríamos hablando de un coupon

Una oferta en ppio no debería poder existir al nivel de item porque no merece la pena el esfuerzo de implementarlo --> los únicos casos que se me ocurren que puedan utilizar esta característica es el descuento por tara o por última unidad/es de algo --> pero en este caso parece más lógico que la vendedora introduzca un descuento a mano y ya, de qué sirve planificarlo como oferta de antemano?

Las ofertas deben salirle al vendedor cuando selecciona los items que está vendiendo y éste decide si las aplica o no...  Si aplica la oferta, esta se traducirá en un descuento al nivel que corresponda (normalmente a nivel de order-item o de order). El vendedor también puede decidir no aplicar la oferta o introducir él mismo un descuento a mano que no esté ligado con una oferta.

Los descuentos deben estar asociados a un order-item o solo a un order? En ppio parece que deberían asociarse al order-item si corresponden a ciertas ofertas para poder tenerlo en cuenta en caso de devolución: por ejemplo, si alguien compra una variante que está a 100eur y que está afectado de una oferta del 50% entonces se le aplicará un descuento de 50eur y el precio final que pagará será de 50eur, con lo cual en caso de una devolución lo suyo es devolverle sus 50eur en lugar de los 100eur originales.  El caso es que esta asociación al order-item que está clara en caso de hablar de una oferta a nivel de product o variant puede no estar tan clara cuando la oferta sea para un pack (por ejemplo, un pague 2 y llévese 3) --> en ese caso el pack se tiene que facturar como un solo order-item y sólo se puede devolver el pack entero.