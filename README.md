# Proyecto Parámetros Clustering KMeans 

## Descripción  
Este proyecto es una extensión de mi proyecto anterior: [Proyecto Clustering Students](https://github.com/juanmacbet/proyecto-clustering-students), en el que entrenábamos un modelo de clustering para segmentar en grupos a 2000 estudiantes según sus hábitos de estudio y posteriormente analizábamos los resultados. En dicho proyecto usamos KMeans, uno de los modelos más utilizados dentro del clustering, pero no indagamos demasiado en los parámetros ajustables del modelo ni en los diferentes resultados que puede provocar cambiar alguno de ellos. En este proyecto, justamente, exploraremos los diferentes parámetros ajustables de KMeans.

---

## Estructura del Repositorio  
- data/ → contiene la información necesaria para entender el dataset y cómo utilizarlo
- notebooks/ → notebook .ipynb y script .py con el código
- images/ → imágenes de análisis hechos en el notebook
- requirements.txt → librerías necesarias para ejecutar el proyecto
- README.md → documentación principal
- LICENSE → licencia

---

## Instalación y Uso  
1. Clonar este repositorio:
   
    *git clone https://github.com/juanmacbet/proyecto-parametros-clustering-kmeans.git*
3. Entrar en la carpeta del proyecto
4. Instalar las dependencias:
   
    *pip install -r requirements.txt*
6. Ejecutar el proyecto (elige una de las dos opciones):
    - **Opción A: Usar el Notebook**  
         - Abrir `notebooks/Parametros_Kmeans_StudentsClustering.ipynb` en Jupyter Notebook  
         - O bien subir el notebook a Google Colab y ejecutarlo ahí
    - **Opción B: Usar el Script**  
         - Ejecutar directamente en terminal:
       
           *python notebooks/parametros_kmeans_studentsclustering.py*

---

## Resultados
Tras probar diferentes configuraciones de parámetros para el modelo KMeans y analizar sus resultados, llegamos a la conclusión de que pequeños cambios en parámetros como el número de clusters (k), la selección de centroides inicial (init) o el número de ejecuciones con diferentes centroides iniciales (n_init) pueden generar diferencias significativas tanto en el tiempo de ejecución como en la segmentación y en la interpretación de los grupos de estudiantes.


Explorar y ajustar estos parámetros permite adaptar el análisis a diferentes objetivos tales como: priorizar una ejecución rápida, capturar detalles finos y específicos de los distintos tipos de estudiantes, generar una división clara y definida entre los grupos que facilite su distinción, etc.


#### Limitaciones del análisis:
Este trabajo se ha realizado sobre un dataset limitado y sintético. Por tanto, los resultados y patrones observados no deben tomarse al pie de la letra ni generalizarse a todos los contextos educativos, sino entenderse como un ejercicio exploratorio de aplicación de técnicas de clustering.

---

### Visualizaciones
#### Métricas Inertia y Silhouette para este DataFrame según el número de Clusters:  

![Gráfico Métricas Clusters](images/grafica_inertia_silhouette.png)

#### (Notebook) División clusters y centroides en Gráfico 2D PCA para el Modelo Original:  

![Gráfico Clusters Modelo Original](images/grafica_clusters_original.png)

#### (Notebook) División clusters y centroides en Gráfico 2D PCA para el Nuevo Modelo:

![Gráfico Clusters Nuevo Modelo](images/grafica_clusters_nuevo.png)

---

## Tecnologías Utilizadas

- **Python** → Lenguaje principal para el análisis y modelado.  
- **Google Colab** → Entorno usado para desarrollar y ejecutar el notebook.  
- **scikit-learn** → Implementación de algoritmos de clustering (KMeans) y métricas (silhouette score).  
- **Pandas & NumPy** → Manipulación y análisis de datos.  
- **Matplotlib & Seaborn** → Visualización básica de datos.  
- **Plotly Express** → Visualización interactiva.
- **SciPy** → Funciones científicas y cálculo de distancias (cdist).
- **Git & GitHub** → Control de versiones y publicación del proyecto.


---

## Autor  

- **Juan Manuel Cano Betancourt**
- [GitHub](https://github.com/juanmacbet)
- [LinkedIn](https://www.linkedin.com/in/juan-manuel-cano-betancourt-1887401b7/)
- [Email](mailto:juanmacanobetancourt@gmail.com)

---

## Licencia

Este proyecto está bajo la licencia [MIT](./LICENSE).
