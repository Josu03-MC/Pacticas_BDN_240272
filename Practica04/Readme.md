# Practica 04

## Documentación en GitHub Pages

[Ver portada del diagrama y diccionario](https://josu03-mc.github.io/Pacticas_BDN_240272/Practica04/diagrama/index.html)

- [Modelo relacional interactivo](https://josu03-mc.github.io/Pacticas_BDN_240272/Practica04/diagrama/erd/)
- [Diccionario de datos](https://josu03-mc.github.io/Pacticas_BDN_240272/Practica04/diagrama/diccionario/)

Validación funcional, transaccional y de auditoría mediante triggers sobre la base de datos de comercio electrónico `db_test_7b` en MySQL, ejecutando cinco escenarios de compra completos y generando vistas individuales de trazabilidad como evidencia.

---

## ¿Qué se hizo?

1. **Configuración y control de auditoría:** Se validó el funcionamiento automático de los disparadores (`triggers`) bajo el usuario `Diego.Garrido@%` para registrar cada operación (`Create`, `Update`, `Delete`) dentro de la bitácora central `tb_logs`.
2. **Ejecución de 5 casos de prueba transaccionales (`START TRANSACTION` / `COMMIT`):**
   * **Caso de Prueba 1 — Compra exitosa:** Registro de un nuevo usuario y sus datos personales (`tb_users`, `tb_people`), creación de carrito con 5 productos disponibles, registro de domicilio y tarjeta de débito, autorización de pago único, descuento automático de inventario en `tb_products` y entrega exitosa (`Delivered`).
   * **Caso de Prueba 2 — Compra con detalles en el último pago, reclamación y reenvío:** Selección de usuario registrado, carrito con 10 productos aleatorios, domicilio laboral y tarjeta de crédito a 6 mensualidades (5 autorizadas y la 6.ª rechazada por límite de crédito excedido), devolución de 1 artículo dañado (`tb_returns`, `tbd_return_items`) y generación de envío de reposición (`tb_shipments`).
   * **Caso de Prueba 3 — Modificación de carrito, cancelación parcial y reembolso:** Creación de carrito con 6 productos, actualización de cantidades (`UPDATE`), eliminación de un ítem (`DELETE`), pago único con billetera digital, cancelación parcial antes del despacho (`tb_order_cancellations`, `tbd_cancellation_items`), reintegro de stock y emisión de reembolso (`tb_refunds`).
   * **Caso de Prueba 4 — Compra del mismo proveedor con entrega en punto de recolección:** Selección de 3 productos pertenecientes al mismo proveedor, pago único mediante transferencia SPEI de 16 dígitos, procesamiento de orden (`Accepted`), envío y recolección exitosa en sucursal (`Delivered`).
   * **Caso de Prueba 5 — Compra fallida por falta de inventario:** Solicitud de 5 unidades de un producto con existencia insuficiente (1 unidad en stock), pago mediante cupón de regalo, rechazo/cancelación automática de la orden (`Canceled`, `status = 0`) sin afectar el inventario y reasignación del cupón al usuario (`status = 1`).
3. **Generación de vistas de evidencia:** Para cada escenario se construyó una vista SQL dedicada que filtra y ordena cronológicamente los eventos auditados por fase, rol, tabla modificada y resultado.

---

## Resultados Obtenidos

| Caso de Prueba | Vista de Evidencia Generada | Registros Auditados | Resultado Validado |
| :--- | :--- | :---: | :--- |
| **Caso 1** | `vw_caso_1_compra_exitosa` | 28 filas | Usuario registrado (`ID=7528`), orden `ID=2` pagada, inventario descontado y entrega completada (`Delivered`). |
| **Caso 2** | `vw_caso_2_reclamacion_reenvio` | 62 filas | Orden `ID=3` con 5 pagos autorizados, 1 pago rechazado por límite excedido, devolución registrada y 2 envíos (`ORIG` y `REENVIO`). |
| **Caso 3** | `vw_caso_3_cancelacion_reembolso` | 40 filas | Carrito modificado (`UPDATE`/`DELETE`), orden `ID=4`, cancelación parcial `ID=1` y reembolso emitido por `$1,786.72`. |
| **Caso 4** | `vw_caso_4_punto_recoleccion` | 28 filas | Orden `ID=5` con 3 productos del mismo proveedor, pago SPEI de 16 dígitos y entrega recolectada en punto DHL (`shipment_id=5`). |
| **Caso 5** | `vw_caso_5_fallida_inventario` | 22 filas | Orden `ID=9` cancelada por falta de stock (`Canceled`), inventario intacto y cupón de regalo reactivado (`status=1`). |

---

## Consultas de Verificación

```sql
USE db_test_7b;

SELECT * FROM vw_caso_1_compra_exitosa;
SELECT * FROM vw_caso_2_reclamacion_reenvio;
SELECT * FROM vw_caso_3_cancelacion_reembolso;
SELECT * FROM vw_caso_4_punto_recoleccion;
SELECT * FROM vw_caso_5_fallida_inventario;