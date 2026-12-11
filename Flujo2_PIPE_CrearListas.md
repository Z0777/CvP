# FLUJO 2 · PIPE_CrearListas

**Qué hace:**
- **A.** Crea las listas nuevas: **CFG_ETAPAS, CFG_CATALOGOS, CFG_COLUMNAS, CFG_CAMPOS, CFG_CORREOS, LOG_CARGA**.
- **B.** Agrega las columnas nuevas que faltan en listas que ya existen: **DATASUMMARY1, SOLICITUDESPA1, PLN_INVERNADEROS, PLN_Parametros**.
- **C.** Carga los datos iniciales en CFG_ETAPAS (90 filas), CFG_COLUMNAS (78) y CFG_CATALOGOS (314).

**Se puede correr varias veces:** lo que ya existe no se toca y no se duplican datos.

**Tipo:** Flujo de nube instantáneo · **Desencadenador:** *Desencadenar un flujo manualmente*

**Archivos que usa:** `Definiciones_Listas.json` y `Datos_Iniciales.json` (están en esta misma carpeta).

> Corre antes el **Flujo 1**, para que DATASUMMARY1 ya exista en Proyecto-usuarios.

---

## Vista general del flujo

```
Desencadenar un flujo manualmente
├─ Inicializar variable  vSitio
├─ Inicializar variable  vLog
├─ Definiciones          (Redactar)  ← Definiciones_Listas.json
├─ Datos                 (Redactar)  ← Datos_Iniciales.json
├─ Para_cada_lista       (Aplicar a cada uno)
│   ├─ BuscarLista       (HTTP GET)
│   └─ ProcesarLista     (Condición)
│       ├─ Verdadero:
│       │   ├─ NoExisteLista (Condición) → Verdadero: CrearLista (HTTP POST)
│       │   ├─ LeerCampos    (HTTP GET)
│       │   ├─ Faltantes     (Filtrar matriz)
│       │   ├─ Para_cada_faltante → CrearCampo (HTTP POST)
│       │   └─ Anexar a variable de cadena vLog
│       └─ Falso: Anexar a variable de cadena vLog
├─ Para_cada_dato        (Aplicar a cada uno)
│   ├─ HayFilas          (HTTP GET)
│   └─ ListaVacia        (Condición)
│       └─ Verdadero: Para_cada_fila → CrearFila (HTTP POST)
└─ Resultado             (Redactar)
```

---

## 1. Crear el flujo

- **1.1** **+ Crear** → **Flujo de nube instantáneo**.
- **1.2** Nombre: `PIPE_CrearListas`.
- **1.3** Desencadenador: **Desencadenar un flujo manualmente** → **Crear**.
- **1.4** No lleva entradas.

---

## 2. Variables

- **2.1** **Inicializar variable**
  - **2.1.1** Nombre: `vSitio` · Tipo: **Cadena**
  - **2.1.2** Valor: `https://TU-TENANT.sharepoint.com/sites/Proyecto-usuarios`
- **2.2** **Inicializar variable**
  - **2.2.1** Nombre: `vLog` · Tipo: **Cadena** · Valor: vacío
  - **2.2.2** Al final dice qué se hizo con cada lista.

---

## 3. Pegar las definiciones y los datos

- **3.1** **Redactar** → nombre `Definiciones`
  - **3.1.1** Abre `Definiciones_Listas.json` con el Bloc de notas → **Ctrl+A** → **Ctrl+C**.
  - **3.1.2** Haz clic en el cuadro **Entradas** → **Ctrl+V** (pegado directo, **sin fx**).
  - **3.1.3** Tiene que empezar con `[` y terminar con `]`.
- **3.2** **Redactar** → nombre `Datos`
  - **3.2.1** Haz lo mismo con `Datos_Iniciales.json`.
  - **3.2.2** Es largo (más de 480 filas). Espera a que termine de pegarse antes de seguir.

> Si al probar aparece el error *“The value must be of type Array”*, el diseñador tomó el JSON como texto. En los pasos 4.1.1 y 5.1.1, usa `json(outputs('Definiciones'))` y `json(outputs('Datos'))` en lugar de `outputs(...)`.

---

## 4. Crear listas y columnas

- **4.1** **Aplicar a cada uno** → nombre `Para_cada_lista`
  - **4.1.1** Salida **fx**: `outputs('Definiciones')`
  - **4.1.2** **Sin paralelismo**.

