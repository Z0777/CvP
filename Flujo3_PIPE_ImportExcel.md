# FLUJO 3 · PIPE_ImportExcel (Excel → DATASUMMARY1 o PLN_VCR)

**Qué hace:** toma un Excel subido a la biblioteca **Cargas Pipeline**, lo limpia con el script **LimpiarExcel** y:
- crea las filas nuevas;
- actualiza las que cambiaron (las que no cambiaron se saltan gracias a `SyncHash`);
- marca `EnExcel = No` en las filas que ya no vienen en el Excel (no las borra);
- registra cada advertencia o error en **LOG_CARGA**;
- te manda un correo con el resumen.

**Destinos:**

| Destino | Lista | Columna clave en el Excel | Columna clave en SharePoint |
|---|---|---|---|
| `Summary` | DATASUMMARY1 | `Set Name` | `Key` |
| `VCR` | PLN_VCR | `VCR ID` | `VCRID` |

**Tipo:** Flujo de nube instantáneo · **Desencadenador:** *Para un archivo seleccionado* (SharePoint)

---

## Vista general del flujo

```
Para un archivo seleccionado  (Destino, Anio, Sitio)
├─ PropsArchivo            (Obtener propiedades de archivo)
├─ Inicializar variable  vSitio · vLista · vClaveExcel · vClaveSP · vExtras · vRun · vFallidos
├─ Campos                  (HTTP GET)
├─ Existentes              (Obtener elementos)
├─ Claves                  (Seleccionar)
├─ EjecutarScript          (Ejecutar script → LimpiarExcel)
├─ Crear                   (Aplicar a cada uno) → CrearItem + Anexar fallo
├─ Actualizar              (Aplicar a cada uno) → ActualizarItem + Anexar fallo
├─ NoEnExcel               (Aplicar a cada uno) → MarcarNoEnExcel
├─ Log                     (Aplicar a cada uno) → CrearLog
└─ Enviar correo electrónico (V2)
```

---

## 1. Preparación (una sola vez)

### 1.1 Office Script LimpiarExcel
- **1.1.1** Abre cualquier archivo de Excel en **Excel para la web** (desde OneDrive o SharePoint, en el navegador).
- **1.1.2** Pestaña **Automatizar** → **Nuevo script**.
- **1.1.3** Borra todo el código de ejemplo.
- **1.1.4** Abre `LimpiarExcel.ts` con el Bloc de notas → **Ctrl+A** → **Ctrl+C** → pega en el editor del script.
- **1.1.5** Arriba, cambia el nombre del script a **LimpiarExcel** → **Guardar script**.
- **1.1.6** Usa **la misma cuenta** con la que vas a crear el flujo.

### 1.2 Biblioteca Cargas Pipeline
- **1.2.1** En Proyecto-usuarios → **+ Nuevo** → **Biblioteca de documentos**.
- **1.2.2** Nombre: `Cargas Pipeline` → **Crear**.

---

## 2. Crear el flujo y el desencadenador

- **2.1** **+ Crear** → **Flujo de nube instantáneo**.
- **2.2** Nombre: `PIPE_ImportExcel`.
- **2.3** En la lista de desencadenadores busca **Para un archivo seleccionado** (SharePoint) → **Crear**.
  - **2.3.1** Si no aparece: **Omitir** → **Agregar un desencadenador** → busca `SharePoint` → **Para un archivo seleccionado**.
- **2.4** Configura el desencadenador:
  - **2.4.1** Dirección del sitio: **Proyecto-usuarios**
  - **2.4.2** Nombre de la biblioteca: **Cargas Pipeline**
- **2.5** Entradas del usuario (en el mismo desencadenador → **+ Agregar una entrada**):
  - **2.5.1** **Texto** → nombre `Destino`
    - En los **…** de la entrada → **Agregar una lista desplegable de opciones** → opciones `Summary` y `VCR`.
  - **2.5.2** **Número** → nombre `Anio`
    - **…** → **Hacer que el campo sea opcional**. Solo se usa para VCR.
  - **2.5.3** **Texto** → nombre `Sitio`
    - **…** → **Hacer que el campo sea opcional**. Solo para VCR, por ejemplo `Salama Station`.

> Nombres internos: Destino = `text`, Anio = `number`, Sitio = `text_1`. Las expresiones usan esos nombres. Si al insertarlas con el rayo ves otros, usa los que te muestre.

---

## 3. Propiedades del archivo

- **3.1** **Obtener propiedades de archivo** (SharePoint) → nombre `PropsArchivo`
  - **3.1.1** Dirección del sitio: **Proyecto-usuarios**
  - **3.1.2** Nombre de la biblioteca: **Cargas Pipeline**
  - **3.1.3** Id.: rayo → **ID** (del desencadenador)

