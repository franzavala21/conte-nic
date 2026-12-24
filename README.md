# Conte Nic · Sistema de gestión de contenedores

Demo navegable del sistema interno para **Conte Nic** (alquiler de contenedores en Sierras Chicas, Córdoba).
Sirve para mostrarle al dueño cómo funcionaría el sistema antes de desarrollar la versión completa.

> La demo arranca **sin datos de prueba**: solo trae la configuración (usuarios, choferes, camiones, servicios, cuentas, basurales, contenedores y obradores). Los pedidos, clientes y pagos se cargan desde cero para probar.
> Los cambios no se guardan: al recargar vuelve al estado inicial. El botón **Borrar todo** (abajo a la izquierda, solo Administración) la vacía sin recargar.
> La versión con datos ficticios está en el commit `158721e`.

## Cómo abrirla

Es un único archivo, `index.html`. Se abre con doble clic en cualquier navegador, sin instalar nada.
Necesita internet solo para cargar las tipografías.

También se puede publicar con **GitHub Pages** (Settings → Pages → Deploy from branch → `main` / root).

## Modelo de datos (borrador)

- `docs/modelo-de-datos.html`: diagrama interactivo de las tablas y sus relaciones, recorrido de un pedido, datos que se calculan y cómo se importa el Excel.
- `db/schema.prisma`: el mismo modelo en Prisma (PostgreSQL), validado. La conexión va en `prisma.config.ts` (variable `DATABASE_URL` en un `.env`).

## Versión 7.1 · sin datos de prueba

- La demo arranca vacía, con los contenedores y obradores disponibles en Simonna, y numera los pedidos desde #000001.
- Botón **Borrar todo** para Administración: vacía lo cargado sin recargar la página.

## Versión 7 · respuestas del 19/11, dudas de Mili (4/12) y anotaciones del 16/12

- **Tablero del día**: arriba, cómo arranca cada camión (sin tacho, con tacho lleno o con tacho vacío ya descargado), según cómo terminó el día anterior. Un retiro de fin de día queda en el camión hasta la entrega del día siguiente ("Retiro que queda para mañana" y opción "En el camión" al vincular). Foto de la entrega obligatoria. Botón para mandar la orden al grupo de WhatsApp del chofer o copiarla. Filas de servicios con el color de cada servicio.
- **Pendiente de ayer** lo marca Ventas al cambiar la fecha por un problema de la empresa; **Primera hora** la marca Ventas al agendar. Al agendar un contenedor: **carga pesada o liviana** (pesada por defecto).
- **Retiros anticipados**: Ventas los autoriza y Logística ya los ve para retirar.
- **Basurales**: costo fijo por descarga, convenio (Salsipuedes) con el ahorro calculado, y 0, 1 o 2 ingresos cobrados por descarga (tachos encimados).
- **Pagos**: un pago se puede repartir en varias formas (efectivo + Shell). Se ve el comprobante de la transferencia. **Shell** reemplaza a YPF, con proveedores de combustible y su cuenta corriente.
- **Servicios y cuentas**: Administración agrega servicios y cuentas de cobro a mano.
- **Autorizaciones**: si Ventas cambia un precio, queda pendiente hasta que Administración lo autoriza. Cancelar un pedido pide motivo opcional.
- **Inicio**: autorizaciones pendientes, indicadores del día contra el día anterior, cambios del día y **resumen semanal en PDF** para Camilo.
- **Historial** filtrado por fecha y "solo lo importante".
- **Clientes**: no se eliminan si tienen pedidos; un cliente con el mismo nombre no se puede cargar dos veces.
- **Sueldos**: comisión fija por contenedor y variable para los demás servicios (se carga en el cierre), extras, Chucky y Alambre por día trabajado, totales en efectivo y transferencia, resumen semanal en PDF y adelantos por día en el PDF de cada empleado.
- **Administración**: devolución de dinero y corrección del contenedor entregado.
- **Contenedores**: columna Chofer (también en la descarga). **Choferes**: el contador es solo de contenedores y los otros servicios aparecen aparte.

## Versión 6 · reunión del 04/11

