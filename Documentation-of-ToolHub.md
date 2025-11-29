🛠️ ToolHub

### 1. Información General del Proyecto

## 2. Análisis del Problema y Requisitos
- 2.1 Descripción del Problema.

Las ferreterías tradicionales suelen llevar el control de inventario de forma manual, utilizando cuadernos, hojas de cálculo o incluso registros informales. Este proceso presenta múltiples problemas:

- Falta de precisión: La actualización manual aumenta el riesgo de errores humanos, productos mal contados o información desactualizada.
- Pérdida de tiempo: El dueño o los empleados deben dedicar tiempo valioso a revisar existencias, hacer cálculos o actualizar listas.
- Desconocimiento del stock real: No se sabe con exactitud qué productos están disponibles, cuáles se agotaron o cuáles tienen baja rotación.
- Problemas durante las ventas: Al no descontarse automáticamente, pueden vender productos que ya no están disponibles.
- Falta de trazabilidad: No existen registros organizados sobre qué se vendió, cuándo y en qué cantidad.
- Dificultad para tomar decisiones: Sin estadísticas sobre ventas o inventario, es difícil planear compras y prevenir pérdidas.
- Perdida de objetos: se pueden llegar a perder o robar objetos de la ferretería sin que se den cuenta ya que no saben que cantidad hay de cada cosa.

En resumen, la ferretería no cuenta con un sistema centralizado que permita gestionar inventario y ventas de forma automática, precisa y accesible.

---
- 2.2 Objetivo General

Desarrollar una aplicación web completa que permita a una ferretería gestionar su inventario y sus ventas de manera automatizada, proporcionando un sistema centralizado donde los dueños puedan registrar, actualizar y controlar los productos disponibles, mientras el sistema descuenta unidades automáticamente con cada venta. De esta manera se garantiza un manejo eficiente, preciso y accesible del inventario en tiempo real.

---

- 2.3 Objetivos Específicos

1. Permitir el registro, edición y eliminación de productos del inventario mediante una interfaz sencilla e intuitiva.

2. Automatizar la actualización del stock, descontando unidades de inventario cada vez que se registra una venta.

3. Registrar las ventas realizadas, incluyendo fecha, productos vendidos, cantidades y total de la venta.

4. Proporcionar una vista general del inventario, mostrando productos disponibles, agotados y próximos a agotarse.

5. Facilitar la búsqueda y filtrado de productos, permitiendo una gestión más rápida y eficiente.

6. Generar trazabilidad de movimientos, almacenando el historial de ventas y cambios en el inventario.

7. Permitir acceso seguro al sistema, gestionando roles como administrador y empleado.

8. Proveer una experiencia fluida en cualquier dispositivo, asegurando que el sistema sea accesible desde computadores o tablets.

---

- 2.4 Requisitos Funcionales

RF01. El sistema debe permitir registrar nuevos productos en el inventario.

RF02. El sistema debe permitir editar la información de un producto existente.

RF03. El sistema debe permitir eliminar un producto del inventario.

RF04. El sistema debe mostrar la lista completa de productos con sus cantidades actuales.

RF05. El sistema debe permitir buscar productos por nombre o categoría.

RF06. El sistema debe permitir filtrar productos por estado (disponible, agotado, bajo stock).

RF07. El sistema debe registrar cada venta realizada en el sistema.

RF08. El sistema debe calcular automáticamente el total de cada venta.

RF09. El sistema debe descontar del inventario la cantidad vendida de cada producto.

RF10. El sistema debe validar que la cantidad solicitada no supere la cantidad disponible.

RF11. El sistema debe generar un historial de ventas accesible desde el panel administrativo.

RF12. El sistema debe permitir consultar los detalles de una venta específica.

RF13. El sistema debe mostrar alertas de productos con inventario bajo.

RF14. El sistema debe permitir registrar la entrada de nuevas unidades a un producto existente.

RF15. El sistema debe permitir autenticación de usuarios mediante credenciales.

