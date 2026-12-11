# FLUJO 1 · PIPE_CopiarLista

**Qué hace:** copia la lista **DATASUMMARY1** de tu sitio personal al sitio **Proyecto-usuarios**. Copia las columnas, con los mismos nombres internos, y después todos los datos.

**Qué no hace:** no toca la lista vieja. procesos01 sigue funcionando mientras tanto.

**Cuándo se corre:** una sola vez. Si la lista destino ya tiene datos, el flujo se detiene para no duplicar nada.

**Tipo:** Flujo de nube instantáneo · **Desencadenador:** *Desencadenar un flujo manualmente*

> Lee primero `Flujo0_Antes_de_empezar.md`: ahí está cómo se usan **fx**, el **rayo**, la **Condición** y los encabezados **H1–H4**.

---

## Vista general del flujo (así queda al final)

```
Desencadenar un flujo manualmente  (SitioOrigen, Lista)
├─ Inicializar variable  vDestino
├─ Inicializar variable  vSelect
├─ Inicializar variable  vNext
├─ CamposOrigen            (HTTP GET)
├─ Copiables               (Filtrar matriz)
├─ BuscarDestino           (HTTP GET)
├─ NoExisteDestino         (Condición)
│   └─ Verdadero: CrearDestino (HTTP POST)
├─ CamposDestino           (HTTP GET)
├─ Para_cada_campo         (Aplicar a cada uno)
│   ├─ FaltaCampo          (Condición)
│   │   └─ Verdadero: BodyCampo (Redactar) → CrearCampo (HTTP POST)
│   └─ Anexar a variable de cadena  vSelect
├─ FaltaIDOrigen           (Condición)
│   └─ Verdadero: CrearIDOrigen (HTTP POST)
├─ DestinoTieneDatos       (HTTP GET)
└─ DestinoVacio            (Condición)
    ├─ Verdadero: Establecer variable vNext → CopiarPaginas (Hasta)
    │              └─ LeerPagina → Para_cada_item (CrearItem) → Establecer variable vNext
    └─ Falso: Terminar (Cancelado)
```

---

## 1. Crear el flujo y el desencadenador

- **1.1** **+ Crear** → **Flujo de nube instantáneo**.
- **1.2** Nombre: `PIPE_CopiarLista`.
- **1.3** Desencadenador: **Desencadenar un flujo manualmente** → **Crear**.
- **1.4** Abre el desencadenador → **+ Agregar una entrada** → **Texto**.
  - **1.4.1** Nombre de la entrada: `SitioOrigen`.
  - **1.4.2** Descripción (opcional): `URL del sitio personal, hasta antes de /Lists/`.
- **1.5** Otra vez **+ Agregar una entrada** → **Texto**.
  - **1.5.1** Nombre: `Lista`.
  - **1.5.2** Al correr el flujo escribirás `DATASUMMARY1`.

> Internamente, la primera entrada se llama `text` y la segunda `text_1`. El paso **9.1** usa `text_1`.

---

## 2. Variables (todas van aquí arriba, nunca dentro de una condición o bucle)

- **2.1** **Inicializar variable**
  - **2.1.1** Nombre: `vDestino`
  - **2.1.2** Tipo: **Cadena**
  - **2.1.3** Valor: `https://TU-TENANT.sharepoint.com/sites/Proyecto-usuarios`
- **2.2** **Inicializar variable**
  - **2.2.1** Nombre: `vSelect`
  - **2.2.2** Tipo: **Cadena**
  - **2.2.3** Valor: `Id,Title,` (con la coma al final)
  - **2.2.4** Aquí se van juntando los nombres de las columnas que se van a copiar.
- **2.3** **Inicializar variable**
  - **2.3.1** Nombre: `vNext`
  - **2.3.2** Tipo: **Cadena**
  - **2.3.3** Valor: vacío
  - **2.3.4** Guarda la dirección de la siguiente página de datos (de 500 en 500).

