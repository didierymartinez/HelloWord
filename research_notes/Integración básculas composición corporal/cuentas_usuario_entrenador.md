# Cuentas por usuario, relación entrenador–cliente y básculas compartidas (arquitectura, producto y obligaciones legales)

Alcance: cómo separar integraciones por usuario, cómo compartir datos coach→cliente con consentimiento y revocación, cómo resolver básculas compartidas (gimnasio / hogar), qué hacen plataformas existentes y qué exige la ley colombiana (Ley 1581/2012, Decreto 1377/2013) con nota breve sobre GDPR/HIPAA. Precios de APIs fuera de alcance. Fecha de investigación: diciembre 2026. Nota metodológica: se hicieron ~20 consultas; varias páginas oficiales (Withings API reference, Función Pública) no se pudieron leer completas (navegación vacía / HTTP 503), lo que se indica en "Gaps".

## 1. Modelo de datos: usuarios, roles, relación coach–cliente, conexiones de dispositivos y mediciones

### Takeaway
Las integraciones deben pertenecer siempre al **cliente** (una fila de conexión por usuario+proveedor, con su propio OAuth y su `external_user_id`), nunca al coach ni al gimnasio; el coach solo "ve" a través de una relación `coach_client` con alcance de consentimiento. Las mediciones se guardan normalizadas (una fila por métrica) con `source`, `device_id`, `attrib`/confianza de atribución, payload crudo y una clave de deduplicación, porque los proveedores (p. ej. Withings) ya señalan cuándo una medición de báscula es ambigua o manual.

