# ChoskyCare

Otra de mis herramientas para el Mac. La idea es ver qué está ocupando el disco, localizar archivos grandes, revisar aplicaciones que ya no usas y encontrar los restos que van dejando por ahí.

Tiene una parte para analizar el almacenamiento y otra para gestionar el software instalado. Todo se procesa en local y tú decides qué se elimina. Nada de esos programas que prometen acelerar la RAM mágicamente o te ponen un porcentaje inventado de lo limpio que está tu Mac.


Una aplicación nativa para revisar el espacio del Mac, explorar archivos grandes y gestionar aplicaciones, cachés y restos.

Storage Care muestra qué ocupa el disco; Software Care ayuda a revisar el software instalado. El análisis se realiza localmente y cada limpieza requiere una decisión del usuario.

[Criterios de funcionamiento](#criterios-de-funcionamiento) · [Funciones principales](#funciones-principales) · [Instalación y arranque](#instalación-y-arranque) · [Seguridad](#seguridad) · [Estado](#estado)

---

## Por dónde empezaría

Yo empezaría por el análisis del disco y bajaría a una carpeta de ejemplo hasta entender de dónde sale el tamaño. En la otra vista puedes revisar una aplicación y los archivos asociados antes de tomar una decisión. Ese paso de revisar cada cosa es el que quería mantener visible.

## Criterios de funcionamiento

- Nada se borra automáticamente.
- Todo se procesa localmente.
- Los elementos se envían a la Papelera cuando es posible.
- Cada limpieza explica qué es, cuánto ocupa y qué puede ocurrir.
- Sin “RAM booster”, porcentajes inventados, telemetría ni servidores.

## Funciones principales

### Storage Care · Análisis de espacio
- Escaneo asíncrono de tu carpeta de usuario o de cualquier carpeta, con progreso y cancelación (⌘R / ⌘.).
- Incluye archivos ocultos y `~/Library` (configurable en Ajustes).
- Los paquetes (apps, fototecas de Fotos, `.xcarchive`…) cuentan con su tamaño real y se tratan como un solo elemento.
- Mapa *treemap* squarified con el total completo (agrupa el resto en «Otros»). Clic en una carpeta para entrar; botón «Carpeta superior» para subir.
- Archivos grandes con umbral configurable, tabla ordenable, Vista rápida (espacio / doble clic) y menú contextual.
- Descargas olvidadas según la fecha en que llegaron a Descargas.
- Envío seguro a la Papelera; las listas se actualizan al momento.

### Software Care · Gestión de aplicaciones
- Inventario de `/Applications`, `~/Applications` y sus subcarpetas (p. ej. `Utilities`).
- Tamaño real, versión, bundle ID y **fecha de última apertura** (las apps sin abrir en 6 meses se marcan).
- Búsqueda y ordenación por cualquier columna.
- Desinstalación asistida: los restos se atribuyen al bundle ID más específico (los datos de una beta no se asignan a la versión estable) y puedes desmarcar cada uno antes de confirmar.
- No permite desinstalar apps abiertas ni la propia ChoskyCare.
- Si hay dos copias de la misma app, no ofrece sus restos (los ajustes son compartidos).

### Limpieza segura
- Cachés, registros, DerivedData, cachés del Simulador, Archives, iOS DeviceSupport, Homebrew y npm.
- Se mueve el **contenido** de cada carpeta, nunca la carpeta en sí; las carpetas anidadas (Homebrew dentro de Caches) no se cuentan dos veces.
- La Papelera se muestra solo como información: vaciarla es decisión tuya, desde Finder.

## Instalación y arranque

```bash
swift run
```

Para generar una app `.app` firmada ad hoc en `dist/`:

```bash
./scripts/build-app.sh
```

Pruebas:

```bash
swift test
```

Pruebas de humo de solo lectura contra tu propio Mac (apps, cachés y Descargas reales; no mueven nada):

```bash
CHOSKY_LIVE=1 swift test --filter LiveSmokeTests
```

También puedes abrir `Package.swift` con Xcode y ejecutar el esquema `ChoskyCare` en **My Mac**.

Requiere macOS 14 o posterior y Xcode con Swift 6.

## Seguridad

- Solo se pueden mover elementos dentro de tu carpeta de usuario o de `/Applications`, comparando rutas por componentes (`/Users/ana` no autoriza `/Users/anabel`).
- Nunca se mueven tu carpeta de usuario, `~/Library`, `Documentos`, `Descargas`, `Caches`, `Containers`, etc. como un todo, ni nada que ya esté en la Papelera.
- Cada acción pide confirmación con el número de elementos y el tamaño, y muestra después qué se movió y qué falló.
- Para escanear carpetas protegidas, macOS puede requerir **Acceso total al disco** (hay un acceso directo en Ajustes).

## Estado

La base funciona y se puede seguir ampliando. Para distribuirla públicamente todavía falta:
- añadir icono y firma con Developer ID;
- probar APFS, clones y hard links en hardware real;
- revisar las reglas de limpieza;
- añadir notarización y política de privacidad.
