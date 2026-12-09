# Formación en empresa · estado y referencia

**Fecha de esta nota:** 09/12/2026  
**Último commit:** `3be126d` (`feat(plan): NUSS en memoria y solo para el PDF`)  
**Rama:** `main`

Esta nota resume lo hecho y lo pendiente para poder retomar la formación en
empresa sin perder contexto.

## 1. Plan formativo individualizado

Ya está integrado en la ficha del alumno:

- Pestañas **Plan formativo**, **Periodos** y **RA y actividades**.
- Formulario del plan dividido en secciones con rail lateral.
- Periodos de formación con calendario laboral, festivos/lectivos, horario y
  cálculo de horas.
- Resumen de días y horas, objetivo del plan y empresa actual.
- Exportación del PDF oficial con la plantilla `FE.docx`.
- Importación de datos desde el PDF oficial generado por la app. Rellena el
  formulario en memoria y **no guarda automáticamente**.
- El formulario incluye **NUSS**, pero es un dato **solo de sesión**:
  - aparece en pantalla y se imprime en la casilla NUSS del PDF;
  - se elimina antes de persistir en SQLite o localStorage;
  - al recargar hay que volver a escribirlo;
  - la importación del PDF también lo carga en memoria.

Archivos clave:

- `src/renderer/src/views/AlumnoFormacionView.vue`
- `src/renderer/src/components/PlanFormacionEmpresaForm.vue`
- `src/renderer/src/components/CalendarioLaboralPeriodo.vue`
- `src/renderer/src/components/SeleccionRasFormacion.vue`
- `src/renderer/src/components/PlanFormacionPreview.vue`
- `src/main/formacion/plan-pdf.ts`
- `src/shared/plan-formacion-fill.js`
- `src/shared/plan-pdf-parse.ts`
- `src/main/db/repositorios/formacion-empresa.ts`

## 2. Programación de aula por quincenas

- Los grupos semipresenciales eligen al crearse **Por día** o **Por quincena**.
- Esa elección **no se puede cambiar después**.
- En modo quincena:
  - se indica el lunes de inicio;
  - el fin se calcula hasta el domingo de la semana siguiente;
  - se guarda el contenido de la quincena, no una fila por día.
- `ProgramacionQuincenas.vue` muestra el formulario y las quincenas como
  tarjetas, con progreso visual.
- Hay un grupo de demo **2º DAW · DESPL · Semipresencial** con 3 quincenas de
  ejemplo, también en el seed de la previsualización web.

Archivos clave:

- `src/renderer/src/components/ProgramacionQuincenas.vue`
- `src/renderer/src/views/ProgramacionView.vue`
- `src/main/db/esquema-v57.sql`
- `src/renderer/src/dev/api-web.ts` (`sembrarDemoExtra`)

## 3. Integración con ITACA

### Objetivo

Importar las **empresas** de ITACA3 SAO para usarlas en los periodos de
formación, sin guardar datos de gerentes/tutores.

Ruta que se automatiza:

1. `https://itaca3.edu.gva.es/itaca3-sao-gestion/`
2. Menú **GESTIÓN** (`span.z-menu-text`; el texto real va en mayúsculas).
3. Opción **Empresas** o **GESTIÓN → Memoria del Curso → Empresas**.
4. Tabla de empresas:
   - contenedor `.itaca-grid.tabla-principal.z-listbox`;
   - respaldo `#cLGP_b-cave`;
   - filas `.z-listitem` / `tbody tr`, celdas `.z-listcell`;
   - cabeceras `.z-listheader` (en el listado real: **CIF** y **EMPRESA**).
5. Paginación:
   - botón **Siguiente**: `.z-paging-button.z-paging-next`;
   - input de página: `.z-paging-input`;
   - total real: `.z-paging-text` (texto ` / 26`).
   - Hay un paginador alternativo que muestra 260 cuando se activa el check de
     «ver todas»; por eso se lee primero `.z-paging-text`.

### Estado actual

- La importación **lee correctamente las filas** (286 empresas en el listado
  probado).