### 4.2 Dentro del bucle: buscar la lista
- **4.2.1** **Enviar una solicitud HTTP a SharePoint** → nombre `BuscarLista`
  - Sitio: rayo **vSitio** · **GET** · **H1**
  - URI: escribe `_api/web/lists?$select=Id&$filter=Title eq '` → **fx** `items('Para_cada_lista')?['lista']` → escribe `'`

### 4.3 Dentro del bucle: Condición `ProcesarLista`
Decide si la lista se trabaja. Las listas nuevas (CFG_…, LOG_CARGA) se crean siempre. Las que ya existen en procesos01 o en el Planner (DATASUMMARY1, SOLICITUDESPA1, PLN_…) solo reciben columnas si existen; **nunca se crean desde aquí**.
- **4.3.1** Primer cuadro **fx**:
  ```
  or(greater(length(body('BuscarLista')?['value']), 0), equals(items('Para_cada_lista')?['soloSiExiste'], false))
  ```
- **4.3.2** **es igual a**
- **4.3.3** Segundo cuadro **fx**: `true`

### 4.4 Rama **Verdadero** de ProcesarLista (en este orden)
- **4.4.1** **Condición** → nombre `NoExisteLista`
  - Primer cuadro **fx**: `length(body('BuscarLista')?['value'])`
  - **es igual a** · segundo cuadro **fx**: `0`
  - Rama **Verdadero** → **Enviar una solicitud HTTP a SharePoint** → nombre `CrearLista`
    - Sitio: **vSitio** · **POST** · **H2**
    - URI: `_api/web/lists`
    - Cuerpo **fx**:
      ```
      setProperty(setProperty(json('{"__metadata":{"type":"SP.List"},"BaseTemplate":100}'), 'Title', items('Para_cada_lista')?['lista']), 'Description', items('Para_cada_lista')?['descripcion'])
      ```
  - Rama **Falso:** vacía.
- **4.4.2** Debajo de *NoExisteLista* → **Enviar una solicitud HTTP a SharePoint** → nombre `LeerCampos`
  - Sitio: **vSitio** · **GET** · **H1**
  - URI: `_api/web/lists/getbytitle('` → **fx** `items('Para_cada_lista')?['lista']` → `')/fields?$select=InternalName,Title&$top=1000`
- **4.4.3** **Filtrar matriz** → nombre `Faltantes`
  - Desde **fx**: `items('Para_cada_lista')?['campos']`
  - Primer cuadro **fx**:
    ```
    and(not(contains(string(body('LeerCampos')?['value']), concat('"InternalName":"', item()?['nombre'], '"'))), not(contains(string(body('LeerCampos')?['value']), concat('"Title":"', item()?['titulo'], '"'))))
    ```
  - **es igual a** · segundo cuadro **fx**: `true`
  - Deja solo las columnas que no existen, ni por nombre interno ni por título.
- **4.4.4** **Aplicar a cada uno** → nombre `Para_cada_faltante`
  - Salida **fx**: `body('Faltantes')`
  - **Sin paralelismo**
  - Dentro → **Enviar una solicitud HTTP a SharePoint** → nombre `CrearCampo`
    - Sitio: **vSitio** · **POST** · **H2**
    - URI: `_api/web/lists/getbytitle('` → **fx** `items('Para_cada_lista')?['lista']` → `')/fields/createfieldasxml`
    - Cuerpo **fx**:
      ```
      setProperty(json('{}'), 'parameters', setProperty(json('{"__metadata":{"type":"SP.XmlSchemaFieldCreationInformation"},"Options":24}'), 'SchemaXml', items('Para_cada_faltante')?['xml']))
      ```
    - **Options 24** = mismo nombre interno + la columna se agrega a la vista predeterminada.
- **4.4.5** Debajo de *Para_cada_faltante* → **Anexar a variable de cadena**
  - Nombre: `vLog`
  - Valor **fx**: `concat(items('Para_cada_lista')?['lista'], ': ', length(body('Faltantes')), ' columnas nuevas | ')`

### 4.5 Rama **Falso** de ProcesarLista
- **4.5.1** **Anexar a variable de cadena** → `vLog`
  - Valor **fx**: `concat(items('Para_cada_lista')?['lista'], ': no existe en el sitio (omitida) | ')`