### Cited Findings
- Withings envía notificaciones por categoría `appli`: `1` = peso y composición corporal (nueva medición de báscula), `46` = cambio de perfil de usuario con `action` = `delete`, `unlink` o `update` (cuenta borrada, desvinculada de tu app o actualizada). El callback es un POST `application/x-www-form-urlencoded` con `userid`, `appli`, `startdate`/`enddate` (epoch), `date`, `deviceid` (cuando aplica) y `action` (solo appli 46). — [Withings Developer – Notification content](https://oauth.withings.com/developer-guide/v3/data-api/notifications/notification-content/)
- Withings no documenta en esa página firma/secreto compartido ni verificación del callback; la página "no describe firmas, secretos compartidos, allowlist de IP" (hay que consultar Subscribe/API reference). — [Withings Developer – Notification content](https://oauth.withings.com/developer-guide/v3/data-api/notifications/notification-content/)
- En las respuestas de `getmeas`, cada grupo de medidas trae `attrib`, `deviceid` y `grpid`; los datos solo están disponibles cuando el dispositivo ya sincronizó con los servidores de Withings. — [Withings measure API (apis.io resumen)](https://apis.io/apis/withings/withings-measure-api/); [Withings LLM reference](https://developer.withings.com/llms.md)
- Valores de `attrib` según la librería comunitaria python_withings_api: `-1` UNKNOWN, `0` DEVICE_ENTRY_FOR_USER, `1` DEVICE_ENTRY_FOR_USER_AMBIGUOUS, `2` MANUAL_USER_ENTRY (no confirmado contra la referencia oficial en esta sesión). — [python_withings_api common.py](https://codeclimate.com/github/vangorra/python_withings_api/withings_api/common.py/source)
- Trainerize, al recibir una lectura Withings, la guarda como "nueva body stat" en el dashboard del cliente; el cliente vincula Withings desde Settings > Devices (la conexión la hace el cliente, no el coach). — [Trainerize blog – Trainerize and Withings](https://www.trainerize.com/blog/get-your-heart-racing-with-trainerize-and-withings/)
- Everfit sincroniza peso, % grasa e IMC desde apps de salud (agregadores), y en julio 2026 su integración con Cronometer empezó a traer grasa corporal, peso y altura → múltiples fuentes para la misma métrica. — [Everfit integrations](https://everfit.io/integration/); [Everfit July 2026 features](https://blog.everfit.io/july-2026-new-features)
- Usuarios de Trainerize se quejan de que al cambiar de entrenador no pueden llevarse el historial Withings/InBody (piden import CSV) → el historial debe pertenecer al cliente, no a la cuenta del coach. — [ABC Trainerize ideas forum](https://ideas.abcfitness.com/forums/167887-coach-trainer-abc-trainerize/suggestions/44311725-ability-to-import-past-body-stats-inbody-entries-i)

### Inferences
Esquema recomendado (Postgres/Supabase), derivado de los hallazgos anteriores:

```sql
-- Identidad y tenencia
profiles(id uuid pk = auth.users.id, full_name, birth_date, sex, height_cm, locale, created_at)
organizations(id, name, type ['gym','independent'], country, created_at)
org_memberships(org_id, user_id, role ['org_admin','coach','client'], status, primary key(org_id,user_id,role))

-- Relación coach–cliente con alcance de consentimiento (propiedad del cliente)
coach_client_links(
  id, org_id null, coach_id, client_id,
  status ['invited','active','revoked','ended'],
  scopes text[]  -- p.ej. {'body_composition','weight','photos','checkins','workouts'}
  history_from timestamptz null,     -- coach ve datos desde esta fecha (o todo el historial)
  consent_id fk -> consents,         -- autorización expresa que respalda el acceso
  granted_at, revoked_at, revoked_by, unique(coach_id, client_id))

consents(id, user_id, purpose ['health_data_processing','share_with_coach','intl_transfer','marketing'],
  policy_version, text_hash, method ['checkbox','signature'], ip, user_agent, granted_at, revoked_at)

-- Conexiones por usuario y proveedor (nunca compartidas)
device_connections(
  id, user_id, provider ['withings','garmin','fitbit','google_health_connect','apple_health','inbody_lookinbody','manual'],
  external_user_id text,            -- Withings userid, Garmin userId, etc.
  access_token_enc bytea, refresh_token_enc bytea, token_expires_at, scopes text[],
  status ['active','expired','revoked_by_user','revoked_by_provider','error'],
  last_sync_at, last_error, created_at, revoked_at,
  unique(provider, external_user_id))  -- impide que la misma cuenta del proveedor quede ligada a dos usuarios

devices(id, user_id null, org_id null, provider, external_device_id, model, shared bool)

-- Serie temporal normalizada
measurements(
  id bigserial, user_id, metric ['weight','body_fat_pct','fat_mass','lean_mass','muscle_mass',
     'skeletal_muscle_mass','bone_mass','water_pct','visceral_fat','bmr','bmi','phase_angle',...],
  value numeric, unit, measured_at timestamptz,
  source ['withings','inbody','evolt','manual_coach','manual_client',...], connection_id null, device_id null,
  attribution ['device_confirmed','device_ambiguous','manual','assigned_by_user','assigned_by_staff'],
  entered_by uuid null,             -- quién la registró si es manual
  external_group_id text,           -- p.ej. grpid de Withings
  dedup_key text unique,            -- hash(provider, external_user_id, external_group_id, metric) o (user, metric, measured_at redondeado, source)
  raw_payload_id fk -> raw_payloads, superseded_by null, deleted_at null)

raw_payloads(id, provider, received_at, payload jsonb)   -- retención corta y cifrada
unassigned_measurements(id, org_id, device_id, measured_at, payload, weight_kg, status ['pending','assigned','discarded'], assigned_to, assigned_by)
access_audit_log(id, actor_id, actor_role, subject_user_id, action, resource, scope, at, ip)
```

- Deduplicación multi-fuente: (a) clave natural del proveedor (`grpid`+`metric` en Withings) para idempotencia de webhooks repetidos; (b) para la misma pesada llegando por dos caminos (Withings directo + Apple Health/Health Connect), regla de prioridad por fuente ("fuente primaria" por métrica elegida por el cliente) y ventana de tiempo (p. ej. ±2 min y |Δ| < 0,1 kg) que marca `superseded_by` en vez de borrar.
- Tratar `attrib = 1 (ambiguo)` como "pendiente de confirmación por el cliente" antes de mostrarlo al coach; `attrib = 2 (manual)` etiquetarlo visualmente distinto.
- Serie temporal: para una app de coaching (decenas de mediciones/cliente/mes) Postgres normal con índice `(user_id, metric, measured_at desc)` sobra; TimescaleDB/particionado solo si se ingieren datos de alta frecuencia (FC, pasos intradía). Guardar unidades canónicas (kg, %) y convertir en presentación.
- Tokens: cifrado a nivel de aplicación o con Supabase Vault/pgsodium, nunca legibles por roles de coach; columna `status` para mostrar "reconectar" al cliente.

### Gaps
- No se pudo leer la referencia oficial de Withings (`attrib`, vida útil de access/refresh token, firma de webhooks); la página api-reference devolvió solo navegación. Por conocimiento previo (no verificado aquí) el access token de Withings dura ~3 h y el refresh token rota en cada uso — verificar en developer.withings.com.
- No se verificó documentación de Garmin Health API sobre el `userId` y la desregistración (`deregistration` webhook).

## 2. Multi-tenencia: gimnasios con varios coaches, RLS y auditoría

### Takeaway
Usar RLS de Postgres/Supabase con una tabla de vínculos (`coach_client_links` activa + scope) como única fuente de autorización; los roles de organización (org_admin) se guardan en metadata no editable por el usuario o en tablas protegidas, y todo acceso de coach a datos de salud se registra en un log de auditoría.

### Cited Findings
- En Supabase cada política RLS se ejecuta en cada acceso a la tabla; con RLS habilitado y sin políticas, la API no devuelve datos con la clave pública. — [Supabase – Row Level Security](https://supabase.com/docs/guides/database/postgres/row-level-security)
- Supabase advierte sobre el impacto de rendimiento de políticas que hacen join contra tablas de equipo por fila; se recomienda envolver la consulta en funciones `SECURITY DEFINER` / `(select auth.uid())` e indexar las columnas usadas. — [Supabase – Row Level Security](https://supabase.com/docs/guides/database/postgres/row-level-security); [MakerKit – Supabase RLS best practices](https://makerkit.dev/blog/tutorials/supabase-rls-best-practices)
- Patrón multi-tenant: tabla de membresías que liga usuario↔tenant y política `USING` que comprueba membresía. — [DEV – RLS in Supabase multi-tenant SaaS](https://dev.to/issuecapture/row-level-security-in-supabase-multi-tenant-saas-from-day-one-4lon)
- El proyecto supabase-tenant-rbac guarda roles de grupo en `raw_app_meta_data`, que solo puede modificar un administrador (no el propio usuario). — [point-source/supabase-tenant-rbac](https://github.com/point-source/supabase-tenant-rbac/blob/main/README.md)
- Evolt Insights ("Coaches mode"): los clientes se asignan a un trainer "en el punto de escaneo"; los trainers ven reportes individuales y agregados, y la instalación puede comparar/ranquear trainers por progreso de clientes (masa muscular, % grasa). La página no explica permisos ni consentimiento. — [Evolt – Coaches mode](https://knowledge.evolt.health/knowledge/what-is-trainer/coaches-mode)

### Inferences
Políticas sugeridas (sketch):

```sql
create function public.coach_can_see(client uuid, scope text) returns boolean
language sql stable security definer set search_path = public as $$
  select exists (select 1 from coach_client_links l
    where l.coach_id = (select auth.uid()) and l.client_id = client
      and l.status = 'active' and scope = any(l.scopes));
$$;

alter table measurements enable row level security;
create policy client_own on measurements for all
  using (user_id = (select auth.uid())) with check (user_id = (select auth.uid()));
create policy coach_read on measurements for select
  using (public.coach_can_see(user_id, 'body_composition')
         and measured_at >= coalesce((select history_from from coach_client_links
              where coach_id=(select auth.uid()) and client_id=user_id), '-infinity'));
-- device_connections: SOLO el dueño; ningún coach/admin lee tokens (o mover tokens a un esquema no expuesto)
```

- `coach_client_links`: INSERT solo vía función/edge function que valida invitación aceptada por el cliente; el cliente puede actualizar `status → revoked`; el coach solo puede pasar a `ended`. Clientes nunca pueden asignarse coaches de otra org sin aceptación.
- Org admin del gimnasio: ver agregados/anónimos por defecto (como el ranking de Evolt) y datos individuales solo si el cliente otorgó scope a la organización (no implícito por ser miembro del gym).
- Auditoría: Postgres no audita SELECT con RLS; registrar accesos desde la capa API (edge function que sirve el dashboard del coach inserta en `access_audit_log`) o con `pgaudit` si el hosting lo permite. Exponer al cliente "quién vio mis datos" refuerza confianza y responsabilidad demostrada.
- Webhooks de proveedores corren con service role (saltan RLS): resolver `external_user_id → user_id` solo vía `device_connections` activas y descartar notificaciones de conexiones revocadas.

### Gaps
- No se encontró un ejemplo oficial de Supabase específico de coach→cliente; el patrón es inferido de docs genéricas.
- No se confirmó si Supabase gestionado soporta `pgaudit` en todos los planes en 2026.

## 3. Básculas compartidas: identificación del usuario (hogar y gimnasio)

### Takeaway
Las básculas de consumo identifican al usuario por peso/historial y fallan con personas de peso similar, por eso generan "mediciones desconocidas" que el usuario reasigna dentro de la misma cuenta del fabricante; los equipos profesionales de gimnasio (InBody, Evolt) identifican por ID de miembro / teléfono / email ingresado en el equipo. Para un gimnasio, el flujo recomendado es identificación explícita antes de medir (QR o ID) con cola de "no asignadas" que el staff/cliente resuelve, y entrada manual del coach como respaldo auditado.

### Cited Findings
- Withings guarda pesadas que no puede atribuir como "Unassigned/Unknown measurements"; en la app (Devices > báscula > Unassigned Measurements) se elige la lectura y se asigna a un usuario o se borra. Causa típica: varios usuarios de peso parecido. — [Withings support – Retrieving unknown measurements](https://support.withings.com/hc/articles/115009126147); [Withings – Assigning measurements from the device](https://support.withings.com/hc/articles/221647748)
- Withings solo permite reasignar a otro usuario **de la misma cuenta Withings**; con varias cuentas en la báscula, una medición puede caer en la cuenta equivocada y hay que borrarla allí. Usuarios reportan reasignaciones que reaparecen en el perfil incorrecto. — [Withings community – syncs wrong user's data](https://support.withings.com/hc/en-us/community/posts/13179193743121-Withings-Account-with-multiple-users-syncs-wrong-user-s-data); [Withings community – scale mixing up users](https://support.withings.com/hc/en-us/community/posts/360026924733-The-scale-is-mixing-up-users)
- Garmin Index reconoce automáticamente por peso y frecuencia de uso, muestra iniciales y permite tocar la báscula para cambiar de usuario; admite hasta 15 usuarios invitados, cada uno con cuenta Garmin Connect propia; los datos de invitado no se guardan ni sincronizan. — [Garmin Index – Changing users](https://www8.garmin.com/manuals/webhelp/indexscale/EN-US/GUID-B44E5291-E649-474C-A57F-74AAA68F0873.html); [Garmin – recognized as guest or another user](https://www8.garmin.com/manuals/webhelp/indexscale/EN-US/GUID-FD11CF01-9169-460B-92B9-1EE0692F5708.html)
- Usuarios de Garmin piden un modo manual de asignación; algunos usuarios adicionales en Index S2 solo ven peso e IMC, no composición completa (reportes de foro). — [Garmin forums – no smart data for additional user](https://forums.garmin.com/sports-fitness/healthandwellness/f/index-s2-smart-scale/399826/no-smart-data-for-additional-user)
- Otros fabricantes tienen el mismo problema: Philips e iHealth documentan "mediciones de otra persona" asignadas al perfil equivocado. — [Philips – receiving someone else's measurements](https://www.usa.philips.com/c-e/heart-health/devices/philips-body-analysis-scale/troubleshoot/receiving-someone-elses-measurements.html); [iHealth – Measurements matched with wrong profiles](https://support.ihealthlabs.com/hc/en-us/articles/20967050618381-Measurements-Matched-With-Wrong-Profiles-Accounts)
- InBody/LookinBody: al ingresar el número de miembro durante el test, el equipo muestra automáticamente la información registrada del miembro; si no aparece, puede ser equipo desconectado o ID/teléfono equivocado. — [LookinBody FAQ – member number during test](https://lbwebfaq.inbodyusa.com/support/solutions/articles/69000670077-after-registering-a-new-member-in-lookinbody-if-i-enter-a-member-number-during-inbody-test-is-the-p)
- Si el teléfono cambia solo en un sistema (app InBody o LookinBody), los nuevos resultados no se pueden ver; al subir datos al LookinBody Web se omite el móvil; hay enmascaramiento de número de miembro/teléfono en exportaciones. — [LookinBody FAQ – different phone number](https://lbwebfaq.inbodyusa.com/support/solutions/articles/69000670048-can-i-enter-a-different-phone-number-in-the-mobile-phone-number-field-of-the-member-profile-); [LookinBody FAQ – mobile number upload](https://lbwebfaq.inbodyusa.com/support/solutions/articles/69000670152-when-uploading-data-copied-from-inbody-to-lookinbody-is-the-mobile-phone-number-also-uploaded-)
- Términos de InBody: una sola cuenta por número de teléfono. — [InBody LB Web Terms of Service (End-User)](https://inbodyusa.com/static/assets/files/LB%20Web%20-%20Terms%20of%20Service%20for%20End-User%20(Updated)%20-%20Device%20(v9).pdf)
- Fuente secundaria (blog de clínica coreana): el ID de miembro suele ser el móvil; algunos centros usan su propio ID de 4 dígitos. No confirmado por InBody. — [baekrokdam blog](https://www.baekrokdam.com/en/blog/인바디-회원번호-확인)
- Evolt 360: el cliente escanea usando el mismo email y teléfono de su cuenta Evolt Active; los escaneos hechos con el equipo offline no se suben; resultados en papel pueden ingresarse manualmente en la cuenta del cliente. — [Evolt – App setup and scan process](https://knowledge.evolt360.com/knowledge/app-setup-and-scan-process); [Evolt – How can I view my scans](https://knowledge.evolt360.com/knowledge/how-can-i-view-my-scans)

### Inferences
- **Hogar**: cada persona debe tener su propia cuenta del fabricante y su propia conexión OAuth en la app. Si dos personas comparten una cuenta Withings (perfiles bajo un mismo login), el `userid` de API es por perfil, pero solo el titular de la cuenta puede autorizar; exigir que cada cliente autorice su propio perfil. Mostrar al cliente las mediciones `ambiguous` para confirmar antes de que cuenten en sus gráficas del coach.
- **Gimnasio con báscula de consumo** (p. ej. Withings del gym): NO conectar la cuenta del gimnasio como "fuente" de varios clientes vía OAuth; en su lugar, la cuenta del gym alimenta una **cola `unassigned_measurements`** y la atribución se hace en la app.
- **Flujo recomendado gimnasio** (orden de preferencia):
  1. Cliente abre la app → "Voy a medirme" → escanea QR pegado al equipo (codifica `device_id` + nonce) → abre una "sesión de medición" de 3–5 min para ese usuario+dispositivo; la siguiente lectura del dispositivo en esa ventana se asigna con `attribution = 'session_claimed'`.
  2. Para equipos profesionales (InBody/Evolt/Tanita): usar el identificador nativo del equipo (ID de miembro/teléfono) mapeado a `profiles` en la integración, como hace InBody↔Trainerize (match por móvil).
  3. Si no hay sesión: lectura cae en cola; el cliente ve "¿Esta pesada de 78,4 kg a las 7:02 fue tuya?" o el staff la asigna (`assigned_by_staff`, auditado). Sugerencia por cercanía al último peso conocido, pero nunca autoasignar silenciosamente.
  4. Respaldo: ingreso manual por coach (foto del ticket InBody) con `source='manual_coach'`, `entered_by`, y visible distinto en gráficas.
- Expirar/descartar mediciones no asignadas tras N días (minimización, Decreto 1377 art. 11).

### Gaps
- No se encontró documentación oficial de Renpho ni Xiaomi/Zepp sobre reconocimiento multiusuario ni sobre API pública; se sabe por reportes generales que usan reconocimiento por peso, pero no se verificó en esta sesión.
- No se verificó el mecanismo de identificación de Tanita (MyTanita/Tanita Pro) en equipos de gimnasio.
- No se encontró evidencia de que InBody o Evolt usen QR para login en el equipo; documentan ID/teléfono/email.

## 4. Funciones de visibilidad del coach en productos existentes

### Takeaway
El patrón dominante es: el cliente conecta su dispositivo/app de salud desde su propia app; las lecturas llegan como "body stats" al perfil del cliente; el coach ve gráficas de tendencia, comparación con mediciones previas y métricas personalizadas. Las integraciones con equipos profesionales (InBody) son B2B (cuenta del gym) con match por teléfono y sin backfill histórico.

### Cited Findings
- **Trainerize + Withings**: sincroniza peso, % grasa, presión arterial y FC; el cliente vincula desde Settings > Devices; cada lectura se empuja al dashboard como nueva body stat. — [Trainerize blog](https://www.trainerize.com/blog/get-your-heart-racing-with-trainerize-and-withings/); [Withings blog – Trainerize & Withings (promocional)](https://www.withings.com/us/en/blog/how-trainerize-withings-help-personal-training-clients-crush-their-fitness-goals)
- **Trainerize + InBody (vía LookinBody Web)**: requiere equipo InBody profesional compatible, suscripción LookinBody Web, Trainerize con API habilitada (Group ID + API Key), aceptación de términos y revisión de InBody (24–48 h); el móvil debe coincidir en ambos perfiles; LookinBody puede crear el miembro si existe en Trainerize; **no se pueden sincronizar resultados pasados** (riesgo de sobrescribir); "Missing Result" no corrige errores de captura del usuario. — [InBody FAQ – Trainerize integration](https://lbwebfaq.inbodyusa.com/support/solutions/articles/69000833516-inbody-trainerize-integration)
- InBody también integra con Heads Up Health vía LookinBody (otra plataforma de coaching/salud). — [InBody FAQ – Heads Up Health](https://lbwebfaq.inbodyusa.com/support/solutions/articles/69000872816-how-do-i-integrate-with-heads-up-health)
- **Everfit**: métricas corporales (peso, % grasa, IMC) sincronizadas desde apps de salud; registro en Client App > Body Metrics. — [Everfit integrations](https://everfit.io/integration/); [Everfit help – Client app body metrics](https://help.everfit.io/en/articles/4604712-client-app-body-metrics)
- **TrueCoach**: métricas por defecto (peso, % grasa) más métricas personalizadas creadas por el coach, gráficas de progreso y comparación con resultados pasados; integraciones de wearables enfocadas en FC, pasos y sueño; no se encontró integración directa con básculas. — [TrueCoach – Metrics feature](https://truecoach.co/blog/truecoach-metrics-track-client-progress-and-save-time/)
- **CoachRx** tiene un artículo de ayuda específico para sincronizar peso de básculas inteligentes. — [CoachRx – Syncing smart scale weight data](https://intercom.help/coachrx/en/articles/15421460-syncing-smart-scale-weight-data-into-coachrx)
- **Evolt Insights**: reportes individuales y agregados por trainer, asignación en el escaneo, analítica de instalación que compara trainers. — [Evolt – Coaches mode](https://knowledge.evolt.health/knowledge/what-is-trainer/coaches-mode)

### Inferences
- MVP de vista coach: gráfica de tendencia por métrica (peso, % grasa, masa muscular) con media móvil 7 días, delta vs. última medición del equipo profesional y vs. inicio del programa, badge de fuente (Withings / InBody / manual), alertas configurables (p. ej. Δ peso > X % en 7 días, sin mediciones en 14 días, conexión expirada), y check-ins/fotos como módulos separados con su propio scope.
- Dar al cliente la propiedad del historial y exportación (CSV/JSON) resuelve la queja de Trainerize sobre portabilidad al cambiar de coach.

### Gaps
- No se obtuvo información verificable sobre Kahunas, MyPTHub, PT Distinction, Exercise.com ni Hevy Coach respecto a integraciones de básculas o cómo el cliente otorga acceso (la búsqueda no devolvió páginas de esos vendors). Requiere revisar sus centros de ayuda.
- No se confirmó si Trainerize mantiene integración Fitbit/Withings en 2026 (fuentes son posts de blog sin fecha clara).

## 5. Consentimiento, revocación, tokens y seguridad de webhooks

### Takeaway
Separar dos permisos independientes controlados por el cliente: (1) conexión app↔proveedor (OAuth, revocable desde la app o desde el proveedor) y (2) acceso coach↔cliente (scopes, revocable). Revocar al coach corta la visibilidad de inmediato sin borrar el historial del cliente; desconectar el proveedor detiene la ingesta y debe ofrecer conservar o suprimir lo ya importado.

### Cited Findings
- Withings notifica `appli=46` con `action=unlink` cuando el usuario desvincula la app, y `delete` cuando borra la cuenta; no existe categoría "revoke" separada. — [Withings – Notification content](https://oauth.withings.com/developer-guide/v3/data-api/notifications/notification-content/)
- Decreto 1377 art. 9: el titular puede revocar la autorización o pedir la supresión en cualquier momento (salvo deber legal/contractual de permanecer). Art. 11: datos solo mientras sea "razonable y necesario"; cumplida la finalidad deben suprimirse. — [Decreto 1377 de 2013 (Cancillería)](https://cancilleria.gov.co/sites/default/files/Normograma/docs/decreto_1377_2013.htm)
- Decreto 1377 art. 5: si cambia la finalidad del tratamiento, se requiere nueva autorización. — [Decreto 1377 de 2013](https://cancilleria.gov.co/sites/default/files/Normograma/docs/decreto_1377_2013.htm)
- InBody→Trainerize no hace backfill histórico; Trainerize no permite al cliente llevarse historial al cambiar de entrenador (queja de usuarios). — [InBody FAQ](https://lbwebfaq.inbodyusa.com/support/solutions/articles/69000833516-inbody-trainerize-integration); [ABC Trainerize ideas](https://ideas.abcfitness.com/forums/167887-coach-trainer-abc-trainerize/suggestions/44311725-ability-to-import-past-body-stats-inbody-entries-i)

### Inferences
- **Desconectar proveedor (cliente)**: llamar al endpoint de revocación/unsubscribe del proveedor, borrar tokens (no solo marcarlos), `status='revoked_by_user'`, dejar de aceptar webhooks de ese `external_user_id`. Preguntar: "¿Conservar las N mediciones importadas?" (por defecto conservar, ya que siguen sirviendo la finalidad de coaching autorizada; si el cliente pide supresión, borrado físico + `raw_payloads`).
- **Revocación desde el proveedor** (appli 46 unlink en Withings, deregistration en Garmin, `invalid_grant` al refrescar): marcar `revoked_by_provider`, notificar al cliente para reconectar, no borrar historial automáticamente.
- **Revocar coach**: `coach_client_links.status='revoked'` → RLS corta acceso al instante; el coach conserva solo lo que él mismo creó (notas, programas) y no copias de mediciones. Evitar exportaciones masivas por coach o registrarlas en auditoría. Al terminar relación comercial, `ended` (mismo efecto).
- **Refresh de tokens**: job que refresca antes de `token_expires_at`, con lock por conexión (evitar dos refrescos concurrentes cuando el refresh token rota); en error 401/`invalid_grant` pasar a `expired` y pedir reconexión.
- **Webhooks**: URL de callback con secreto no adivinable por entorno, HTTPS, responder 200 rápido y procesar en cola; como la notificación de Withings solo trae `userid` y rango de fechas, tratarla como "pista" y recuperar los datos con el token del usuario (lo cual ya autentica el contenido); idempotencia por `grpid`; rate limiting y descartar `userid` sin conexión activa. Verificar en docs del proveedor si ofrecen firma (Garmin/Fitbit/Oura difieren).
- Registro de consentimiento versionado (texto, versión de política, timestamp, método) porque la carga de la prueba de la autorización es del responsable (ver sección 6).

### Gaps
- No se verificó la documentación de revocación (`/v2/oauth2` revoke) ni de firma de callbacks de Withings, ni el webhook de desregistro de Garmin.

## 6. Obligaciones legales: Colombia (Ley 1581/2012, Decreto 1377/2013, SIC) y nota GDPR/HIPAA

### Takeaway
Peso y composición corporal vinculados a una persona son datos relativos a la salud → **datos sensibles** en Colombia: requieren autorización **explícita, previa e informada**, informando que el titular no está obligado a autorizar, sin condicionar el servicio a entregarlos más allá de lo necesario, con política de tratamiento publicada, contratos de transmisión con encargados (hosting, agregadores) y base legal para transferencia internacional (lo más práctico: autorización expresa del titular para la transferencia + contratos). El registro RNBD solo es obligatorio para sociedades con activos > 100.000 UVT, por lo que una startup pequeña normalmente no está obligada, pero sí a todo lo demás.

### Cited Findings
- Ley 1581 art. 5: datos sensibles son los que afectan la intimidad o cuyo uso indebido puede generar discriminación, incluyendo expresamente "datos relativos a la salud, a la vida sexual y los datos biométricos". Art. 6: se prohíbe su tratamiento salvo excepciones, la primera "El Titular haya dado su autorización explícita". — [Ley 1581 de 2012 (Función Pública)](https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=49981); [Ley 1581 (Secretaría Senado/Alcaldía Bogotá)](https://www.alcaldiabogota.gov.co/sisjur/normas/Norma1.jsp?i=49981)
- Decreto 1377 art. 6 (hoy art. 2.2.2.25.2.3 del Decreto 1074/2015): el responsable debe "Informar al titular que por tratarse de datos sensibles no está obligado a autorizar su Tratamiento", informar previamente cuáles datos son sensibles y la finalidad; ninguna actividad puede condicionarse a que el titular suministre datos sensibles. — [Decreto 1377 de 2013](https://cancilleria.gov.co/sites/default/files/Normograma/docs/decreto_1377_2013.htm)
- Decreto 1377 art. 5: autorización a más tardar al momento de la recolección. Art. 7: puede darse por escrito, oral o por conductas inequívocas, pero "En ningún caso el silencio podrá asimilarse a una conducta inequívoca". — [Decreto 1377 de 2013](https://cancilleria.gov.co/sites/default/files/Normograma/docs/decreto_1377_2013.htm)
- Decreto 1377 art. 13: la política de tratamiento debe incluir al menos identificación del responsable, finalidades, derechos del titular, área responsable de peticiones, procedimiento para ejercer derechos y fecha de vigencia. — [Decreto 1377 de 2013](https://cancilleria.gov.co/sites/default/files/Normograma/docs/decreto_1377_2013.htm)
- Decreto 1377 art. 24–25: transmisiones responsable→encargado no requieren informar ni consentimiento del titular **si existe contrato de transmisión**, que debe definir alcances, obligaciones de seguridad y confidencialidad. Arts. 5,6,7,9,11,13,24 compilados en el Decreto 1074 de 2015 (arts. 2.2.2.25.x); art. 25 figura "no compilado". — [Decreto 1377 de 2013](https://cancilleria.gov.co/sites/default/files/Normograma/docs/decreto_1377_2013.htm)
- Transferencias internacionales: Ley 1581 art. 26 prohíbe transferir a países sin nivel adecuado salvo excepciones; el Título V de la Circular Única SIC exige validar que el destinatario esté en país adecuado o ampararse en una excepción, o pedir declaración de conformidad. La Circular Externa 005/2017 listó a EE. UU. como adecuado solo respecto de empresas adheridas a Safe Harbor/Privacy Shield (marco luego invalidado en la UE). Un proyecto de resolución de la SIC propone añadir países (Brasil, Ecuador, Kenia, Panamá, Sudáfrica); no se confirmó si se adoptó ni el estado actual de EE. UU. — [Circular SIC 005 de 2017](https://cancilleria.gov.co/sites/default/files/Normograma/docs/circular_superindustria_0005_2017.htm); [Forvis Mazars – proyecto actualización Circular Única](https://www.forvismazars.com/co/es/acerca-de-nosotros/noticias-publicaciones-y-media/nuestras-publicaciones/governace-compliance-and-risk-management/sic-publica-resolucion-a-circular-unica); [Brigard Urrutia – proyecto Circular Única](https://www.bu.com.co/es/insights/noticias/la-sic-publico-proyecto-que-actualiza-la-circular-unica)
- Circular Externa SIC 002 de 2025 (7 oct 2025, DO 9 oct 2025): instrucciones para procesos de transferencia de tecnología que involucren datos personales — verificación preliminar de funcionalidades que tratan datos, responsabilidad demostrada (gestión de riesgos documentada), privacidad desde el diseño y por defecto (minimización, anonimización/seudonimización), cláusulas contractuales sobre seguridad, transferencias internacionales y auditoría; reitera la prohibición de transferir a países sin nivel adecuado salvo excepciones del art. 26. No modifica la lista de países. — [Circular SIC 002 de 2025](https://cancilleria.gov.co/normograma/compilacion/docs/circular_superindustria_0002_2025.htm)
- RNBD: obligatorio para sociedades y entidades sin ánimo de lucro con activos totales > 100.000 UVT (Decreto 1074/2015, Circular Única SIC); actualización anual del reporte (guía 2025 indicaba plazo). — [Deloitte – RNBD 2025](https://www2.deloitte.com/content/dam/Deloitte/co/Documents/legal/Registro-Nacional-de-Bases-de-Datos-2025.pdf); [SIC – manual registro bases de datos](https://www.minsalud.gov.co/sites/rid/Lists/BibliotecaDigital/RIDE/INEC/IGUB/sic-manual-registro-bases-de-datos.pdf)
- Sanciones SIC incluyen multas y cierre inmediato y definitivo de la operación que involucre tratamiento de datos sensibles. — [Ley 1581 de 2012](https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=49981)

### Inferences
Checklist práctico para la app (Colombia):
1. **Roles**: la empresa de la app es Responsable frente a clientes directos; si un gimnasio contrata la plataforma B2B, el gimnasio puede ser Responsable y la app Encargado → contrato de transmisión con cada gimnasio. Withings/Garmin/InBody y el proveedor cloud (Supabase/AWS/GCP en EE. UU.) son terceros/encargados → contratos o DPAs revisados.
2. **Autorización de datos sensibles** separada y explícita (checkbox no premarcado + texto) en el onboarding antes de conectar báscula: qué datos (peso, % grasa, masa muscular, agua, FC, fotos), finalidades (seguimiento por coach, cálculo de progreso), que no está obligado a autorizar, con quién se comparte (coach/gimnasio X), transferencia internacional (país y proveedor), derechos (conocer, actualizar, rectificar, revocar, suprimir, quejarse ante SIC) y canal de contacto.
3. **Autorización separada para compartir con cada coach/gimnasio** (scopes), revocable desde la app.
4. **Transferencia internacional**: obtener además autorización expresa e inequívoca para la transferencia (excepción art. 26 lit. a) y documentar contratos; no depender del estatus de EE. UU. en la lista.
5. **Política de tratamiento** publicada con contenido mínimo del art. 13; aviso de privacidad en app; procedimiento de consultas/reclamos (plazos legales de 10 y 15 días hábiles según Ley 1581 arts. 14–15 — verificar).
6. **Seguridad y responsabilidad demostrada**: cifrado de tokens y datos sensibles, RLS, auditoría de accesos, evaluación de impacto documentada (exigencia alineada con Circular 002/2025), plan de incidentes (reporte de incidentes a la SIC vía RNBD si aplica).
7. **Retención**: suprimir datos al terminar la finalidad o a solicitud; purgar `raw_payloads` y no asignados.
8. **Menores**: si hay clientes menores de edad, autorización del representante y respeto del interés superior (Ley 1581 art. 7) — evaluar.

Nota otros mercados:
- **GDPR (UE)**: datos de salud son categoría especial (art. 9) → normalmente consentimiento explícito; además DPIA probable, DPA con encargados, mecanismo de transferencia (EU-US Data Privacy Framework o SCC). (Conocimiento de fondo; no verificado en esta sesión — ver [GDPR art. 9](https://gdpr-info.eu/art-9-gdpr/).)
- **HIPAA (EE. UU.)**: aplica solo a covered entities (proveedores de salud, aseguradoras) y sus business associates; una app de coaching B2C normalmente no está cubierta, salvo que opere para clínicas/médicos (entonces BAA). Las apps de salud no cubiertas por HIPAA quedan bajo la FTC Health Breach Notification Rule (actualizada 2024) y leyes estatales (p. ej. Washington My Health My Data Act). (Conocimiento de fondo; no verificado en esta sesión — ver [FTC HBNR](https://www.ftc.gov/legal-library/browse/rules/health-breach-notification-rule).)

### Gaps
- No se confirmó el listado vigente (2026) de países con nivel adecuado de la SIC ni si el proyecto de actualización del Título V fue adoptado; tampoco el estatus actual de EE. UU.
- No se verificó el valor de la UVT 2026 ni la fecha límite de actualización RNBD 2026.
- No se encontró pronunciamiento específico de la SIC que califique expresamente peso/composición corporal como dato de salud; la calificación como sensible es inferencia razonable a partir de la definición legal ("datos relativos a la salud") y de que la bioimpedancia puede considerarse dato biométrico/de salud. Conviene validar con abogado.
- La página oficial de Función Pública para el Decreto 1377 devolvió HTTP 503; se usó la compilación de Cancillería.
