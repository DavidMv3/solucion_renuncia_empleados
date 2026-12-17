# Predicción de Renuncia de Empleados (Aprendizaje Supervisado)

**Asignatura:** Base de Conocimiento — Ingeniería de Software (7mo Semestre)  
**Institución:** Escuela Superior Politécnica de Chimborazo (ESPOCH)  
**Autor:** Jaime David Morales Quingatuña  

## Descripción del proyecto
Este proyecto implementa un flujo completo de clasificación supervisada para predecir si un empleado renunciará en los próximos 6 meses (`renuncia = 1`) o permanecerá en la empresa (`renuncia = 0`), a partir de un dataset sintético coherente de **1,000 empleados** y 10 variables laborales.

## Estructura del repositorio
- `solucion_renuncia_empleados.ipynb` — Notebook principal con EDA, preprocesamiento, entrenamiento, evaluación y optimización.
- `dataset_empleados.csv` — Dataset original simulado (1,000 registros, 11 columnas, sin nulos ni duplicados).
- `requirements.txt` — Dependencias necesarias para ejecutar el notebook.
- `*.png` — Gráficos generados (heatmap, distribución objetivo, boxplots, curva ROC, matrices de confusión y feature importance).

## Resultados principales (conjunto de prueba, 20%)
| Modelo | Accuracy | Precisión | Recall | F1-Score | AUC-ROC |
|---|---:|---:|---:|---:|---:|
| Regresión Logística (base, `class_weight='balanced'`) | 0.7150 | 0.2239 | 0.7500 | 0.3448 | 0.8308 |
| Random Forest (`class_weight='balanced'`) | 0.8900 | 0.0000 | 0.0000 | 0.0000 | 0.7368 |
| Gradient Boosting | 0.9000 | 0.5000 | 0.3500 | 0.4118 | 0.7756 |

- El dataset presenta un desbalance de clases (**90% se quedó / 10% renunció**), por lo que se utilizó división estratificada (`stratify=y`) y se priorizaron métricas como **Recall**, **F1-Score** y **AUC-ROC**.
- La optimización del mejor modelo (Regresión Logística) mediante `StratifiedKFold (k=5)` y `GridSearchCV` obtuvo una media de **F1 = 0.3220 ± 0.0510** en CV base y mejores hiperparámetros `{'C': 10, 'penalty': 'l1', 'solver': 'liblinear'}`.

## Cómo ejecutarlo
### Opción 1: Local (Jupyter Notebook / VS Code)
```bash
git clone https://github.com/DavidMv3/solucion_renuncia_empleados.git
cd solucion_renuncia_empleados
pip install -r requirements.txt
jupyter notebook solucion_renuncia_empleados.ipynb

## Video demostrativo
- **Enlace al video:** https://drive.google.com/drive/folders/1KxcT_-Ha-LmdfhK152Cv31iynOwfnsLL?usp=sharing

