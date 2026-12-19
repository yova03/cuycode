# CuyCode

Editor de código y documentos para Windows, hecho a partir de [VSCodium](https://vscodium.com) (MIT), con la marca cuycuy.

## Descargar

1. Entra a **[la última versión](https://github.com/yova03/cuycode/releases/latest)** y baja `CuyCodeSetup-x.y.z.exe`.
2. Ábrelo. Como el instalador no está firmado, Windows puede mostrar «Windows protegió su PC»: pulsa **Más información** y luego **Ejecutar de todas formas**.
3. Se instala solo para tu usuario, sin pedir permisos de administrador.

Necesita Windows 10 u 11 de 64 bits.

## Qué trae

- Visores dentro del editor: PDF (miniaturas, dos páginas, girar), Word y Excel (editables), CSV, mapas KML, KMZ y GeoJSON (también en coordenadas UTM) y planos DXF con capas.
- Vista previa de HTML que se recarga al guardar.
- Ctrl+clic en los nombres de archivo que muestran los programas de la terminal (Claude, Codex, git…) para abrirlos en su visor.
- Arrastrar archivos del explorador a otros programas: WhatsApp, el correo o el Explorador de Windows.
- Terminal con pestañas y divisiones, tema e iconos propios, todo en español.

## Actualizaciones

CuyCode revisa una vez al día si hay una versión nueva. Si la hay, aparece **CuyCode x.y.z** en la barra de estado: al pulsarlo pide confirmación, se descarga, CuyCode se cierra (las terminales se detienen), se actualiza y vuelve a abrirse con lo que tenías abierto. También se puede buscar a mano desde la paleta de comandos: «CuyCode: Buscar actualizaciones».

## Licencias

CuyCode se distribuye con licencia MIT (ver [LICENSE](LICENSE)). Incluye software de terceros, cuyas licencias van dentro de la instalación:

| Componente | Licencia |
|---|---|
| VSCodium / Code - OSS | MIT |
| Electron y Chromium | MIT, BSD y otras (`LICENSES.chromium.html`) |
| pdf.js | Apache-2.0 |
| SheetJS Community Edition | Apache-2.0 |
| docx-preview | Apache-2.0 |
| JSZip | MIT |
| Leaflet | BSD-2-Clause |
| @tmcw/togeojson | BSD-2-Clause |
| three.js | MIT |
| dxf-viewer 1.0.51 | MPL-2.0 · código fuente: <https://github.com/vagran/dxf-viewer> |
| Lucide (iconos) | ISC |
| Liberation Sans (fuente) | SIL OFL 1.1 |

Las imágenes satelitales de los mapas son de Esri (World Imagery) y se muestran con su atribución.

«Visual Studio Code» es una marca de Microsoft. CuyCode no está afiliado a Microsoft ni al proyecto VSCodium.
