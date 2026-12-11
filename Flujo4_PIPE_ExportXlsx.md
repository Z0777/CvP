# FLUJO 4 · PIPE_ExportXlsx (botón ⤓ Excel → se descarga directo en la PC)

**Qué hace:** cuando el usuario da clic en **⤓ Excel** en la app, el archivo `.xlsx` llega a su carpeta **Descargas**. No tiene que buscar nada en SharePoint.

**Por qué usa una biblioteca temporal:** Power Apps no puede crear un `.xlsx` por sí solo. El flujo:
1. arma el archivo un momento en una biblioteca oculta (**TempExport**);
2. le pasa a la app una dirección de descarga;
3. **lo borra solo a los 10 minutos**.

En SharePoint no queda nada guardado.

**Tipo:** Flujo de nube instantáneo · **Desencadenador:** *Cuando Power Apps llama a un flujo (V2)*

---

## Vista general del flujo

```
Cuando Power Apps llama a un flujo (V2)   (Datos)
├─ Plantilla        (Obtener contenido de archivo mediante ruta de acceso)
├─ Crear_archivo    (Crear archivo en /TempExport)
├─ EjecutarScript   (Ejecutar script → EscribirExcel)
├─ Responder a una aplicación o flujo de Power Apps   (url)
├─ Retraso          (10 minutos)
└─ BorrarTemporal   (Eliminar archivo · se ejecuta siempre)
```

---

## 1. Preparación (una sola vez)

### 1.1 Biblioteca temporal TempExport
- **1.1.1** En **Proyecto-usuarios** → **+ Nuevo** → **Biblioteca de documentos**.
- **1.1.2** Nombre: `TempExport` (sin espacios) → **Crear**.
- **1.1.3** Ocúltala del menú: ⚙ → **Configuración de la biblioteca** → **Nombre, descripción y navegación** → **Mostrar esta biblioteca de documentos en la barra de navegación del sitio:** **No** → **Guardar**.
- **1.1.4** **Permisos:** la biblioteca hereda los del sitio. Cada usuario de la app necesita al menos **lectura** en Proyecto-usuarios, porque la descarga la hace su propio navegador.

### 1.2 Plantilla.xlsx
- **1.2.1** En tu PC, abre Excel → **Libro en blanco** → **Guardar como** → nombre `Plantilla.xlsx`.
- **1.2.2** Súbelo a la **raíz** de **TempExport** (no dentro de una carpeta).
- **1.2.3** Esta plantilla **nunca se borra**. El flujo la copia cada vez y borra solo la copia.

### 1.3 Office Script EscribirExcel
- **1.3.1** Abre `Plantilla.xlsx` desde SharePoint en **Excel para la web**.
- **1.3.2** Pestaña **Automatizar** → **Nuevo script** → borra el código de ejemplo.
- **1.3.3** Pega todo el contenido de `EscribirExcel.ts`.
- **1.3.4** Nombre del script: **EscribirExcel** → **Guardar script**.
- **1.3.5** Usa **la misma cuenta** con la que vas a crear el flujo.
- **1.3.6** Qué hace el script: escribe los encabezados y las filas, los convierte en tabla **Summary**, ajusta el ancho de las columnas y fija la primera fila.

---

## 2. Crear el flujo y el desencadenador

- **2.1** **+ Crear** → **Flujo de nube instantáneo**.
- **2.2** Nombre: `PIPE_ExportXlsx` (exacto, porque la app lo llama con ese nombre).
- **2.3** Desencadenador: **Cuando Power Apps llama a un flujo (V2)** → **Crear**.
- **2.4** Abre el desencadenador → **+ Agregar una entrada** → **Texto**.
  - **2.4.1** Nombre: `Datos`.
  - **2.4.2** La app manda aquí el JSON con el nombre del archivo, los encabezados y las filas.

> El nombre interno de la entrada es `text`. El paso 4.4 lo usa.

---

## 3. Leer la plantilla

- **3.1** **Obtener contenido de archivo mediante ruta de acceso** (SharePoint) → nombre `Plantilla`
  - **3.1.1** Dirección del sitio: **Proyecto-usuarios**
  - **3.1.2** Ruta del archivo: haz clic en el icono de carpeta → **TempExport** → **Plantilla.xlsx**, o escribe `/TempExport/Plantilla.xlsx`
  - **3.1.3** **Configuración:** déjala como está.

---

## 4. Crear la copia temporal

- **4.1** **Crear archivo** (SharePoint) → nombre `Crear_archivo`
  - **4.1.1** Dirección del sitio: **Proyecto-usuarios**
  - **4.1.2** Ruta de la carpeta: icono de carpeta → **TempExport**, o escribe `/TempExport`
  - **4.1.3** Nombre de archivo **fx**:
    ```
    concat(json(triggerBody()?['text'])?['nombre'], '_', substring(guid(), 0, 6), '.xlsx')
    ```
  - **4.1.4** Contenido del archivo: rayo → **Contenido del archivo** (de *Plantilla*)
