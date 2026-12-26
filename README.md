<p align="center">
  <img src="capturas/cuy.svg" alt="" width="120">
</p>

<h1 align="center">CuyCode</h1>

<p align="center">
  Documentos y código en un solo lugar, para Windows y en español.<br>
  Tesis, informes, expedientes, planos, mapas o programas: ábrelos, revísalos y ordénalos sin saltar de un programa a otro.
</p>

<p align="center">
  <a href="https://github.com/yova03/cuycode/releases/latest"><b>⬇ Descargar CuyCode para Windows</b></a><br>
  <sub>Gratis · Windows 10 y 11 de 64 bits · unos 140 MB</sub>
</p>

![CuyCode con un proyecto de ejemplo: código, vista previa web y terminal](capturas/principal.png)

## Para quién es

Para cualquier profesional que trabaja con muchos archivos a la vez: quien escribe una tesis, arma un expediente, revisa planos o programa. Abres la carpeta de tu trabajo y todo queda a mano: lees y firmas el PDF, corriges el Word, revisas el Excel, el mapa o el plano, comprimes lo que vas a enviar y, si programas, tienes el editor y la terminal al lado.

## Instalación

1. Entra a **[la última versión](https://github.com/yova03/cuycode/releases/latest)** y descarga `CuyCodeSetup-x.y.z.exe`.
2. Ábrelo. El instalador todavía no tiene firma digital, así que Windows puede mostrar «Windows protegió su PC»: pulsa **Más información** y luego **Ejecutar de todas formas**.
3. Deja la carpeta que propone y pulsa **Siguiente**.
4. Revisa las opciones (vienen marcadas) y pulsa **Instalar**:
   - Crear un acceso directo en el escritorio.
   - Agregar «Abrir con CuyCode» al menú del clic derecho, para abrir archivos y carpetas desde el Explorador de Windows.
   - Agregar el comando `cuycode` a la terminal, para abrir una carpeta con `cuycode .`.
5. Al terminar, pulsa **Finalizar** y CuyCode se abre.

Se instala solo para tu usuario, sin permisos de administrador.

## Pantalla de inicio

![Pantalla de inicio con los últimos archivos en miniatura y las carpetas de trabajo](capturas/inicio.png)

Sin ningún archivo abierto ves lo último que abriste, con miniatura de fotos y videos, y tus otras carpetas. Si ya estás trabajando en una, las demás se abren en otra ventana y no se cierra nada.

## Visores internos

CuyCode abre estos archivos en sus propios visores, dentro del editor, sin instalar nada más:

| Tipo | Extensiones | Qué puedes hacer |
|---|---|---|
| PDF | `.pdf` | Leer con miniaturas o de dos en dos páginas, buscar, copiar texto y modo nocturno. Con **Editar**: girar, borrar, ordenar, insertar y extraer páginas; resaltar, subrayar, tachar, corregir un texto, rellenar formularios, escribir, firmar, poner imágenes, notas y figuras, y guardar con `Ctrl+S` |
| Word | `.docx` | Ver el documento por páginas, casi como en Word (membretes, tablas, notas, ecuaciones), y editarlo con su barra: letra, colores, alineación, viñetas, títulos, regla, filas de tabla, imágenes, membrete y pie, buscar y reemplazar |
| PowerPoint | `.pptx` `.ppsx` | Ver las diapositivas con miniaturas y notas del orador, y buscar |
| Excel | `.xlsx` `.xlsm` | Ver hojas grandes y editarlas con su barra: formatos, bordes, combinar, autosuma, ordenar, inmovilizar, filas y columnas, copiar y pegar. Los totales se recalculan al cambiar un número; lo que no sabe calcular queda marcado para Excel |
| | `.xls` `.ods` | Ver |
| Tablas | `.csv` `.tsv` | Verlas como hoja de cálculo, con búsqueda |
| Mapas | `.kml` `.kmz` | Ver sobre imagen satelital, dibujar polígonos, líneas y puntos, mover vértices, cambiar colores y ordenar las capas, y guardar con `Ctrl+S` en el mismo archivo |
| | `.geojson` | Ver, también en coordenadas UTM |
| Planos | `.dxf` | Encender y apagar capas, leer coordenadas, fondo claro u oscuro |
| ZIP | `.zip` | Ver lo que contiene sin extraerlo, buscar dentro, abrir un archivo para verlo y sacarlo todo con «Extraer aquí» |
| Páginas web | `.html` | Vista previa que se recarga al guardar |
| Imágenes, audio y video | `.png` `.jpg` `.gif` `.webp` `.svg` `.mp3` `.wav` `.mp4` `.webm`… | Vista previa |
| Código y texto | Python, JavaScript, HTML, CSS, LaTeX, Markdown, JSON y muchos más | Editor con colores de sintaxis, búsqueda y reemplazo en todo el proyecto, git integrado |

<table>
  <tr>
    <td width="50%"><img src="capturas/pdf.png" alt="PDF de dos páginas con una frase resaltada, una nota escrita y una firma"></td>
    <td width="50%"><img src="capturas/word.png" alt="Documento de Word abierto en CuyCode"></td>
  </tr>
  <tr>
    <td align="center">PDF: resaltar, escribir y firmar</td>
    <td align="center">Word</td>
  </tr>
  <tr>
    <td><img src="capturas/excel.png" alt="Hoja de Excel con una fórmula seleccionada"></td>
    <td><img src="capturas/csv.png" alt="Archivo CSV abierto como hoja de cálculo"></td>
  </tr>
  <tr>
    <td align="center">Excel</td>
    <td align="center">CSV</td>
  </tr>
  <tr>
    <td><img src="capturas/mapa.jpg" alt="KMZ sobre imagen satelital con sus capas y la ficha de un polígono: área, perímetro y colores"></td>
    <td><img src="capturas/dxf.png" alt="Plano DXF con su panel de capas"></td>
  </tr>
  <tr>
    <td align="center">Mapas KML, KMZ y GeoJSON</td>
    <td align="center">Planos DXF</td>
  </tr>
  <tr>
    <td><img src="capturas/zip.png" alt="ZIP abierto con sus carpetas y fotos, sin extraer"></td>
    <td><img src="capturas/archivos.png" alt="Menú del clic derecho del explorador con Abrir con su programa, Cortar, Copiar, Unir en un PDF y Comprimir en ZIP"></td>
  </tr>
  <tr>
    <td align="center">ZIP sin extraer</td>
    <td align="center">Gestor de archivos</td>
  </tr>
</table>

### Mapas KML y KMZ

- **Capas**: las carpetas del archivo, con el área o la longitud de cada elemento. Se muestran, se ocultan, se crean, se renombran y se borran; arrastra un elemento para pasarlo a otra capa.
- **Dibujar** un polígono, una línea o un punto: el área o la longitud se ve mientras dibujas. Al acercarte al vértice de otro elemento se pega a él, para que los linderos coincidan (con `Alt`, no).
- **Ficha** de cada elemento: área, perímetro o longitud en UTM WGS84, color, grosor, opacidad, descripción y los datos que ya traía. En una capa, el cambio vale para todo lo que tiene dentro.
- **Vértices**: arrástralos, añade uno desde los puntos pequeños o quítalo con el clic derecho.
- Se guarda con `Ctrl+S` dentro del mismo KML o KMZ y se deshace con `Ctrl+Z`. Las fotos, los estilos y los datos que no tocas quedan como estaban. Los mapas de más de 5 MB una vez descomprimidos se abren solo para ver.

Lo que abres desde un ZIP es una copia para ver: no se puede cambiar. Para editarlo, usa primero «Extraer aquí».

## Gestor de archivos

Con el clic derecho sobre los archivos del explorador de CuyCode:

- **Abrir con su programa**: lo abre con el programa que Windows usa para ese tipo de archivo (Word, Excel, el visor de fotos…).
- **Comprimir en ZIP**: junta lo que elegiste en un ZIP, en la misma carpeta.
- **Extraer aquí**: saca el contenido de un ZIP en una carpeta nueva a su lado.
- **Unir en un PDF**: junta los PDF y fotos (JPG o PNG) que elegiste, en orden por nombre, en un `PDF unido.pdf`. Cada foto va en su propia hoja A4.

**Buscar en todo el equipo.** `Ctrl+Shift+B`, o la lupa del explorador, encuentra archivos y carpetas por su nombre o el de su carpeta, sin tildes y con las palabras en cualquier orden. Busca en tus discos de trabajo, Descargas, Escritorio, Documentos y la carpeta abierta; sin escribir nada, muestra lo último de Descargas. Cada resultado se abre, se pone en la terminal, se copia para WhatsApp o se muestra en su carpeta. La lista de nombres se guarda en tu equipo y no sale de él.

**Copiar y pegar con Windows.** `Ctrl+C` o `Ctrl+X` sobre un archivo del explorador de CuyCode y `Ctrl+V` en una carpeta del Explorador de Windows. También al revés: lo que copias en el Explorador de Windows se pega en CuyCode.

**Arrastrar a otros programas.** Arrastra un archivo desde el explorador de CuyCode a WhatsApp, al correo web o a cualquier página que acepte archivos, y se adjunta el archivo de verdad, sin buscarlo en el Explorador de Windows. Dentro de CuyCode, arrastrar sigue moviendo archivos entre carpetas.

## Terminal y agentes de IA

![Columna de terminales con un bloque de color por proyecto: unas trabajan y otras esperan respuesta](capturas/terminales.png)

Si trabajas con varios agentes a la vez, la columna **Terminales** te dice de un vistazo en qué proyecto está cada uno y qué hace:

- **Un bloque de color por proyecto**, con sus terminales dentro. Con Claude Code, el proyecto se reconoce por los archivos que toca; en las demás, por la carpeta en la que están. Con el clic derecho en el bloque le cambias el nombre o el color.
- Cada terminal lleva la tarea del agente o su carpeta, en vez de repetir «powershell». El aro que gira: está trabajando. **«!» ámbar: te espera.** «✓» verde: un comando terminó. `Alt+Shift+T` te lleva a la siguiente que te espera.
- **Arrastra** una terminal sobre otra para verlas juntas, o sobre otro bloque para cambiarla de proyecto. Con el clic derecho también se abre **en otra ventana**, y desde ahí vuelve cuando quieras.
- El **+** de cada bloque abre Claude u otra terminal en la carpeta de ese proyecto. Al pie se abren con un clic Claude, Codex, OpenCode o Gemini, si los tienes instalados.
- Si CuyCode no está a la vista y un agente termina, Windows te avisa (se apaga en el botón de paneles de la terminal).
- **Retomar** lista tus conversaciones de Claude Code guardadas en el equipo, con su proyecto; marca una o varias y cada una vuelve en su terminal. Con una sola terminal abierta la columna no se muestra: lo encuentras en la flecha junto al **+** o con `Ctrl+Shift+P` › «Retomar conversaciones de Claude».
- Pestañas y divisiones: `Ctrl+Shift+D` divide a la derecha y `Alt+Shift+D` hacia abajo.
- **Ctrl+clic** en un nombre o una ruta de archivo que muestre cualquier programa en la terminal (Claude Code, Codex, git, Python…) lo abre en su visor y lo señala en el explorador, aunque la ruta tenga espacios, esté partida en varias líneas o el archivo esté ignorado por `.gitignore`. Con el **clic derecho** lo muestras en su carpeta, copias el archivo para pegarlo en WhatsApp o copias su ruta. Los programas (`.exe`, `.bat`…) solo se señalan: no se ejecutan.

## Extensiones

Las extensiones se instalan desde [Open VSX](https://open-vsx.org), un registro abierto de extensiones: abre la vista de Extensiones con `Ctrl+Shift+X`, búscala e instálala. Algunas extensiones de Microsoft no están en Open VSX porque su licencia solo permite usarlas en Visual Studio Code.

Si una extensión publica su archivo `.vsix`, instálalo desde la vista de Extensiones → `···` → **Instalar desde VSIX...**.

## Actualizaciones

CuyCode revisa cada 5 minutos si hay una versión nueva. Si la hay, aparece el botón **Actualizar a x.y.z**, con el cuy, en la barra de abajo: al pulsarlo pide confirmación, se descarga, CuyCode se cierra (las terminales se detienen), se actualiza y vuelve a abrirse con lo que tenías abierto. Tus conversaciones de Claude Code se recuperan con **Retomar**. También puedes buscarla a mano desde la paleta de comandos (`Ctrl+Shift+P`): «CuyCode: Buscar actualizaciones».

## Desinstalar

Configuración de Windows → **Aplicaciones** → busca CuyCode → **Desinstalar**. Tus ajustes y extensiones quedan en `%APPDATA%\CuyCode` y `%USERPROFILE%\.cuycode`; bórralos si quieres empezar de cero.

## Preguntas frecuentes

**¿Por qué Windows dice que el instalador puede ser peligroso?**
Porque el instalador no tiene firma digital y Windows avisa con los programas que todavía no conoce. Descárgalo siempre desde esta página.

**¿Funciona en Mac o Linux?**
Por ahora solo en Windows.

## Licencias

CuyCode se distribuye con licencia MIT (ver [LICENSE](LICENSE)). Incluye software libre de terceros: la lista y sus licencias están en [TERCEROS.md](TERCEROS.md). Las capturas usan un proyecto de ejemplo.
