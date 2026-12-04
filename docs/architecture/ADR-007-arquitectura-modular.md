# ADR-007 — Arquitectura modular y contratos API

**Estado**. Aprobado para el diseño del MVP el 4 de diciembre de 2026.

**Tarjeta**. GRT-009.

**Contrato**. [OpenAPI inicial](openapi.yaml).

## Decisión

Gym Rat usa un monolito Laravel con PostgreSQL. La API móvil, Filament y las rutas Inertia llaman a servicios de aplicación y políticas compartidos. Cada módulo es dueño de sus escrituras. Los cruces entre módulos pasan por servicios explícitos o eventos posteriores a la confirmación de la transacción. Los eventos que requieren entrega durable se registran junto con el cambio que los origina y se despachan mediante trabajos Laravel recuperables. Los consumidores deduplican por identidad de evento.

| Módulo | Datos y escrituras propias | Servicios para otras superficies | Eventos posteriores al guardado |
| --- | --- | --- | --- |
| Identidad | Cuenta, perfil, credenciales, tokens y solicitudes de eliminación | Registro, autenticación, revocación del token actual, perfil y coordinación de eliminación | `AccountRegistered`, `AccountDeletionRequested` |
| Catálogo | Favoritos propios, referencias externas y caché temporal autorizada | Búsqueda, detalle, favoritos y acceso a medios bajo demanda | `FavoriteChanged` |
| Entrenamiento | Planes, plantillas, calendario, borradores, sesiones y series propias | Gestionar planes y calendario, guardar borradores, finalizar, consultar historial y progreso | `WorkoutCompleted` |
| Retos e Insignias | Definiciones, avance y otorgamientos con trazabilidad | Evaluar sesiones válidas, consultar reto vigente e insignias, administrar reglas desde el panel | `BadgeGranted`, `ChallengeCompleted` |
| Acceso y Pagos | Consumo de vista previa, derecho de acceso, transacciones verificadas y notificaciones de tienda | Evaluar capacidades, reservar/consumir vista previa, verificar y restaurar compras, reconciliar revocaciones | `AccessChanged`, `PurchaseReconciled` |
| Administración y Finanzas | Membresías y roles administrativos, auditoría, costos, importaciones y conciliación | Operaciones autorizadas del panel, importación idempotente, tablero y exportación auditada | `FinancialImportConfirmed`, `PayoutReconciled` |
| Captación | Leads, evidencia del consentimiento y estado de entrega operativa | Registrar o deduplicar un contacto | `LeadCaptured` |

Los nombres de eventos son contratos internos. El evento de sesión se deduplica por sesión y versión de regla. El reto semanal es individual, con inscripción automática, y cuenta cada sesión válida una vez. Finanzas distingue una compra verificada de una liquidación de tienda y de un depósito bancario. Filament administra los recursos mediante los servicios de su módulo dueño. [Diseño financiero](financial-module-design.md).

## Rutas y seguridad