- **Tablero del día (Logística)** rediseñado: pestañas Todos, Sin asignar, una por chofer (Gustavo naranja, Nico verde, Chucky azul, Alambre fucsia) y Realizados hoy. Prioridad (Pendiente de ayer, Primera hora, Normal), colores por zona como los usa Lucía, viajes de agua en celeste fuerte y filas que se arrastran para ordenar.
- Al asignar chofer, el pedido sale de Sin asignar y pasa al recorrido del chofer. Cada entrega se completa en pasos: **vincular retiro** (o sacar del depósito), **registrar retiro**, **registrar descarga** en el basural y **completar entrega** con hora real y foto. Recién ahí pasa a Realizados.
- **Alerta** en pantalla si pasa más de 1 hora sin cargar datos de una entrega asignada. La foto de la entrega también se ve en Retiros.
- **Basurales y puntos de carga**: ingresos comprados al Basural Villa Allende y a la Pileta Arcoíris, que se descuentan solos (1 por contenedor descargado y 1 por viaje de agua), con compras, ajustes y aviso al quedar pocos. Costo por ingreso de cada basural, sumado al costo de cada camión en Control de flota.
- **Obradores** (16): estado, ubicación, cliente, entrega, vencimiento con aviso, fotos, contrato PDF, cerraduras, candados y juegos de llaves, renovación e historial. En el mapa, cuadrado violeta con el número.
- **Sueldos** por cierre semanal: Nico y Gustavo por servicio (contenedor, viaje de tierra, movimiento), Laura por hora, el resto fijo. Adelantos que se pueden descontar en parte (el resto pasa a la semana siguiente), **préstamos** en cuotas y resumen en PDF o imagen.
- **Descargas** en PDF y Excel: contenedores con cualquier filtro, servicios de cada chofer ordenados por hora, facturación A y B por período y pagos por cuenta.
- **Avisos de cheques** por Telegram o mail a Mili y Camilo (simulado). En el Inicio de todos, el dinero en caja; en Administración, los cheques por vencer en rojo.
- Usuario de Ventas para **Laura**. Cambio de ubicación de contenedores con fecha, hora y chofer. **Modo claro y oscuro**. Reportes con 6 gráficos nuevos.
- Modelo de datos v5: 53 tablas (`Obrador`, `ObradorRental`, `LandfillCost`, `PrepaidPoint`, `PrepaidPurchase`, `PrepaidAdjustment`, `EmployeeRate`, `WorkHours`, `Loan`, `LoanPayment`) y campos nuevos en el pedido (prioridad, hora de asignación, orden, retiro vinculado).

## Versión 5 · diseño final del cliente (02/11)

- **Menú agrupado** como en el diseño: Inicio, Agenda, Operaciones (Servicios, Entregas, Retiros), Caja, Logística (Contenedores, Mapa), Camiones (Control de flota, Choferes, Combustible, Basurales), Administración (Pagos, Gastos, Compras, Stock, Remitos, Cheques, Facturación, Grupo Chamba, Sueldos…) y Clientes.
- **Agenda**: navegación por día o semana, "Martes 20 · 12 pedidos", chips Agendados / Por confirmar / Sin asignar / Realizados, filtros en el orden pedido (buscar, localidad, barrio, pendientes de confirmación, cancelados), separación por servicio y panel lateral con el resumen del pedido (mapa, WhatsApp, pago, documentos).
- **Agendar pedido en 5 partes**: cliente y entrega (varias direcciones por cliente, link de Maps, WhatsApp), pedido (contenedor, obrador, viaje de agua, viaje de tierra, minicargadora, retroexcavadora, Roll-Off), precio y pago (precio sin IVA + menú IVA, dónde se cobró, comprobante), datos adicionales opcionales (CUIT con búsqueda ARCA simulada, factura A/B, punto de venta 00001, nota de crédito) y remitos (encuentra el talonario solo). Estado pendiente de confirmación o cancelado con motivo obligatorio.
- **Localidades y barrios privados** reales, ordenados de Ascochinga a Argüello Norte.
- **Retiros** por vencimiento con WhatsApp y resumen lateral del cliente con pago y comprobante. **Mapa** con lista, filtros y extensión, sobre **OpenStreetMap** (Leaflet); solo si un visor bloquea sus mosaicos se usa un mapa de respaldo.
- **Control de flota** (FWU 010, EPK 581, RXB 892, FEO 193, CASE, JCB): km de Warrior a mano, consumo en L/km entre cargas, actividad por localidad (top 5), documentación con vencimientos e historial que junta combustible, stock, compras y gastos.
- **Stock de oficina** (ingresos por presentación, salidas a un vehículo, devoluciones, ajustes, retirado vs. instalado), **Compras** con vehículo asignable después.
- **Control de remitos**: talonarios de 50, reservas y entregas, estados por número (cargado, salto a revisar, anulado, disponible) y control diario por chofer.
- **Cheques**: chequeras de 50, eCheqs, vencimientos a 7 y 30 días, recordatorios, varios cheques por compra.
- **Grupo Chamba** por cierres quincenales: efectivo recibido, monto a favor de Chamba editable, pagos parciales.
- Modelo de datos v4: 43 tablas (`CreditNote`, `KmReading`, `VehicleDocument`, `Purchase`, `Product`, `StockMovement`, `RemitoBook`, `RemitoVoid`, `Checkbook`, `Cheque`, `ChambaClosing`, `ChambaPayment`).