---

## 4. Variables (todas seguidas, debajo de PropsArchivo)

| # | Nombre | Tipo | Valor |
|---|---|---|---|
| **4.1** | `vSitio` | Cadena | `https://TU-TENANT.sharepoint.com/sites/Proyecto-usuarios` |
| **4.2** | `vLista` | Cadena | **fx** `if(equals(triggerBody()?['text'], 'VCR'), 'PLN_VCR', 'DATASUMMARY1')` |
| **4.3** | `vClaveExcel` | Cadena | **fx** `if(equals(triggerBody()?['text'], 'VCR'), 'VCR ID', 'Set Name')` |
| **4.4** | `vClaveSP` | Cadena | **fx** `if(equals(triggerBody()?['text'], 'VCR'), 'VCRID', 'Key')` |
| **4.5** | `vExtras` | Cadena | **fx** `if(equals(triggerBody()?['text'], 'VCR'), concat('{"Anio":', string(triggerBody()?['number']), ',"SiteName":"', triggerBody()?['text_1'], '","Estado":"Pendiente"}'), '{}')` |
| **4.6** | `vRun` | Cadena | **fx** `concat(triggerBody()?['text'], '-', formatDateTime(utcNow(), 'yyyyMMdd-HHmm'))` |
| **4.7** | `vFallidos` | Matriz | `[]` |

- **4.8** `vExtras` son los valores que se ponen en las filas **nuevas** de PLN_VCR (año, sitio y estado Pendiente).
- **4.9** `vRun` identifica la carga en LOG_CARGA, por ejemplo `Summary-20261211-1430`.

---

## 5. Leer las columnas de la lista destino

- **5.1** **Enviar una solicitud HTTP a SharePoint** → nombre `Campos`
  - **5.1.1** Sitio: rayo **vSitio** · **GET** · **H1**
  - **5.1.2** URI: `_api/web/lists/getbytitle('` → rayo **vLista** → `')/fields?$select=InternalName,Title,TypeAsString&$filter=Hidden eq false and ReadOnlyField eq false&$top=1000`
  - **5.1.3** El script usa esto para saber qué tipo tiene cada columna (fecha, número, opción…).

---

## 6. Leer las filas que ya existen

- **6.1** **Obtener elementos** (SharePoint) → nombre `Existentes`
  - **6.1.1** Dirección del sitio: **Proyecto-usuarios**
  - **6.1.2** Nombre de la lista: abre la lista → **Escribir un valor personalizado** → rayo **vLista**
  - **6.1.3** **Parámetros avanzados** → **Consulta de filtro** → **fx**:
    ```
    if(equals(triggerBody()?['text'], 'VCR'), concat('Anio eq ', string(triggerBody()?['number']), ' and SiteName eq ''', triggerBody()?['text_1'], ''''), '')
    ```
    Para Summary queda vacío (lee todo). Para VCR solo lee el año y el sitio elegidos.
  - **6.1.4** **Configuración** → **Paginación:** Activado → **Umbral:** `100000`
- **6.2** **Seleccionar** (en *Operación de datos*) → nombre `Claves`
  - **6.2.1** Desde **fx**: `body('Existentes')?['value']`
  - **6.2.2** Asignar, en modo tabla (clave | valor), una fila por clave:

    | Clave | Valor (**fx**) |
    |---|---|
    | `Id` | `item()?['ID']` |
    | `Clave` | `item()?[variables('vClaveSP')]` |
    | `SyncHash` | `item()?['SyncHash']` |
    | `EnExcel` | `item()?['EnExcel']` |

  - **6.2.3** Así el script recibe una lista corta en lugar de todas las columnas.

---

## 7. Ejecutar el script LimpiarExcel

- **7.1** **Ejecutar script** (Excel Online (Empresa)) → nombre `EjecutarScript`
  - **7.1.1** Ubicación: **Proyecto-usuarios**
  - **7.1.2** Biblioteca de documentos: **Cargas Pipeline**
  - **7.1.3** Archivo: rayo → **Identificador** (de *PropsArchivo*)
  - **7.1.4** Script: **LimpiarExcel**. Al elegirlo, aparecen sus parámetros.