- La API móvil usa `/api/v1` y tokens Bearer revocables por dispositivo. El backend comprueba el propietario de cada recurso y responde `404 RESOURCE_NOT_FOUND` para recursos privados ajenos. Los endpoints públicos de autenticación limitan intentos y la recuperación devuelve una respuesta genérica.
- `/admin` usa Filament v5 con sesión web, CSRF y políticas Laravel. El eventual portal Inertia usa rutas y permisos propios en la misma aplicación. Cada consulta, acción y exportación de tenant comprueba contexto, membresía y permiso. Los recursos globales y financieros requieren permisos explícitos. La auditoría guarda actor, acción, recurso, hora UTC y resultado con datos mínimos.
- La app conserva cuentas personales. La unidad de tenant, las altas, el modelo de membresías y la matriz detallada del panel se definen antes de implementar GRT-021. GRT-010 define relaciones, índices, retención y la representación del historial. [ADR de backoffice](../decisions/ADR-002-backoffice-stack.md) · [ADR multitenant](../decisions/ADR-006-admin-multitenant.md).
- `POST /leads` es una ruta web pública con CSRF, límite de frecuencia, correo válido y consentimiento explícito. Laravel guarda y deduplica el lead antes de emitir el evento. n8n recibe solo los datos mínimos para captación, avisos consentidos y reportes. Su indisponibilidad no altera entrenamientos, acceso ni compras.
- Los webhooks quedan fuera de la API móvil. Apple autentica el cuerpo firmado; Google utiliza un token OIDC de Pub/Sub validado contra el emisor, audiencia e identidad configurados. Confirmar recepción después de guardar el evento autenticado, deduplicado por tienda e identificador. El trabajo Laravel consulta el estado vigente del proveedor antes de cambiar acceso. [Apple](https://developer.apple.com/documentation/appstoreservernotifications/responsebodyv2) · [Google Play](https://developer.android.com/google/play/billing/rtdn-reference).

## Invariantes entre módulos

- **Primera sesión Free**. Un borrador no gasta la vista previa. Al finalizar, Entrenamiento y Acceso operan en la misma transacción y serializan el consumo por cuenta. Solo un intento concurrente consume la vista previa. El otro recibe `403 UNLOCK_REQUIRED` y conserva el borrador. La respuesta exitosa incluye `preview_consumed`; Ionic presenta la oferta al recibir `true`, incluso si recupera la respuesta tras un reintento.
- **Historial**. El guardado de borradores comprueba la versión. Al finalizar, el registro conserva los valores propios y las referencias externas permitidas. Editar el plan no altera una sesión completada. Esta versión del contrato permite leer sesiones completadas y editar borradores. Una corrección futura de sesión completada requerirá un contrato explícito y reglas de recálculo.
- **Compras**. La misma clave y solicitud recuperan el resultado registrado, con ámbito por cuenta y operación, incluido el recurso cuando aplique. Una clave reutilizada con otra entrada genera conflicto. Los fallos transitorios anteriores al guardado permiten reintentar. La transacción de tienda tiene una deduplicación independiente. Un estado pendiente conserva el acceso anterior; un reembolso o contracargo confirmado puede revocarlo. Consultar `GET /api/v1/access` para el estado vigente después de una respuesta pendiente o reproducida. El precio visible proviene del storefront de la tienda. [ADR de compra única](../decisions/ADR-003-one-time-full-unlock.md).
- **Catálogo**. Consultas bajo demanda, texto Free y medios según derecho de acceso, licencia y plan. Aplica los TTL y headers del proveedor. El catálogo público queda condicionado a la confirmación contractual. Un fallo del proveedor degrada el catálogo y conserva la posibilidad de guardar una sesión con referencias seleccionadas previamente. [Integración MuscleWiki](musclewiki-api-integration.md).

## Revisión del contrato

Estos son escenarios de revisión documental. Las tarjetas de implementación aportarán la evidencia de ejecución.

| Escenario | Resultado que exige el contrato |
| --- | --- |
| Primera sesión Free | Crear borrador no consume acceso. Finalizar devuelve sesión completada y `preview_consumed: true`. |
| Dos dispositivos Free | Una sesión completa el consumo. El otro intento recibe `403 UNLOCK_REQUIRED` y su borrador sigue editable. |
| Edición y reintento | Una versión obsoleta recibe `409 WORKOUT_VERSION_CONFLICT`. Repetir clave y carga devuelve la respuesta anterior; variar la carga devuelve `409 IDEMPOTENCY_CONFLICT`. |
| Recursos ajenos | Consultar o modificar una sesión, plan o entrada privada de otra cuenta devuelve `404 RESOURCE_NOT_FOUND`. |
| Catálogo caído | Catálogo puede responder `503 CATALOG_UNAVAILABLE`; guardar o finalizar un entrenamiento propio sigue disponible. |
| Compra pendiente o restauración | Verificar y restaurar requieren autenticación y clave idempotente. Pendiente conserva el acceso; una compra verificada y vinculada otorga acceso; otra cuenta produce `409 PURCHASE_ACCOUNT_CONFLICT`. |
| Notificación duplicada | Tras autenticar y registrar, ambas entregas pueden recibir `204`; la reconciliación modifica el derecho una sola vez por cambio de estado verificado. |