- **4.2** Ejemplo de nombre: `Summary_2026_20261211_1430_a3f9c2.xlsx`.
- **4.3** Los 6 caracteres al final evitan que choquen dos personas que descargan al mismo tiempo.
- **4.4** `triggerBody()?['text']` es la entrada **Datos**. Si en el rayo la ves con otro nombre interno, cámbialo.

---

## 5. Llenar el Excel con el script

- **5.1** **Ejecutar script** (Excel Online (Empresa)) → nombre `EjecutarScript`
  - **5.1.1** Ubicación: **Proyecto-usuarios**
  - **5.1.2** Biblioteca de documentos: **TempExport**
  - **5.1.3** Archivo: rayo → **Id** (de *Crear_archivo*)
  - **5.1.4** Script: **EscribirExcel**. Al elegirlo aparece el parámetro `datosJson`.
  - **5.1.5** `datosJson`: rayo → **Datos** (del desencadenador)

> Si el campo **Archivo** no deja poner el rayo, elige con el selector cualquier archivo de TempExport, por ejemplo Plantilla.xlsx. Después haz clic en la **X** del campo para borrarlo y vuelve a intentar con el rayo **Id**.

---

## 6. Responder a la app con la dirección de descarga

- **6.1** **Responder a una aplicación o flujo de Power Apps**
  - **6.1.1** **+ Agregar una salida** → **Texto**
  - **6.1.2** Nombre de la salida: `url` (en minúscula, exacto; la app lee `varXlsRes.url`)
  - **6.1.3** Valor **fx**:
    ```
    concat('https://TU-TENANT.sharepoint.com/sites/Proyecto-usuarios', replace(body('Crear_archivo')?['Path'], ' ', '%20'), '?download=1')
    ```
  - **6.1.4** Cambia `TU-TENANT` por el de BTI.
- **6.2** `Path` es la ruta del archivo creado, por ejemplo `/TempExport/Summary_…xlsx`.
- **6.3** `?download=1` hace que el navegador **descargue** el archivo en lugar de abrirlo en Excel Online.

---

## 7. Esperar y borrar el temporal

- **7.1** **Retraso** (en *Programación*)
  - **7.1.1** Recuento: `10`
  - **7.1.2** Unidad: **Minuto**
  - **7.1.3** Le da tiempo al navegador para terminar la descarga.
- **7.2** **Eliminar archivo** (SharePoint) → nombre `BorrarTemporal`
  - **7.2.1** Dirección del sitio: **Proyecto-usuarios**
  - **7.2.2** Identificador de archivo: rayo → **Id** (de *Crear_archivo*)
  - **7.2.3** **Configuración** → **Ejecutar después** → marca las cuatro: **Se realizó correctamente**, **Ha fallado**, **Se omitió**, **Se agotó el tiempo de espera**.
  - **7.2.4** Así el archivo temporal se borra aunque el script o la respuesta hayan fallado.

---

## 8. Guardar

- **8.1** **Guardar**.
- **8.2** El flujo sigue corriendo después de **Responder**. La app recibe la dirección de inmediato y **no espera** los 10 minutos.
- **8.3** En el historial de ejecuciones, cada descarga aparece como “En ejecución” durante 10 minutos y luego como “Correcto”. Es normal.

---

## 9. Conectarlo en Power Apps

- **9.1** En Power Apps Studio → menú izquierdo **Power Automate** (o **Acción → Power Automate**) → **Agregar flujo** → **PIPE_ExportXlsx**.
- **9.2** Si ya estaba agregado y cambiaste la entrada o la salida, **quítalo** (… → **Quitar de la aplicación**) y **agrégalo otra vez**. Si no, la app sigue usando la versión vieja.
- **9.3** El botón `btnXlsGenerar` ya está listo (usa `Download(varXlsRes.url)`).

---

## 10. Probar

- **10.1** Reproduce la app → **Summary** → **⤓ Excel (.xlsx)** → elige **All filtered** u **Only selected** → **Download**.
- **10.2** **En la PC:** el archivo aparece en **Descargas**. Ábrelo: hoja **Summary** con la tabla y los encabezados fijos.
- **10.3** **En el teléfono (app de Power Apps):** se abre el navegador del teléfono y descarga el archivo.
- **10.4** Diez minutos después, revisa **TempExport**: solo debe quedar `Plantilla.xlsx`.

---

## 11. Si algo falla

- **11.1** La app dice **“The Excel could not be created”**: abre el historial del flujo y busca la acción en rojo.
- **11.2** `EjecutarScript` en rojo con *“No se encontró el script”*: el script se guardó con otra cuenta (paso 1.3.5).
- **11.3** Se abre una página de **“Acceso denegado”** en lugar de descargar: ese usuario no tiene lectura en Proyecto-usuarios (paso 1.1.4).
- **11.4** Se abre Excel Online en vez de descargar: falta `?download=1` al final de la URL (paso 6.1.3).
- **11.5** La descarga tarda: con muchas filas, el script puede tardar 20–40 segundos. La app muestra **“Creating Excel…”** mientras tanto.
- **11.6** Quedan archivos viejos en TempExport: revisa que **BorrarTemporal** tenga marcadas las cuatro casillas de **Ejecutar después** (paso 7.2.3).
