# Auditoría de Calidad y Seguridad: Módulo de Ventas POS (Ksmart360)

Este reporte consolida el análisis técnico del módulo de ventas POS bajo cuatro metodologías integradas: **Code Review (/review)**, **Garantía de Calidad (/qa)**, **Revisión de Diseño y UX (/design-review)** e **Investigación de Errores de Negocio (/investigate)**.

La URL objetivo de producción/staging es [appjeylor.com](https://www.appjeylor.com).

---

## 1. 🔍 Code Review (/review)
*Análisis estático de la arquitectura, concurrencia, transacciones y control de acceso.*

### 1.1 Concurrencia y Bloqueo de Stock
En el endpoint de creación de ventas ([ventas.py:L55-75](file:///Users/keilormartinez/Desktop/ksmart/backend/api/v1/endpoints/ventas.py#L55-75)), se implementa una estrategia defensiva correcta para evitar condiciones de carrera (*race conditions*) sobre el inventario físico:
```python
prod = (
    db.query(models.Producto)
    .filter(
        models.Producto.id == d.producto_id,
        models.Producto.empresa_id == empresa_id,
        models.Producto.vigente == True,
    )
    .with_for_update(of=models.Producto)
    .first()
)
```
> [!NOTE]
> El uso de `with_for_update` bloquea las filas de los productos seleccionados en la base de datos hasta que termine la transacción (`db.commit()`), previniendo que dos cajeros vendan el mismo stock de forma simultánea.

### 1.2 Vulnerabilidad por Desacoplamiento de Lógica
La deducción del stock físico y el consumo FEFO de lotes se ejecuta **en el endpoint de la API** ([ventas.py:L112-172](file:///Users/keilormartinez/Desktop/ksmart/backend/api/v1/endpoints/ventas.py#L112-172)) y no dentro de la función de base de datos `crud.create_venta`. 
* **Riesgo:** Si otra parte del sistema (como la API de cotizaciones, agendamientos o un webhook externo) llama a `crud.create_venta`, la venta se creará **sin validar ni descontar stock**.
* **Recomendación:** Mover toda la lógica de validación de inventario, consumo de lotes y rebaja de stock a un servicio unificado (ej. `services/ventas.py`) o encapsularla directamente en la transacción del CRUD.

---

## 2. 🕵️ Investigación de Errores Críticos (/investigate)
*Análisis causa-raíz de fallos de sincronización y lógica de base de datos.*

### Bug 1: Desincronización Total de Stock en Actualización de Ventas
Al actualizar una venta mediante el endpoint `PUT /ventas/{venta_id}`, se ejecuta la función `crud.update_venta` ([ventas.py:L259-310](file:///Users/keilormartinez/Desktop/ksmart/backend/crud/ventas.py#L259-310)):

* **Causa Raíz:** La función elimina los detalles anteriores de la venta y guarda los nuevos, pero **no realiza ninguna actualización de inventario**. No reestablece el stock de los productos removidos ni descuenta el de los nuevos productos añadidos.
* **Impacto:** Si un administrador modifica la cantidad de un ítem vendido o cambia un producto por otro, el inventario del negocio queda desfasado permanentemente del stock real.
* **Reparación Requerida:** 
  ```python
  # Dentro de crud.update_venta, antes de eliminar los detalles anteriores:
  # 1. Obtener los detalles actuales y devolver el stock a Producto y variantes/lotes.
  # 2. Después de insertar los nuevos detalles, descontar el stock correspondiente.
  ```

### Bug 2: Fuga de Stock al Eliminar Ventas con Variantes y Lotes
Cuando se elimina una venta ([devoluciones.py:L190-209](file:///Users/keilormartinez/Desktop/ksmart/backend/crud/devoluciones.py#L190-209)), el sistema revierte los movimientos:

* **Causa Raíz:** La función `revertir_movimientos_venta` solo incrementa `prod.stock_actual` del producto padre. **Ignora por completo si la línea vendió una variante** (`det.variante_id`) y **no devuelve la cantidad al lote FEFO original** (`prod.maneja_lotes`).
* **Impacto:** 
  * El stock global del producto sube, pero el stock de la variante específica sigue disminuido.
  * El stock del lote nunca se devuelve, provocando inconsistencias críticas en productos perecederos.
* **Reparación Requerida:** 
  ```python
  # En revertir_movimientos_venta:
  if det.variante_id:
      variante = db.query(models.ProductoVariante).filter_by(id=det.variante_id).first()
      if variante:
          variante.stock_actual = (variante.stock_actual or 0) + det.cantidad
  
  if getattr(prod, "maneja_lotes", False):
      # Buscar el movimiento de salida original de esta venta y sumar la cantidad al lote respectivo.
  ```

### Bug 3: Error 500 tras Rollback de Asiento Contable
En el flujo de creación ([ventas.py:L191-200](file:///Users/keilormartinez/Desktop/ksmart/backend/api/v1/endpoints/ventas.py#L191-200)):
```python
try:
    registrar_asiento_venta(db, db_venta)
    db.commit()
except Exception:
    db.rollback()
```
* **Causa Raíz:** Si la contabilidad falla y se ejecuta `db.rollback()`, SQLAlchemy expira todos los objetos cargados en la sesión. Cuando FastAPI intenta serializar `db_venta` para responder al cliente, se disparan consultas de carga perezosa (*lazy-load*) que fallan porque la transacción fue abortada.
* **Impacto:** El cliente recibe un error HTTP 500 (Internal Server Error) a pesar de que la venta fue guardada exitosamente en el primer commit. El cajero intentará cobrar de nuevo, duplicando la factura.
* **Reparación Requerida:** Ejecutar `db.refresh(db_venta)` o cargar los atributos necesarios con `joinedload` antes de ejecutar el bloque contable.

---

## 3. 🎨 Revisión de Diseño e Interfaz (/design-review)
*Evaluación de la experiencia visual, consistencia de componentes y AI slop.*

### 3.1 Defecto de Usabilidad: Arrastre e Ítems Fantasma en Móviles
En el componente táctil ([TouchPOSMode.js:L47-64](file:///Users/keilormartinez/Desktop/ksmart/frontend/src/features/sales/TouchPOSMode.js#L47-64)):
```javascript
onPointerDown={() => setPressed(true)}
onPointerUp={() => { setPressed(false); onPress(); }}
```
* **Problema:** Al utilizar eventos de puntero (`onPointerDown`/`onPointerUp`), el sistema interpreta el deslizamiento de pantalla (scroll) como una secuencia de pulsación. 
* **Impacto en UX:** Cuando un cajero desliza verticalmente para buscar productos en una tablet o celular, al levantar el dedo agregará accidentalmente al carrito el producto donde finalizó el arrastre.
* **Solución:** Reemplazar por eventos estándar de React `onClick` y manejar el estado de active mediante pseudo-clases CSS (`&:active`) o verificar si hubo desplazamiento en el eje Y antes de disparar la acción.

### 3.2 Jerarquía y Espaciado en Contenedores Flexibles
* **El Panel del Carrito:** El total de cobro y el botón de acción principal ("Registrar Venta") están encapsulados dentro de la caja de opciones dinámicas ([TouchPOSMode.js:L551-608](file:///Users/keilormartinez/Desktop/ksmart/frontend/src/features/sales/TouchPOSMode.js#L551-608)). Si el carrito tiene pocos productos, este bloque sube, dejando un vacío antiestético en la parte inferior.
* **Mejora Premium:** El total de cobro y el botón de registro deben estar fijos en la base del panel lateral (`position: 'sticky'`, `bottom: 0`), con un sutil degradado blanco o desenfoque de fondo (*backdrop-filter*) para mantener la consistencia estética clásica de aplicaciones POS de alta gama (ej. Shopify POS).

---

## 4. 🧪 Plan de Pruebas y QA (/qa)
*Estrategia para verificación interactiva en el entorno de staging.*

Dado que `https://www.appjeylor.com` es un entorno SaaS multi-tenant activo, las pruebas automatizadas directas sobre la base de datos de producción están restringidas. Se define el siguiente **Playbook de QA Manual**:

| ID de Prueba | Componente / Flujo | Acción del Usuario | Resultado Esperado |
|---|---|---|---|
| **QA-POS-001** | Búsqueda por Código | Enfocar buscador POS y escanear un código de barras de 13 dígitos. | El producto se añade de inmediato, se emite un pitido de confirmación y el cursor mantiene el foco en el campo. |
| **QA-POS-002** | Control de Cupo | Seleccionar un cliente con deuda acumulada e intentar vender a crédito sobrepasando su cupo. | La interfaz muestra un aviso restrictivo en color ámbar y bloquea el botón "Registrar Venta". |
| **QA-POS-003** | Facturación Electrónica | Activar el switch de Factura Electrónica. | El sistema obliga a seleccionar un cliente identificado con NIT/cédula (deshabilita el botón "Mostrador"). |
| **QA-POS-004** | Scroll Móvil | En modo responsive (viewport 375x812), deslizar rápidamente el catálogo de productos. | El catálogo se desliza suavemente sin añadir productos al carrito de forma involuntaria. |

### Configuración del Navegador para QA
Para probar flujos autenticados sin alterar credenciales de administración, se debe inyectar la cookie de sesión correspondiente al tenant de pruebas en el navegador antes de iniciar el recorrido de QA en `https://www.appjeylor.com`.
