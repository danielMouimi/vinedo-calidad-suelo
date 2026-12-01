# Informe de la práctica UD3 · Calidad del suelo en viñedos

> ✏️ **Plantilla.** Complétala y guárdala como `docs/informe.md`; el PDF final se genera a partir de ella (ver `guias/guia_informe_pdf.md`). Sustituye los textos entre `[corchetes]`. Las capturas van en `docs/capturas/` y se enlazan así: `![A1 · Entorno de Colab](capturas/A1_entorno_colab.png)`. **Comenta con tus palabras**: una tabla o una captura sin explicación no cuenta.
> ⚠️ Evita emojis y símbolos raros si vas a usar el script `md_a_pdf.py`.

**Autor:** `[Nombre y apellidos]` · **Repositorio:** `[URL]` · **Versión final:** `[v0.2.0]` · **Fecha:** `[dd/mm/aaaa]`

## 1. Entorno de ejecución

| Dato | venv + pip | uv |
|---|---|---|
| Sistema operativo | [ ] | [ ] |
| Versión de Python | [ ] | [ ] |
| pandas · numpy · scikit-learn | [ ] | [ ] |
| matplotlib · seaborn · pillow | [ ] | [ ] |
| pytest · pytest-cov · pytest-bdd | [ ] | [ ] |

Versiones en Colab: `[...]`. ¿Coinciden con las locales? ¿Por qué importa? `[tu respuesta]`

## 2. Parte A · Prototipo en Colab

| Modelo | MAE | RMSE | R² |
|---|---|---|---|
| Media (referencia) | [ ] | [ ] | [ ] |
| Ridge | [ ] | [ ] | [ ] |
| Bosque aleatorio | [ ] | [ ] | [ ] |

| Entorno | Núcleos | GPU | `n_jobs=1` (s) | `n_jobs=-1` (s) |
|---|---|---|---|---|
| Colab · CPU | [ ] | no | [ ] | [ ] |
| Colab · GPU | [ ] | [modelo] | [ ] | [ ] |

![A1](capturas/A1_...png) ![A2](capturas/A2_...png)

**Conclusiones:** ¿se acelera scikit-learn con la GPU? ¿Y con más núcleos? ¿Por qué rinde peor Ridge? ¿Es lineal la relación humedad–índice? Respuestas a las preguntas de diagnóstico del cuaderno: `[...]`

## 3. Parte B · Entornos aislados

![B1](capturas/B1_...png) ![B2](capturas/B2_...png) ![B3](capturas/B3_...png) ![B4](capturas/B4_...png) ![B5](capturas/B5_...png)

Qué falló y cómo lo corregí (pip y uv): `[...]`

| Aspecto | venv + pip | uv |
|---|---|---|
| Comandos para crear el entorno e instalar | [ ] | [ ] |
| Fichero de dependencias | [ ] | [ ] |
| Fichero de versiones exactas («lock») | [ ] | [ ] |
| Comando para añadir una librería | [ ] | [ ] |
| Tiempo de instalación desde cero (s) | [ ] | [ ] |
| Ventajas e inconvenientes que he notado | [ ] | [ ] |

## 4. Parte C · Depuración

### 4.1 Errores sembrados

| Nº | Mensaje / síntoma | Tipo | Archivo:línea | Causa | Corrección | Commit |
|---|---|---|---|---|---|---|
| 1 | [ ] | [ ] | [ ] | [ ] | [ ] | `[hash]` |
| … | | | | | | |

**El error «engañoso»** (el traceback no señalaba la causa): ¿cuál fue y cómo lo localicé con la pila de llamadas? `[...]`

![C1](capturas/C1_...png) ![C2](capturas/C2_...png) ![C3](capturas/C3_...png)

### 4.2 Depurador avanzado

| Ejercicio | Técnica usada | Condición o configuración | Qué observé (respuestas) | Captura |
|---|---|---|---|---|
| 1 · iteración | Expression / Hit Count | `[i == 50]` · `[== ?]` | `acumulado` = [ ] · lectura [ ] · primera `i` con `acumulado > 1000`: [ ] | C4, C5 |
| 1 · paso a paso | Step Into/Out | — | Marcos de la pila en `_redondear`: [ ] · Set Value: total final [ ] | C4 |
| 2 · valor en dict/lista | Expression | `[...]` | Primera lectura de P03 con humedad < 16: [ ] · error: [ ] | C6 |
| 3 · longitud/estado | Expression / Hit Count | `[...]` | Hit Count para la 2.ª llamada: [ ] · error: [ ] | C7 |
| 4 · excepciones | Raised Exceptions · Logpoint | `[...]` | Ids de las filas rotas: [ ] | C8 |