RF16. El sistema debe restringir el acceso a funcionalidades de administración según el rol del usuario.

RF17. El sistema debe permitir crear, editar y eliminar usuarios del sistema (solo administrador).

RF18. El sistema debe permitir que el usuario cierre sesión de forma segura.

RF19. El sistema debe mostrar estadísticas básicas del inventario (top productos vendidos, productos agotados, ventas totales).

RF20. El sistema debe permitir exportar el historial de ventas en formato PDF o Excel.

RF21. El sistema debe permitir visualizar la información del inventario en tiempo real sin recargar la página.

RF22. El sistema debe manejar errores y mostrar mensajes comprensibles para el usuario.

---

- 2.5 Requisitos No Funcionales

RNF01. Rendimiento: El sistema debe cargar y mostrar la información del inventario en menos de 2 segundos bajo condiciones normales de uso.

RNF02. Disponibilidad: El sistema debe estar disponible al menos el 99% del tiempo durante horarios operativos.

RNF03. Seguridad: El sistema debe proteger las credenciales de los usuarios mediante cifrado y evitar accesos no autorizados.

RNF04. Escalabilidad: El sistema debe permitir el crecimiento del número de productos, usuarios y ventas sin afectar significativamente el rendimiento.

RNF05. Usabilidad: La interfaz debe ser intuitiva, fácil de navegar y accesible para usuarios sin experiencia técnica.

---

- 2.6 Usuarios y Roles

1. Administrador

Rol con acceso total al sistema.
Permisos:

- Gestionar productos (crear, editar, eliminar).
- Registrar ventas y entradas de inventario.
- Consultar historial de ventas.
- Ver estadísticas y reportes.
- Crear, editar y eliminar usuarios.
- Configurar permisos.

2. Empleado

Rol operativo para uso diario en la ferretería.
Permisos:

Iniciar sesión.
- Consultar inventario.
- Buscar y filtrar productos.
- Registrar ventas.
- Ver alertas de inventario bajo.
- Registrar entradas de productos (si está permitido por el administrador).

---

- 2.7 Historias de Usuario

HU01: Como administrador, quiero registrar nuevos productos para mantener actualizado el inventario.

HU02: Como administrador, quiero editar la información de los productos para corregir datos o actualizarlos.

HU03: Como administrador, quiero eliminar productos para mantener un inventario limpio y sin duplicados.

HU04: Como empleado, quiero ver la lista de productos disponibles para saber qué puedo vender.

HU05: Como empleado, quiero buscar productos por nombre para encontrarlos rápidamente.

HU06: Como empleado, quiero filtrar productos por estado para identificar los que están agotados o bajos.

HU07: Como empleado, quiero registrar una venta para descontar el inventario de manera automática.

HU08: Como administrador, quiero consultar el historial de ventas para llevar control del movimiento diario.

HU09: Como empleado, quiero consultar los detalles de una venta específica para revisar cantidades y productos vendidos.

HU10: Como empleado, quiero ver alertas de inventario bajo para informar al administrador.

HU11: Como administrador, quiero registrar nuevas unidades a un producto para actualizar su stock.

HU12: Como usuario, quiero iniciar sesión para acceder al sistema de manera segura.

HU13: Como administrador, quiero gestionar usuarios y roles para controlar los accesos.

HU14: Como usuario, quiero cerrar sesión para proteger mi cuenta.

HU15: Como administrador, quiero ver estadísticas del inventario para tomar decisiones de compra y reposición.

---

- 2.8 Criterios de Aceptación

CA01 — Registrar productos
- El sistema debe permitir ingresar nombre, cantidad y precio.
- El sistema debe guardar el producto en la base de datos.
- El sistema debe mostrar mensaje de confirmación.

CA02 — Editar productos
- El sistema debe mostrar los datos actuales del producto.
- El usuario debe poder modificar cualquier campo permitido.
- La actualización debe reflejarse en la lista de productos.

