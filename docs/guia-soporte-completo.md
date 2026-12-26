# SEID — Guía completa del proyecto y manual de soporte

**Para:** Daniel Guarachi Tito
**Cliente:** SEID (Electricidad Industrial Domiciliaria SEID SRL), Ing. Abel Galarza, Santa Cruz de la Sierra
**Versiones al entregar:** App PWA **2.1.2** · APK Android **2.0.4** (versionCode 2) · API **1.0.0**
**Fecha:** 22 de diciembre de 2026

> Esta guía no contiene contraseñas, tokens ni claves. Los secretos están guardados solo en Cloudflare y en la carpeta local del keystore (ver sección 2.3).

---

## Índice

1. Resumen del proyecto
2. Contenido de la carpeta SEID y del repositorio
3. Arquitectura técnica, URLs e identificadores
4. Catálogo y precios 2026 (versión 2.1.2)
5. Guía de mantenimiento y soporte
6. APK Android
7. Dominio propio seid.com.bo
8. Estado actual y pendientes
9. Historial de versiones
10. Problemas comunes

---

## 1. Resumen del proyecto

Se construyeron cuatro piezas que trabajan juntas:

| Pieza | Qué es | Dónde está publicada |
| --- | --- | --- |
| **Landing page** | Sitio público de SEID: servicios, fotos de trabajos, precios referenciales de aires 2026, botón de WhatsApp, páginas de términos y privacidad. | https://danielcrackvz-stack.github.io/seid/ |
| **App Admin (PWA)** | Panel de trabajo para el Ing. Abel: registro de trabajos y mantenimientos, notas e imprevistos con foto, firmas del técnico y del cliente, informe PDF para compartir por WhatsApp, historial y clientes, calendario y recordatorios de mantenimiento a los 6 meses, respaldo y PIN. Funciona sin internet. | https://danielcrackvz-stack.github.io/seid/app/ |
| **Backend (API)** | Servidor en Cloudflare Workers con base de datos D1: inicio de sesión con correo y contraseña, sincronización en la nube de los registros, respaldo completo y notificaciones push de recordatorios (revisión diaria a las 08:00 de Bolivia). | https://seid-api.seidbolivia.workers.dev |
| **APK Android** | App Android (Trusted Web Activity, paquete `bo.seid.app`) que abre la PWA publicada. Las mejoras de la web llegan solas, sin reinstalar el APK. | `SEID.apk` en la carpeta de respaldo |

Pendiente para más adelante: el **agente de WhatsApp** con cotizaciones (fase 3), que quedó pospuesto.

### Reglas de negocio que hay que respetar

- **Contacto:** el único canal publicado es el WhatsApp Business **+591 736 43342** (`59173643342`). Se configura en `landing/js/config.js` y en `app/demo/js/config.js`.
- **Nunca mostrar** correo, dirección de oficina ni NIT en el sitio ni en la app.
- **Producción limpia:** no dejar textos como "demo", "falta implementar" o "pendiente" en lo que ve el usuario.
- **Acceso:** la contraseña de la app la tiene y la conoce **solo el Ing. Abel**. No cambiarla ni restablecerla sin que él lo pida.
- **Precios:** en bolivianos (Bs), sin equivalentes en dólares. Son referenciales; el precio acordado siempre se puede cambiar a mano en el formulario.

### Qué hace la app (flujo de uso)

1. Abel entra con su **correo y contraseña** (cuenta en la nube). Además puede poner un **PIN de 4 dígitos** que bloquea la app tras 15 minutos de inactividad.
2. Toca **+ (Nuevo)** y elige el servicio. Completa cliente y WhatsApp, ubicación, fecha, tiempo estimado, datos del equipo y precio.
3. Guarda. Después puede agregar **notas o imprevistos** (texto, foto, costo extra o descuento).
4. **Terminar y firmar**: firma el técnico y luego el cliente (con nombre y CI opcional). El registro queda cerrado.
5. **Ver PDF** genera el informe para enviarlo por WhatsApp.
6. Los mantenimientos e instalaciones de aire programan solos el próximo mantenimiento a los **6 meses**; 15 días antes aparece el aviso, con opción de **Avisar** al cliente por WhatsApp.

