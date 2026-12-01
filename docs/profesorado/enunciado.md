# Práctica integradora UD3 · Predicción de la calidad del suelo en viñedos (regresión)

**Módulo 5149 · Desarrollo de componentes software para sistemas de aprendizaje automático**
**UD3 · Herramientas de desarrollo, librerías y calidad del código**

---

## 1. Contexto

Una cooperativa vitivinícola instala sensores en el suelo de sus parcelas (humedad, pH, temperatura, conductividad, materia orgánica, nitrógeno, radiación) y toma una foto de cada muestra. Quiere un **índice de calidad del suelo (0-100)** que se calcule automáticamente, para decidir dónde regar o fertilizar.

Tu equipo de datos ya tiene un **prototipo** en un cuaderno. Tu trabajo es **convertirlo en un componente software de calidad**: con su propio entorno, depurado, con imágenes procesadas, probado a todos los niveles, documentado, versionado y **distribuible**, de forma que cualquier compañero pueda instalarlo y mantenerlo.

No partes de cero: recibes un cuaderno guiado y un repositorio plantilla **que contiene errores**. Encontrarlos y corregirlos forma parte del trabajo.

## 2. Qué practicas

| Parte | Qué haces | Apartados UD3 |
|---|---|---|
| **0** | Preparar tu repositorio en GitHub | 1.5 |
| **A** | Prototipo en Colab: datos, gráficos, modelo, CPU/GPU | 1.1, 1.2, 1.3 |
| **B** | Entornos aislados en VS Code: `venv + pip` **y** `uv` | 1.1, 1.2 |
| **C** | Depuración: errores sembrados y depurador avanzado (paradas condicionales) | 1.1 |
| **D** | Lectura y escritura de ficheros: **imágenes con Pillow** | 1.3 |
| **E** | **Pruebas:** unitarias (7 tipos), integración (fixtures + Testcontainers), BDD, E2E (Playwright), cobertura e informes | 1.4, 1.7 |
| **F** | Docstrings, doctests y guía de desarrollador | 1.6 |
| **G** | **Empaquetado, versionado semántico y distribución** | 1.5 |
| **H** | Git, informes y **PDF final** con explicaciones y capturas | 1.7, 1.8 |

## 3. Organización y tiempos

**Unas 7 h 30 min de trabajo en total**, pensadas para **tres sesiones**. Cada docente decide qué parte de cada sesión se hace en clase y cuál en casa. Cada estudiante trabaja con su propio ordenador.

| Sesión | Partes | Tiempo |
|---|---|---|
| **1** · Entorno y depuración | 0 (10) · A (35) · B (25) · C guiada (30) · C avanzada (35) | ≈ 2 h 15 min |
| **2** · Datos y pruebas unitarias | D (30) · diagnóstico (20) · plan y BDD (40) · unitarias (60) | ≈ 2 h 30 min |
| **3** · Integración, calidad y entrega | integración (30) · E2E (25) · informes y cobertura (15) · mutación (10) · F (20) · G (30) · H (40) | ≈ 2 h 50 min |

> 💡 **Haz las capturas mientras trabajas**, no al final. Cada parte indica qué evidencias necesitas (**A1, B2, C5…**). La lista completa está en el apartado 6.

## 4. Materiales que recibes

- `01_prototipo_colab.ipynb`: cuaderno guiado con huecos (`# TODO`).
- `plantilla_repo.zip`: repositorio inicial del componente `calidad_suelo` (**con errores sembrados**).
- `plantilla_informe.md`: esqueleto del informe.
- `rubrica.md`: cómo se evalúa.

Y **dentro del repositorio**, la carpeta `guias/` con una guía por tema. **Léelas antes de cada parte:**

| Guía | Parte |
|---|---|
| `guias/guia_depurador.md` | C |
| `guias/guia_imagenes.md` | D |
| `guias/guia_pruebas.md` | E |
| `guias/guia_empaquetado.md` | G |
| `guias/guia_informe_pdf.md` | H |

Estructura de `plantilla_repo/`:

