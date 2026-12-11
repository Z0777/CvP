# Antes de crear los flujos (léelo una vez)

Este documento explica cómo se hace cada cosa en el diseñador de Power Automate en español. Los documentos de cada flujo usan estas mismas palabras.

---

## 1. Orden de los flujos

- **1.1** **Flujo 1 · PIPE_CopiarLista**: copia DATASUMMARY1 de tu sitio personal a Proyecto-usuarios. Se corre **una sola vez**.
- **1.2** **Flujo 2 · PIPE_CrearListas**: crea las listas y columnas nuevas y carga los datos iniciales. Se puede correr varias veces.
- **1.3** **Flujo 3 · PIPE_ImportExcel**: carga un Excel a DATASUMMARY1 o a PLN_VCR. Se usa cada vez que hay un Excel nuevo.
- **1.4** **Flujo 4 · PIPE_ExportXlsx**: lo llama el botón **⤓ Excel** de la app. El Excel se descarga directo en la PC.

> Haz el **1 antes del 2**. El flujo 2 agrega columnas nuevas a DATASUMMARY1, y esa lista tiene que existir primero en Proyecto-usuarios.

---

## 2. Datos que necesitas tener a mano

- **2.1 URL del sitio nuevo:** `https://TU-TENANT.sharepoint.com/sites/Proyecto-usuarios`
  - **2.1.1** Cambia `TU-TENANT` por el nombre de tu tenant. Es lo que ves al principio de cualquier dirección de SharePoint de BTI.
- **2.2 URL de tu sitio personal** (donde está hoy DATASUMMARY1):
  - **2.2.1** Abre la lista DATASUMMARY1 en el navegador.
  - **2.2.2** Copia la dirección **hasta antes** de `/Lists/`.
  - **2.2.3** Ejemplo: `https://TU-TENANT-my.sharepoint.com/personal/tu_usuario_bti_com`
- **2.3 Cuenta:** crea **todos** los flujos y los Office Scripts con **la misma cuenta**. Un flujo solo puede ejecutar los scripts que son de su propia cuenta.

---

## 3. Cómo crear un flujo

- **3.1** Entra a **make.powerautomate.com** → menú izquierdo **+ Crear**.
- **3.2** Elige **Flujo de nube instantáneo** (los 4 flujos son de este tipo).
- **3.3** Escribe el nombre del flujo, por ejemplo `PIPE_CopiarLista`.
- **3.4** Elige el desencadenador que indica cada documento → **Crear**.
- **3.5** Si no ves el desencadenador en la lista, haz clic en **Omitir**. Luego, en el diseñador, haz clic en **Agregar un desencadenador** y búscalo por su nombre.

---

## 4. Acciones básicas del diseñador

### 4.1 Agregar una acción
- **4.1.1** Pasa el mouse debajo de la última acción → aparece el **+** → **Agregar una acción**.
- **4.1.2** Escribe el nombre de la acción en el buscador, por ejemplo `Enviar una solicitud HTTP a SharePoint`, y elígela.

### 4.2 Cambiar el nombre de una acción
- **4.2.1** Abre la acción. En el panel de la derecha, haz clic en el **título** (arriba, junto al icono).
- **4.2.2** Escribe el nombre exacto que indico, por ejemplo `BuscarLista`, y presiona Enter.
- **4.2.3** **Cámbialo antes de usar la acción en una expresión.** Las expresiones usan ese nombre, y los espacios se convierten en `_`.

### 4.3 Escribir una expresión (fx)
- **4.3.1** Haz clic dentro del campo. Aparecen dos iconos pequeños: el **rayo** y **fx**.
- **4.3.2** Haz clic en **fx** (*Insertar expresión*).
- **4.3.3** Pega la expresión en el cuadro de arriba → **Agregar**.
- **4.3.4** El campo muestra una “píldora” con el nombre de la función. Eso significa que quedó bien.
- **4.3.5** **No pegues la expresión como texto normal en el campo**, porque el flujo la tomaría como texto.

### 4.4 Insertar contenido dinámico (rayo)
- **4.4.1** Haz clic dentro del campo → icono del **rayo**.
- **4.4.2** Busca el valor por su nombre (por ejemplo **Lista**, **vSitio** o **Datos**) y haz clic.

### 4.5 Campo con texto + rayo + texto (las URI)
Muchas URI se arman en tres partes dentro del mismo campo:
- **4.5.1** Escribe la primera parte del texto, por ejemplo `_api/web/lists/getbytitle('`.
- **4.5.2** Sin salir del campo, inserta el rayo o la fx que se indica.
- **4.5.3** Sigue escribiendo el resto del texto, por ejemplo `')/items`.
- **4.5.4** El resultado se ve así: `_api/web/lists/getbytitle('` [píldora] `')/items`

