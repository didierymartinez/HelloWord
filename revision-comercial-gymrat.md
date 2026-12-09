# Revisión de requisitos: GymRat como producto comercial para gimnasios de Colombia

> **Versión superada.** Las decisiones del 9 de diciembre de 2026 y la versión vigente están en
> `docs/investigacion/revision-comercial-2026-12.md` de `didierymartinez/gymrat` (PR #87).
>
> Diciembre de 2026 · Propuesta para decidir. No cambia todavía la especificación.
> Base revisada: `main` de `didierymartinez/gymrat` (94 RF: 53 M, 32 S, 9 C; 21 RN; 22 RNF; 13 ADR),
> el PR #86 (medidas corporales y básculas) y el PR #85 (ocupación).

## Resumen

1. **La base técnica es sólida y vendible:** aislamiento por gimnasio con RLS, dinero en funciones
   transaccionales, recibos consecutivos, tiquetera, morosos, app sin conexión, Ley 1581 y
   trazabilidad requisito → issue → E2E. Nada de eso hay que rehacerlo.
2. **Falta el producto comercial.** No hay planes de GymRat para vender, ni prueba gratis, ni cobro a
   los gimnasios, ni alta por cuenta propia, ni consola del operador. P-02 ("¿cómo se cobra a los
   gimnasios?") sigue abierta, y sin resolverla no hay negocio.
3. **El diseño asume un gimnasio que no es el de barrio.** Supone recepción con computador (panel
   desde 1024 px), miembros con correo, avisos push y cobro por datáfono. El gimnasio pequeño se
   maneja desde **un celular Android**, cobra en **efectivo, Nequi, Daviplata o Bre-B** y habla con
   sus clientes **por WhatsApp**.
4. **Lo que paga el dueño es la gestión, no la experiencia de entrenamiento.** El dueño quiere saber
   quién le debe, cobrarle sin pena, cuadrar la caja, que nadie se cuele y que la gente no se vaya.
   Hoy la v1 dedica dos hitos (M4 y M5) a la app de entrenamiento, con iOS incluido, antes de tener
   un solo gimnasio pagando.
5. **Propuesta:** tres niveles (Barrio, Crece y Pro) más la app personal gratis. Lanzar primero el
   nivel Barrio, que se usa entero desde el celular, con un piloto de 3 a 5 gimnasios que paguen, y
   dejar la app de entrenamiento como lo que hace subir de nivel.
6. **Hay trabajo duplicado entre sesiones en paralelo** (#82, #83 y #84 frente a #73 y el PR #86, e
   IDs que chocan en el PR #85). La reconciliación está en la [sección 9](#9-reconciliación-del-trabajo-en-paralelo).

---

## 1. A quién le vendemos

**Gimnasio objetivo:** independiente, de barrio, de pueblo o de ciudad intermedia.

| Rasgo | Cómo es (hipótesis a validar en entrevistas) | Qué implica para el producto |
|---|---|---|
| Tamaño | 50 a 400 miembros activos; 0 a 3 entrenadores; el dueño a veces atiende y entrena | Pocas pantallas, sin configuraciones complejas |
| Equipo de recepción | Un celular Android, a veces una tablet; rara vez un computador | **Todo el panel del administrador usable desde el celular** |
| Conexión | Datos móviles prepago o Wi-Fi inestable | Páginas livianas; check-in y consulta aunque la señal sea mala |
| Cobro | Efectivo, Nequi, Daviplata, transferencia y Bre-B; datáfono poco común | Métodos colombianos, foto del comprobante y QR de cobro |
| Comunicación | WhatsApp para todo: cobrar, recordar y promocionar | WhatsApp como canal principal; el push solo llega a quien tiene la app |
| Hoy usa | Cuaderno, Excel o nada; algunos tienen lector de huella | Importar desde Excel desde el primer día; integración biométrica en el nivel alto |
| Productos | Mensualidad, quincena, semana, **pase diario**, tiqueteras, inscripción, planes por horario y de pareja o familia | Catálogo de planes más amplio que "por tiempo / por sesiones" |
| Amenaza | Smart Fit y las cadenas de bajo costo están entrando en municipios intermedios ([Portafolio](https://www.portafolio.co/negocios/empresas/smart-fit-sigue-creciendo-en-colombia-asi-avanza-su-expansion-y-su-apuesta-por-los-municipios-intermedios-507275)) | Nuestro argumento: **retener clientes y verse profesional**, con app propia para sus miembros |

**Quién decide y quién usa:** compra el **dueño**; usan la recepción (o el mismo dueño), los
entrenadores y los miembros. El miembro de barrio no instala una app solo para pagar; la instala
si le sirve para entrenar.

**Los trabajos que el dueño quiere resolver, por orden:**

1. "Saber quién me debe y cobrarle sin que sea incómodo."
2. "Que no entre nadie sin pagar."
3. "Cuadrar la caja del día y saber cuánto me queda al mes."
4. "Que la gente no se me vaya" (retención), sobre todo después de enero.
5. "Verme más profesional que el gimnasio de enfrente."
6. "Que mis entrenadores den rutinas sin papelitos."

---

## 2. Lo que está bien y se conserva

- Multi-gimnasio con RLS y tests pgTAP con dos gimnasios y tres roles (ADR-0003).
- Dinero solo en funciones de base de datos, recibos consecutivos, anulaciones auditadas y nada se
  borra (ADR-0012, RN-03, RN-14).
- Tiquetera, gracia, morosos, renovación programada y abonos.
- Miembro sin cuenta creado en recepción (RF-MIE-01): clave para el barrio.
- Recordatorio a morosos con enlace de WhatsApp (RF-REP-03): gratis y efectivo.
- Datos de entrenamiento de la persona y consentimiento de salud aparte (ADR-0010 y ADR-0013).
- App sin conexión primero (ADR-0009).
- Trazabilidad y definición de terminado (GUIA.md).

---

## 3. Brechas críticas para vender

### B1 · No hay modelo comercial

- P-02 sigue abierta y no existen planes de GymRat, límites por plan, prueba gratis ni cobro de la
  suscripción.
- P-01 propone que el operador cree cada gimnasio. Eso no escala a cientos de gimnasios.
- El "operador de la plataforma" no es un perfil de producto, pero alguien tiene que ver qué
  gimnasios hay, en qué nivel están, si pagaron y cómo darles soporte.

**Propuesta:** módulos nuevos **SUS** (suscripción del gimnasio) y **OPE** (consola del operador).
Ver la [sección 6](#6-requisitos-nuevos-propuestos).

### B2 · Recepción con computador

- El supuesto "la recepción tiene un computador o tablet" y RNF-COM-01 ("panel usable desde
  1024 px") dejan fuera al gimnasio de barrio.

**Propuesta:** panel **pensado primero para el celular** (desde 360 px) e instalable como app web
(PWA). Cobrar, hacer check-in y ver morosos en menos de 30 segundos con una mano.

### B3 · Cuentas por correo

- RF-ACC-01 y RF-ACC-04 usan correo y contraseña e invitaciones por correo. En el barrio la
  identidad es **el celular**: muchos miembros no usan el correo. El celular también es lo que
  InBody usa para asociar mediciones (PR #86).

**Propuesta:** entrar con el celular y un código (SMS o WhatsApp), sin quitar el correo, e
invitaciones con enlace por WhatsApp.

### B4 · Pagos a la colombiana

- RF-PAG-01 habla de "efectivo, transferencia, datáfono, otro".
- Bre-B ya pasa de 116 millones de llaves, y cerca del 29 % de los comercios aceptaba QR
  interoperable en abril de 2026 ([Banco de la República](https://banrep.gov.co/es/noticias/seis-meses-bre-b-acumula-34-millones-usuarios)).

**Propuesta:**
- Métodos Nequi, Daviplata, Bre-B (llave) y transferencia, con **foto del comprobante**.
- La llave o el QR de cobro del gimnasio en el recibo y en el recordatorio.
- El cobro en línea automático (pasarela) queda para el nivel Pro. Como referencia, Wompi bajó el
  QR al 1 % + IVA en 2026 ([Cambio](https://cambiocolombia.com/peso-a-peso-paso-a-paso/articulo/2026/9/wompi-amplia-los-pagos-sin-contacto-y-baja-al-uno-por-ciento-la-tarifa-de-los-pagos-con-qr)).

### B5 · Lo que venden de verdad los gimnasios pequeños

| Falta | Por qué importa |
|---|---|
| **Pase diario** para visitantes sin ficha completa | Es la venta más frecuente en muchos gimnasios de barrio |
| **Inscripción o matrícula** (cobro único) | Muy común; hoy no hay dónde registrarla |
| Planes por horario (mañana o noche), de pareja o familia, y descuentos de estudiante | El catálogo actual solo distingue por tiempo y por sesiones |
| **Congelar** la membresía (RF-PLA-06, hoy C) | Viajes, lesiones y trabajo por temporadas; es una pregunta de todos los días |
| **Ventas rápidas** (agua, bebidas, suplementos) y **gastos** (arriendo, servicios) | Sin esto la caja no cuadra y el dueño no sabe cuánto le queda. No es inventario: solo ingresos y gastos |

### B6 · Comunicación por WhatsApp, dentro de la ley

- El push (RF-NOT-01, RF-NOT-02) solo llega a quien instaló la app, que en un gimnasio pequeño es
  una minoría.

**Propuesta:**
- **Nivel Barrio:** botones con enlace de WhatsApp y mensaje armado (gratis, lo envía la recepción).
- **Nivel Crece:** recordatorios automáticos por la API de WhatsApp (vencimiento, mora, cumpleaños,
  inasistencia) con una bolsa de mensajes por nivel. Un mensaje de utilidad cuesta poco (unos
  COP 3, según tablas de terceros); uno de marketing cuesta mucho más (unos COP 46). Hay que
  confirmar esas cifras en la tabla oficial de Meta
  ([Meta](https://developers.facebook.com/docs/whatsapp/pricing) · [useinvent](https://www.useinvent.com/whatsapp-pricing/colombia)).
- **Reglas legales en el sistema:**
  - Los mensajes de cobro respetan la **Ley 2300 de 2023 ("Dejen de fregar")**: horarios de lunes a
    viernes de 7 a. m. a 7 p. m. y sábados hasta las 3 p. m., y un límite de frecuencia
    ([Función Pública](https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=213990) · [Forvis Mazars](https://www.forvismazars.com/co/es/acerca-de-nosotros/noticias-publicaciones-y-media/nuestras-publicaciones/actualidad-juridica-y-tributaria/2024/conozca-la-ley-2300-de-2023)).
    El sistema no debe programarlos fuera de esos límites. Hay que confirmar con el abogado si la
    ley aplica a un gimnasio.
  - Los mensajes promocionales exigen autorización para esa finalidad (Ley 1581).

### B7 · Retención: el argumento de venta frente a las cadenas

- Hoy no hay ningún reporte de clientes que se están yendo.

**Propuesta:**
- **"Miembros en riesgo":** vigentes que no vienen hace N días, o vencidos que no renovaron, con
  botón de WhatsApp para reactivarlos.
- Nuevos frente a perdidos por mes, tasa de renovación y comparación contra enero.
- "Cuánto me quedó": ingresos menos gastos del mes.

### B8 · Control de acceso sin app

- El check-in con QR (RF-ASI-02) exige la app del miembro.

**Propuesta:**
- **QR personal del miembro** (imagen enviada por WhatsApp o carné impreso) que la recepción
  escanea con su celular.
- **Modo kiosco** en una tablet o celular a la entrada (documento o celular).
- **Integración con lectores de huella y torniquetes** en el nivel Pro (requiere un ADR con
  proveedores comunes en Colombia).

### B9 · Facturación electrónica

- Una persona natural no responsable de IVA que supera **3.500 UVT** de ingresos al año debe
  facturar electrónicamente ([Gerencie](https://www.gerencie.com/personas-naturales-obligadas-a-facturar-electronicamente.html)).
  Con una UVT cercana a COP 52.000 son unos COP 180 millones al año, es decir, unos 250 miembros a
  COP 60.000.
  Además, las personas jurídicas y las responsables de IVA facturan siempre. **Hay que confirmarlo
  con un contador**, igual que si el servicio de gimnasio está gravado con IVA.
- Conclusión: el gimnasio pequeño suele poder usar el recibo interno (ADR-0006), pero el **mediano
  necesita factura electrónica**. Dejarla en fase 3 le cierra el nivel Pro.

**Propuesta:**
- Perfil tributario por gimnasio: persona natural o jurídica, responsable de IVA o no, obligado a
  facturar o no. El perfil decide qué documento se emite y qué dice.
- Exportar el mes para el contador en todos los niveles.
- Factura electrónica mediante un proveedor tecnológico en el nivel Pro.
- GymRat también debe facturar electrónicamente su suscripción a cada gimnasio.

### B10 · Lo legal del negocio

- **GymRat es encargado** del tratamiento de datos y **cada gimnasio es el responsable** (Ley
  1581). Faltan:
  - Términos del servicio y contrato de transmisión de datos con cada gimnasio.
  - Una política de datos modelo que el gimnasio adopte.
  - Exportar los datos y cancelar en cualquier momento, sin secuestrar información.
- **Menores de edad:** comunes en el barrio (14 a 17 años). Su tratamiento de datos exige la
  autorización del representante legal. RF-MIE-08 está en C y debe subir a S.
- **Consentimiento informado y reglamento firmados en el celular** al dar de alta, con cuestionario
  de salud previo al ejercicio (tipo PAR-Q, dato sensible según ADR-0010). La Ley 729 de 2001 habla
  de valoración en los centros de acondicionamiento
  ([Función Pública](https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=52060)).
  El abogado debe confirmar qué exige hoy a un gimnasio de barrio. En cualquier caso, reemplaza un
  papel que muchos ya hacen firmar.

### B11 · Puesta en marcha

- Importar desde CSV (RF-MIE-06) está en S, pero es lo primero que hace cada gimnasio nuevo.

**Propuesta:**
- Subirlo a **M**, con plantilla de Excel y pegado desde WhatsApp o Excel.
- Asistente inicial con planes típicos precargados.
- Meta: **un gimnasio operando el mismo día** en que se registra.

### B12 · Costo por gimnasio

- RNF-COS-01 solo habla del piloto.

**Propuesta:** meta de costo de infraestructura y mensajería por gimnasio, por ejemplo menos del
15 % de su cuota. Los mensajes de WhatsApp por encima de la bolsa se cobran aparte.

---

## 4. Lo que sobra o va antes de tiempo para este segmento

| Hoy en la v1 | Propuesta | Por qué |
|---|---|---|
| iOS desde la v1 (M4, ADR-0004, #44) | **Android primero**; iOS después de los primeros gimnasios que paguen. Mientras tanto, quien tenga iPhone ve su membresía y su QR en la web | En Colombia Android tuvo entre 75 % y 87 % de los celulares entre mayo y septiembre de 2026 ([StatCounter](https://gs.statcounter.com/os-market-share/mobile/colombia)), y probablemente más en pueblos |
| M5 completo: zonas de volumen, tarjetas por músculo, ajustes sugeridos (#50 a #55) | Mantener la tabla de series (#50); el resto pasa a **después del lanzamiento** como argumento del nivel Crece | Diferencian, pero no es lo que compra el dueño |
| Traslado de gimnasio (épica #73, RF-TRA en M) | Mantener en M solo el modelo de datos (`owner_id`, barato de hacer al principio); las pantallas (#75 a #79) pasan a **S, después del lanzamiento** | Es valor para el usuario, pero el dueño no paga por algo que facilita que sus clientes se vayan. Bien hecho, sí atrae usuarios |
| Seguimiento en vivo, retos, InBody (PR #86) | Siguen en C; InBody en el nivel Pro | Correcto como está |
| Piloto con **un** gimnasio durante un mes (M6) | Piloto comercial con **3 a 5 gimnasios que paguen** (con descuento), en cuanto esté el nivel Barrio | Un solo gimnasio no valida ni el precio ni la venta |

---

## 5. Niveles propuestos

Los precios son **hipótesis**: hay que validarlos en entrevistas y en el piloto.
- Como referencia, el software internacional cuesta entre US$50 y US$300 al mes
  ([Gymdesk](https://gymdesk.com/es/blog/gym-management-software-cost) · [Zenoti](https://www.zenoti.com/es/thecheckin/gym-management-software)),
  demasiado para un gimnasio de barrio.
- Regla práctica: que el plan cueste lo de **una o dos mensualidades** de un miembro.

| Nivel | Para quién | Incluye | Límites | Precio orientativo |
|---|---|---|---|---|
| **App personal** | Cualquier persona, sin gimnasio | Lo que hace Entreno hoy: rutina, series, reloj e historial | — | Gratis. Es el canal de adquisición: "invita a tu gimnasio a GymRat" |
| **Barrio** | Dueño solo o con recepción, hasta ~150 miembros | Miembros, planes (incluye pase diario e inscripción), cobros con recibo por WhatsApp, caja con ventas rápidas y gastos, check-in con QR personal o kiosco, morosos y "en riesgo" con enlaces de WhatsApp, importar desde Excel, reportes básicos, consentimiento firmado. **Todo desde el celular** | 2 usuarios de equipo | COP 59.900 al mes; anual con 2 meses gratis |
| **Crece** | Con entrenadores, hasta ~500 miembros | Barrio + entrenadores y rutinas, **app de miembros** (Android; iOS después) con su rutina, membresía y QR, recordatorios automáticos por WhatsApp (bolsa mensual), congelar, retos, ocupación, reportes de retención | Entrenadores ilimitados; bolsa de N mensajes | COP 119.900 al mes |
| **Pro** | Gimnasios medianos o con 2 a 3 sedes | Crece + varias sedes, huella o torniquete, cobro en línea (enlaces, QR, débito recurrente), **factura electrónica**, InBody y básculas, roles a medida, soporte prioritario | Por sede | COP 249.900 al mes por sede |

**Adicionales:** mensajes de WhatsApp extra, documentos de factura electrónica por encima del
cupo, sede adicional.

**Reglas de los niveles:**
- La prueba gratis de 30 días es del nivel Crece completo y luego baja al nivel que se pague.
- Bajar de nivel **nunca borra datos**: lo que excede el nivel queda de solo lectura.
- Si la suscripción vence, hay gracia de 7 días, luego modo solo lectura, y la **exportación sigue
  siempre disponible**.
- Los límites se aplican en la base de datos, con una tabla de capacidades por nivel, no solo
  ocultando botones.

---

## 6. Requisitos nuevos propuestos

IDs provisionales (`N-xx`) para no chocar con los PR abiertos. Se numeran al aplicarlos.

| ID | Módulo | Requisito | Perfil | Prio | Nivel |
|---|---|---|---|---|---|
| N-01 | SUS | Registro del gimnasio por cuenta propia con prueba de 30 días y asistente inicial (datos, planes típicos, importar miembros) | Admin | M | Todos |
| N-02 | SUS | Elegir y cambiar de nivel; ver la factura y el estado de la suscripción | Admin | M | Todos |
| N-03 | SUS | Capacidades y límites por nivel aplicados en la base de datos; al bajar de nivel nada se borra | — | M | Todos |
| N-04 | SUS | Suscripción vencida: gracia de 7 días, luego solo lectura; exportar siempre disponible | Admin | M | Todos |
| N-05 | OPE | Consola del operador: gimnasios, nivel, estado de pago, uso y alertas | Operador | M | — |
| N-06 | OPE | Soporte con acceso temporal **autorizado por el gimnasio**, con vencimiento y auditado | Operador, Admin | S | — |
| N-07 | ACC | Entrar con el celular y un código (SMS o WhatsApp), además del correo | Todos | M | Todos |
| N-08 | ACC | Invitaciones con enlace por WhatsApp | Admin | M | Todos |
| N-09 | PAG | Métodos Nequi, Daviplata, Bre-B y transferencia, con foto del comprobante opcional | Admin | M | Todos |
| N-10 | PAG | Llave o QR de cobro del gimnasio en el recibo y en los recordatorios | Admin | S | Todos |
| N-11 | PAG | Recibo en tirilla (58 u 80 mm) y como imagen para WhatsApp, además del PDF | Admin | S | Todos |
| N-12 | CAJ | Ventas rápidas (productos u otros ingresos) y gastos del día, incluidos en el cierre de caja | Admin | S | Todos |
| N-13 | PLA | Pase diario o de visitante, con datos mínimos | Admin | M | Todos |
| N-14 | PLA | Inscripción o matrícula como cobro único al vender la primera membresía | Admin | S | Todos |
| N-15 | PLA | Planes por horario y planes de pareja o familia (una membresía, varios miembros) | Admin | C | Crece |
| N-16 | MIE | Consentimiento informado, reglamento y cuestionario de salud firmados en el celular al dar de alta | Admin, Usuario | S | Todos |
| N-17 | ASI | QR personal del miembro (por WhatsApp o impreso) que la recepción escanea con el celular | Admin | M | Todos |
| N-18 | ASI | Modo kiosco: check-in con documento o celular en una tablet de entrada | Admin | S | Todos |
| N-19 | ASI | Check-in sin conexión en recepción que se sube al volver la señal (sin descontar dos veces) | Admin | S | Todos |
| N-20 | ASI | Integración con lectores de huella y torniquetes (ADR con proveedores) | Admin | C | Pro |
| N-21 | COM | Plantillas de mensajes de WhatsApp editables por el gimnasio | Admin | S | Todos |
| N-22 | COM | Recordatorios automáticos por WhatsApp (vencimiento, mora, cumpleaños, inasistencia), respetando la Ley 2300 y las autorizaciones de la Ley 1581 | Admin | S | Crece |
| N-23 | REP | Miembros en riesgo (no vienen hace N días; vencidos sin renovar) con botón de reactivar | Admin, Entrenador | M | Todos |
| N-24 | REP | Nuevos frente a perdidos por mes, tasa de renovación y "cuánto me quedó" (ingresos menos gastos) | Admin | S | Todos |
| N-25 | FAC | Perfil tributario del gimnasio que decide el documento que se emite y su texto | Admin | M | Todos |
| N-26 | FAC | Exportar el mes para el contador (pagos, anulaciones, gastos) | Admin | S | Todos |
| N-27 | FAC | Factura electrónica mediante un proveedor (reemplaza la fase 3 de ADR-0006 para este nivel) | Admin | C | Pro |
| N-28 | SED | Varias sedes bajo un mismo dueño, con miembros que entran a todas | Admin | C | Pro |

**Requisitos no funcionales nuevos o cambiados:**

| ID | Requisito |
|---|---|
| RNF-COM-01 (cambia) | Panel usable desde **360 px** en Android de gama media, instalable como PWA. Las tareas de recepción (cobrar, check-in) se prueban en celular |
| N-RNF-01 | Panel liviano: primera carga de menos de 1 MB transferido y uso aceptable con 3G |
| N-RNF-02 | App Android en celulares de 2 GB de RAM con Android 8 o superior; tamaño de la app menor de 30 MB |
| N-RNF-03 | Costo de infraestructura y mensajería por gimnasio menor del 15 % de su cuota |
| N-RNF-04 | Soporte por WhatsApp en horario hábil; tiempo de respuesta según el nivel |
| N-RNF-05 | Términos del servicio, contrato de transmisión de datos y política modelo para el gimnasio (revisión legal) |

---

## 7. Cambios a requisitos existentes

| ID | Hoy | Propuesta |
|---|---|---|
| Supuestos (00) | "La recepción tiene un computador o tablet" | "La recepción tiene al menos un celular Android" |
| P-01 | Lo crea el operador | Registro por cuenta propia con prueba (N-01) |
| P-02 | Abierta | Responder con los niveles de la sección 5 |
| P-11 | Push en la v1 | WhatsApp como canal principal; push para quien tenga la app |
| P-12 / RF-MIE-08 | Menores con acudiente, C | **S**, con autorización del representante (Ley 1581) |
| RF-GYM-01 | El operador crea el gimnasio | Reemplazado por N-01 |
| RF-ACC-01 / RF-ACC-04 | Correo y contraseña; invitación por correo | Celular o correo (N-07); invitación por WhatsApp o correo (N-08) |
| RF-MIE-06 | Importar CSV, S | **M**, con plantilla de Excel |
| RF-PLA-06 | Congelar, C | **S** |
| RF-PAG-01 | Efectivo, transferencia, datáfono, otro | + Nequi, Daviplata, Bre-B y comprobante (N-09) |
| RF-PAG-04 | Recibo PDF | + tirilla e imagen (N-11) |
| RF-PAG-06 | Cierre de caja por método | + ventas rápidas y gastos (N-12) |
| RF-ASI-02 | QR solo desde la app | + QR personal sin app (N-17) |
| RF-NOT-01 / RF-NOT-02 | Push | Push o WhatsApp según el canal del miembro (N-22) |
| RF-REP-01 | Ingresos, vigentes, por vencer, morosos, asistencia | + miembros en riesgo (N-23) |
| RF-TRA-02 a RF-TRA-10 | M y S en M3 a M5 | S, después del lanzamiento; RF-TRA-01, RF-TRA-07 y el `owner_id` siguen en M1 |
| RF-SEG-06, RF-SEG-07, RF-RUT-06 | S en la v1 | Después del lanzamiento (nivel Crece) |
| ADR-0004 | KMP para Android e iOS desde la v1 | Se mantiene KMP, pero se publica primero Android |
| ADR-0006 | Pasarela en fase 2, DIAN en fase 3 | Ambas dentro del nivel Pro; la fecha depende de cuántos gimnasios Pro haya |
| Fuera de alcance (00) | Varias sedes, tienda, reservas de clases | Varias sedes pasa al nivel Pro (N-28). La tienda sigue fuera, pero hay ventas rápidas. **Clases grupales** (rumba, spinning, funcional) son muy comunes en barrio: **pregunta abierta** |

---

## 8. Hoja de ruta propuesta

| Hito | Contenido | Resultado comercial |
|---|---|---|
| M0 · Fundaciones | Como está + decisiones comerciales (niveles, precios, entidad legal) | — |
| M1 · Backend | Como está + suscripción, capacidades por nivel, `owner_id`, perfil tributario | — |
| **M2 · Nivel Barrio** | Panel desde el celular: registro con prueba, importar Excel, miembros, planes (pase diario, inscripción), cobros con métodos colombianos, recibo por WhatsApp, caja, QR personal, morosos y en riesgo, consentimiento firmado | **Piloto comercial con 3 a 5 gimnasios que pagan** |
| M3 · Nivel Crece (entrenadores) | Entrenadores, biblioteca, plantillas, asignación y seguimiento; recordatorios automáticos por WhatsApp | Primer cambio de nivel |
| M4 · App Android de miembros | KMP con publicación en Android: cuenta con celular, membresía, QR, rutina asignada, sesión guiada y sincronización | Miembros activos en la app |
| M5 · Experiencia y traslado | Zonas, ajustes sugeridos, fin de sesión, pantallas de traslado de gimnasio, **iOS** | Retención y crecimiento por usuarios |
| M6 · Nivel Pro | Varias sedes, huella o torniquete, cobro en línea, factura electrónica, InBody | Gimnasios medianos |

**Métricas de éxito comerciales** (reemplazan o complementan las del piloto actual):

| Métrica | Meta inicial |
|---|---|
| Gimnasios que pagan a los 3 meses del lanzamiento | 20 |
| Conversión de prueba a pago | ≥ 30 % |
| Gimnasios que cancelan por mes | < 3 % |
| Tiempo desde el registro hasta el primer cobro registrado | < 1 día |
| Pagos del gimnasio registrados en GymRat | ≥ 95 % |
| Morosos recuperados con los recordatorios | ≥ 25 % |

---

## 9. Reconciliación del trabajo en paralelo

Mientras creaba los issues #81 a #84 y el PR #85, otra sesión fusionó la planeación en `main`
(PR #72, con el traslado de gimnasio y los issues #73 a #80) y abrió el PR #86 (medidas y
básculas). Resultado:

| Elemento | Problema | Propuesta |
|---|---|---|
| #84 Compartir con un entrenador | Duplica la épica #73 (RF-TRA-02, RF-TRA-06, ADR-0013), que es más completa | Cerrar como duplicado de #73 |
| #82 ADR InBody y #83 Importar mediciones | Duplican el PR #86 (ADR-0014, RF-SEG-08 a RF-SEG-10, RN-22, RN-23), que además trae investigación | Cerrar como duplicados del PR #86 |
| PR #85 | Parte de la rama vieja: sus RN-17 a RN-19 chocan con `main`, RF-SEG-08/09 y E2E-SEG-06/07 chocan con el PR #86, y B-100 a B-102 ya existen | Rehacerlo sobre `main` **solo con la ocupación** (#81): RN-24, B-99 y E2E-ASI-05/06 |
| Proceso | Dos sesiones editaron la especificación a la vez | Un PR de especificación abierto a la vez, o rebasar sobre `main` y numerar los IDs al fusionar |

---

## 10. Decisiones que necesito

1. **Niveles y precios:** ¿adoptamos Barrio, Crece y Pro como hipótesis para validar?
2. **Celular primero:** ¿el panel de recepción se diseña para celular desde 360 px?
3. **Android primero:** ¿iOS pasa a M5?
4. **Reordenar:** ¿M5 y las pantallas de traslado de gimnasio van después del lanzamiento del nivel
   Barrio?
5. **Piloto:** ¿de 3 a 5 gimnasios pagando con descuento en lugar de uno gratis? ¿Tienes gimnasios
   candidatos?
6. **Entrar con el celular:** ¿código por SMS (más caro, universal) o por WhatsApp (más barato,
   requiere la API)?
7. **Clases grupales:** ¿las ofrecen tus gimnasios objetivo? Si sí, entran como pregunta abierta
   para el nivel Crece.
8. **Entidad legal:** ¿GymRat ya es una empresa? Hace falta para los contratos con gimnasios y para
   facturar la suscripción.

Validaciones pendientes antes de cerrar:
- **Contador:** si el servicio de gimnasio está gravado con IVA y el umbral de 3.500 UVT.
- **Abogado:** Ley 2300 aplicada a un gimnasio, Ley 729 y el contrato de encargado.
- **Meta:** tarifas oficiales de WhatsApp para Colombia.
- **Entrevistas con 10 dueños:** precios y planes reales.

## Fuentes

- [Portafolio · Smart Fit y los municipios intermedios](https://www.portafolio.co/negocios/empresas/smart-fit-sigue-creciendo-en-colombia-asi-avanza-su-expansion-y-su-apuesta-por-los-municipios-intermedios-507275)
- [La República · Precios de membresías](https://www.larepublica.co/empresas/desde-69-900-hasta-750-000-cuestan-las-membresias-de-los-diferentes-gimnasios-4185992)
- [Banco de la República · Bre-B](https://banrep.gov.co/es/noticias/seis-meses-bre-b-acumula-34-millones-usuarios)
- [Cambio · Wompi baja el QR al 1 %](https://cambiocolombia.com/peso-a-peso-paso-a-paso/articulo/2026/9/wompi-amplia-los-pagos-sin-contacto-y-baja-al-uno-por-ciento-la-tarifa-de-los-pagos-con-qr)
- [StatCounter · Android e iOS en Colombia](https://gs.statcounter.com/os-market-share/mobile/colombia)
- [Gymdesk · Costo del software de gimnasios 2026](https://gymdesk.com/es/blog/gym-management-software-cost)
- [Zenoti · Comparativa de software 2026](https://www.zenoti.com/es/thecheckin/gym-management-software)
- [Gerencie · Personas naturales obligadas a facturar](https://www.gerencie.com/personas-naturales-obligadas-a-facturar-electronicamente.html)
- [Meta · Precios de WhatsApp Business](https://developers.facebook.com/docs/whatsapp/pricing) · [useinvent · Colombia](https://www.useinvent.com/whatsapp-pricing/colombia)
- [Ley 2300 de 2023](https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=213990) · [Forvis Mazars](https://www.forvismazars.com/co/es/acerca-de-nosotros/noticias-publicaciones-y-media/nuestras-publicaciones/actualidad-juridica-y-tributaria/2024/conozca-la-ley-2300-de-2023)
- [Ley 729 de 2001](https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=52060)