---

## 3. Leer las columnas de la lista origen

- **3.1** **Enviar una solicitud HTTP a SharePoint** → nombre `CamposOrigen`
  - **3.1.1** Dirección del sitio: **Escribir un valor personalizado** → rayo **SitioOrigen**
  - **3.1.2** Método: **GET**
  - **3.1.3** URI, en tres partes:
    - escribe `_api/web/lists/getbytitle('`
    - rayo **Lista**
    - escribe `')/fields?$select=InternalName,Title,TypeAsString,SchemaXml&$filter=Hidden eq false and ReadOnlyField eq false&$top=1000`
  - **3.1.4** Encabezados: **H1**
- **3.2** **Filtrar matriz** → nombre `Copiables`
  - **3.2.1** Desde: **fx** `body('CamposOrigen')?['value']`
  - **3.2.2** Primer cuadro, **fx**:
    ```
    and(not(contains(createArray('User','UserMulti','Lookup','LookupMulti','Calculated','Computed','Attachments','ContentTypeId','Guid','File','TaxonomyFieldType','TaxonomyFieldTypeMulti'), item()?['TypeAsString'])), not(startsWith(item()?['InternalName'], '_')), not(contains(createArray('Title','ContentType','Attachments','ComplianceAssetId','LinkTitle'), item()?['InternalName'])))
    ```
  - **3.2.3** Operador: **es igual a**
  - **3.2.4** Segundo cuadro: **fx** `true`
  - **3.2.5** Este filtro deja fuera las columnas que no se pueden copiar (persona, búsqueda, calculadas y las del sistema).

---

## 4. Crear la lista destino si no existe

- **4.1** **Enviar una solicitud HTTP a SharePoint** → nombre `BuscarDestino`
  - **4.1.1** Sitio: rayo **vDestino**
  - **4.1.2** Método: **GET**
  - **4.1.3** URI: escribe `_api/web/lists?$select=Id&$filter=Title eq '` → rayo **Lista** → escribe `'`
  - **4.1.4** Encabezados: **H1**
- **4.2** **Condición** → nombre `NoExisteDestino`
  - **4.2.1** Primer cuadro **fx**: `length(body('BuscarDestino')?['value'])`
  - **4.2.2** **es igual a**
  - **4.2.3** Segundo cuadro **fx**: `0`
  - **4.2.4** Rama **Verdadero** → **Enviar una solicitud HTTP a SharePoint** → nombre `CrearDestino`
    - **4.2.4.1** Sitio: **vDestino** · Método: **POST** · Encabezados: **H2**
    - **4.2.4.2** URI: `_api/web/lists`
    - **4.2.4.3** Cuerpo: escribe `{"__metadata":{"type":"SP.List"},"BaseTemplate":100,"Title":"` → rayo **Lista** → escribe `"}`
  - **4.2.5** Rama **Falso:** vacía.

---

## 5. Leer las columnas que ya tiene el destino

- **5.1** **Enviar una solicitud HTTP a SharePoint** → nombre `CamposDestino`
  - **5.1.1** Sitio: **vDestino** · **GET** · **H1**
  - **5.1.2** URI: `_api/web/lists/getbytitle('` → rayo **Lista** → `')/fields?$select=InternalName&$top=1000`
  - **5.1.3** Esta acción va **afuera** de la condición del paso 4, debajo de ella.

---

## 6. Crear en el destino las columnas que faltan

- **6.1** **Aplicar a cada uno** → nombre `Para_cada_campo`
  - **6.1.1** Salida: **fx** `body('Copiables')`
  - **6.1.2** **Sin paralelismo**: las columnas se crean una por una, en orden.
