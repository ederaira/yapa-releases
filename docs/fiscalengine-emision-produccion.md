# FiscalEngine: certificado y emisión en producción (para el asistente de yapa)

Notas de la sesión backend de FiscalEngine, 2026-12-17. Salen de leer el **código** (no la documentación), así que describen lo que el
sistema hace hoy. API de producción: `https://api-fiscalengine.gocloud.pe`. Se autentica con la clave del tenant (`X-Api-Key`).

> **Estado:** el campo `productionReadiness` y el arreglo de `certificateManaged` están implementados y probados en el backend, pero
> **hasta que se despliegue** no existen en producción. Lo demás de este documento ya aplica hoy.

## 1. Cuenta creada por el alta pública (`POST /api/v1/signup/tenant`)

- Nace en **PRODUCCIÓN**, con el plan gratuito (tope mensual de comprobantes) y el **certificado de la empresa (PSE de FiscalEngine)**
  adjunto. Ese certificado es el que el administrador tenga cargado en el panel de plataforma (o en las variables
  `FISCALENGINE_PSE_CERTIFICATE_*`). El código no distingue si es real o de pruebas; el demo es otra cosa y solo existe en BETA.
- **No tiene credencial de envío** (ni OSE ni SOL). Consecuencia: una factura emitida con la cuenta recién creada **no llega a SUNAT**.
  - `POST /api/v1/documents` responde `202` (no se comprueba nada al recibirlo).
  - El worker firma, intenta enviar, no encuentra credencial y el comprobante termina en `FAILED` («No active SOL_CREDENTIALS
    credential for tenant …»), sin reintentos. El fallo se ve después, de forma asíncrona.
- El correo verificado **no** hace falta para emitir; solo para pedir el servicio gestionado.

## 2. ¿Para qué sirve el servicio gestionado si el alta ya trae certificado?

El certificado es el mismo (aprobar lo vuelve a adjuntar). Lo que añade la aprobación es la **credencial OSE gestionada** (la ruta de
envío) y el registro de que el cliente aceptó los términos. Sin ella, el cliente firma pero no tiene por dónde enviar, salvo que
registre su propio usuario secundario SOL.

## 3. Qué le falta a una cuenta de alta pública para emitir de verdad (en orden)

1. Cuenta sin bloqueo (suspendida o con deuda vencida).
2. Cupo disponible (tope mensual del plan gratuito; sin plan, 5 comprobantes de prueba en total).
3. Correo verificado (`PUT /api/v1/email` y abrir el enlace) — solo si va por el servicio gestionado.
4. Plan con servicio gestionado («Todo incluido»): `POST /api/v1/plan`. El plan gratuito y los «tu certificado y SOL» responden
   «not available in your plan».
5. `POST /api/v1/managed-service/request` con `acceptTerms: true`, `termsVersion` (el que devuelve `GET /api/v1/managed-service`) y
   `withOse` (por defecto `true`).
6. **Aprobación del administrador** de FiscalEngine (`POST /api/v1/admin/managed-service-requests/{id}/approve`). Adjunta certificado
   y credencial OSE. **Hoy no se envía correo** al aprobar o rechazar: hay que consultar el estado.
7. **El titular del RUC da de alta al PSE en SUNAT con su Clave SOL.** Trámite externo; el sistema no puede verificarlo. Sin él, SUNAT
   rechaza lo firmado con el certificado de FiscalEngine.
8. Emitir.

**Alternativa sin servicio gestionado:** el cliente carga su usuario secundario SOL con `POST /api/v1/credentials`
(`type: SOL_CREDENTIALS`, `environment: PRODUCTION`) y envía directo a SUNAT. Sigue necesitando el paso 7 si firma con el certificado de
FiscalEngine, o su propio certificado si no.

## 4. Qué devuelven hoy los endpoints

`GET /api/v1/managed-service` en una cuenta recién creada:
`status: "NONE"`, `certificateManaged: false`, `oseManaged: false`, `solCredentialsConfigured: false`, `request: null`, más `pse`
(datos del PSE a dar de alta en SUNAT), `termsVersion` y los términos.

**Error corregido (pendiente de despliegue):** `certificateManaged` salía siempre `false` y `status` nunca llegaba a `"ACTIVE"` (una
cuenta aprobada mostraba `APPROVED`). Mientras no se despliegue, **no uses `status == "ACTIVE"` ni `certificateManaged`**; usa
`oseManaged` y `solCredentialsConfigured`. Después del despliegue ambos funcionan.

`GET /api/v1/tenant`: `environment`, `planId`/`planName`, `emailVerified`, `certificateExpiresAt`, `aiDraftEnabled`. Ninguno dice por sí
solo si puede enviar. `GET /api/v1/credentials` lista tipo, entorno, `active`, `expiresAt` y `managed` de cada credencial.

## 5. Cuenta creada por un reseller (`POST /api/v1/reseller/tenants`)

Nace en **BETA** con el certificado **demo**, sin correo ni plan. El reseller recibe la clave de API del tenant en la respuesta, pero
**no puede** adjuntar certificado ni OSE ni asignar plan. Para pasarla a producción con servicio gestionado, sin que el cliente suba
certificado:

1. `PUT /api/v1/email` (clave del tenant) y el dueño del correo abre el enlace.
2. `POST /api/v1/plan` (clave del tenant) con un plan «Todo incluido».
3. `POST /api/v1/managed-service/request` (clave del tenant).
4. El administrador aprueba (`.../approve`). Atajo del administrador, sin solicitud:
   `POST /api/v1/admin/tenants/{id}/credentials/managed-certificate` y `.../managed-ose`.
5. El titular del RUC da de alta al PSE en SUNAT con su Clave SOL.
6. `PUT /api/v1/reseller/tenants/{id}/environment` con `{"environment":"PRODUCTION"}`. Solo pasa si ya hay certificado de producción y
   OSE o SOL. **La aprobación no cambia el entorno**: la cuenta sigue en BETA hasta este paso.

## 6. «¿Ya puede emitir en producción?» — `productionReadiness` (nuevo)

`GET /api/v1/tenant` trae ahora este bloque, calculado con las mismas reglas que usan el envío y el worker:

```json
{
  "productionReadiness": {
    "canIssue": false,
    "route": null,
    "certificateSource": "COMPANY_PSE",
    "missing": ["TRANSPORT_CREDENTIALS"],
    "nextSteps": ["VERIFY_EMAIL", "CHOOSE_PLAN_WITH_MANAGED_SERVICE", "REQUEST_MANAGED_SERVICE", "REGISTER_SOL_CREDENTIALS"],
    "unverifiable": ["SUNAT_PSE_REGISTRATION"]
  }
}
```

| Campo | Valores |
|---|---|
| `canIssue` | `true` solo si `missing` está vacío |
| `route` | `OSE`, `SUNAT_DIRECT` o `null` (sin credencial de envío) |
| `certificateSource` | `COMPANY_PSE` (el de FiscalEngine), `OWN` (subido por el tenant) o `null` |
| `missing` | `ENVIRONMENT_NOT_PRODUCTION`, `ACCOUNT_BLOCKED`, `SIGNING_CERTIFICATE`, `CERTIFICATE_EXPIRED`, `TRANSPORT_CREDENTIALS`, `QUOTA_EXHAUSTED` |
| `nextSteps` | solo con `TRANSPORT_CREDENTIALS`: `VERIFY_EMAIL`, `CHOOSE_PLAN_WITH_MANAGED_SERVICE`, `REQUEST_MANAGED_SERVICE` o `AWAIT_MANAGED_SERVICE_APPROVAL`, y siempre al final `REGISTER_SOL_CREDENTIALS` (la alternativa) |
| `unverifiable` | `SUNAT_PSE_REGISTRATION` cuando se usa el certificado de FiscalEngine |

Notas para el asistente:
- Se evalúa con las credenciales de **PRODUCCIÓN** aunque la cuenta siga en BETA: sirve para decir «qué falta para pasar».
- `nextSteps` ya viene ordenado y sin los pasos hechos; mostrar el primero y, como alternativa, `REGISTER_SOL_CREDENTIALS`.
- `SUNAT_PSE_REGISTRATION` **nunca desaparece** (el sistema no lo puede comprobar): preséntalo como una confirmación que el usuario
  marca («ya di de alta al PSE en SUNAT»), no como algo que el sistema valida.
- `AWAIT_MANAGED_SERVICE_APPROVAL`: ya hay solicitud; no volver a pedirla, consultar de nuevo más tarde (no hay aviso por correo).
- El campo `productionReadiness` solo viene en `GET /api/v1/tenant`; en los demás endpoints que devuelven un tenant es `null`.

## 7. Textos sugeridos para el asistente (a ajustar por quien lo diseñe)

| Código | Mensaje |
|---|---|
| `ENVIRONMENT_NOT_PRODUCTION` | La cuenta aún está en pruebas (BETA). |
| `ACCOUNT_BLOCKED` | La cuenta está suspendida o tiene un pago vencido. |
| `SIGNING_CERTIFICATE` | Falta el certificado digital para firmar. |
| `CERTIFICATE_EXPIRED` | El certificado digital venció. |
| `TRANSPORT_CREDENTIALS` | Falta la forma de enviar a SUNAT (servicio gestionado o tu usuario secundario SOL). |
| `QUOTA_EXHAUSTED` | Alcanzaste el límite de comprobantes de tu plan. |
| `VERIFY_EMAIL` | Confirma tu correo con el enlace que te enviamos. |
| `CHOOSE_PLAN_WITH_MANAGED_SERVICE` | Elige un plan que incluya el servicio gestionado. |
| `REQUEST_MANAGED_SERVICE` | Solicita el servicio gestionado y acepta los términos. |
| `AWAIT_MANAGED_SERVICE_APPROVAL` | Tu solicitud está en revisión. |
| `REGISTER_SOL_CREDENTIALS` | O registra tu usuario secundario SOL para enviar directo a SUNAT. |
| `SUNAT_PSE_REGISTRATION` | Da de alta al PSE en SUNAT con tu Clave SOL (una sola vez). Sin esto SUNAT rechaza los comprobantes. |

## Referencias en el repositorio de FiscalEngine

- `docs/integration/13-servicio-gestionado.md` (flujo y contrato de `productionReadiness`).
- Código: `ManagedServiceController`, `ProductionReadinessService`, `CompanyPseCertificateAttachment`, `DocumentProcessingScheduler`.