CA03 — Eliminar productos
- El sistema debe solicitar confirmación antes de eliminar.
- El producto debe desaparecer de la vista y de la base de datos.

CA04 — Ver inventario
- El inventario debe mostrar todos los productos.
- Debe incluir nombre, cantidad y precio.
- Debe actualizarse automáticamente tras ventas o ediciones.

CA05 — Buscar productos
- La búsqueda debe funcionar por coincidencias parciales del nombre.
- Debe mostrar resultados en tiempo real o al presionar buscar.

CA06 — Filtrar productos
- El usuario debe poder filtrar por: disponible, agotado, bajo stock.
- La lista debe actualizarse según el filtro elegido.

CA07 — Registrar venta
- El sistema debe permitir seleccionar uno o varios productos.
- Debe validar cantidades disponibles.
- Debe generar una venta con fecha, total y detalles.

CA08 — Calcular total de la venta
- El sistema debe sumar automáticamente los subtotales.
- Debe actualizar el total si el usuario modifica cantidades.

CA09 — Descontar stock
- La cantidad de cada producto debe disminuir según lo vendido.
- No debe permitir ventas mayores al stock disponible.

CA10 — Historial de ventas
- Debe mostrar fecha, productos vendidos, cantidades y total.
- Debe permitir consultar ventas anteriores.

CA11 — Detalles de venta
- El sistema debe mostrar los productos incluidos en la venta.
- Debe incluir precios unitarios y totales.

CA12 — Alertas de inventario bajo
- Debe mostrarse una alerta si la cantidad ≤ umbral definido.
- Debe actualizarse automáticamente tras ventas o entradas.

CA13 — Registrar entrada de productos
- El usuario debe poder agregar nuevas unidades.
- El stock debe actualizarse inmediatamente.

CA14 — Autenticación
- El sistema debe validar usuario y contraseña.
- No debe permitir acceso sin credenciales válidas.

CA15 — Roles
- Los usuarios con rol empleado deben tener acceso limitado.
- Los administradores deben acceder a toda la funcionalidad.

CA16 — Gestión de usuarios
- El sistema debe permitir crear, editar y eliminar usuarios.
- Debe mostrar confirmaciones después de cada acción.

CA17 — Cerrar sesión
- El sistema debe eliminar la sesión del usuario.
- Debe redirigir a la pantalla de inicio de sesión.

CA18 — Estadísticas
- Debe mostrar ventas totales, productos más vendidos y productos agotados.
- Los datos deben actualizarse en tiempo real.

## 3. Diseño del Sistema
- 3.1 Casos de Uso
- 3.2 Diagramas de Flujo / BPMN
- 3.3 Modelo Conceptual de Datos
- 3.4 Mockups / Wireframes
- 3.5 Arquitectura General

## 4. Base de Datos
- 4.1 Diagrama Entidad–Relación (ERD)
- 4.2 Descripción de Tablas
- 4.3 Reglas de Integridad
- 4.4 Migraciones

## 5. Arquitectura del Proyecto
- 5.1 Estructura del Backend
- 5.2 Estructura del Frontend
- 5.3 Patrones de Diseño Utilizados
- 5.4 Seguridad

## 6. API (Backend)
- 6.1 Endpoints de Autenticación
- 6.2 Endpoints de Productos
- 6.3 Endpoints de Ventas
- 6.4 Códigos de Error y Respuestas

## 7. Frontend
- 7.1 Organización del Frontend
- 7.2 Consumo de API
- 7.3 Diseño UI/UX

## 8. Backend
- 8.1 Tecnologías
- 8.2 Lógica de Negocio
- 8.3 Validaciones

## 9. Deploy
- 9.1 Servicios Utilizados
- 9.2 Variables de Entorno
- 9.3 Pasos de Despliegue

## 10. Testing
- 10.1 Tipos de Testing
- 10.2 Herramientas
- 10.3 Casos de Prueba