- **6.2** **Dentro** del bucle → **Condición** → nombre `FaltaCampo`
  - **6.2.1** Primer cuadro **fx**:
    ```
    contains(string(body('CamposDestino')?['value']), concat('"InternalName":"', items('Para_cada_campo')?['InternalName'], '"'))
    ```
  - **6.2.2** **es igual a**
  - **6.2.3** Segundo cuadro **fx**: `false`
  - **6.2.4** Rama **Verdadero** (la columna no existe todavía):
    - **6.2.4.1** **Redactar** → nombre `BodyCampo` → Entradas **fx**:
      ```
      setProperty(json('{}'), 'parameters', setProperty(json('{"__metadata":{"type":"SP.XmlSchemaFieldCreationInformation"},"Options":8}'), 'SchemaXml', items('Para_cada_campo')?['SchemaXml']))
      ```
    - **6.2.4.2** **Enviar una solicitud HTTP a SharePoint** → nombre `CrearCampo`
      - Sitio: **vDestino** · **POST** · **H2**
      - URI: `_api/web/lists/getbytitle('` → rayo **Lista** → `')/fields/createfieldasxml`
      - Cuerpo: rayo → **Salidas** de *BodyCampo*
  - **6.2.5** Rama **Falso:** vacía.
- **6.3** Todavía **dentro** del bucle, pero **debajo** de la condición (no dentro de ella) → **Anexar a variable de cadena**
  - **6.3.1** Nombre: `vSelect`
  - **6.3.2** Valor **fx**: `concat(items('Para_cada_campo')?['InternalName'], ',')`

> **Options 8** hace que la columna se cree con el **mismo nombre interno** que en la lista vieja. Así procesos01 y la app la encuentran igual.

---

## 7. Columna IDOrigen (guarda el ID que tenía cada fila en la lista vieja)

- **7.1** **Condición** → nombre `FaltaIDOrigen` (afuera del bucle, debajo de él)
  - **7.1.1** Primer cuadro **fx**: `contains(string(body('CamposDestino')?['value']), '"InternalName":"IDOrigen"')`
  - **7.1.2** **es igual a** · segundo cuadro **fx**: `false`
  - **7.1.3** Rama **Verdadero** → **Enviar una solicitud HTTP a SharePoint** → nombre `CrearIDOrigen`
    - **7.1.3.1** Sitio: **vDestino** · **POST** · **H2**
    - **7.1.3.2** URI: `_api/web/lists/getbytitle('` → rayo **Lista** → `')/fields/createfieldasxml`
    - **7.1.3.3** Cuerpo (texto normal, sin fx):
      ```json
      {"parameters":{"__metadata":{"type":"SP.XmlSchemaFieldCreationInformation"},"SchemaXml":"<Field Type='Number' Name='IDOrigen' StaticName='IDOrigen' DisplayName='IDOrigen' Indexed='TRUE'/>","Options":8}}
      ```

---

## 8. Revisar que el destino esté vacío

- **8.1** **Enviar una solicitud HTTP a SharePoint** → nombre `DestinoTieneDatos`
  - **8.1.1** Sitio: **vDestino** · **GET** · **H1**
  - **8.1.2** URI: `_api/web/lists/getbytitle('` → rayo **Lista** → `')/items?$select=Id&$top=1`
- **8.2** **Condición** → nombre `DestinoVacio`
  - **8.2.1** Primer cuadro **fx**: `length(body('DestinoTieneDatos')?['value'])`
  - **8.2.2** **es igual a** · segundo cuadro **fx**: `0`
  - **8.2.3** Rama **Falso** → **Terminar** (en *Control*)
    - **8.2.3.1** Estado: **Cancelado**
    - **8.2.3.2** Mensaje: `El destino ya tiene datos; no se copió para no duplicar`
  - **8.2.4** Rama **Verdadero** → los pasos **9** y **10** van aquí adentro.

---

## 9. Preparar la primera página (dentro de *Verdadero* de DestinoVacio)