```
plantilla_repo/
├── calidad_suelo/
│   ├── config.py               # constantes: columnas, rangos válidos, semilla
│   ├── datos/
│   │   ├── generador.py        # dataset sintético parametrizable
│   │   ├── repositorio.py      # lee CSV o SQLite
│   │   └── repositorio_sql.py  # lee de una base de datos con SQLAlchemy
│   ├── imagenes.py             # imágenes con Pillow (3 funciones por implementar)
│   ├── preprocesado.py         # limpieza, one-hot, partición y escalado
│   ├── modelos/regresor.py     # RegresorCalidadSuelo
│   ├── metricas.py             # MAE, RMSE, R², error por parcela
│   ├── visualizacion.py        # gráficos en PNG
│   ├── entrenar.py             # pipeline completo (línea de comandos)
│   └── web.py                  # aplicación web mínima (para las pruebas E2E)
├── ejercicios/practica_depurador.py   # 4 ejercicios de depuración avanzada
├── tests/
│   ├── unitarios/              # estándar, parametrizado, mocks, excepciones, propiedades, snapshot
│   ├── integracion/            # fixtures y Testcontainers
│   ├── bdd/                    # .feature + .py (pytest-bdd)
│   └── e2e/                    # Playwright
├── guias/                      # guías por tema
├── informes/                   # informes de pruebas y cobertura (SE VERSIONA)
├── scripts/                    # verificar_entorno, comprobar_docstrings, resumen_informes, md_a_pdf
├── .vscode/launch.json         # configuraciones de depuración ya preparadas
├── pyproject.toml · requirements.txt · requirements-extra.txt
├── README.md · CHANGELOG.md · LICENSE
└── .gitignore
```

## 5. Convenciones de trabajo

- **Todo el trabajo se hace en VS Code.** Terminal integrada: `Ver → Terminal`.
- **Siempre desde la raíz del repositorio** (donde está `pyproject.toml`) y con `python -m ...`.
- Para el informe usa **siempre** `2000` registros y semilla `42`, así tus resultados serán comparables.
- **Una rama y un Pull Request por parte** (se indican en cada una). Mensajes de commit en español, en imperativo y **descriptivos**: `Corrige el formato de fecha en el repositorio de lecturas`. Evita `arreglos`, `cambios`, `fix`.
- Haz **commits pequeños**: uno por error corregido, uno por función probada, uno por cada ejercicio.
- **No se suben** `venv/`, `.venv/`, datos generados, `dist/` ni `resultados/` (el `.gitignore` ya lo evita). **Sí se sube `informes/`**.

---

## Parte 0 · Prepara tu repositorio (10 min)

1. En GitHub crea un repositorio **vacío** llamado `vinedo-calidad-suelo` (sin README, sin `.gitignore`, sin licencia).
2. Clónalo y copia dentro **el contenido** de `plantilla_repo/` (descomprime el `.zip`; los ficheros, no la carpeta contenedora).
3. Abre la carpeta en VS Code y haz el primer commit en `main`:

```bash
git add .
git commit -m "Añade la plantilla inicial del componente calidad_suelo"
git push origin main
```

✅ En GitHub no debe aparecer ninguna carpeta `venv`.

---

## Parte A · Prototipo en Colab (35 min)

Abre `01_prototipo_colab.ipynb` en Google Colab y sigue sus instrucciones. Completarás **10 TODOs**: exploración, limpieza, gráficos con seaborn, partición y escalado, tres modelos y medición de tiempos con `n_jobs`.

- Comprueba el hardware **con CPU y con GPU**. ¿Para qué sirve (y para qué no) la GPU con scikit-learn?
- Usa `N_REGISTROS = 2000` y `SEMILLA = 42`. Responde las preguntas **en el informe**.
- Descarga el `.ipynb` ejecutado y guárdalo en `notebooks/`.

📸 **A1** ★ celda de entorno con CPU y con GPU · **A2** ★ tabla de resultados y de tiempos.

---

## Parte B · Entornos aislados en VS Code (25 min)

El prototipo funcionaba porque Colab ya trae las librerías. En tu ordenador debes **crear un entorno aislado** y declarar las dependencias, de dos formas, y compararlas.

