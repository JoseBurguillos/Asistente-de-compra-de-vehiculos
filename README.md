# 🚗 MotorWise: asistente de compra de vehículos (en desarrollo)

Asistente que ayudará a comprar un coche de segunda mano en España estimando si su **precio es justo** con un modelo de **machine learning** entrenado con anuncios reales.

> 🚧 **Proyecto en desarrollo.** Ya están hechas la limpieza de datos y el primer modelo de predicción de precios. La API y la web están empezadas.

## Estado actual

- ✅ **Limpieza de datos** (`backend/ML/clean_data.py`): parte de un dataset europeo de coches de segunda mano, se queda con los anuncios de **España** y elimina precios y kilometrajes poco realistas (precio entre 3.000 € y 250.000 €, kilometraje entre 0 y 500.000 km). Guarda el resultado en Parquet.
- ✅ **Modelo de precio** (`backend/ML/inspect_data.py`): **Random Forest** de scikit-learn con año, kilómetros, potencia, marca, modelo, combustible, cambio y carrocería. One-hot encoding en un Pipeline, división 80/20 y evaluación con MAE, RMSE y R², comparando entrenamiento y prueba para detectar sobreajuste.
- 🛠️ **API** (`backend/app/main.py`): FastAPI con un endpoint de salud; falta exponer la predicción.
- 🛠️ **Frontend**: proyecto Angular creado; falta la interfaz.

## Arquitectura prevista

```
Web (Angular)  ──►  API (FastAPI)  ──►  modelo de precio (scikit-learn)
```

## Tecnologías

`Python` `pandas` `NumPy` `scikit-learn` `FastAPI` `Angular` `Parquet`

## Próximos pasos

1. Endpoint `/api/predict` que reciba los datos de un coche y devuelva el precio estimado.
2. Formulario en Angular que indique si el precio de un anuncio está por encima o por debajo del estimado.
3. Guardar el modelo entrenado para no reentrenarlo en cada arranque.