- **9.1** **Establecer variable**
  - **9.1.1** Nombre: `vNext`
  - **9.1.2** Valor **fx**:
    ```
    concat('_api/web/lists/getbytitle(''', triggerBody()?['text_1'], ''')/items?$select=', substring(variables('vSelect'), 0, sub(length(variables('vSelect')), 1)), '&$top=500')
    ```
  - **9.1.3** `text_1` es la entrada **Lista**. Si en el rayo la ves con otro nombre interno, cámbialo.
  - **9.1.4** El `substring` quita la última coma de `vSelect`.

---

## 10. Copiar los datos página por página (dentro de *Verdadero*, debajo del 9)

- **10.1** **Hasta** (en *Control*) → nombre `CopiarPaginas`
  - **10.1.1** Condición, primer cuadro **fx**: `variables('vNext')`
  - **10.1.2** **es igual a**
  - **10.1.3** Segundo cuadro **fx**: `''` (dos comillas simples, es decir, texto vacío)
  - **10.1.4** **Cambiar límites** (o **Configuración**): Recuento `500` · Tiempo de espera `PT12H`
- **10.2** **Dentro** del Hasta → **Enviar una solicitud HTTP a SharePoint** → nombre `LeerPagina`
  - **10.2.1** Sitio: rayo **SitioOrigen** (la lista vieja)
  - **10.2.2** **GET** · **H1**
  - **10.2.3** URI: rayo **vNext**
- **10.3** Debajo, dentro del Hasta → **Aplicar a cada uno** → nombre `Para_cada_item`
  - **10.3.1** Salida **fx**: `body('LeerPagina')?['value']`
  - **10.3.2** **Paralelismo: 10**
  - **10.3.3** Dentro → **Enviar una solicitud HTTP a SharePoint** → nombre `CrearItem`
    - **10.3.3.1** Sitio: **vDestino** · **POST** · **H3**
    - **10.3.3.2** URI: `_api/web/lists/getbytitle('` → rayo **Lista** → `')/items`
    - **10.3.3.3** Cuerpo **fx**:
      ```
      setProperty(removeProperty(removeProperty(items('Para_cada_item'), 'Id'), 'ID'), 'IDOrigen', items('Para_cada_item')?['Id'])
      ```
- **10.4** Debajo del bucle, todavía dentro del Hasta → **Establecer variable**
  - **10.4.1** Nombre: `vNext`
  - **10.4.2** Valor **fx**:
    ```
    if(empty(body('LeerPagina')?['odata.nextLink']), '', concat('_api/', last(split(body('LeerPagina')?['odata.nextLink'], '/_api/'))))
    ```
  - **10.4.3** Cuando ya no hay más páginas, `vNext` queda vacía y el Hasta termina.

---

## 11. Guardar, correr y comprobar

- **11.1** **Guardar** → **Probar** → **Manualmente** → **Probar**.
- **11.2** Llena las entradas:
  - **11.2.1** SitioOrigen: la URL de tu sitio personal (ver `Flujo0`, punto 2.2)
  - **11.2.2** Lista: `DATASUMMARY1`
- **11.3** **Ejecutar flujo**. Con muchos datos puede tardar varios minutos.
- **11.4** Para comprobar, en cada lista → ⚙ → **Configuración de la lista** → arriba aparece **Elementos**. Los dos números deben ser iguales.
- **11.5** Abre la lista nueva y revisa algunas filas al azar: fechas, opciones y la columna **IDOrigen**.

## 12. Si algo falla

- **12.1** Abre la ejecución → **Para_cada_item** → usa las flechas para encontrar el elemento en rojo → revisa el mensaje.
- **12.2** `Column 'X' does not exist`: esa columna no se creó en el paso 6. Revisa *Para_cada_campo* → *CrearCampo* en rojo.
- **12.3** Si falló a la mitad y quedaron datos copiados: borra la lista destino (⚙ → Configuración de la lista → **Eliminar esta lista**) y vuelve a correr el flujo.
- **12.4** Las columnas de **persona** y de **búsqueda** no se copian. Si DATASUMMARY1 tiene alguna, se queda vacía en la lista nueva.
