## REQUISITOS FUNCIONALES

### 1. Registro e inicio de sesión de clientes y personal
- El sistema debe permitir crear e iniciar sesión al personal del restaurante (administrador, meseros, cocina) con un usuario y una contraseña asignada por el restaurante.
- El sistema debe permitir a los clientes crear una cuenta de usuario con un correo electrónico y contraseña para realizar los pedidos en línea.
- Los clientes deben poder iniciar sesión y cerrar sesión.
- El sistema debe permitir la recuperación de contraseñas en caso de olvido.

### 2. Visualización del menú
- El cliente debe poder ver el menú completo del restaurante, con descripciones, precios e imágenes de los platos.
- Los platos deben poder clasificarse en categorías (entradas, platos principales, postres, bebidas, etc.).

### 3. Personalización de pedidos
- El cliente debe poder personalizar su pedido, eligiendo opciones como el tamaño de porción, las preferencias de cocción para platillos seleccionados, y la posibilidad de agregar o eliminar ingredientes y aderezos.
- El sistema debe permitir agregar o quitar productos del carrito de compras antes de realizar el pedido.

### 4. Proceso de pedido
- El cliente debe poder agregar productos al carrito y realizar un pedido seleccionando la opción de recogida o entrega.
- El sistema debe mostrar un resumen de los productos en el carrito, incluyendo los precios y los impuestos.
- El cliente debe poder elegir el método de pago (tarjeta de crédito/débito, Nequi, efectivo a la entrega, etc.).

### 5. Notificaciones
El sistema debe enviar notificaciones al cliente en diferentes etapas del proceso de pedido:
- Confirmación del pedido.
- Notificación cuando el pedido esté listo para recoger o enviar.
- Notificación en caso de cambios en el estado del pedido (por ejemplo, si hay retrasos).

### 6. Seguimiento en tiempo real
- El cliente debe poder seguir el estado de su pedido en tiempo real (por ejemplo, "En preparación", "Listo para recoger", "En camino", etc.).

### 7. Historial de pedidos
- El cliente debe poder consultar su historial de pedidos anteriores, incluyendo detalles de los productos y el estado de los pedidos.

### 8. Sistema de calificaciones y comentarios
- Los clientes deben poder calificar y dejar comentarios sobre los platos y la experiencia general.
- Los clientes deben poder calificar y dejar comentarios sobre el repartidor y la experiencia en el tiempo de entrega.

### 9. Gestión de inventarios
- El sistema debe permitir al restaurante actualizar el inventario de productos, indicando si un artículo está fuera de stock.

### 10. Panel de administración del restaurante
- El administrador del restaurante debe poder ver y gestionar los pedidos en curso.
- El administrador debe poder actualizar el menú, los precios y las promociones.
- El administrador debe recibir notificaciones sobre nuevos pedidos y cambios en el estado de los pedidos.

## REQUISITOS NO FUNCIONALES

### 1. Seguridad
- Cifrado de contraseñas y datos personales.
- Protección contra fraudes y pagos no autorizados.
- Protección de los datos personales de las tarjetas en los pagos en línea.

### 2. Escalabilidad
- El sistema debe soportar un gran número de usuarios y pedidos simultáneos sin afectar el rendimiento.

### 3. Disponibilidad
- El servicio debe estar disponible 24/7 con tiempos de respuesta rápidos.

### 4. Usabilidad
- La interfaz debe ser intuitiva y fácil de usar tanto en móviles como en computadoras, o en cualquier dispositivo.
- Diseño accesible para personas con discapacidad visual.

### 5. Integraciones
- Integración con servicios de pago (Nequi) y sistemas de entrega (Domiciliario, Rappi, etc.).

### 6. Mantenimiento y soporte
- Actualizaciones frecuentes para corregir errores y mejorar la seguridad.
- Soporte técnico para clientes y administradores.
