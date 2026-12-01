# Rúbrica · Práctica integradora UD3

**Total: 10 puntos.** Se valora que el trabajo funcione **y** que el alumnado lo entienda y lo explique (en el informe y en el PDF).

| Bloque | Pts | Excelente (100 %) | Adecuado (60-70 %) | Insuficiente (< 40 %) |
|---|---:|---|---|---|
| **A · Cuaderno en Colab** | 0,5 | 10 TODOs correctos; evidencias A1-A2; conclusión razonada sobre CPU/GPU/`n_jobs` | Completo con errores menores o respuestas superficiales | Incompleto o sin evidencias |
| **B · Entornos** | 1,0 | `venv` **y** `uv` con evidencias; dependencia declarada en todos los ficheros; lock generados; comparativa razonada con tiempos | Ambos entornos, pero falta una evidencia o la comparativa es superficial | Un solo entorno o dependencia sin declarar |
| **C · Depuración** | 1,5 | Errores sembrados con causa correcta y un commit cada uno; **cuatro ejercicios avanzados** con condiciones bien escritas (iteración, valor en dict/lista, longitud/estado, excepción/logpoint), capturas C1-C8 y reflexión | Mayoría resuelta; condiciones correctas pero respuestas poco precisas | Sin uso real del depurador o sin resolver |
| **D · Imágenes (Pillow)** | 0,5 | Las tres funciones correctas, mosaico y rasgos generados, análisis con 4 respuestas razonadas | Funciones correctas, análisis superficial | Funciones sin implementar |
| **E · Pruebas** | 3,0 | Plan diseñado **antes**; **mínimos de la guía cumplidos** en los 7 tipos unitarios, integración, Testcontainers, E2E y **BDD completo (`.feature` + `.py`)**; cobertura ≥ 80 %; mutación con dos errores; diagnóstico por **causa raíz**; explica la utilidad de cada tipo | Mínimos cumplidos en la mayoría de tipos; pruebas correctas pero poco variadas o con poca explicación | Faltan tipos enteros, suite con fallos o BDD sin su `.feature`/`.py` |
| **F · Documentación** | 0,5 | Docstrings completos y coherentes; doctests; README completo con Mermaid y ejemplos que funcionan | Huecos o ejemplos sin comprobar | Sin docstrings o README sin completar |
| **G · Empaquetado y SemVer** | 1,0 | Wheel construido e **instalado desde otro directorio**; 10 cambios bien clasificados y justificados; `v0.1.1` y `v0.2.0` con ciclo completo; instalación desde etiqueta y Release | Versiones publicadas pero clasificación o justificación pobre | Sin versiones nuevas o sin instalación verificada |
| **H · Git, informes y PDF** | 2,0 | **≥ 8 PR** fusionados y ≥ 25 commits descriptivos; etiquetas; `informes/` versionados; **PDF** claro, con capturas legibles y explicadas, informes incorporados y explicaciones propias | Flujo correcto con mensajes mejorables; PDF correcto pero con poca explicación | Todo en `main`, informes ausentes o PDF solo con capturas |

## Penalizaciones

- Subir `venv/`, `.venv/`, datos, `dist/` o `resultados/`: **−0,5**.
- Falta del PDF: **−1,0** (se puede recuperar entregándolo).
- Informe o PDF copiado: **0** en el bloque.
- Resultados que no usen `2000` registros y semilla `42` sin justificarlo: se pide rehacer.
- Hacer pasar una prueba cambiando su expectativa (o con `--snapshot-update`) **sin justificarlo**: no cuenta como corrección.

## Cómo se califica «entender»

En cualquier bloque, una tabla rellenada **sin la causa explicada** (por qué ocurría el error, por qué falla la prueba, por qué se elige ese tipo de prueba) no supera el 60 % de la puntuación del bloque.

## Nota sobre las partes que requieren infraestructura

- **Testcontainers** necesita Docker y **E2E** necesita un navegador instalado. Si un equipo no puede ejecutarlos, se valora **el código de las pruebas** y el informe razonado de por qué se saltan; no se penaliza la imposibilidad técnica, sí la falta de las pruebas.