---

## 2. Contenido de la carpeta SEID y del repositorio

### 2.1 Carpeta `SEID` en el escritorio

```
SEID\
|-- Guia-Completa-y-Soporte-SEID.pdf  esta guia
|-- LEEME.txt                         orientacion rapida
|-- SEID.apk                          APK Android 2.0.4
|-- seid\                             repositorio (con .git e historial)
|   |-- landing\                      sitio publico
|   |-- app\demo\                     app PWA
|   |-- api\                          backend (Workers + D1)
|   |-- docs\                         documentacion
|   |-- scripts\                      armado del sitio
|   |-- .github\workflows\            despliegue automatico
|   |-- release\                      APK 2.0.4, AAB, assetlinks
|   |-- android-keystore\             LLAVE DE FIRMA (solo local)
|   |-- catalogo\                     catalogo de WhatsApp
|   |-- fotos-hd\                     fotos originales
|   `-- app-shots*, audit-shots\      capturas de pantalla
|-- seid-android\                     proyecto Android (Bubblewrap)
|-- referencias\                      audios de Abel y transcripciones
`-- herramientas-pruebas\             scripts de prueba del desarrollo
```

### 2.2 Qué hay en GitHub (`danielcrackvz-stack/seid`, rama `main`)

El repositorio es **público** (lo exige GitHub Pages en cuentas gratuitas). Por eso solo contiene lo que se puede publicar: `landing/`, `app/demo/`, `api/` (código, sin secretos), `docs/`, `scripts/` y `.github/`.

Se quedaron **solo en la carpeta local** del escritorio (no están en GitHub):

- `seid/android-keystore/` (llave de firma del APK y su contraseña).
- `seid/release/` (APK y AAB firmados, `assetlinks.json`, `twa-manifest.json`).
- `seid-android/` (proyecto Android).
- Material de trabajo: `catalogo/`, `fotos-hd/`, capturas, previsualizaciones y logos de prueba. `docs/catalogo-whatsapp.md` tampoco se subió porque contiene datos de contacto del perfil de WhatsApp que no deben publicarse.

### 2.3 La llave de firma Android (keystore) — MUY IMPORTANTE

- Archivo: `seid\android-keystore\seid-release.jks`, alias `seid`. Su contraseña está en `password.txt` de esa misma carpeta.
- **Por qué es solo local:** si alguien obtiene la llave y su contraseña, podría firmar una app falsa que Android aceptaría como actualización de SEID. Por eso nunca se sube a GitHub ni a ningún sitio público.
- **Por qué hay que cuidarla:** Android solo permite actualizar una app instalada si la actualización está firmada con **la misma llave**. Si se pierde, habría que desinstalar la app de los celulares e instalar otra con otra firma (se perderían los datos locales). Haga al menos una copia más (USB o disco externo) y no la comparta.
- Huella SHA-256 del certificado (dato público, va en `assetlinks.json`):
  `28:57:80:CC:6A:DF:00:AD:A8:61:2E:D9:A1:36:F9:56:D2:72:81:9E:34:1C:DF:BB:2E:75:FF:EF:7B:BE:1E:90`

---

## 3. Arquitectura técnica, URLs e identificadores

```
  Celular de Abel (PWA o APK)                 GitHub (danielcrackvz-stack/seid, main)
  ┌──────────────────────────┐   carga web   ┌──────────────────────────────────┐
  │ App SEID  ── IndexedDB   │ ◄──────────── │ GitHub Actions → GitHub Pages    │
  │ (datos locales, offline) │               │  /seid/  = landing               │
  └────────────┬─────────────┘               │  /seid/app/ = app                │
               │ HTTPS + token JWT           └──────────────────────────────────┘
               ▼
  ┌──────────────────────────────────────────┐
  │ Cloudflare Worker seid-api               │
  │  + base D1 seid-db (registros, fotos)    │
  │  + Cron diario 08:00 Bolivia (avisos)    │
  └──────────────────────────────────────────┘
```

### 3.1 GitHub y publicación

