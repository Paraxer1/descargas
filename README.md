# Descargas · Paraxer Labs

Aplicaciones terminadas y empaquetadas, listas para instalar. Aquí solo están los programas; el código fuente es privado.
Más información y demostraciones: **[paraxerlab.com](https://paraxerlab.com)**.

> Son **versiones de prueba**: guarda una copia de tus originales antes de usarlas con archivos importantes.

---

## Grapa — PDF, fotos y escáner en tu propia computadora

Todo lo que necesitas para tus documentos, sin subir tus archivos a ningún servidor.

<p>
  <img src="capturas/grapa-documentos.webp" alt="Grapa: documentos" width="32%">
  <img src="capturas/grapa-unir.webp" alt="Grapa: unir PDF" width="32%">
  <img src="capturas/grapa-fotos.webp" alt="Grapa: fotos" width="32%">
</p>

**Qué hace**
- **Ordenar PDF:** unir, dividir, reordenar, comprimir y reparar.
- **Firmar y proteger:** firmar, rellenar formularios, proteger, censurar y comparar.
- **Texto y conversión:** reconocer el texto de un escaneo y convertir a Word, PowerPoint, Excel, imágenes o Markdown (el formato es aproximado).
- **Oficina a PDF:** pasar Word, PowerPoint, Excel y texto a PDF dentro de la app.
- **Fotos:** comprimir, recortar y convertir.
- **Escáner:** usa el teléfono como escáner de la computadora por Wi‑Fi.

**Descargar · versión 1.2.0** → [Releases › Grapa 1.2.0](https://github.com/Paraxer1/descargas/releases/tag/grapa-v1.2.0)

| Sistema | Archivo |
|---|---|
| Windows | `Grapa_1.2.0_x64-setup.exe` |
| Linux (cualquier distribución) | `Grapa_1.2.0_amd64.AppImage` |
| Debian / Ubuntu | `Grapa_1.2.0_amd64.deb` |
| Fedora / openSUSE | `Grapa-1.2.0-1.x86_64.rpm` |

La app de Android todavía no tiene enlace público en Google Play.

---

## Urban Pets — gestión de refugios de animales, gratis

Un equipo del refugio guarda todo y los celulares entran por el Wi‑Fi. Sin nube, sin cuotas y sin instalar servidores.

<p>
  <img src="capturas/urbanpets-inicio.webp" alt="Urban Pets: inicio" width="24%">
  <img src="capturas/urbanpets-animales.webp" alt="Urban Pets: animales" width="24%">
  <img src="capturas/urbanpets-nuevo.webp" alt="Urban Pets: nuevo registro" width="24%">
  <img src="capturas/urbanpets-mas.webp" alt="Urban Pets: más opciones" width="24%">
</p>

**Qué hace**
- Animales con foto, vacunas y consultas; adoptantes, adopciones y su seguimiento; pendientes y Excel.
- Funciona sin internet, también en campo. Empieza con un solo teléfono; la computadora es opcional.
- Los demás equipos se enlazan cifrados y con código.
- Documentos (acuerdo de entrega, contrato, historial) generados y firmados por la computadora del refugio.

**Descargar · 2.0.0 beta** → [Releases › Urban Pets 2.0.0 beta](https://github.com/Paraxer1/descargas/releases/tag/urbanpets-v2.0.0-beta)

| Sistema | Archivo |
|---|---|
| Android 7 o posterior (64 bits) | `UrbanPets-2.0.0-beta-android-arm64.apk` |
| Linux | `UrbanPets-2.0.0-beta-linux-x64.tar.gz` |
| Windows 10/11 (64 bits) | `UrbanPets-2.0.0-beta-windows-x64.zip` (necesita Visual C++ Redistributable 2015-2022; sin firma digital) |

Uso gratuito. No es software libre: el código fuente no se entrega.

---

## Comprobar que la descarga es auténtica

Cada release trae `SHA256SUMS` y sus firmas `.asc`.

```sh
sha256sum -c SHA256SUMS --ignore-missing
gpg --import grapa-firma.asc && gpg --verify SHA256SUMS.asc SHA256SUMS
```

En Windows, el instalador usa una firma propia, así que SmartScreen puede avisar la primera vez: comprueba el SHA‑256 antes de continuar.

## Avisos legales y componentes de terceros

- Términos y privacidad: [Grapa](https://paraxerlab.com/grapa/privacidad) · [sitio y apps](https://paraxerlab.com/privacidad).
- Licencias de los componentes de terceros incluidos: [Grapa](avisos/Grapa-avisos-de-terceros.txt) · [Urban Pets](avisos/UrbanPets-avisos-de-terceros.txt).
- Grapa usa `heic-to` (LGPL-3.0, incluye libheif y libde265) para abrir fotos HEIC. Su código fuente está en
  [hoppergee/heic-to](https://github.com/hoppergee/heic-to) y [strukturag/libheif](https://github.com/strukturag/libheif).
  Se carga como un módulo aparte que puede sustituirse por otra versión del mismo componente.
- Urban Pets guarda sus datos con SQLite (dominio público). Grapa en Android usa ML Kit y Google Play services, sujetos a los términos de Google.

## Licencia

Software propietario de Paraxer Labs. Urban Pets es de uso gratuito. Ver [LICENSE](LICENSE).