- **7.2** Parámetros:

  | # | Parámetro | Valor |
  |---|---|---|
  | **7.2.1** | `claveExcel` | rayo **vClaveExcel** |
  | **7.2.2** | `claveSP` | rayo **vClaveSP** |
  | **7.2.3** | `camposJson` | **fx** `string(body('Campos')?['value'])` |
  | **7.2.4** | `existentesJson` | **fx** `string(body('Claves'))` |
  | **7.2.5** | `vaciosBorran` | **fx** `equals(triggerBody()?['text'], 'Summary')` |
  | **7.2.6** | `protegidas` | `Status;Remarks;CamposExtra;StatusManual;Estado` |
  | **7.2.7** | `extrasCrearJson` | rayo **vExtras** |
  | **7.2.8** | `hoja` | vacío (lee todas las hojas que tengan la columna clave) |
  | **7.2.9** | `formatoFecha` | `DMY` |

- **7.3** `vaciosBorran`: en Summary, una celda vacía en el Excel borra el valor en SharePoint. En VCR no.
- **7.4** `protegidas`: columnas que la carga **nunca** sobrescribe, porque se editan en la app.

---

## 8. Crear las filas nuevas

- **8.1** **Aplicar a cada uno** → nombre `Crear`
  - **8.1.1** Salida **fx**: `json(outputs('EjecutarScript')?['body/result/crearJson'])`
  - **8.1.2** **Paralelismo: 10**
- **8.2** Dentro → **Enviar una solicitud HTTP a SharePoint** → nombre `CrearItem`
  - **8.2.1** Sitio: **vSitio** · **POST** · **H3**
  - **8.2.2** URI: `_api/web/lists/getbytitle('` → rayo **vLista** → `')/items`
  - **8.2.3** Cuerpo **fx**: `items('Crear')`
- **8.3** Dentro, debajo de CrearItem → **Anexar a variable de matriz** → nombre `FalloCrear`
  - **8.3.1** Nombre: `vFallidos`
  - **8.3.2** Valor **fx**: `items('Crear')`
  - **8.3.3** **Configuración** → **Ejecutar después** → marca **solo** **Ha fallado**. Así solo guarda las filas que SharePoint rechazó.

---

## 9. Actualizar las filas que cambiaron

- **9.1** **Aplicar a cada uno** → nombre `Actualizar`
  - **9.1.1** Salida **fx**: `json(outputs('EjecutarScript')?['body/result/actualizarJson'])`
  - **9.1.2** **Paralelismo: 10**
  - **9.1.3** **Configuración** → **Ejecutar después** → marca **Se realizó correctamente** y **Ha fallado**. Así corre aunque alguna fila del paso 8 haya fallado.
- **9.2** Dentro → **Enviar una solicitud HTTP a SharePoint** → nombre `ActualizarItem`
  - **9.2.1** Sitio: **vSitio** · **POST** · **H4**
  - **9.2.2** URI: `_api/web/lists/getbytitle('` → rayo **vLista** → `')/items(` → **fx** `items('Actualizar')?['Id']` → `)`
  - **9.2.3** Cuerpo **fx**: `items('Actualizar')?['campos']`
- **9.3** Dentro, debajo → **Anexar a variable de matriz** → nombre `FalloActualizar`
  - **9.3.1** Nombre `vFallidos` · Valor **fx** `items('Actualizar')`
  - **9.3.2** **Ejecutar después:** solo **Ha fallado**.

---

## 10. Marcar las filas que ya no vienen en el Excel

- **10.1** **Aplicar a cada uno** → nombre `NoEnExcel`
  - **10.1.1** Salida **fx**: `json(outputs('EjecutarScript')?['body/result/noEnExcelJson'])`
  - **10.1.2** **Paralelismo: 10**
  - **10.1.3** **Ejecutar después:** **Se realizó correctamente** y **Ha fallado**.
- **10.2** Dentro → **Enviar una solicitud HTTP a SharePoint** → nombre `MarcarNoEnExcel`
  - **10.2.1** Sitio: **vSitio** · **POST** · **H4**
  - **10.2.2** URI: `_api/web/lists/getbytitle('` → rayo **vLista** → `')/items(` → **fx** `items('NoEnExcel')` → `)`
  - **10.2.3** Cuerpo (texto normal): `{"EnExcel": false}`

---

## 11. Guardar el registro en LOG_CARGA

- **11.1** **Aplicar a cada uno** → nombre `Log`
  - **11.1.1** Salida **fx**: `json(outputs('EjecutarScript')?['body/result/logJson'])`
  - **11.1.2** **Paralelismo: 20**
  - **11.1.3** **Ejecutar después:** **Se realizó correctamente** y **Ha fallado**.