| Dato | Valor |
| --- | --- |
| Repositorio | https://github.com/danielcrackvz-stack/seid |
| Rama que se publica | `main` |
| Despliegue | Automático con GitHub Actions (`.github/workflows/pages.yml`) en cada `push` a `main` |
| Landing | https://danielcrackvz-stack.github.io/seid/ |
| App | https://danielcrackvz-stack.github.io/seid/app/ |
| Armado del sitio | `scripts/assemble-site.sh` copia `landing/` a la raíz y `app/demo/` a `/app/`, y reemplaza `__SITE_ORIGIN__` por el contenido de `landing/site-origin.txt` |

### 3.2 Backend en Cloudflare

| Dato | Valor |
| --- | --- |
| URL de la API | https://seid-api.seidbolivia.workers.dev |
| Cuenta | `seidbolivia` |
| Account ID | `169f4a89b348326d0b62a07d2827a851` |
| Worker | `seid-api` |
| Base D1 | `seid-db`, ID `6fd19883-68c4-4a0b-a7bf-dfdacd184648` |
| Configuración | `api/wrangler.toml` |
| Esquema de la base | `api/migrations/0001_init.sql` |

**Rutas de la API** (definidas en `api/src/index.ts`):

| Método y ruta | Sesión | Para qué sirve |
| --- | --- | --- |
| `GET /` y `GET /health` | No | Comprobar que la API está en línea (`{"ok":true,...}`) |
| `POST /auth/login` | No | Entrar con correo y contraseña; devuelve un token |
| `GET /auth/me` | Sí | Datos del usuario de la sesión |
| `POST /auth/password` | Sí | Cambiar la contraseña (pide la actual); cierra las demás sesiones |
| `GET /sync?since=N` | Sí | Descargar los cambios desde el número de secuencia N |
| `POST /sync` | Sí | Subir cambios hechos en el teléfono |
| `GET /export` (`?fotos=1`) | Sí | Respaldo completo en JSON (con fotos si se pide) |
| `PUT /fotos/:id/archivo` | Sí | Subir una foto (JPEG, PNG o WebP, hasta 1 MB) |
| `GET /fotos/:id/archivo` | Sí | Descargar una foto |
| `GET /push/vapid-public-key` | No | Clave pública para activar notificaciones |
| `POST /push/subscribe` / `POST /push/unsubscribe` | Sí | Activar o quitar las notificaciones de un teléfono |
| `POST /push/test` | Sí | Enviar una notificación de prueba |
| `GET /recordatorios` | Sí | Recordatorios pendientes |

**Tablas de D1** (`api/migrations/0001_init.sql`):

| Tabla | Contenido |
| --- | --- |
| `users` | Usuarios (Abel). `password_hash` en formato `pbkdf2_sha256$iteraciones$sal$hash`, `token_version`, `disabled` |
| `devices` | Teléfonos que iniciaron sesión |
| `clients` | Clientes |
| `records` | Trabajos y mantenimientos (documento JSON completo en `doc`, próximo mantenimiento en `next_due_on`) |
| `record_events` | Notas, imprevistos, cambios de estado y cierres (solo se agregan) |
| `signatures` | Firmas en imagen PNG |
| `photos` y `photo_blobs` | Datos de las fotos y su contenido |
| `reminders` | Recordatorios generados por el servidor |
| `push_subscriptions` | Suscripciones a notificaciones push |
| `login_attempts` | Límite de intentos de inicio de sesión |
| `counters` | Contador `seq` (número de secuencia de sincronización) |

**Cómo funciona el acceso:**

- No hay registro público: los usuarios solo se crean con el script `api/scripts/create-user.mjs`.
- La contraseña se guarda como hash **PBKDF2-SHA256** (40.000 iteraciones, con sal). No se puede leer la contraseña desde la base.
- Al entrar, la API entrega un **token JWT** firmado con el secreto `JWT_SECRET`, válido 365 días. El token lleva el `token_version` del usuario; si ese número sube (por ejemplo al cambiar la contraseña), todas las sesiones anteriores dejan de valer.
- Tras 5 intentos fallidos por correo o 20 por conexión, el acceso se bloquea 15 minutos.
- Solo pueden llamar a la API los sitios de `ALLOWED_ORIGINS` (`https://danielcrackvz-stack.github.io`, `https://seid.com.bo`, `https://www.seid.com.bo`).
- **Secretos del Worker** (guardados en Cloudflare, no en el código): `JWT_SECRET`, `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`.