## Versión 4 · notas del 10/10

- **Servicios nuevos** además de contenedores: Agua, Obradores, Minicargadora, Retroexcavadora y Rolloff, cada uno con su color. En la Agenda hay filtros por servicio arriba de las fechas y una sección **Servicios** (entre Agenda y Entregas). Cómo se carga cada servicio (litros, días, horas, m³) queda a revisar.
- **Ventas**: accede a Caja, Gastos y Clientes; ya no ve Entregas.
- **Clientes**: al tocar un cliente se ve su estado de cuenta (entrega, localidad, factura, monto, estado, fecha y forma de pago), con descarga en PDF y Excel, y un PDF de **detalle de venta** por pedido para mandar al cliente.
- **Caja diaria** (todo efectivo): cobros con estado de rendición, selección para confirmar rendición o marcar como no rendido, pendiente por chofer, resumen, gastos en efectivo, historial de rendiciones, cierre del día con saldo que pasa al día siguiente y descarga Excel/PDF por rango de fechas.
- **Sueldos**: por semana o por mes; Gustavo y Nico a comisión por contenedor entregado ($10.000, editable), Chucky y Alambre carga manual, oficina fijo. Actividad del chofer como base. Los adelantos se cargan desde **Gastos** y se descuentan solos el sábado; si son en efectivo salen de la caja.
- Modelo de datos v3: `Service`, `CashHandover` (rendición), `CashClosing` (cierre), modalidad de sueldo en `Employee`, adelantos en `Expense.employeeId`.
- Las descargas usan jsPDF y SheetJS desde cdnjs: necesitan internet.

## Versión 3 · modificaciones del 06/10

- **Ingreso con usuario y contraseña**. Tres perfiles: Administración (Mili y Camilo, ven todo), Ventas y Logística. Usuarios de prueba: `mili`, `camilo`, `belen`, `lucia`, contraseña `conte` (desde la versión 6 también `laura`).
- **Agenda**: filtros por localidad, barrio y pendiente de confirmación; sin columnas Chofer ni Contenedor; Cant. entre Dirección y Horario. Logística ya no ve la Agenda.
- **Nuevo pedido**: CUIT, servicio *Extensión de tiempo* (corre la fecha de retiro, precio lo pone Ventas), efectivo cobrado por FWU 010 / EPK 581 / RXB 892 / Oficina, datos de factura y remito (N.º, firmado, foto), que pasan de Logística a Ventas.
- **Tablero del día**: Por asignar y Retiros funcionan como pestañas; filtro por localidad y barrio.
- **Retiro**: hora de retiro y hora en que se dejó en el basural.
- **Choferes**: cantidad de basurales por chofer y vista por servicio (Entrega, Retiro, Recambio, Basural).
- **Contenedores**: alta de contenedor nuevo y cambio de estado y ubicación.
- **Pagos**: las transferencias las verifica Administración; muestra lo que queda en limpio (cobrado − gastos − sueldos).
- Solo Administración: **Facturación** (verificar cada factura contra la razón social en el banco, listado por cliente), **Grupo Chamba** (cuenta corriente y diferencia a devolver), **Sueldos** (semanal y adelantos, efectivo/transferencia/comprobante) y **Gastos** (categoría y subcategoría).
- **Facturación según la planilla del cliente**: tipo, N° (punto de venta 00030 / 00015), fecha, vencimiento, período facturado, CUIT, razón social, producto/servicio, neto, con IVA (21 %), condición Debe / Pagada / Anulada con los mismos colores, forma y fecha de pago. Una factura puede cubrir varios pedidos (abono mensual), admite pagos parciales y, si está mal facturada, se anula y se hace la que la reemplaza. Pestañas: Facturas, Por razón social y Pedidos sin facturar.
- Modelo de datos v2.1: `Invoice` rehecha, más `InvoiceItem` (pedidos de cada factura) e `InvoicePayment` (pagos de factura).
- Modelo de datos v2: nuevas tablas `Invoice`, `Employee`, `SalaryPayment`, `Expense`, `ExpenseCategory`, `Setting`.