- **11.2** Dentro → **Enviar una solicitud HTTP a SharePoint** → nombre `CrearLog`
  - **11.2.1** Sitio: **vSitio** · **POST** · **H3**
  - **11.2.2** URI: `_api/web/lists/getbytitle('LOG_CARGA')/items`
  - **11.2.3** Cuerpo **fx**:
    ```
    setProperty(setProperty(setProperty(setProperty(setProperty(setProperty(setProperty(setProperty(setProperty(setProperty(json('{}'), 'Title', variables('vRun')), 'Destino', variables('vLista')), 'Archivo', body('PropsArchivo')?['{FilenameWithExtension}']), 'Fila', items('Log')?['Fila']), 'Columna', items('Log')?['Columna']), 'ValorExcel', string(items('Log')?['ValorExcel'])), 'Accion', items('Log')?['Accion']), 'Nivel', items('Log')?['Nivel']), 'FechaCarga', utcNow()), 'Usuario', coalesce(triggerOutputs()?['headers']?['x-ms-user-email'], ''))
    ```

---

## 12. Correo con el resumen

- **12.1** **Enviar correo electrónico (V2)** (Office 365 Outlook)
  - **12.1.1** **Ejecutar después:** **Se realizó correctamente** y **Ha fallado**.
  - **12.1.2** Para **fx**: `coalesce(triggerOutputs()?['headers']?['x-ms-user-email'], 'TU_CORREO@bti.com')`. Le llega a quien corrió la carga. Cambia el correo de respaldo por el tuyo.
  - **12.1.3** Asunto **fx**:
    ```
    concat('Carga ', variables('vLista'), ': ', string(outputs('EjecutarScript')?['body/result/nuevas']), ' nuevas, ', string(outputs('EjecutarScript')?['body/result/actualizadas']), ' actualizadas')
    ```
  - **12.1.4** Cuerpo: haz clic en el cuadro → botón **</>** (vista de código) → **fx**:
    ```
    concat('<b>Archivo:</b> ', body('PropsArchivo')?['{FilenameWithExtension}'], '<br><b>Carga:</b> ', variables('vRun'), '<br><br>Filas leídas: ', string(outputs('EjecutarScript')?['body/result/leidas']), '<br>Nuevas: ', string(outputs('EjecutarScript')?['body/result/nuevas']), '<br>Actualizadas: ', string(outputs('EjecutarScript')?['body/result/actualizadas']), '<br>Sin cambio: ', string(outputs('EjecutarScript')?['body/result/sinCambio']), '<br>Advertencias: ', string(outputs('EjecutarScript')?['body/result/advertencias']), '<br>Errores: ', string(outputs('EjecutarScript')?['body/result/errores']), '<br>Columnas del Excel sin columna en SharePoint: ', outputs('EjecutarScript')?['body/result/columnasSinMatch'], '<br><b>Filas que SharePoint rechazó: ', string(length(variables('vFallidos'))), '</b><br><br>Detalle en la lista LOG_CARGA (Title = ', variables('vRun'), ').')
    ```

---

## 13. Guardar y usarlo

- **13.1** **Guardar**.
- **13.2** Para cargar un Excel:
  - **13.2.1** Sube el Excel a **Cargas Pipeline**.
  - **13.2.2** Selecciónalo (el círculo a la izquierda del nombre).
  - **13.2.3** Menú superior **Automatizar** → **PIPE_ImportExcel**.
  - **13.2.4** Elige **Destino**. Para VCR llena también **Anio** y **Sitio**.
  - **13.2.5** **Ejecutar flujo** → **Listo**.
- **13.3** En unos minutos llega el correo con el resumen.
- **13.4** Cuando compruebes que funciona, **desactiva tu flujo viejo de Excel** para que no carguen los dos.

---

## 14. Si algo falla

- **14.1** `EjecutarScript` en rojo con *“No se encontró el script”*: el script se guardó con otra cuenta. Créalo con la cuenta del flujo (paso 1.1).
- **14.2** `EjecutarScript` en rojo con *“Key header not found”*: el Excel no tiene la columna `Set Name` (Summary) o `VCR ID` (VCR). Revisa que el encabezado esté escrito igual.
- **14.3** El correo dice **Columnas del Excel sin columna en SharePoint: …**: esos encabezados del Excel no coinciden con ninguna columna. No se cargan, pero el resto sí.
- **14.4** **Filas que SharePoint rechazó > 0**: abre la ejecución → *Crear* o *Actualizar* → busca la fila en rojo → el mensaje dice qué columna falló (normalmente un valor de opción que no existe en la lista).
- **14.5** Si en *Existentes* aparece el error de umbral de 5000 elementos: revisa que **Key** (Summary) o **Anio** y **SiteName** (VCR) estén indexadas.