**Variables de `api/wrangler.toml`:**

| Variable | Valor | Significado |
| --- | --- | --- |
| `ALLOWED_ORIGINS` | github.io, seid.com.bo, www.seid.com.bo | Sitios autorizados (CORS) |
| `APP_BASE_URL` | `/seid/app/` | Ruta que abren las notificaciones |
| `TIMEZONE` | `America/La_Paz` | Zona horaria |
| `REMINDER_MONTHS` | `6` | Meses hasta el próximo mantenimiento |
| `REMINDER_DAYS_BEFORE` | `15` | Días antes para el aviso |
| `REMIND_DAY_OF` | `true` | Avisar también el mismo día |
| `REMIND_SERVICES` | `mantenimiento-aire,instalacion-aire,instalacion-inverter` | Servicios que generan recordatorio en el servidor |
| `TOKEN_TTL_DAYS` | `365` | Duración de la sesión |
| Cron | `0 12 * * *` (UTC) | 08:00 en Bolivia |

> Nota: la app, en el teléfono, también programa recordatorio para **Instalación convencional** (`catalog.js`, función `generaRecordatorio`), pero `REMIND_SERVICES` del servidor todavía no la incluye. Ver pendientes.

### 3.3 App PWA (frontend)

| Archivo | Contenido |
| --- | --- |
| `app/demo/index.html` | Estructura de la app y política de seguridad (CSP). Si cambia la URL de la API, agréguela a `connect-src`. |
| `app/demo/js/config.js` | `APP_VERSION`, `WHATSAPP_NUMBER`, `TECNICO_NOMBRE`, `API_BASE_URL` |
| `app/demo/js/catalog.js` | Servicios, tipos de equipo, capacidades BTU, precios 2026, extras, lista de verificación, ambientes |
| `app/demo/js/app.js` | Pantallas y formularios (rutas `#/inicio`, `#/nuevo`, `#/registro/...`, `#/historial`, `#/cliente/...`) |
| `app/demo/js/records.js` | Lógica de registros, notas, estados, firmas y recordatorios |
| `app/demo/js/store.js` | Almacenamiento local (IndexedDB) |
| `app/demo/js/api.js` | Comunicación con la API y sincronización |
| `app/demo/js/auth.js` | PIN local de 4 dígitos y bloqueo por inactividad |
| `app/demo/js/pdf.js` | Generación del informe PDF (jsPDF) |
| `app/demo/js/signature.js` | Captura de firmas |
| `app/demo/manifest.json` | Datos de instalación de la PWA (`id`: `/seid/app/`) |
| `app/demo/sw.js` | Service worker: caché sin internet y avisos |
| `app/demo/css/styles.css` | Estilos |

**Caché sin internet y versiones.** El service worker guarda todos los archivos de la app en una caché llamada con `VERSION` (hoy `seid-app-v2.1.2`) y los sirve desde ahí, aunque no haya internet. Cuando cambia `VERSION`, borra la caché anterior y descarga la nueva. Por eso, **en cada cambio de la app hay que subir la versión en dos lugares**:

- `app/demo/sw.js` → `const VERSION = 'seid-app-vX.Y.Z';`
- `app/demo/js/config.js` → `export const APP_VERSION = 'X.Y.Z';`

Si no se sube, los teléfonos pueden seguir mostrando la versión anterior.

### 3.4 Landing

| Archivo | Contenido |
| --- | --- |
| `landing/index.html` | Página principal |
| `landing/css/styles.css` | Estilos |
| `landing/js/config.js` | Número de WhatsApp y datos de contacto publicados |
| `landing/js/main.js` | Interacciones |
| `landing/img/` | Fotos de trabajos (JPG y WebP) |
| `landing/brand/` | Logos |
| `landing/privacidad.html`, `landing/terminos.html` | Páginas legales |
| `landing/site-origin.txt` | URL pública del sitio (hoy `https://danielcrackvz-stack.github.io/seid`) |
| `landing/sitemap.xml`, `landing/robots.txt` | Para Google |

