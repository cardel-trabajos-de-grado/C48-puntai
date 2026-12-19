# UnitEval 🔬
**Evaluador automático de pruebas unitarias Python con IA**

Aplicación web local que detecta, ejecuta y analiza pruebas unitarias con un modelo de lenguaje: Laguna, Claude o GPT-4o.

| Dato | Detalle |
|---|---|
| Trabajo de grado | Desarrollo de una aplicación web local para la evaluación automática de efectividad de pruebas unitarias a través de inteligencia artificial generativa para la educación de los estudiantes de programación |
| Autor | Juan David Valencia Montalvo |
| Director | Carlos Andrés Delgado Saavedra |
| Universidad y programa | Universidad del Valle, sede Tuluá. Ingeniería de Sistemas |
| Año | 2026 |
| Repositorios del trabajo | [C48-puntai](https://github.com/cardel-trabajos-de-grado/C48-puntai): código de UnitEval y proyecto de ejemplo |
| Repositorio original | [juancursed/puntai](https://github.com/juancursed/puntai) |
| Versión en línea | https://cardel-trabajos-de-grado.github.io/C48-puntai-web/ |

---

## De qué trata

Una cobertura de código alta no garantiza que las pruebas detecten fallos. El trabajo desarrolla una aplicación web local que evalúa pruebas unitarias y sirve de apoyo a estudiantes de programación en Python.

UnitEval ejecuta las pruebas de un proyecto con pytest, mide la cobertura de líneas y ramas, y pide a un modelo de lenguaje un análisis de cada prueba con una nota de 1 a 5. La ejecución dice si una prueba falla. El modelo explica sus debilidades.

---

## Cómo funciona

1. **Escáner.** Recorre el proyecto y extrae, con el árbol sintáctico (AST), las funciones `test_*` de los archivos `test_*.py` y `*_test.py`.
2. **Ejecución.** Corre pytest con un límite de 120 segundos y recoge los resultados y la cobertura.
3. **Código evaluado.** Localiza las funciones que ejercita cada prueba, incluso a través de fixtures y llamadas indirectas.
4. **Análisis.** Envía al modelo ese código y la prueba. El modelo revisa cobertura, inestabilidad y adecuación, y cierra con una nota.
5. **Reporte.** Muestra la nota, el resumen, los pasos y las recomendaciones, y guarda el reporte para consultarlo después.

---

## Requisitos

- Python 3.10+
- pip
- Una clave de API de Anthropic, de OpenAI o de un proveedor de Laguna (Poolside, NVIDIA NIM u OpenRouter)

---

## Instalación

Los pasos de instalación y uso salen del código y no se volvieron a probar.

```bash
# 1. Clona o descarga el proyecto
cd C48-puntai

# 2. (Opcional pero recomendado) Crea un entorno virtual
python -m venv .venv
source .venv/bin/activate        # Linux/Mac
.venv\Scripts\activate           # Windows

# 3. Instala dependencias
pip install -r requirements.txt
```

---

## Uso

```bash
python main.py          # o bien: python -m uniteval
```

Abre el navegador en: **http://localhost:6060** (puedes cambiar el puerto con la variable `UNITEVAL_PORT`).

Para correr las pruebas de UnitEval:

```bash
python -m pytest
```

---

## Configuración

1. Ve a la pestaña **Configuración** en la interfaz
2. Ingresa la ruta a tu proyecto Python
3. Agrega tu API Key desde Configuración, o defínela en `.env` (ver `.env.example`)
4. Guarda la configuración

---

## Flujo de uso

```
1. Escanear proyecto  →  Detecta archivos test_*.py con AST
2. Ejecutar pruebas   →  Corre pytest, captura resultados y mide la cobertura (líneas y ramas)
3. Evaluar con IA     →  Envía cada prueba al modelo elegido
4. Ver análisis       →  Calidad, sugerencias, casos no cubiertos
```

---

## Despliegue en Vercel (demo en línea)

La app se despliega como demo de solo lectura que evalúa el proyecto de ejemplo
`Proyecto_test/proyecto_test_tg` incluido en el repositorio.

1. En [vercel.com](https://vercel.com): **Add New → Project** e importa este repositorio.
   Vercel detecta FastAPI y usa el punto de entrada `uniteval.app:app` (definido en `pyproject.toml`).
2. En **Settings → Environment Variables** agrega la API key del modelo que usarás
   (`ANTHROPIC_API_KEY`, `OPENAI_API_KEY` o `LAGUNA_API_KEY`). Nunca la subas al repositorio.
3. Pulsa **Deploy**. Cada `git push` a `main` vuelve a desplegar.

Cuando corre en Vercel (variable `VERCEL` definida):

- Solo se puede escanear, ejecutar y evaluar el proyecto de ejemplo.
- La configuración es de solo lectura; el modelo por defecto es el primero con clave configurada.
- Los reportes se guardan en `/tmp` y se pierden cuando Vercel recicla la instancia.

> Pon un límite de gasto en tu proveedor de IA: cada visitante usa tu API key.

---

## Estructura del proyecto

```
C48-puntai/
├── main.py                    # Punto de entrada (python main.py)
├── pyproject.toml             # Metadatos y configuración de pytest
├── requirements.txt
├── config.json                # Generado al guardar la configuración
├── uniteval/                  # Paquete de la aplicación
│   ├── __main__.py            # Arranque del servidor (python -m uniteval)
│   ├── app.py                 # Construye la app FastAPI
│   ├── routes.py              # Endpoints /api/...
│   ├── schemas.py             # Modelos de entrada (Pydantic)
│   ├── config.py              # Rutas, config.json y API keys (.env)
│   ├── reports.py             # Guarda y lee reportes en reports/
│   ├── core/
│   │   ├── scanner.py         # Detecta pruebas con AST (sin ejecutar código)
│   │   ├── runner.py          # Ejecuta pytest y parsea resultados
│   │   ├── coverage_report.py # Cobertura de líneas y ramas (pytest-cov)
│   │   └── source_resolver.py # Localiza el código que ejercita cada prueba
│   └── ai/
│       ├── client.py          # analyze_test: elige el proveedor
│       ├── providers.py       # Llamadas HTTP a Claude, OpenAI y Laguna
│       ├── parser.py          # Convierte la respuesta en análisis estructurado
│       ├── prompts.py         # Carga y rellena los prompts
│       └── prompts/
│           ├── system.md      # Prompt de sistema (rol, 4 pasos, few-shot)
│           └── user.md        # Plantilla con el código fuente y la prueba
├── frontend/
│   ├── templates/index.html   # Estructura de la interfaz
│   └── static/
│       ├── css/styles.css     # Estilos (tema claro y oscuro)
│       └── js/app.js          # Lógica de la interfaz
├── tests/                     # Pruebas de UnitEval, una por módulo
└── Proyecto_test/             # Proyecto de ejemplo a evaluar
```

---

## API REST (endpoints)

| Método | Ruta | Descripción |
|--------|------|-------------|
| GET | `/api/config` | Obtiene configuración actual |
| POST | `/api/config` | Guarda configuración |
| POST | `/api/scan` | Escanea el proyecto en busca de pruebas |
| POST | `/api/run` | Ejecuta pytest en el proyecto |
| POST | `/api/analyze` | Analiza una prueba con IA |
| GET | `/api/diagnostics` | Muestra datos del entorno de ejecución |
| GET | `/api/diagnostics/run` | Ejecuta el diagnóstico de pytest |
| GET | `/api/reports` | Lista los reportes guardados |
| POST | `/api/reports` | Guarda un reporte |
| GET | `/api/reports/{report_id}` | Obtiene un reporte |

---

## Modelos soportados

- **Claude Sonnet 4** (Anthropic), recomendado
- **GPT-4o** (OpenAI)
- **Laguna 2.1** (Poolside), a través de Poolside, NVIDIA NIM u OpenRouter, según la clave

La evaluación del documento se hizo con Laguna.

---

## Resultados

Estas cifras son del documento del trabajo.

**Elección del modelo.** Entre cuatro modelos de acceso gratuito probados con 37 casos, Laguna S 2.1 obtuvo el mayor coeficiente Kappa (0,549). Después la aplicación pasó a Laguna XS 2.1.

**Verificación de Laguna XS 2.1.** Se evaluaron 30 casos adicionales, tres veces cada uno:

- Todas las pruebas sólidas recibieron 4 o 5, y todas las débiles, 3 o menos.
- El modelo detectó entre 6 y 9 de las 12 pruebas que fallan.
- La nota cambió entre corridas en 12 de los 30 casos.

**Evaluación con 18 estudiantes.** La facilidad de uso obtuvo 4,80 sobre 5. En la medición técnica, aparte, falló 1 de 184 solicitudes (0,54 %).

El autor concluye que la ejecución debe determinar si una prueba es válida, y que el modelo sirve para explicar los resultados y señalar debilidades.

---

## Limitaciones

- La nota puede variar entre evaluaciones de una misma prueba.
- Cuando la aplicación localiza el código evaluado, el modelo recibe ese código y la prueba, sin el resultado de pytest.
- La evaluación con estudiantes usó una encuesta, sin grupo de comparación. No permite afirmar que la herramienta mejore el aprendizaje.
- El código evaluado se envía al proveedor del modelo. La interfaz carga además Microsoft Clarity, que registra la navegación.

---

## Próximas funcionalidades (roadmap)

- [ ] Exportar reporte PDF
- [x] Historial de reportes guardados
- [ ] Sugerencias automáticas de pruebas faltantes
- [ ] Soporte para clases de prueba (`TestCase`)

---

## Licencia

El repositorio no declara licencia.
