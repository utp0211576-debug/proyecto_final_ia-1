## Arquitectura y Estructura del Proyecto
El proyecto sigue una arquitectura modular con punto de acceso único
(main.py), validación estricta de datos mediante esquemas **Pydantic**
(models.py) y separación de la lógica matemática y de modelos en
"services.py":
proyecto_final_ia/
├── dataset_cardiaco_simulado.csv # Conjunto de datos clínicos para
entrenar el Árbol de Decisión
├── main.py # Punto de acceso único:
inicialización de FastAPI y endpoints
├── models.py # Esquemas Pydantic (Request /
Response) con validación de rangos
├── services.py # Lógica de negocio: Algoritmo
Genético, Árbol de Decisión y K-Means
├── requirements.txt # Dependencias del proyecto
├── .gitignore # Exclusión de entorno virtual
(venv/) y caché (__pycache__/)
└── README.md # Documentación técnica y guía
de uso
Instalación y Configuración
Sigue estos pasos para ejecutar el proyecto de manera local:
1. Clonar el repositorio
Si es estas en github clonalo desde el repositorio de este
Bash
git clone <Aqui pones el URL del repositorio Alita>
cd proyecto_final_ia
2. Crear y activar el entorno virtual
--En Windows (PowerShell):
PowerShell
python -m venv venv
.\venv\Scripts\activate
--En Mac / Linux:
Bash
python3 -m venv venv

source venv/bin/activate
3. Instalar dependencias
Bash
pip install -r requirements.txt
Ejecución del Servidor
Con el entorno virtual (venv) activo y ubicado en la carpeta raíz donde
se encuentra main.py, inicia el servidor con Uvicorn:
Bash
uvicorn main:app --reload
Documentación interactiva (Swagger UI): http://127.0.0.1:8000/docs
Documentación de Endpoints y Ejemplos de Prueba
Todas las peticiones reciben y devuelven datos exclusivamente en
formato application/json.
1. Algoritmo Genético (POST /genetico)
Reconstruye una cadena de texto objetivo mediante selección, cruce y
mutación genética.
Ejemplo JSON
{
"mensaje_oculto": "IA EVOLUTIVA 2026",
"tam_poblacion": 100,
"max_generaciones": 500,
"prob_cruce": 0.8,
"prob_mutacion": 0.05
}
Ejemplo con cURL:
curl -X POST "[http://127.0.0.1:8000/genetico](http://127.0.0.1:8000/
genetico)" \
-H "Content-Type: application/json" \
-d "{\"mensaje_oculto\": \"IA EVOLUTIVA 2026\", \"tam_poblacion\":
100, \"max_generaciones\": 500, \"prob_cruce\": 0.8, \"prob_mutacion\":
0.05}"
2. Aprendizaje Supervisado - Árbol de Decisión (POST /arbol_decision)
Evalúa los parámetros clínicos de un paciente utilizando un
clasificador de Árbol de Decisión (criterion='entropy', max_depth=3)
entrenado con datos cardiovasculares para predecir el riesgo de
cardiopatía.
Ejemplo JSON

{
"edad": 55,
"presion_sistolica": 145,
"colesterol": 240,
"frecuencia_max": 130,
"angina_ejercicio": 1
}
Ejemplo cURL
curl -X POST "[http://127.0.0.1:8000/arbol_decision](http://
127.0.0.1:8000/arbol_decision)" \
-H "Content-Type: application/json" \
-d "{\"edad\": 55, \"presion_sistolica\": 145, \"colesterol\": 240,
\"frecuencia_max\": 130, \"angina_ejercicio\": 1}"
3. Aprendizaje No Supervisado - Clustering K-Means (POST /
cluster)Agrupa una matriz dinámica de muestras numéricas sin etiquetar
en $K$ clústeres, devolviendo los centroides finales, las etiquetas
asignadas y la inercia total (WCSS).
Ejmplo JSON:
{
"k_clusters": 3,
"max_iteraciones": 100,
"datos": [
[10.2, 12.5],
[11.0, 10.8],
[9.8, 11.9],
[50.1, 52.3],
[52.0, 49.8],
[48.9, 51.0],
[90.5, 15.2],
[88.7, 14.0],
[91.2, 16.5]
]
}
Ejemplo cURL:
curl -X POST "[http://127.0.0.1:8000/cluster](http://127.0.0.1:8000/
cluster)" \
-H "Content-Type: application/json" \
-d "{\"k_clusters\": 3, \"max_iteraciones\": 100, \"datos\": [[10.2,
12.5], [11.0, 10.8], [9.8, 11.9], [50.1, 52.3], [52.0, 49.8], [48.9,
51.0], [90.5, 15.2], [88.7, 14.0], [91.2, 16.5]]}"
**Nota para Windows PowerShell:** Si ejecutas las pruebas desde
PowerShell, sustituye `curl` por `curl.exe --%` (como se muestra en los

bloques de PowerShell) para evitar que la consola modifique las
comillas internas del JSON.