---

## 4. Catálogo y precios 2026 (versión 2.1.2)

Todo esto está en `app/demo/js/catalog.js`.

### 4.1 Servicios

Instalación de aire acondicionado, Mantenimiento de aire, **Instalación convencional**, Instalación inverter, Electricidad industrial, Electricidad domiciliaria, Panel trifásico, Transformadores, Proyectos eléctricos, Plomería, Gas, Cámaras de seguridad, Cerco eléctrico y Otro trabajo.

### 4.2 Tipo de equipo (en este orden)

1. Split / minisplit
2. Convencional
3. Inverter
4. Ventana
5. Piso techo
6. Cassette
7. Central

### 4.3 Campos del equipo (en este orden)

1. Tipo de equipo
2. Capacidad y precio 2026 (BTU)
3. **Marca** (texto)
4. **Número de serie** (texto libre)
5. **Gas refrigerante** (texto libre, por ejemplo R-410A)
6. **Ambiente**: Sala, Dormitorio, Living u **Otro** (texto libre)
7. Extras

### 4.4 Capacidades y precios por BTU

Capacidades: 9.000, 12.000, 18.000, 24.000, 30.000, 36.000 y 60.000 BTU (sin opción "Otra").

| Capacidad | Instalación (también convencional e inverter) | Mantenimiento |
| --- | ---: | ---: |
| 9.000 BTU | Bs 840 | Bs 665 |
| 12.000 BTU | Bs 840 | Bs 665 |
| 18.000 BTU | Bs 1.060 | Bs 665 |
| 24.000 BTU | Bs 1.060 | Bs 840 |
| 30.000 BTU | Bs 1.750 | Bs 840 |
| 36.000 BTU | Bs 1.750 | Bs 1.060 |
| 60.000 BTU | Bs 1.750 | Bs 1.060 |

Al elegir la capacidad, el precio se llena solo en "Precio acordado"; se puede cambiar a mano.

### 4.5 Extras de aire (precio fijo)

| Extra | Precio |
| --- | ---: |
| Montaje sin mantenimiento | Bs 700 |
| Traslado sin mantenimiento | Bs 400 |
| Corrección de fuga y reposición de refrigerante | Bs 900 |
| Visita técnica y diagnóstico | Bs 200 |
| Reparación de placa | Bs 700 |
| Soldadura en unidad condensadora | Bs 600 |
| Extensión de tubería | Bs 200 por metro |
| Drenaje | Bs 150 |

Los extras marcados se suman solos al precio.

### 4.6 Lista de verificación del mantenimiento

Limpiador externo «Evap Clean», limpiador interno «Flash Flush», limpieza de evaporador, limpieza de filtros, limpieza de compresor, eliminación de olores, medición de gas refrigerante y medición de voltaje.

---

## 5. Guía de mantenimiento y soporte

### 5.1 Abrir el proyecto en la PC

Requisitos: **Git** y **Node.js** (ya instalados en su PC) y un editor: **Visual Studio Code** o **Claude Code**.

1. Abra la carpeta `Escritorio\SEID\seid`. En los comandos, `<Escritorio>` es esa carpeta del escritorio (`C:\Users\Hp\OneDrive\Imágenes\Escritorio`).
2. Con VS Code: *Archivo → Abrir carpeta*. Con Claude Code: abra una terminal en esa carpeta y escriba `claude`.
3. Puede pedirle a la herramienta, por ejemplo: *"Lee docs/guia-soporte-completo.md y cambia el precio de mantenimiento de 24.000 BTU a Bs 850"*.

La carpeta incluye `.git`, así que conserva todo el historial y ya está conectada a GitHub (`origin`).

Para ver el sitio en la PC antes de publicar:

