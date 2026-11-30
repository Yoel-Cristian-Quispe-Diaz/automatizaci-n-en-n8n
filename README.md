# ST.LABS — Cotizaciones automáticas

Este proyecto recibe solicitudes de cotización desde una página web y las procesa automáticamente con n8n.

En pocas palabras: el cliente llena un formulario, una IA entiende su pedido, se consulta el inventario, el pedido se guarda y todos reciben un aviso.

---

## ¿Qué hace?

1. El cliente completa el formulario de la página web.
2. El sistema revisa que los datos estén correctos.
3. Una IA interpreta qué productos pide el cliente.
4. Se consulta el inventario para ver stock y precios.
5. Se revisa si el cliente ya hizo pedidos antes.
6. El pedido se guarda en Google Sheets.
7. El equipo recibe un aviso por Telegram y por correo.
8. El cliente recibe un correo de confirmación.

```text
Cliente → Página web → n8n → IA → Inventario
                            ↓
                  Google Sheets → Avisos al equipo
                                → Correo al cliente
```

---

## Archivos del proyecto

| Archivo | Para qué sirve |
| --- | --- |
| `index.html` | La página web con el formulario que ve el cliente. |
| `ST.LABS - Automatización de cotizaciones.json` | El workflow de n8n para importar. Tiene valores pendientes por completar. |
| `ST.LABS - Nivel 2 (import n8n Cloud).json` | El mismo workflow con los datos ya cargados, listo para importar. |
| `config.local.js` | Guarda la dirección del formulario que usa la página web. |
| `config.local.json` | Guarda los datos de conexión: planilla, chat, correos y credenciales. |
| `diagrama n8n.png` | Imagen del flujo dentro de n8n. |
| `README.md` | Esta guía rápida. |
| `README_documentacion.md` | Documentación detallada, nodo por nodo. |

---

## La página web (`index.html`)

La página muestra la propuesta de ST.LABS y un formulario con cinco datos:

| Dato | ¿Es obligatorio? | Regla |
| --- | --- | --- |
| Nombre y apellido | Sí | Al menos 2 caracteres. |
| Empresa | Sí | No puede quedar vacío. |
| Correo | Sí | Debe tener formato de correo. |
| Teléfono | No | Se puede dejar vacío. |
| Pedido | Sí | Al menos 10 caracteres y 2 palabras. |

Cuando el cliente envía el formulario:

- La página revisa los campos y marca los que estén mal.
- Si todo está bien, envía el pedido a n8n.
- Mientras envía, el botón queda deshabilitado.
- Al terminar, muestra un mensaje de éxito o de error.

Si la dirección de n8n no está configurada, la página funciona en **modo de prueba**: guarda el pedido en el navegador y avisa que no se envió a n8n.

---

## El workflow de n8n

El workflow tiene 29 nodos de trabajo y 3 notas de ayuda. Se puede entender en siete etapas:

### 1. Recibir el pedido

El nodo **Formulario** recibe los datos que envía la página web.

### 2. Validar

El nodo **Validar datos** revisa el correo y el pedido:

- Si el correo está mal, avisa por Telegram y detiene el proceso.
- Si el pedido es muy corto o faltan datos, detiene el proceso.
- Si todo está bien, continúa.

### 3. Interpretar con IA

**Interpretar pedido** usa Gemini para obtener:

- Productos y cantidades.
- Urgencia: alta, media o baja.
- Presupuesto.
- Un resumen.
- Estado: nuevo o revisar a mano.

Si la IA no puede entender el pedido, se envía una alerta al equipo y el pedido queda marcado para revisión manual.

### 4. Consultar inventario

Se lee la pestaña **Inventario** y se compara con los productos del pedido. El sistema calcula:

- Si hay stock suficiente, parcial o nada.
- El precio unitario y el subtotal.
- El costo total estimado.
- La disponibilidad general: disponible, parcial, sin stock o revisar.