### 4.6 Condición sin “modo avanzado”
La acción **Condición** (en *Control*) muestra tres cuadros: **Elegir un valor** | **es igual a** | **Elegir un valor**.
- **4.6.1** Primer cuadro → icono **fx** → pega la expresión que te doy → **Agregar**.
- **4.6.2** Operador: deja **es igual a**.
- **4.6.3** Segundo cuadro → icono **fx** → escribe `true` (o el valor que indique el paso) → **Agregar**.
- **4.6.4** La condición tiene dos ramas: **Verdadero** y **Falso**. Cada paso dice qué va en cada una.

### 4.7 Filtrar matriz (misma idea que la condición)
- **4.7.1** **Desde:** fx con la expresión indicada.
- **4.7.2** Primer cuadro: fx con la expresión del filtro.
- **4.7.3** Operador: **es igual a**.
- **4.7.4** Segundo cuadro: fx `true`.

### 4.8 Aplicar a cada uno
- **4.8.1** Está en *Control* → **Aplicar a cada uno**.
- **4.8.2** **Seleccionar una salida de los pasos anteriores:** usa fx con la expresión indicada.
- **4.8.3** Las acciones de adentro se agregan con el **+** que aparece **dentro** del cuadro del bucle.

### 4.9 Paralelismo (en *Aplicar a cada uno*)
- **4.9.1** Abre el bucle → pestaña **Configuración**.
- **4.9.2** **Control de simultaneidad:** Activado.
- **4.9.3** **Grado de paralelismo:** el número que indique el paso (10 o 20).
- **4.9.4** Si el paso dice **sin paralelismo**, deja el control de simultaneidad apagado.

### 4.10 Paginación (en *Obtener elementos*)
- **4.10.1** Abre la acción → **Configuración** → **Paginación:** Activado → **Umbral:** `100000`.

### 4.11 Ejecutar después (para que una acción corra aunque la anterior falle)
- **4.11.1** Abre la acción → **Configuración** → **Ejecutar después**.
- **4.11.2** Aparece la acción anterior con cuatro casillas: **Se realizó correctamente**, **Ha fallado**, **Se omitió**, **Se agotó el tiempo de espera**.
- **4.11.3** Marca solo las que indique el paso.

---

## 5. Enviar una solicitud HTTP a SharePoint

Esta acción se usa en casi todos los flujos.

- **5.1 Dirección del sitio:** abre la lista → **Escribir un valor personalizado** → rayo con la variable del sitio (`vSitio`, `vDestino` o `SitioOrigen`).
- **5.2 Método:** GET para leer, POST para crear o actualizar.
- **5.3 URI:** el texto que indica el paso. **Empieza siempre con `_api/`**, sin `/` al inicio.
- **5.4 Encabezados:** **Parámetros avanzados** → **Mostrar todo** o marca **Encabezados** → una fila por encabezado: la clave a la izquierda y el valor a la derecha.
- **5.5 Cuerpo:** el texto o la fx que indique el paso. Los GET no llevan cuerpo.

### 5.6 Grupos de encabezados

| Grupo | Para qué | Filas (clave → valor) |
|---|---|---|
| **H1** | Leer | `Accept` → `application/json;odata=nometadata` |
| **H2** | Crear lista o columna | `Accept` → `application/json;odata=verbose`<br>`Content-Type` → `application/json;odata=verbose` |
| **H3** | Crear elementos | `Accept` → `application/json;odata=nometadata`<br>`Content-Type` → `application/json;odata=nometadata` |
| **H4** | Actualizar un elemento | las 2 filas de **H3** +<br>`IF-MATCH` → `*`<br>`X-HTTP-Method` → `MERGE` |

---

## 6. Probar y revisar errores

- **6.1** **Guardar** (arriba a la derecha) → **Probar** → **Manualmente** → **Probar** → **Ejecutar flujo**.
- **6.2** Al terminar, cada acción muestra ✔ verde o ✖ rojo.
- **6.3** Haz clic en una acción roja → **Mostrar salidas sin procesar**. El mensaje de error está en `body` → `odata.error` → `message`.
- **6.4** Errores más comunes:
  - **6.4.1** `List 'X' does not exist`: el nombre de la lista está mal escrito, o falta crearla.
  - **6.4.2** `The expression is invalid`: la expresión se pegó como texto y no con **fx**, o falta una comilla.
  - **6.4.3** `Column 'X' does not exist`: la columna no existe en la lista. Corre el flujo 2.
  - **6.4.4** `InvalidTemplate ... property 'xxx' doesn't exist`: la acción tiene otro nombre. Revisa el paso **4.2**.