```powershell
cd "<Escritorio>\SEID\seid"
bash scripts/assemble-site.sh _site      # si tiene Git Bash; si no, use la siguiente línea
python -m http.server 8080 --directory _site
```

Luego abra `http://localhost:8080/` (landing) y `http://localhost:8080/app/` (app).

### 5.2 Cambiar precios

En `app/demo/js/catalog.js`:

- Precios por capacidad: objeto `PRECIO_BTU` (claves `instalacion` y `mantenimiento`).
- Extras: lista `EXTRAS_AIRE` (campo `monto`).
- Tablas por rango usadas como referencia: `PRECIOS_MANTENIMIENTO` y `PRECIOS_INSTALACION`.

Si el precio también aparece en la landing, búsquelo en `landing/index.html` y actualice `docs/precios-aire-2026.md`.

### 5.3 Cambiar capacidades, tipos de equipo, ambientes o servicios

- Capacidades: `CAPACIDADES_BTU`. Si agrega una, agregue también su precio en `PRECIO_BTU`.
- Tipos de equipo: `TIPOS_EQUIPO` (el orden de la lista es el orden en pantalla).
- Ambientes: `AMBIENTES`.
- Servicios del botón Nuevo: `SERVICIOS`. Cada servicio de aire lleva `aire: 'instalacion'` o `aire: 'mantenimiento'`, lo que decide qué columna de precios usa y si genera recordatorio.

### 5.4 Cambiar textos

- Landing: `landing/index.html`.
- App: `app/demo/js/app.js` (textos de pantallas) y `app/demo/js/pdf.js` (textos del PDF).
- Recuerde las reglas: solo WhatsApp, sin correo, dirección ni NIT, sin textos "demo".

### 5.5 Publicar cambios de la web y la app

1. Suba la versión en `app/demo/sw.js` y `app/demo/js/config.js` (por ejemplo de 2.1.2 a 2.1.3), si cambió la app.
2. Revise en el navegador que todo se ve bien.
3. Publique:

```powershell
cd "<Escritorio>\SEID\seid"
git status
git pull origin main
git add -A
git commit -m "Descripción corta del cambio"
git push origin main
```

4. Espere 1 a 3 minutos a que termine GitHub Actions (pestaña **Actions** del repositorio) y recargue el sitio. En el celular, cierre y vuelva a abrir la app.
5. **Antes de hacer `git add -A`**, revise `git status`: nunca deben aparecer `android-keystore/`, archivos `.jks`, `.env` ni contraseñas. (La exclusión local de `android-keystore/` y `release/` está en `.git/info/exclude`; si clona el repositorio de nuevo, esa exclusión no viene y hay que volver a agregarla o revisar con cuidado.)

### 5.6 Backend (API)

Para cambiar la API se trabaja en `api/`. Desde PowerShell:

```powershell
cd "<Escritorio>\SEID\seid\api"
npm ci                      # primera vez: instala dependencias
npx.cmd wrangler login      # abre el navegador para entrar a Cloudflare (cuenta seidbolivia)
npm test                    # pruebas automáticas
npx.cmd wrangler deploy     # publica la API
```

Comprobar: abrir https://seid-api.seidbolivia.workers.dev/health.

**Respaldar y consultar la base de datos:**

```powershell
# Copia completa de la base a un archivo SQL
npx.cmd wrangler d1 export seid-db --remote --output respaldo-seid.sql

# Consultas de solo lectura (no modifican nada)
npx.cmd wrangler d1 execute seid-db --remote --command "SELECT COUNT(*) AS registros FROM records"
npx.cmd wrangler d1 execute seid-db --remote --command "SELECT email, name, role, disabled FROM users"
```

Cloudflare D1 además guarda un historial automático de los últimos días (Time Travel): `npx.cmd wrangler d1 time-travel info seid-db`.

**Si algún día Abel olvidara su contraseña** (solo si él lo pide):

1. Haga primero un respaldo: `npx.cmd wrangler d1 export seid-db --remote --output respaldo-antes-reset.sql`.
2. Desde `api/`, ejecute `npm run create-user -- --email CORREO_DE_ABEL --reset --generate`. El script pone una contraseña nueva, la muestra una sola vez y cierra las sesiones abiertas.
3. Entréguesela a Abel por un medio privado. No la escriba en documentos ni la suba a GitHub.
4. No borre ni modifique otros datos de la tabla `users`.

