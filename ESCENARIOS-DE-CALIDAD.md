SEGURIDAD
| Id : EC001 | Latencia | Versión | 1.0 |
|-----|---------|---------|-----|
| **Fuente**  | **Estímulo** | **Artefacto** | **Ambiente** |
| Usuario final | Solicitud de protección de contraseñas y datos personales | Sistema | En operación normal |
| **Respuesta** | **Medida de respuesta** |
| Se implementa almacenamiento seguro de contraseñas con hashing (bcrypt) y protección de datos personales con cifrado básico. | Procesamiento en menos de 200 ms en autenticación.|



| Id: EC002  | Latencia | Versión | 1.0 |
|-----|---------|---------|-----|
| **Fuente**  | **Estímulo** | **Artefacto** | **Ambiente** |
| Estándares de la industria (PCI-DSS)| Requerimiento de protección de datos de tarjetas en pagos en línea | Sistema | En operación normal |
| **Respuesta** | **Medida de respuesta** |
|  Cumplimiento estricto de los estándares PCI-DSS, asegurando que los datos de las tarjetas sean encriptados y tokenizados para evitar accesos no autorizados. | Menos de 200 ms en procesamiento seguro de pagos.|

USABILIDAD 

| Id : EC003 | Latencia | Versión | 1.0 |
|-----|---------|---------|-----|
| **Fuente**  | **Estímulo** | **Artefacto** | **Ambiente** |
| Usuario final | Necesidad de una interfaz intuitiva y fácil de usar en móviles y computadoras| Sistema | En operación normal |
| **Respuesta** | **Medida de respuesta** |
| Diseño responsivo con navegación clara y tiempos de carga rápidos en todos los dispositivos. |Menos de 1 segundo en carga inicial de la interfaz. |


| Id : EC004 | Latencia | Versión | 1.0 |
|-----|---------|---------|-----|
| **Fuente**  | **Estímulo** | **Artefacto** | **Ambiente** |
| Usuarios con discapacidad visual | Requerimiento de accesibilidad en la interfaz | Sistema | En operación normal |
| **Respuesta** | **Medida de respuesta** |
| Implementación de alto contraste, textos legibles y compatibilidad con lectores de pantalla para garantizar accesibilidad. |Menos de 1 segundo en carga de interfaz accesible.|

| Id: EC005 | Latencia | Versión | 1.0 |
|-----|---------|---------|-----|
| **Fuente**  | **Estímulo** | **Artefacto** | **Ambiente** |
| Proveedor de servicios de pago (Nequi)  | Necesidad de integración con plataformas de pago | Sistema | En operación normal |
| **Respuesta** | **Medida de respuesta** |
| Implementación de API segura para conexión en tiempo real con plataformas de pago, asegurando transacciones fluidas y seguras| Menos de 300 ms en procesamiento de pago.|

| Id : EC006 | Latencia | Versión | 1.0 |
|-----|---------|---------|-----|
| **Fuente**  | **Estímulo** | **Artefacto** | **Ambiente** |
| Proveedores de servicios de entrega (Domiciliario, Rappi, etc. | Necesidad de integración con sistemas de entrega | Sistema | En operación normal |
| **Respuesta** | **Medida de respuesta** |
| Sincronización con APIs de entrega para actualizaciones en tiempo real sobre el estado de los pedidos y tiempos estimados de entrega. | Menos de 500 ms en actualización de estado de pedidos. |

MANTENIMIENTO Y SOPORTE 

| Id : EC07  | Latencia | Versión | 1.0 |
|-----|---------|---------|-----|
| **Fuente**  | **Estímulo** | **Artefacto** | **Ambiente** |
| Equipo de desarrollo  |Necesidad de actualizaciones frecuentes para corrección de errores y mejoras en seguridad| Sistema | En operación normal |
| **Respuesta** | **Medida de respuesta** |
|Ciclos de actualización programados con implementación segura de parches y mejoras en segundo plano, sin afectar la disponibilidad del sistema. |Menos de 2 segundos en actualización sin interrupción.|

| Id : EC08  | Latencia | Versión | 1.0 |
|-----|---------|---------|-----|
| **Fuente**  | **Estímulo** | **Artefacto** | **Ambiente** |
| Clientes y administradores  | Solicitud de soporte técnico| Sistema | En operación normal |
| **Respuesta** | **Medida de respuesta** |
| Atención a consultas y problemas mediante  correo electrónico y asistencia telefónica, con resolución rápida de incidencias. | Menos de 30 segundos en respuesta inicial a consultas.  |