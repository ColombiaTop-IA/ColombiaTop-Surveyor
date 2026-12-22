# Colombia Top — Exportador Surveyor (v12.4.8) + ApeSurvey (v16)

Herramienta oficial de **Colombia Top** para llevar obras lineales desde **Autodesk Civil 3D 2027** a **Surveyor v12.4.8** y **ApeSurvey v16** con precisión milimétrica, sin depender de Excel y sin errores de curvas verticales.

> **Estado:** Release **`v1.1.1`** compilado, ofuscado y verificado end-to-end sobre Civil 3D 2027 (`accoreconsole.exe`), con aceptación obligatoria del descargo de responsabilidad en la ventana de activación.  
> **Licencia:** Software propietario protegido — consulta [`TERMINOS_DE_USO_LICENCIA.txt`](TERMINOS_DE_USO_LICENCIA.txt) y [`DESCARGO_DE_RESPONSABILIDAD.md`](DESCARGO_DE_RESPONSABILIDAD.md). No es MIT ni código abierto.

---

## Dos caminos para usar este repositorio

### Camino A — Usuarios de Autodesk Civil 3D 2027 (Windows x64)
1. Descarga **`ColombiaTop_Surveyor_v1.1.1.zip`** y descomprímelo.
2. Cierra Civil 3D 2027 y ejecuta **`INSTALAR_BOTON.bat`**.
3. Abre Civil 3D 2027: en la pestaña **`Colombia Top`** tendrás 3 botones:
   - **`Exportar Surveyor`** (`EXPSURVEYOR`) — genera los 8 pares clásicos (`.xls` + `.txt`) para **Surveyor v12.4.8** (`/Bingce/`).
   - **`Exportar ApeSurvey v16`** (`EXPSURVEYOR_V16`) — genera Excel en español (`.xls`), taludes CAD (`.dxf` `AC1009`) y **`GUIA_CARGA_V16.txt`** listos para **ApeSurvey v16** (sin `/Bingce/`).
   - **`Licencia`** (`COLOMBIATOP_LICENCIA`) — muestra tu `HWID`, exige aceptar el descargo de responsabilidad y permite activar tu llave gratuita.
4. **Activa tu llave gratuita (1 vez por equipo):** pulsa **`Solicitar llave gratis por WhatsApp`** dentro de la ventana de Licencia (o escribe a [+57 302 3853642](https://wa.me/573023853642?text=Hola%20Colombia%20Top,%20acepto%20el%20descargo%20de%20responsabilidad%20y%20quiero%20activar%20mi%20llave%20del%20boton%20Surveyor) enviando tu `HWID` y confirmando que leíste y aceptas el descargo).

### Camino B — Usuarios solo-celular (sin Civil 3D)
En la carpeta **`Kit_Campo_Celular_ES/`** tienes guías rápidas gratuitas en español:
- `GUIA_CTM12_COLOMBIA.txt` — parámetros oficiales **MAGNA-SIRGAS Origen Nacional CTM12** (EPSG:9377, Res. IGAC 471/2020).
- `GUIA_RAPIDA_SURVEYOR_V12.txt` — cómo estructurar carpetas y cargar con `Update Database` en `v12.4.8`.
- `GUIA_RAPIDA_APESURVEY_V16.txt` — cómo importar `.xls`, cargar taludes por `IMPORTAR CAD` (DXF) y replantear en `Replanteo de lado común` en `v16` sin depender de `/Bingce/`.
- `EJEMPLO_TALUD_CORTE.dxf` — plantilla DXF `AC1009` verificada (9 segmentos `LINE` explotados, lado derecho `+X`, origen `(0,0)`, escala `1:1`).

---

## Precisión verificada
- **Eje horizontal (`Lines` / elementos de línea):** `≤ 0.7 mm` (`ΔN`, `ΔE`), incluyendo teselación automática de espirales no-clotoides (`BiQuadratic`, etc.).
- **Rasante vertical (`.xls`):** `≤ 0.2 mm` (`ΔH`). *(Evita `LandXML` en `v16`: omite curvas verticales parabólicas).*
- **Taludes DXF en `v16` (`Replanteo de lado común`):** `0–1 mm` en corte derecho, corte izquierdo (espejado automático) y relleno derecho.

---

## ⚠️ Aviso legal y descargo de responsabilidad
Estas herramientas son **apoyo técnico provisto «tal cual»**. Antes de replantear o ejecutar obra, debes verificar puntos de control, sistema **CTM12**, alturas ($h$ vs. $H$), peraltes, sobreanchos, taludes y estructuras especiales contra tu diseño original en Civil 3D. **Colombia Top** no está afiliado ni respaldado por Autodesk ni por los desarrolladores de Surveyor / ApeSurvey.

Al descargar, solicitar llave o activar el software, aceptas íntegramente:
- [`DESCARGO_DE_RESPONSABILIDAD.md`](DESCARGO_DE_RESPONSABILIDAD.md)
- [`TERMINOS_DE_USO_LICENCIA.txt`](TERMINOS_DE_USO_LICENCIA.txt)

---

## Comunidad y soporte
- **WhatsApp Business Colombia Top:** https://wa.me/573023853642
- **Comunidad WhatsApp (`App Surveyor` y `Civil 3D + IA`):** https://chat.whatsapp.com/LUhrPP9tppP8KdcXbKRoZA

---

© 2026 **Colombia Top** (Emilio Suaza Prieto). Todos los derechos reservados.