```bash
git switch -c chore/entorno
```

### B1 · `venv` + `pip` (10 min)

```bash
python --version
python -m venv venv
```

| Sistema | Activar |
|---|---|
| Linux / macOS | `source venv/bin/activate` |
| Windows (cmd) | `venv\Scripts\activate` |
| Windows (PowerShell) | `venv\Scripts\Activate.ps1` |

> Si PowerShell lo bloquea: `Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned`.

El prompt debe empezar por `(venv)`.

```bash
python -m pip install -r requirements.txt
python scripts/verificar_entorno.py
```

🔎 **El script informa de que falta una dependencia.** Es intencionado: el componente usa una librería que nadie declaró. 📸 **B1** ★ el fallo.

Corrígelo **bien**: (1) instálala con `pip`; (2) añádela a `requirements.txt`; (3) vuelve a verificar → `Entorno correcto.` 📸 **B2** ★ con `(venv)` visible.

```bash
python -m pip freeze > requirements.lock.txt
python -m pip install -e .
python -c "import calidad_suelo; print(calidad_suelo.__version__)"
```

- `requirements.txt` = lo que **necesita** el proyecto (versiones mínimas).
- `requirements.lock.txt` = lo que **tienes instalado exactamente** (para reproducir).
- `pip install -e .` instala **tu paquete** en modo editable usando `pyproject.toml`.

Selecciona el intérprete: `Ctrl+Shift+P` → **Python: Select Interpreter** → `venv`. 📸 **B5**.

### B2 · `uv` (10 min)