**Secretos del Worker:** no los cambie sin necesidad. Si cambia `JWT_SECRET` se cierran todas las sesiones; si cambian las claves VAPID, los teléfonos tienen que volver a activar las notificaciones.

Más detalle: `docs/api-deploy.md` y `docs/app-sync-contract.md`.

---

## 6. APK Android

| Dato | Valor |
| --- | --- |
| Paquete | `bo.seid.app` |
| Versión | 2.0.4 (versionCode 2) |
| Tecnología | Trusted Web Activity generada con Bubblewrap |
| Proyecto | `SEID\seid-android\` |
| Configuración | `seid-android\twa-manifest.json` (host `danielcrackvz-stack.github.io`, inicio `/seid/app/`) |
| Firma | `seid\android-keystore\seid-release.jks` |

**Las mejoras de la web llegan solas.** El APK abre la app publicada en GitHub Pages, así que cualquier cambio publicado en `main` aparece en el APK sin reinstalarlo. Solo hace falta un APK nuevo cuando cambia algo propio de Android: el nombre, el ícono, el dominio que abre o la verificación para quitar la barra de direcciones.

**La barra de direcciones.** Hoy el APK muestra una barra fina con la dirección porque Android solo la oculta si el sitio demuestra que la app es suya, con el archivo `assetlinks.json` en la raíz del dominio (`https://dominio/.well-known/assetlinks.json`). En `danielcrackvz-stack.github.io` esa raíz no pertenece al proyecto SEID, por eso se decidió esperar al dominio propio. El archivo ya está preparado en `seid\release\assetlinks.json`.

**Reconstruir el APK con el mismo keystore** (cuando haga falta):

1. Instale JDK 17 y el SDK de Android (o use los que ya tenga Android Studio). Bubblewrap: `npm i -g @bubblewrap/cli`.
2. En `seid-android\twa-manifest.json` suba `appVersionCode` (por ejemplo a 3) y `appVersionName` / `appVersion`.
3. Si cambió el dominio, cambie `host`, `startUrl`, `fullScopeUrl`, `webManifestUrl`, `iconUrl` y las URL de los accesos directos.
4. Compile y firme:

```powershell
cd "...\SEID\seid-android"
bubblewrap update          # regenera el proyecto Android desde twa-manifest.json
bubblewrap build           # pide la contraseña del keystore (está en seid\android-keystore\password.txt)
```

5. El resultado es `app-release-signed.apk`. Instálelo encima del anterior (sin desinstalar) para conservar los datos.

No genere una llave nueva: use siempre `seid-release.jks`.

---

## 7. Dominio propio seid.com.bo

Cuando el dominio esté activo:

1. **DNS hacia GitHub Pages** (detalle completo en `docs/guia-dominio.md`):
   - Agregar `seid.com.bo` a Cloudflare y poner en NIC Bolivia los nameservers de Cloudflare.
   - En GitHub, *Settings → Pages → Custom domain*: `seid.com.bo`.
   - Registros: `A` en `@` hacia `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`; `AAAA` en `@` hacia `2606:50c0:8000::153` … `2606:50c0:8003::153`; `CNAME` en `www` hacia `danielcrackvz-stack.github.io`. Todos en modo *DNS only*.
   - Activar **Enforce HTTPS**.
