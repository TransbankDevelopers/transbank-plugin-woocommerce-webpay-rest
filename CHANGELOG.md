# Changelog

Las notas de las versiones anteriores están en [plugin/readme.txt](plugin/readme.txt).

## 1.15.0

Esta versión no tiene cambios en el comportamiento de las funcionalidades de la API.

### Agrega

- Se agrega un mensaje para el cliente y una nota en el pedido cuando Transbank rechaza la inscripción de una tarjeta en Webpay Oneclick.

### Actualiza

- Se mejora la confirmación de pagos de Webpay Plus.
- Se mejora el manejo de timeout en los pagos de Webpay Plus.
- Se refuerza la seguridad de la inscripción de tarjetas en Webpay Oneclick.
- Se guardan como medio de pago solo las tarjetas cuya inscripción fue aprobada.
- Se mejora la detección de las inscripciones canceladas por el cliente en Webpay Oneclick.
- Se mejoran los mensajes de error en las tiendas que usan el checkout clásico de WooCommerce.
- Se restringe la consulta del estado de una transacción a usuarios con permiso para editar el pedido.
- Se corrige el orden del listado de transacciones al ordenar por número de pedido o monto.
- Se mejora la carga de los estilos del plugin para que se apliquen solo en el checkout de bloques.
- Se actualizan las dependencias necesarias para construir el plugin.
