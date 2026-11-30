# Operación

Módulo de **punto de venta** e **inventario operativo** — ventas en mostrador y movimientos de stock.

---

## Punto de venta (POS)

| | |
|---|---|
| **Ruta** | `/panel/pos` |
| **Permiso** | `pos` |
| **Roles típicos** | Cajero, Gerente de sucursal, Gerente regional, Administrador |

### Qué puedes hacer

| Acción | Descripción |
|--------|-------------|
| Abrir turno | Inicia jornada de caja en un almacén indicando el **fondo inicial** (puede ser `$0`) |
| Buscar productos | Por nombre, SKU o escaneo de código de barras (`F2` enfoca el buscador) |
| Agregar al carrito | Cantidades, descuentos aplicables automáticamente y opción de **Deshacer** tras vaciar el carrito |
| Cobrar (`F9`) | Panel integrado con **pago mixto** (efectivo, tarjeta y transferencia), importes rápidos en efectivo, cálculo de cambio y referencia opcional |
| Cerrar turno (arqueo ciego) | Capturas el efectivo contado sin ver antes el esperado; al confirmar muestra esperado, contado, diferencia y totales por forma de pago |
| Pantalla completa | Interfaz optimizada para mostrador; en tablet y celular incluye barra fija inferior y hoja desplegable del carrito |

### Requisitos previos

- Productos dados de alta en **Catálogo → Productos**
- Stock disponible (entradas en **Movimientos**)
- Usuario con almacén asignado (o rol con `warehouses.all`)
- Turno abierto antes de vender

### Atajos y cobro

- **`F2`** enfoca la búsqueda de productos; **`F9`** abre el panel de cobro.
- En el panel de cobro, **`Enter`** confirma el pago y **`Esc`** regresa al carrito.
- Puedes combinar varios pagos parciales (por ejemplo, una parte en tarjeta y el resto en efectivo). Solo el pago en efectivo puede exceder el saldo restante y generar cambio.
- El rol **Cajero** solo accede a esta pantalla y a su perfil.
- Las ventas quedan ligadas al turno y al almacén activo.

---

## Tickets / recibos

| | |
|---|---|
| **Ruta** | `/panel/recibos` |
| **Permiso** | `pos` |
| **Roles típicos** | Cajero, gerentes, Administrador |

### Qué puedes hacer

| Acción | Descripción |
|--------|-------------|
| Listar ventas | Historial de tickets emitidos |
| Ver detalle | Productos, totales, formas de pago y cambio |
| Reimprimir | Ticket térmico (58 mm u 80 mm según configuración) o PDF |
| Filtrar | Por fecha, turno o búsqueda |

---

## Movimientos de inventario

| | |
|---|---|
| **Ruta** | `/panel/movimientos` |
| **Permiso** | `inventory` |
| **Roles típicos** | Gerente de sucursal, Gerente regional, Administrador |

### Qué puedes hacer

| Acción | Descripción |
|--------|-------------|
| Entrada de mercancía | Compras, devoluciones de proveedor |
| Salida | Mermas manuales, ajustes negativos |
| Ajuste de inventario | Corrección de existencias |
| Lotes y caducidad | Registro de lote y fecha de vencimiento cuando aplica |
| Consultar historial | Movimientos por producto y almacén |

### Alcance por almacén

- Sin `warehouses.all`: solo almacenes asignados al usuario.
- Con `warehouses.all`: todos los almacenes activos.

### Relación con otros módulos

- Las **ventas en POS** generan salidas automáticas de inventario.
- Los **reportes de compras** y **mermas** se alimentan de estos movimientos.

---

## Resumen de permisos

| Pantalla | Clave de sección |
|----------|------------------|
| Punto de venta | `pos` |
| Tickets / recibos | `pos` |
| Movimientos | `inventory` |

[← Inicio](/) · [Consultorio →](./consultorio)
