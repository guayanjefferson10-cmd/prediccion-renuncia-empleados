# Predicción de renuncia de empleados

Tarea complementaria de Aprendizaje Supervisado · Base de Conocimiento · Ingeniería de Software, ESPOCH
Autor: Bryan Jefferson Guayan Pandashina · Docente: Ing. Isaac Torres

Predice si un empleado renunciará en los próximos 6 meses. Usa un dataset propio de 1 200 empleados simulados con reglas de coherencia y compara Regresión Logística, Random Forest y Gradient Boosting.

## Cómo ejecutarlo

**Google Colab:** abrir `prediccion_renuncia.ipynb` y elegir *Entorno de ejecución → Ejecutar todo*. No hay que subir archivos: el notebook genera el dataset.

**En la computadora** (Python 3.11 o superior):

```bash
python3 -m venv .venv
source .venv/bin/activate        # En Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook prediccion_renuncia.ipynb
```

La ejecución completa tarda uno o dos minutos. La versión de scikit-learn está fijada porque Random Forest da cifras distintas entre versiones.

## Contenido

| Ruta | Descripción |
|---|---|
| `prediccion_renuncia.ipynb` | Dataset, EDA, modelos, validación cruzada y optimización |
| `data/empleados.csv` | Dataset generado |
| `data/*.csv` | Tablas de resultados |
| `figuras/` | Gráficos usados en el informe |

## Resultados en el conjunto de prueba (240 empleados)

| Modelo | Accuracy | Precisión | Recall | F1 | AUC-ROC |
|---|---|---|---|---|---|
| Regresión Logística | 0,746 | 0,435 | 0,740 | 0,548 | 0,825 |
| Random Forest | 0,796 | 0,510 | 0,500 | 0,505 | 0,803 |
| Gradient Boosting | 0,796 | 0,508 | 0,620 | 0,559 | 0,819 |
| Random Forest optimizado (umbral 0,50) | 0,800 | 0,518 | 0,580 | 0,547 | 0,849 |
| **Random Forest optimizado (umbral 0,38)** | 0,742 | 0,432 | 0,760 | 0,551 | 0,849 |

Los datos son simulados: los resultados muestran el método, no el comportamiento de una empresa real.