- El total real era **26 páginas**; ya se lee de `.z-paging-text` en vez del
  paginador alternativo.
- Se importan resultados parciales si una página falla, para no perder lo leído.
- En la web, las empresas importadas se guardan **solo en memoria**
  (`empresas` del plan formativo), no en localStorage.
- En escritorio, la importación **no escribe en SQLite**: devuelve las empresas
  al renderer y se mezclan en memoria.
- La barra de progreso del plan muestra página, total y empresas leídas.
- La búsqueda por CIF usa el catálogo en memoria durante la sesión.

### Pendiente / a revisar

1. Volver a probar la importación completa tras leer el total de
   `.z-paging-text`; debería terminar en **26 de 26** y no avisar de 260.
2. Confirmar que el paginador avanza siempre con el botón o el input. Si se
   atasca, revisar `irASiguientePagina` en `servidor-web.mjs`.
3. Decidir si las empresas importadas deben estar disponibles también en
   **Tutoría → Empresas** (hoy viven en la memoria del plan del alumno).
4. Revisar que guardar un periodo con una empresa importada no la persista por
   accidente en el catálogo (hoy `guardarEmpresaDesdePeriodo` /
   `guardarEmpresaWeb` hacen upsert al guardar el periodo).
5. No se usa el check de «ver más páginas»; la importación va página a página.
   Con 26 páginas es asumible; con 260 habría que replantear el tamaño de
   página.

### Cómo probar la importación en web

```bash
git pull
npm install
npm run dev:web:itaca
```

- `dev:web:itaca` arranca Vite y el servidor local de ITACA en
  `http://127.0.0.1:9224`.
- La web habla con el helper a través del proxy de Vite: `/itaca`.
- Comprobar `http://localhost:5173/itaca/estado` → JSON con `version: 2`.
- Pulsar **Abrir ITACA**, iniciar sesión **en la ventana que abre Playwright**
  (perfil `.conselleria-profile-web`, distinto del navegador habitual) y pulsar
  **Importar empresas**.

Scripts y archivos:

- `scripts/conselleria/servidor-web.mjs`: helper HTTP + Playwright.
- `scripts/conselleria/navegador.mjs`: flujo de escritorio/CLI.
- `scripts/conselleria/automatizacion.mjs`: automatización de ejemplo.
- `src/main/conselleria/servicio.ts`: sesión de ITACA en Electron.
- `src/main/conselleria/importar.ts`: extracción y paginación en Electron.
- `src/shared/itaca-empresas.ts`: mapeo de cabeceras/filas a nombre + CIF.
- `src/renderer/src/dev/api-web.ts`: mock web y llamada al helper.
- `src/preload/index.ts`, `src/shared/tipos.ts`: canales `conselleria.*`.

### Navegadores

El helper detecta Chrome, Chromium, Edge y Brave. Si no encuentra ninguno:

```bash
npm run conselleria:navegador
```

o indicar la ruta:

```bash
CONSELLERIA_CHROME="/Applications/Brave Browser.app/Contents/MacOS/Brave Browser" npm run dev:web:itaca
```

## 4. Correcciones de interfaz relacionadas

- Barra lateral con secciones plegables **Grupos** y **Tutoría**.
- Nombres cortos de grupo y scroll propio.
- Autoría movida a la barra superior (nombre, rol y correo).
- Listado de entregas con pestañas por categoría.
- Resumen del plan y tablas sin scroll horizontal.

## 5. Verificación de referencia

Antes del último commit:

- `npm run typecheck`: OK.
- `npm test`: **285 tests** en 47 archivos.
- `npm run build`: OK.
- Smoke Electron: **173 comprobaciones / 0 fallos**.

## 6. Siguiente paso recomendado

Retomar por el punto 3: ejecutar una importación completa en local, comprobar
que termina en 26 de 26 y verificar que las 286 empresas están en memoria y se
pueden buscar por CIF en el periodo. Después decidir si se comparten en
Tutoría y si se evita su persistencia al guardar un periodo.