1. `deactivate`, e instala `uv` **fuera** del entorno: `python -m pip install --user uv` (o <https://docs.astral.sh/uv/getting-started/installation/>). Comprueba `uv --version`.
2. ```bash
   uv sync
   uv run python scripts/verificar_entorno.py
   ```
   `uv` crea `.venv/` y `uv.lock`. **Vuelve a faltar** la misma librería (`pyproject.toml` tampoco la declara). 📸 **B3**.
3. Corrige con `uv add <librería>` (no edites el fichero a mano) y verifica. 📸 **B4** ★ resultado correcto y `pyproject.toml` modificado.

> `uv sync` instala también las herramientas de prueba básicas (grupo `dev`). Los grupos opcionales (`e2e`, `contenedores`, `publicacion`) se instalan cuando los necesites: `uv sync --group e2e`.

### B3 · Comparativa y commits (5 min)

Mide el tiempo de instalación **desde cero** en cada caso (Linux/macOS: `time <comando>`; PowerShell: `Measure-Command { <comando> }`) y rellena la tabla del informe.

```bash
git add requirements.txt requirements.lock.txt
git commit -m "Añade seaborn a requirements.txt y guarda las versiones exactas"
git add pyproject.toml uv.lock
git commit -m "Añade seaborn a pyproject.toml con uv y guarda uv.lock"
git push -u origin chore/entorno
```

Abre un **Pull Request**, fusiónalo y actualiza `main` (`git switch main && git pull`).

---

## Parte C · Depuración (65 min)

**Lee `guias/guia_depurador.md`.** Tiene dos bloques.

```bash
git switch -c fix/depuracion
python -m calidad_suelo.datos.generador --n-registros 2000 --semilla 42 --formato ambos
```

### Bloque guiado: los errores sembrados (30 min)

Sigue siempre el ciclo: **reproducir → breakpoint → paso a paso → inspeccionar → corregir y verificar.** Lanza `Entrenar (datos por defecto)` desde *Ejecutar y depurar* (`F5`), anota cada *traceback* y corrige. Repite hasta ver `Resultados guardados en: resultados/`.

- **Un commit por error corregido**, y una fila por error en la **tabla de depuración** del informe (mensaje, tipo, archivo:línea, causa, corrección, commit).
- ⚠️ A veces el error **no está donde dice el traceback**: usa la **pila de llamadas** y la **consola de depuración**.
- ✅ Si termina sin errores, mira `resultados/metricas.json`. **Que un programa no falle no significa que sea correcto**: la Parte E te lo demostrará.

📸 **C1** ★ *traceback* de cada error · **C2** ★ depurador detenido en el error engañoso (*Variables* + *Pila*) · **C3** ★ dos capturas más del depurador.

### Bloque avanzado: paradas condicionales (35 min)

Cuatro ejercicios en `ejercicios/practica_depurador.py` (datos deterministas):

| Ejercicio | Técnica |
|---|---|
| 1 | Paso a paso (*Step Over / Into / Out*), Watch y parada **por número de iteración** (`i == 50`, Hit Count) |
| 2 | Parada **por valor en un diccionario o lista** (y un error de diccionarios compartidos) |
| 3 | Parada **por longitud o estado** (y un error de argumento mutable por defecto) |
| 4 | Puntos de parada de **excepción** y *logpoints* |

Lánzalos con *«Ejercicios de depuración (pregunta el nº)»*. Responde las preguntas en el **apartado 5 del informe**, **corrige** los tres errores y comprueba que las autocomprobaciones muestran ✅.

📸 **C4** ★ pila de llamadas · **C5** ★ `i == 50` · **C6** ★ valor en diccionario · **C7** ★ longitud/estado · **C8** ★ excepción y logpoint.

Commits, `git push -u origin fix/depuracion`, Pull Request y fusión.

---

## Parte D · Lectura y escritura de ficheros: imágenes con Pillow (30 min)

**Lee `guias/guia_imagenes.md`.** Hasta ahora has leído datos estructurados (CSV y SQLite); aquí trabajas con **datos no estructurados**.

```bash
git switch main && git pull && git switch -c feature/imagenes
```

1. En `calidad_suelo/imagenes.py` implementa **tres funciones**: `redimensionar`, `rasgos_imagen` y `crear_mosaico` (leen su docstring y lanzan `NotImplementedError`).
2. Las **pruebas te dicen cuándo has terminado**.
3. Genera las imágenes, el mosaico y los rasgos:
   ```bash
   python -m calidad_suelo.imagenes --datos datos/suelo_vinedo.csv --max 48
   ```
4. Responde las cuatro preguntas de análisis de la guía (correlación brillo–humedad, PNG frente a JPG…).

📸 **D1** ★ `mosaico.png` · **D2** `rasgos.csv` · **D3** ★ pruebas de imágenes en verde.

Commits, push, Pull Request y fusión.

---

## Parte E · Pruebas (200 min)

**Lee `guias/guia_pruebas.md` completa.** Aquí está todo el detalle: herramientas, ejemplos resueltos, catálogo de prácticas y mínimos exigidos.

```bash
git switch main && git pull && git switch -c feature/pruebas
```

| Bloque | Qué haces | Tiempo |
|---|---|---|
| **Diagnóstico** | `python -m pytest -v`: verás **varias** pruebas fallidas. Agrúpalas por **causa raíz**, depura y corrige | 20 |
| **Plan de pruebas y BDD** | Diseñas el plan (tabla del informe) y lo implementas como **`.feature` + `.py`** con `pytest-bdd` | 40 |
| **Unitarias** | 7 tipos: estándar, parametrizada, con mocks, de excepciones, por propiedades, snapshot y doctests | 60 |
| **Integración** | Con fixtures de `pytest` y con una base de datos real en un contenedor (`Testcontainers`) | 30 |
| **Funcional / E2E** | Con `Playwright` sobre la aplicación web | 25 |
| **Informes y cobertura** | `pytest-cov` (≥ 80 %), informes en `informes/`, mismas pruebas en `venv` y en `uv` | 15 |
| **Mutación manual** | Introduces errores a propósito para comprobar que tus pruebas los detectan | 10 |

### Diagnóstico de pruebas fallidas
Aplica el procedimiento del apartado 7 de la guía. Rellena la tabla *prueba fallida → causa raíz → corrección* y contesta: **¿por qué corregir una causa arregla varias pruebas a la vez?**
📸 **E1** ★ `pytest -v` con fallos. Un commit por causa corregida.

### Plan de pruebas y BDD
1. Elige **tres funciones o métodos con lógica relevante** y diseña para **cada una** un caso **normal**, uno **límite** y uno de **error** (≥ **9 filas**) en el apartado 6.1 del informe: función, caso, entrada, resultado esperado. El **Apéndice A** dice qué debe pasar en cada caso.
2. Escribe **una funcionalidad completa en BDD** (`BDD-1`, `BDD-2` o `BDD-3`): el `.feature` (el plan en lenguaje natural) **y** el `.py` (la implementación). Mínimo **3 escenarios, uno de ellos un esquema**. Enlaza cada escenario con una fila de tu plan.
📸 **E5** ★ `pytest tests/bdd -v` con tus escenarios.

### Pruebas unitarias
Completa los huecos `# PRÁCTICA` de `tests/unitarios/` hasta cumplir los **mínimos** de la guía (apartado 10). Hay un **ejemplo resuelto** de cada tipo: léelo, ejecútalo y **rómpelo** antes de escribir el tuyo. Añade los **doctests** (`DOC-1` … `DOC-4`) y ejecuta `pytest --doctest-modules calidad_suelo -v`.
📸 **E4** doctests.

### Integración
- Con **fixtures:** `INT-1` e `INT-2`.
- Con **Testcontainers:** instala las dependencias opcionales y comprueba `docker ps`; completa `TC-1` y `TC-2`. Sin Docker, la variante PostgreSQL se **salta sola**: documéntalo en el informe (guía, apartado 4.2).
📸 **E6** ★ la ejecución de `tests/integracion` (con `PASSED` y, si procede, `SKIPPED` con su motivo).

### Funcional y E2E con Playwright
Prueba a mano `python -m calidad_suelo.web`, instala Playwright (`python -m playwright install chromium`) y completa `E2E-1` … `E2E-4` (mínimo 2). Genera la evidencia: `pytest -m e2e --tracing on --video on --screenshot on --output informes/playwright`.
📸 **E7** ★ la ejecución y una **traza** abierta con `show-trace`. *(Sin navegador instalable: documenta el motivo y entrega el código de las pruebas.)*

### Informes y cobertura
```bash
python -m pytest --junitxml=informes/junit.xml --html=informes/pytest.html --self-contained-html \
  --cov=calidad_suelo --cov-branch --cov-report=xml:informes/cobertura.xml \
  --cov-report=html:informes/cobertura_html --cucumberjson=informes/bdd.json
python scripts/resumen_informes.py
```
**Objetivo: cobertura total ≥ 80 %.** Ejecuta también `uv run pytest -q` y compara con `venv` (versiones de `pandas` y `scikit-learn`).
📸 **E2** ★ todo en verde · **E3** ★ `informes/pytest.html` · **E8** ★ cobertura (terminal y HTML).

### Mutación manual
Introduce **dos errores intencionados distintos**, comprueba que **al menos una prueba falla** en cada caso (y de **qué tipo**) y revierte con `git restore`. 📸 **E9** ★.

Haz commits pequeños (uno por función o ejercicio), push, Pull Request y fusión.

---

## Parte F · Documentación (20 min)

```bash
git switch main && git pull && git switch -c docs/guia-desarrollador
```

1. **Docstrings:** hay **cuatro** funciones o métodos públicos sin docstring. Encuéntralos con `python scripts/comprobar_docstrings.py` y complétalos (**estilo Google**) hasta que diga `Todos los elementos públicos tienen docstring.` 📸 **F1** ★.
2. **`README.md`:** completa **todos** los `TODO` de la guía de desarrollador: problema, entorno (con `venv + pip` **y** `uv`), **diagrama de clases en Mermaid**, API, **tres ejemplos funcionales** (compruébalos ejecutándolos), el **comando exacto de cada tipo de prueba** y la instalación. 📸 **F2** el README renderizado en GitHub.

Commit, push, Pull Request y fusión.

---

## Parte G · Empaquetado, versionado y distribución (30 min)

**Lee `guias/guia_empaquetado.md`.** Antes de empezar, etiqueta la versión base en `main`:

```bash
git switch main && git pull
git tag -a v0.1.0 -m "Primera versión funcional, probada y documentada"
git push origin v0.1.0
```

1. **Metadatos:** rellena `authors`, la URL del repositorio y el nombre en `LICENSE`.
2. **Construir** (`python -m build`, `twine check`) e **inspeccionar el wheel**. 📸 **G1** ★ · **G2** ★
3. **Instalarlo en un entorno limpio desde otro directorio** y comprobar que se usa lo instalado (`site-packages`). 📸 **G3** ★
4. **Versionado semántico:** clasifica los 10 cambios de la tabla de la guía y **publica dos versiones nuevas** siguiendo el ciclo completo (prueba, regresión, docstring, `CHANGELOG`, `__version__`, Pull Request, etiqueta):
   - **`v0.1.1`** (PARCHE): validar el tamaño en `generar_imagen_muestra`.
   - **`v0.2.0`** (MENOR): añadir `RepositorioLecturas.parcelas()`.
   📸 **G4** ★ `git tag -l` y `CHANGELOG`.
5. **Distribuir:** instalar **desde una etiqueta de Git** (📸 **G5** ★) y crear una **Release de GitHub** con los ficheros adjuntos (📸 **G6** ★). *(Opcional: TestPyPI, 📸 **G7**).*

---

## Parte H · Git, informes y PDF final (40 min)

**Lee `guias/guia_informe_pdf.md`.**

```bash
git switch main && git pull && git switch -c docs/informe-final
```

1. Completa `plantilla_informe.md` y guárdalo como `docs/informe.md`. Las capturas van en `docs/capturas/` (`A1_…png`, `C5_…png`…).
2. **Incorpora los informes** (resumen de `scripts/resumen_informes.py`, capturas de `pytest.html` y de la cobertura, BDD, Playwright…).
3. Genera el **PDF final** (`docs/informe_final_<apellidos>_<nombre>.pdf`) y revísalo con la lista de comprobación de la guía.
4. Último Pull Request, fusión y `git log --oneline --graph --all`. 📸 **H1** ★ el grafo · **H2** ★ los Pull Requests fusionados · **H3** ★ el PDF.
5. **Para compartir en clase:** 2-3 frases sobre **la mayor dificultad de cada fase**.

---

## 6. Entrega y evidencias

**Entrega:** la **URL del repositorio** y el **PDF final** en la plataforma del curso. El repositorio debe contener:

- ✅ Código corregido y pruebas (`pytest` en verde), cobertura ≥ 80 %.
- ✅ Los **tres informes de pruebas** en `informes/` (HTML, JUnit XML, cobertura) además de los de BDD y E2E.
- ✅ `README.md` y docstrings completos; `CHANGELOG.md` con las tres versiones.
- ✅ `requirements.txt`, `requirements.lock.txt`, `pyproject.toml` y `uv.lock` actualizados.
- ✅ **Un Pull Request fusionado por parte** (≥ 8), **≥ 25 commits** descriptivos y las etiquetas **`v0.1.0`, `v0.1.1` y `v0.2.0`**.
- ✅ `docs/informe.md`, `docs/capturas/` y el **PDF** `docs/informe_final_…pdf`.
- ✅ El cuaderno ejecutado en `notebooks/` y tu BDD (`.feature` + `.py`).
- ❌ Sin `venv/`, `.venv/`, datos, `dist/` ni `resultados/`.

**Evidencias** (★ = obligatoria):

| Parte | Id | Qué debe verse |
|---|---|---|
| A | A1 ★ · A2 ★ | Entorno CPU/GPU · resultados y tiempos |
| B | B1 ★ · B2 ★ · B3 · B4 ★ · B5 | `venv` falla · OK · `uv` falla · OK + `pyproject` · intérprete |
| C | C1 ★ … C8 ★ | *Tracebacks* · depurador (error engañoso) · 2 más · pila · `i == 50` · valor en dict/lista · longitud/estado · excepción y logpoint |
| D | D1 ★ · D2 · D3 ★ | Mosaico · `rasgos.csv` · pruebas de imágenes |
| E | E1 ★ | `pytest -v` con fallos |
| E | E2 ★ · E3 ★ | Todo en verde · `pytest.html` |
| E | E4 · E5 ★ · E6 ★ | Doctests · BDD · integración (SQLite y Testcontainers/`SKIPPED`) |
| E | E7 ★ · E8 ★ · E9 ★ | E2E y traza · cobertura (terminal y HTML) · mutación |
| F | F1 ★ · F2 | Docstrings completos · README en GitHub |
| G | G1 ★ … G6 ★ · G7 | `build` · wheel · instalación limpia · etiquetas · desde Git · Release · TestPyPI (opc.) |
| H | H1 ★ · H2 ★ · H3 ★ | Grafo de Git · Pull Requests · PDF |

## 7. Evaluación

Consulta `rubrica.md`. Se valora que **entiendas y expliques** lo que haces: los comentarios del informe y del PDF pesan tanto como el código.

## 8. Ampliaciones opcionales

- Añade el `brillo` de las imágenes como variable del modelo y analiza el resultado (ver la guía de imágenes).
- Publica en **TestPyPI** (guía de empaquetado, apartado 8.3).
- Escribe las tres prácticas BDD (`BDD-1`, `BDD-2`, `BDD-3`) en lugar de una.

---

## Apéndice A · Comportamiento esperado de las funciones

Úsalo para decidir **qué debe pasar** en cada caso de prueba (si el código no lo hace, el error está en el código).

| Función | Comportamiento esperado |
|---|---|
| `RepositorioLecturas.cargar()` | Lee `.csv` o `.db`/`.sqlite`; `fecha` pasa a `datetime`. `FileNotFoundError` si la ruta no existe; `ValueError` si el formato no está soportado |
| `RepositorioLecturas.filtrar_por_parcela(id)` | Solo las filas de esa parcela; **DataFrame vacío** si no existe |
| `RepositorioSQL(url, tabla)` | `guardar(df)` devuelve el nº de filas; `cargar()` y `filtrar_por_parcela(id)` equivalen a `RepositorioLecturas`; `ValueError` si `tabla` no es un identificador válido |
| `filtrar_valores_imposibles(df)` | Elimina filas con algún valor fuera de `RANGOS_VALIDOS`; **conserva los nulos**; no modifica el original |
| `preparar_matriz(df)` | `X` e `y` con **el mismo índice** y sin nulos; categorías en *one-hot* (columnas numéricas); `KeyError` si falta una columna |
| `dividir_y_escalar(X, y, test_size)` | Partición según `test_size`; el escalador **solo ve el entrenamiento** (la media del entrenamiento escalado es 0); `ValueError` si `test_size` no está en (0, 1) |
| `media(valores)` | Media aritmética; **`ValueError`** con mensaje que mencione «vacía» si la lista está vacía |
| `evaluar(y_real, y_pred)` | `{"mae", "rmse", "r2"}`; predicción perfecta → MAE 0 y R² 1; `ValueError` si las longitudes difieren |
| `error_medio_por_parcela(...)` | Error absoluto medio por parcela; una parcela **sin predicciones devuelve `NaN`** |
| `RegresorCalidadSuelo` | `RuntimeError` si se predice sin entrenar; `ValueError` si el tipo no es `"bosque"` o `"ridge"`; `importancias()` solo con `"bosque"` (suman 1, ordenadas); misma semilla → mismas predicciones |
| `redimensionar(imagen, tamano)` | Copia con `.size == tamano`; `ValueError` («positivos») si el ancho o el alto no son positivos |
| `rasgos_imagen(imagen)` | `r_medio`, `g_medio`, `b_medio` y `brillo` (= 0,299·R + 0,587·G + 0,114·B), con 2 decimales |
| `crear_mosaico(rutas, columnas, tamano)` | Imagen de `(columnas·ancho, filas·alto)`; `ValueError` si no hay imágenes o `columnas < 1` |
| `guardar_muestras(df, carpeta, formato)` | Una imagen por fila; `ValueError` si el formato no es `png` ni `jpg` |
| `categoria(indice)` | `"alta"` (≥ 80), `"media"` (≥ 70), `"baja"` |
| `validar_entrada(datos)` | `(entrada, None)` si es válida; `({}, mensaje)` si un campo no es número o está fuera de rango |

## Apéndice B · Parámetros del generador de datos

```bash
python -m calidad_suelo.datos.generador [opciones]
```

| Opción | Por defecto | Significado |
|---|---|---|
| `--n-registros` | 2000 | Número de lecturas (filas) |
| `--n-parcelas` | 12 | Número de parcelas (P01, P02...) |
| `--semilla` | 42 | Misma semilla → mismos datos |
| `--pct-nulos` | 0.03 | Proporción de nulos por sensor |
| `--pct-atipicos` | 0.01 | Proporción de valores imposibles por sensor |
| `--salida` | `datos/suelo_vinedo` | Ruta base (sin extensión) |
| `--formato` | `csv` | `csv`, `sqlite` o `ambos` |

## Apéndice C · Pistas para el bloque guiado de depuración (ábrelas solo si estás atascado)

<details>
<summary>Un error de sintaxis</summary>

Python indica la línea donde **se da cuenta** del problema, que no siempre es donde está la causa. Fíjate en la definición de las funciones de ese fichero.
</details>

<details>
<summary>Un error de fecha</summary>

Compara cómo están escritas las fechas en `datos/suelo_vinedo.csv` con el formato que espera `pd.to_datetime`.
</details>

<details>
<summary>Un KeyError</summary>

El error nombra la columna que no existe. ¿Dónde se define la lista de columnas? ¿Cómo se llama exactamente esa columna en el CSV (`df.columns.tolist()` en la consola de depuración)?
</details>

<details>
<summary>«inconsistent numbers of samples»</summary>

En la consola de depuración evalúa `X.shape` y `y.shape` justo antes de `train_test_split`. Después sube por la **pila de llamadas** hasta la función que construyó `X` e `y`: ¿qué hace con cada uno cuando hay valores nulos?
</details>

<details>
<summary>Pruebas que fallan por culpa del filtro de rangos (Parte E, diagnóstico)</summary>

Evalúa en la consola de depuración la condición booleana de la máscara con los datos de la prueba. ¿Puede un mismo número ser **a la vez** menor que 0 y mayor que 100? Verás que **muchas** pruebas fallan por esta única causa.
</details>

<details>
<summary>La prueba de «no fuga de datos» falla (Parte E, diagnóstico)</summary>

Piensa en **qué filas** ve el escalador cuando calcula su media. Compáralo con el TODO 8 del cuaderno.
</details>

<details>
<summary>Una división entre cero (Parte E, diagnóstico)</summary>

Lee el mensaje de la prueba y el docstring de `media`: ¿qué debería ocurrir con una lista vacía? Después lee el de `error_medio_por_parcela`: ¿qué debe devolver una parcela sin predicciones?
</details>

## Apéndice D · Problemas frecuentes

| Problema | Solución |
|---|---|
| `python` no se reconoce | En Linux/macOS prueba `python3`; en Windows usa `py` o reinstala marcando *Add to PATH* |
| PowerShell no deja activar `venv` | `Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned` |
| `uv` no se reconoce tras instalarlo | Cierra y abre la terminal; si persiste, usa `python -m uv` |
| VS Code no ve el entorno | `Ctrl+Shift+P` → *Python: Select Interpreter*; si no aparece, *Developer: Reload Window* |
| `ModuleNotFoundError: calidad_suelo` | Ejecuta desde la **raíz** y con `python -m ...`, o instala con `pip install -e .` |
| `pytest` usa otro Python | Usa `python -m pytest` |
| El depurador no se detiene | Comprueba la configuración de `launch.json` y el intérprete seleccionado |
| Las pruebas E2E no se ejecutan | Necesitan `-m e2e` y `python -m playwright install chromium` |
| `docker.errors.DockerException` | Docker no está en marcha; la variante PostgreSQL se salta sola |
| Git me pide identificarme | `git config user.name "Tu nombre"` y `git config user.email "tu@correo"` |
| Más ayuda sobre pruebas | Apartado 11 de `guias/guia_pruebas.md` |
