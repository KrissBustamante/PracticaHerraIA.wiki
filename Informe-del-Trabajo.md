# Proyecto: Predicción de Diabetes con MLflow y Flask

Bienvenidos. Este proyecto muestra cómo se puede usar un modelo de inteligencia artificial para predecir la probabilidad de que una persona tenga diabetes, partiendo de un archivo de datos público y usando herramientas que permiten gestionar y desplegar el modelo como un servicio web.


## Archivo de datos

Se utilizó un archivo de datos libre llamado `diabetes.csv`, que contiene información sobre personas y ciertos valores médicos relacionados con la diabetes.  
Este archivo se encuentra en la carpeta `/data` del proyecto.


## Entrenamiento y registro del modelo

El modelo fue entrenado usando los datos mencionados y se registró el proceso con la herramienta MLflow.  
Esta herramienta permite guardar los experimentos, métricas y el modelo generado para consultarlos después de manera sencilla.


## Visualización y gestión con MLflow

MLflow se usó para ver y comparar los resultados de cada intento de entrenamiento del modelo. Se puede acceder al panel visual desde el navegador para ver los experimentos realizados, los resultados y descargar el modelo si se necesita.


## Despliegue del modelo con Flask

Después de entrenar el modelo, se creó una aplicación web sencilla usando Flask.  
Esta aplicación permite que, al enviarle ciertos datos médicos, responda con una predicción sobre si la persona tiene diabetes o no.

El servicio funciona en la dirección `http://127.0.0.1:5000/predict` y acepta solicitudes en formato JSON.