Reflexión: ¿cuándo uso un punto de parada condicional, un Hit Count y un logpoint? `[...]` ¿Qué tienen en común los errores de los ejercicios 2 y 3 (objetos compartidos)? `[...]`

![C4](capturas/C4_...png) ![C5](capturas/C5_...png) ![C6](capturas/C6_...png) ![C7](capturas/C7_...png) ![C8](capturas/C8_...png)

## 5. Parte D · Imágenes con Pillow

![D1](capturas/D1_mosaico.png)

| Pregunta | Mi respuesta |
|---|---|
| Correlación de `brillo` con `humedad_pct` y con `materia_organica_pct`; ¿por qué ese signo? | [ ] |
| PNG frente a JPG: tamaño medio en disco y diferencia de brillo | [ ] |
| ¿Por qué `with Image.open` y `.convert`? | [ ] |
| ¿Por qué un tamaño común y qué le pasa a la proporción? | [ ] |

## 6. Parte E · Pruebas

### 6.1 Plan de pruebas (diseñado **antes** de programarlo)

| Función | Tipo de caso | Entrada | Resultado esperado | Prueba / escenario BDD | Resultado |
|---|---|---|---|---|---|
| [ ] | Normal | [ ] | [ ] | `[...]` | OK / FALLA |
| [ ] | Límite | [ ] | [ ] | `[...]` | OK / FALLA |
| [ ] | Error | [ ] | [ ] | `[...]` | OK / FALLA |
| … (mínimo 9 filas, 3 funciones) | | | | | |

### 6.2 Diagnóstico de las pruebas fallidas

| Prueba | Esperado | Obtenido | **Causa raíz** | Corrección (¿código o prueba?) |
|---|---|---|---|---|
| [ ] | [ ] | [ ] | [ ] | [ ] |

¿Cuántas causas raíz distintas había y cuántas pruebas fallaban? ¿Por qué corregir una causa arregla varias pruebas? `[...]`

![E1](capturas/E1_...png)

### 6.3 Tipos de prueba realizados

| Tipo | Herramienta | Pruebas que he escrito (ids) | Qué aporta / cuándo lo usaría | Dificultad |
|---|---|---|---|---|
| Estándar | pytest | [EST-..] | [ ] | [ ] |
| Parametrizada | parametrize | [PAR-..] | [ ] | [ ] |
| Con mocks | unittest.mock | [MOC-..] | [ ] | [ ] |
| De excepciones | pytest.raises | [EXC-..] | [ ] | [ ] |
| Por propiedades | hypothesis | [PRO-..] | [ ] | [ ] |
| Snapshot | syrupy | [SNA-..] | [ ] | [ ] |
| Doctests | doctest | [DOC-..] | [ ] | [ ] |
| Integración | fixtures | [INT-..] | [ ] | [ ] |
| Integración con BD real | Testcontainers | [TC-..] | [ ] | [ ] |
| Casos de prueba | pytest-bdd | [BDD-..] | [ ] | [ ] |
| Funcional / E2E | Playwright | [E2E-..] | [ ] | [ ] |

**Mocks:** explica con tus palabras la regla «se parchea donde se usa, no donde se define». `[...]`
**Propiedades:** ¿qué propiedad escribiste y qué caso raro podría encontrar hypothesis que a ti no se te ocurriría? `[...]`
**Snapshot:** ¿por qué no se debe hacer snapshot de datos aleatorios? `[...]`
**Testcontainers:** ¿qué aporta una base de datos real frente a SQLite? ¿Se ejecutó PostgreSQL o se saltó? ¿Por qué? `[...]`

### 6.4 BDD

Pega aquí el `.feature` completo de tu funcionalidad y explica cómo se enlaza con tu plan de pruebas:

```gherkin
[contenido de tu .feature]
```

![E5](capturas/E5_...png)

### 6.5 Resultados e informes

| Métrica | Valor |
|---|---|
| Pruebas ejecutadas / superadas / fallidas / saltadas | [ ] / [ ] / [ ] / [ ] |
| Cobertura total (líneas · ramas) | [ ] % · [ ] % |
| Tiempo total | [ ] s |