2. **`landing/site-origin.txt`**: cambiar a `https://seid.com.bo` (sin barra final) y publicar.
3. **Rutas:** con dominio propio el sitio queda en la raíz: la landing en `https://seid.com.bo/` y la app en `https://seid.com.bo/app/`. Revise `id` en `app/demo/manifest.json` (hoy `/seid/app/`) y `APP_BASE_URL` en `api/wrangler.toml`.
4. **CORS del Worker:** `ALLOWED_ORIGINS` ya incluye `https://seid.com.bo` y `https://www.seid.com.bo`. Si se usa otro dominio, agréguelo y ejecute `npx.cmd wrangler deploy`.
5. **`assetlinks.json`:** publicar `seid\release\assetlinks.json` como `https://seid.com.bo/.well-known/assetlinks.json` (se puede poner en `landing/.well-known/assetlinks.json` para que se publique con el sitio). Comprobar que abre en el navegador.
6. **APK nuevo:** reconstruir el APK apuntando a `seid.com.bo` con inicio `/app/`, firmado con el mismo keystore (sección 6). Así desaparece la barra de direcciones.
7. **Google Search Console:** verificar el dominio y enviar `https://seid.com.bo/sitemap.xml`.
8. **Perfil de Negocio de Google (Maps):** crear o actualizar la ficha con el sitio y el WhatsApp, sin mostrar la dirección si Abel así lo prefiere.

---

## 8. Estado actual y pendientes

| Tema | Estado |
| --- | --- |
| App 2.1.2 | Publicada y funcionando |
| API | En línea (`/health` responde `ok`) |
| APK 2.0.4 | Falta confirmar que abre bien en el celular de Abel |
| Precios de mantenimiento | Falta que Abel revise la columna de mantenimiento (36.000 y 60.000 BTU = Bs 1.060) |
| Recordatorio de instalación convencional | La app lo programa, pero el servidor aún no lo incluye en `REMIND_SERVICES`; falta confirmar con Abel |
| Texto "Empresa formal, con factura" | Falta confirmarlo en la landing |
| Dominio `seid.com.bo` | En trámite; ver sección 7 |
| Barra de direcciones del APK | Se quita con el dominio |
| Agente de WhatsApp | Pospuesto |

---

## 9. Historial de versiones

| Fecha | Commit | Cambio |
| --- | --- | --- |
| 2026-11-23 | ff10789 | Estructura inicial y análisis de viabilidad |
| 2026-11-23 | 2e7bf4f | Landing fase 1 y despliegue en GitHub Pages |
| 2026-11-24 | 9e106ac | Primera versión del panel de trabajo (PWA) |
| 2026-11-24 | a690e52 | Landing con la identidad oficial de marca |
| 2026-11-25 | 98e0023 | Despliegue con GitHub Actions |
| 2026-11-25 | 9ce1804 | Páginas legales, CSP y tipografía propia |
| 2026-11-27 | 698b33c | Fotos de trabajos, precios de aires y dos servicios nuevos |
| 2026-11-27 | c1f957b | App 2.0: trabajos, mantenimientos, notas, firmas, PDF, historial, respaldo, PIN |
| 2026-11-27 | 329c281 | API (Cloudflare Workers + D1) |
| 2026-11-27 | d439b96 | App 2.0.2 conectada a la nube |
| 2026-11-27 | b650573 | App 2.0.3: instalación en Android |
| 2026-11-30 | 7298b3a | App 2.1.0: instalación convencional, BTU, gas, serie, ambiente |
| 2026-11-30 | 9d646df | App 2.1.1: orden de equipos y campos, gas libre |
| 2026-11-30 | d01a3e1 | App 2.1.2: Split primero, BTU hasta 60.000 con precio 2026, extras con precio fijo |

---

## 10. Problemas comunes

| Problema | Qué hacer |
| --- | --- |
| Publiqué un cambio y no se ve | Revisar que terminó GitHub Actions; subir la versión en `sw.js` y `config.js`; cerrar y abrir la app |
| `git push` pide usuario | Iniciar sesión en GitHub desde el navegador que abre Git Credential Manager |
| `npx.ps1 cannot be loaded` | Usar `npx.cmd` |
| La app dice "sesión vencida" | Abel vuelve a iniciar sesión. No restablecer la contraseña sin que él lo pida |
| No llegan notificaciones | La app debe estar instalada y con permiso de notificaciones; probar con "Probar notificaciones" en Ajustes |
| El APK no se actualiza encima del anterior | Está firmado con otra llave: usar `seid-release.jks` |
| Se perdieron datos en un teléfono | Restaurar desde un respaldo (Ajustes → Restaurar) o desde la nube al iniciar sesión |