## Versión 2 · cambios de la reunión con el cliente

- **Inicio** (lo ven todos): resumen del día con pedidos, transferencias SAS / YPF / Otro, efectivo, deudores y Chamba; contenedores en calle, en Simonna, en Lote Paraguay y en otro lugar; viajes a cada basural; combustible por chofer.
- **Agenda** (antes "Operaciones"): una tabla por día con N.º, cantidad, cliente, dirección, horario, chofer, contenedor, pago, observaciones y estado. Filtros: hoy, mañana, esta semana, este mes, todas las fechas o un día puntual.
- **Transferencias**: al elegir transferencia se indica la cuenta (SAS, YPF u Otro). Ventas verifica que llegó.
- **Contenedores** con nombre `CN-000 | DETALLE | medida` y ubicación (en calle, Simonna, Lote Paraguay, otro lugar).
- **Entregas y Retiros** filtrables por barrio, con opción de combinar una entrega y un retiro en el mismo viaje.
- **Etiqueta "Pendiente de confirmación"** para pedidos que el cliente todavía no confirmó.
- **Combustible**: cuenta corriente YPF (transferencias de clientes menos cargas) y litros/importe por chofer.
- **Basurales**: cada retiro registra a qué basural fue.
- **Tablero del día** con solo "Por asignar" y "Retiros".
- **Mapa real** (Leaflet con OpenStreetMap y Esri, gratuito y sin clave, con vista satelital) con 3 estados: en cliente (verde), por vencer (amarillo) y vencido (rojo). Si no hay conexión, muestra un esquema de la zona.
- **Link de Google Maps** al agendar un pedido: si trae coordenadas, el pedido se ubica en el punto exacto del mapa. El link se ve en la Agenda, Entregas, Retiros, el Tablero y la ficha del pedido.
- **Horario de retiro**: se acuerda en Retiros y se registra la hora real al marcar el retiro.
- Pestañas por perfil: Logística y Ventas ven Inicio, Agenda, Entregas, Retiros, Choferes, Combustible, Basurales, Contenedores y Mapa; Ventas además Pagos; administrador y dueño ven todo.

## Qué incluía la versión 1

- **Ingreso por perfil**: Administrador, Ventas, Logística y Dueño. Cada uno ve solo lo que necesita.
- **Inicio**: contenedores (totales, operativos, disponibles, en clientes, pendientes de retiro, en reparación), operaciones, pagos, servicios por chofer y alertas. Se filtra por hoy, semana, mes o rango.
- **Buscador global**: responde "¿dónde está el CN-056?" con el cliente y la dirección.
- **Tablero del día** (logística): por asignar, programadas, en camino y retiros, con botones para registrar cada paso.
- **Operaciones**: alta en un formulario simple, con aviso de cliente duplicado. Cada operación se divide en comercial, logística y pago.
- **Contenedores**: tabla con filtros y ficha con historial completo de movimientos.
- **Retiros**: semáforo verde / amarillo / rojo según el plazo.
- **Mapa**: contenedores en clientes por localidad (esquema).
- **Clientes, Pagos, Choferes, Reportes, Usuarios y permisos, Historial de cambios**.

## Reglas que ya muestra la demo

- La información se carga una sola vez: ventas crea la operación y logística completa solo su parte.
- Al asignar un contenedor pasa a *En cliente*; al retirarlo vuelve a *Disponible* o pasa a *En reparación*.
- Un recambio entrega un contenedor nuevo y retira el anterior en el mismo paso.
- Nada se borra definitivamente: las operaciones se cancelan y cada acción queda en el historial.

## Próximo paso

Versión real con React + TypeScript, Node.js, PostgreSQL (Prisma) y Leaflet, más la importación de la planilla histórica.