**Resumen generado por `scripts/resumen_informes.py`:**

```text
[pega aquí la salida]
```

![E2](capturas/E2_...png) ![E3](capturas/E3_pytest_html.png) ![E8](capturas/E8_cobertura.png) ![E6](capturas/E6_integracion.png) ![E7](capturas/E7_e2e.png)

**Líneas sin cubrir y por qué:** `[...]`

### 6.6 Prueba de mutación manual

| Error intencionado (archivo y cambio) | Pruebas que lo detectaron (y tipo) | Cómo lo revertí |
|---|---|---|
| [ ] | [ ] | `git restore ...` |
| [ ] | [ ] | `git restore ...` |

![E9](capturas/E9_...png)

### 6.7 Mismas pruebas, dos entornos

| | venv + pip | uv |
|---|---|---|
| Pruebas superadas | [ ] | [ ] |
| pandas / scikit-learn | [ ] | [ ] |

¿Hay diferencias? ¿Por qué podrían aparecer? `[...]`

## 7. Parte F · Documentación

- Docstrings completados: `[funciones]` (estilo Google). Salida de `comprobar_docstrings.py`: `[pegar]`
- ¿A quién va dirigida la guía de desarrollador? ¿Qué le faltaría a un manual de usuario o a una guía de administrador? `[...]`

![F1](capturas/F1_...png) ![F2](capturas/F2_...png)

## 8. Parte G · Empaquetado y distribución

![G1](capturas/G1_...png) ![G2](capturas/G2_...png) ![G3](capturas/G3_...png)

| Pregunta | Respuesta |
|---|---|
| ¿Qué hay (y qué no) dentro del wheel? ¿Por qué? | [ ] |
| Wheel frente a sdist | [ ] |
| ¿Por qué hay que probar la instalación desde otro directorio? | [ ] |

**Clasificación SemVer** (partiendo de `1.2.3`):

| N.º | Cambio | Versión | Justificación |
|---:|---|---|---|
| 1 | Errata en el mensaje de `media` | [ ] | [ ] |
| 2 | Nuevo método `parcelas()` | [ ] | [ ] |
| 3 | `evaluar` → `evaluar_modelo` sin alias | [ ] | [ ] |
| 4 | Parámetro opcional `semilla` en `guardar_muestras` | [ ] | [ ] |
| 5 | `NaN` → `None` en `error_medio_por_parcela` | [ ] | [ ] |
| 6 | Optimización sin cambio de resultados | [ ] | [ ] |
| 7 | Se elimina el soporte de Python 3.10 | [ ] | [ ] |
| 8 | Nuevo tipo de modelo `"gradiente"` | [ ] | [ ] |
| 9 | Validación del tamaño en `generar_imagen_muestra` | [ ] | [ ] |
| 10 | `pandas>=2.3` sin cambios de API | [ ] | [ ] |

**Versiones publicadas:**

| Versión | Cambio | PR | Etiqueta | Wheel |
|---|---|---|---|---|
| v0.1.0 | Primera versión funcional | [ ] | sí | `calidad_suelo-0.1.0-py3-none-any.whl` |
| v0.1.1 | [ ] | [ ] | [ ] | [ ] |
| v0.2.0 | [ ] | [ ] | [ ] | [ ] |

![G4](capturas/G4_...png) ![G5](capturas/G5_...png) ![G6](capturas/G6_...png)

**Preguntas:** ¿por qué una versión publicada es inmutable? ¿Qué ventaja tiene instalar desde una etiqueta frente a `main`? ¿Cómo evitarías romper a quien dependa de ti al renombrar una función? `[...]`

## 9. Parte H · Git

```text
[Pega aquí la salida de: git log --oneline --graph --all]
```

| Dato | Valor |
|---|---|
| Nº de commits | [ ] |
| Pull Requests fusionados | [ ] |
| Etiquetas | v0.1.0 · v0.1.1 · v0.2.0 |

![H1](capturas/H1_...png) ![H2](capturas/H2_...png)

## 10. Conclusiones

- Lo que más me ha costado de cada fase (depuración, imágenes, pruebas, documentación, empaquetado, Git): `[...]`
- ¿Qué tipo de prueba me ha parecido más útil y por qué? ¿Cuál menos? `[...]`
- ¿Qué haría diferente? `[...]`
