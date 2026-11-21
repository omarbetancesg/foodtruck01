# Pendientes del sistema — La Bandera Food Truck

## 📦 Módulo de Inventario (pendiente — anotado 21 nov 2026)

**Estado actual:** el repo solo tiene la landing page. **No existe todavía un módulo de inventario.**
Verificar en la computadora de la casa si el sistema que estamos trabajando allá ya tiene algo de inventario; si no, agregarlo.

### Lo que tiene que hacer

Cuando se pase inventario en el negocio, el sistema debe decir:

- **Cuánto tengo en costo** → cantidad × costo unitario de cada producto, y el total de todo el inventario.
- **Cuánto tengo a precio de venta** → cantidad × precio de venta de cada producto, y el total.
- **Ganancia potencial** → valor de venta − valor de costo (en dólares y en % de margen).

### Campos sugeridos por producto

| Campo | Ejemplo |
|---|---|
| Nombre | Carne para chimi |
| Categoría | Carnes / Panes / Bebidas / Desechables / Salsas |
| Unidad | lb, unidad, caja, paquete |
| Cantidad en existencia | 25 |
| Costo unitario | $3.50 |
| Precio de venta unitario | $9.00 (si aplica) |
| Mínimo para reordenar | 10 |
| Proveedor | — |
| Fecha del último conteo | — |

### Funciones para tenerlo todo organizado

- [ ] Agregar / editar / eliminar productos.
- [ ] Hacer un **conteo de inventario** (pasar inventario) y guardar la fecha.
- [ ] Resumen con totales: **valor en costo**, **valor en venta**, **ganancia potencial**.
- [ ] Totales por categoría.
- [ ] Alerta de productos por debajo del mínimo (lo que hay que comprar).
- [ ] Historial de conteos para comparar semana contra semana (merma / pérdidas).
- [ ] Exportar a Excel/PDF.

> Nota: los insumos (ej. carne, pan) muchas veces no se venden solos sino dentro de un plato.
> Decidir si el "precio de venta" se calcula por producto suelto o por receta (costo del plato vs. precio del plato).