---

## 5. Cargar los datos iniciales (afuera del bucle anterior, debajo de él)

- **5.1** **Aplicar a cada uno** → nombre `Para_cada_dato`
  - **5.1.1** Salida **fx**: `outputs('Datos')`
  - **5.1.2** **Sin paralelismo**
- **5.2** Dentro → **Enviar una solicitud HTTP a SharePoint** → nombre `HayFilas`
  - **5.2.1** Sitio: **vSitio** · **GET** · **H1**
  - **5.2.2** URI: `_api/web/lists/getbytitle('` → **fx** `items('Para_cada_dato')?['lista']` → `')/items?$select=Id&$top=1`
- **5.3** Debajo → **Condición** → nombre `ListaVacia`
  - **5.3.1** Primer cuadro **fx**: `length(body('HayFilas')?['value'])`
  - **5.3.2** **es igual a** · segundo cuadro **fx**: `0`
  - **5.3.3** Rama **Verdadero** → **Aplicar a cada uno** → nombre `Para_cada_fila`
    - Salida **fx**: `items('Para_cada_dato')?['filas']`
    - **Paralelismo: 10**
    - Dentro → **Enviar una solicitud HTTP a SharePoint** → nombre `CrearFila`
      - Sitio: **vSitio** · **POST** · **H3**
      - URI: `_api/web/lists/getbytitle('` → **fx** `items('Para_cada_dato')?['lista']` → `')/items`
      - Cuerpo **fx**: `items('Para_cada_fila')`
  - **5.3.4** Rama **Falso:** vacía. Si la lista ya tiene datos, no se cargan otra vez.

---

## 6. Resultado

- **6.1** **Redactar** → nombre `Resultado` → Entradas: rayo **vLog**.
- **6.2** **Guardar** → **Probar** → **Manualmente** → **Ejecutar flujo**.
- **6.3** Al terminar, abre *Resultado*. Debe decir, por ejemplo: `CFG_ETAPAS: 6 columnas nuevas | … | DATASUMMARY1: 42 columnas nuevas | …`
- **6.4** Si lo corres otra vez, todas deben decir `0 columnas nuevas`.

---

## 7. Después de correrlo (a mano, una sola vez)

### 7.1 Revisar columnas indexadas
En cada lista → ⚙ → **Configuración de la lista** → **Columnas indizadas**. Si falta alguna → **Crear un nuevo índice**:

| Lista | Columnas |
|---|---|
| CFG_CATALOGOS | Tipo, Cultivo |
| CFG_ETAPAS | Cultivo |
| DATASUMMARY1 | Key, IDOrigen |
| SOLICITUDESPA1 | NoSolicitud, SetID |
| LOG_CARGA | Destino, FechaCarga |

### 7.2 PLN_Config
- **7.2.1** Agrega los elementos que falten (Title → Valor):
  - `VentTras` → `14`
  - `Criterio` → `0`
- **7.2.2** Ya deberían existir `Gracia`, `Agrupar`, `Sobre`, `Ventana` y `Prox`.

### 7.3 PLN_Parametros (en cada cultivo)
- **7.3.1** **Familia:** `Solanaceas` o `Cucurbits`
- **7.3.2** **ColorHex:** por ejemplo `#d35442`
- **7.3.3** **Orden:** 1, 2, 3…

### 7.4 PLN_INVERNADEROS (en cada invernadero)
- **7.4.1** **Bloque** y **Tipo**
- **7.4.2** **Sitio:** `Salama Station`. Si lo dejas vacío, el invernadero aparece en todos los sitios.

---

## 8. Si algo falla

- **8.1** `CrearLista` en rojo con *“A list ... with the same name already exists”*: la lista existe con otro título visible. Revisa el nombre exacto en SharePoint.
- **8.2** `CrearCampo` en rojo con *“A duplicate field name was found”*: la columna ya existe con otro nombre interno. Se puede ignorar; vuelve a correr el flujo y esa columna sigue omitiéndose.
- **8.3** `CrearFila` en rojo con *“Column 'X' does not exist”*: esa columna no se creó. Revisa el *CrearCampo* de esa lista en la misma ejecución.
- **8.4** Si `Resultado` dice `DATASUMMARY1: no existe en el sitio (omitida)`: falta correr el **Flujo 1**.