Si el cliente no indica una cantidad, se toma **1 unidad**.

### 5. Revisar el historial

Se leen los pedidos anteriores y se agrupan por correo. Así se sabe si el cliente es nuevo o recurrente, cuántos pedidos lleva y cuál es su historial.

### 6. Guardar

- El pedido se guarda en la pestaña **Pedidos**.
- El cliente se crea o se actualiza en la pestaña **Clientes**, usando el correo como clave.

### 7. Avisar

- El equipo recibe un mensaje por **Telegram** y un correo por **Gmail**.
- El cliente recibe un correo HTML con el detalle de su solicitud, el folio, los productos, el total estimado y los próximos pasos.

---

## Qué se guarda en Google Sheets

### Pestaña `Pedidos`

Guarda cada solicitud con estos datos:

- Fecha y hora.
- Nombre, empresa, correo y teléfono.
- Resumen y productos.
- Urgencia, presupuesto y estado.
- Disponibilidad, costo total y moneda.
- Detalle del inventario.
- Número de pedidos del cliente, identificador e historial.

### Pestaña `Inventario`

Es el catálogo que se consulta:

| Columna | Contenido |
| --- | --- |
| `Producto` | Nombre del producto. |
| `Stock` | Unidades disponibles. |
| `Precio` | Precio por unidad. |
| `Moneda` | USD, BOB u otra. |

### Pestaña `Clientes`

Guarda una fila por cliente:

- Correo, nombre, empresa y teléfono.
- Total de pedidos.
- Último pedido y fecha de inicio como cliente.
- Última disponibilidad y último costo.
- Moneda, identificador e historial.

---

## Qué necesitas para usarlo

- Una cuenta de n8n.
- Una planilla de Google Sheets con tres pestañas: `Pedidos`, `Inventario` y `Clientes`.
- Credenciales de Google Gemini, Google Sheets, Telegram y Gmail.
- Completar los datos de conexión:
  - Dirección del formulario.
  - ID de la planilla.
  - Nombres de las tres pestañas.
  - Chat de Telegram.
  - Correo del equipo.

---

## Cómo ponerlo en marcha

1. Importar uno de los dos archivos JSON en n8n.
2. Conectar las credenciales de Gemini, Sheets, Telegram y Gmail.
3. Completar los valores de conexión que falten.
4. Crear las pestañas `Pedidos`, `Inventario` y `Clientes`.
5. Activar el workflow.
6. Abrir `index.html` y enviar una solicitud de prueba.
7. Revisar el resultado en **Executions**, en la planilla y en los avisos.

---

## Estados que puedes ver

| Estado | Significado |
| --- | --- |
| `valido` | El pedido pasó la validación. |
| `email_invalido` | El correo tiene un formato incorrecto. |
| `pedido_invalido` | Faltan datos o el pedido es muy corto. |
| `DISPONIBLE` | Hay stock para todos los productos. |
| `PARCIAL` | Hay stock solo para una parte del pedido. |
| `SIN STOCK` | No hay existencias. |
| `REVISAR` | No se encontraron productos o falta información. |
| `nuevo` | El pedido se entendió correctamente. |
| `revisar a mano` | Una persona debe revisar el pedido. |
| `guardado: true` | El pedido se guardó en Sheets. |
| `guardado: false` | No se pudo guardar en Sheets. |

---

## Si algo falla

- **La IA no entiende el pedido:** se avisa al equipo y el pedido queda para revisión manual.
- **No se puede leer el inventario:** se marca como `REVISAR` y el flujo continúa.
- **No se puede leer el historial:** el cliente se trata como nuevo y el flujo continúa.
- **Sheets no guarda:** el equipo y el cliente reciben el aviso con el estado del fallo.
- **Telegram o Gmail fallan:** los demás avisos siguen enviándose.

---

## Documentación completa

Para ver el detalle de cada nodo, las columnas exactas y el manejo de los datos, consulta `README_documentacion.md`.
