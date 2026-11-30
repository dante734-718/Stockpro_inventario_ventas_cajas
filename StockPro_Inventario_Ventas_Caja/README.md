# StockPro - Inventario, ventas y caja

Proyecto educativo de gestión de stock, movimientos, ventas y caja realizado con HTML, CSS y JavaScript.


## Funciones
- Login de demostración (admin / 1234).
- Dashboard con estadísticas de inventario y ventas del día.
- Alta, edición, búsqueda y eliminación de productos.
- Gestión de proveedores.
- Movimientos de entrada y salida de stock con varios productos por operación.
- Registro de ventas de varios productos en una operación; calcula importe y descuenta stock.
- Caja: total vendido del día, operaciones, detalle de ventas y cierres diarios.
- Cierre de caja por día; una vez cerrada, bloquea nuevas ventas de esa fecha.
- Movimientos ordenados del más reciente al más antiguo.
- Capitalización inicial de nombres de productos, categorías y proveedores.
- Persistencia local mediante `localStorage`.
- Diseño responsive.

## Cómo ejecutar
Abrir `index.html` en el navegador. Para una experiencia más cómoda, usar Live Server en VS Code.

## Importante
El login es solamente una demostración y `localStorage` guarda los datos en el navegador del dispositivo. No es una base de datos compartida ni un sistema de autenticación seguro. Para uso real se debe integrar un backend con autenticación y políticas de seguridad.
