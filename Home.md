¡Bienvenido a la wiki del Proyecto!

# Proyecto BI - Entrega 1 - Grupo 15

## 1. Entendimiento del negocio y enfoque analítico

Este es el [documento del proyecto](https://uniandes-my.sharepoint.com/:w:/g/personal/d_diazm_uniandes_edu_co/ER9woCAXiKZIqpSGNHayg-YBBxa88iXqFqauUJymRP1cdA?e=8veUek)

Se analizó la oportunidad y el problema de negocio, estableciendo los objetivos, criterios de éxito, el impacto y el enfoque analítico respectivo para la clasificación de textos
 
## 2. Entendimiento y preparación de los datos 

Se cargaron los datos y se inició su proceso de entendimiento. En este, se pudo hacer un análisis descriptivo de una columna con texto y de un atributo categórico que indicaba la clasificación del comentario respecto a los ODS en cuestión. No se evidenciaron problemas de calidad de datos asociados a completitud, unicidad, validez ni consistencia. 

Posteriormente, en la preparación de datos se realizó One Hot Encoding. El procesamiento de texto utilizó técnicas de stemming, lematización y nm-gramas. También se dividió el conjunto de entrenamiento en dos para tener un conjunto de validación, se aplicó el balanceo de clases SMOTE y se estandarizaron los atributos resultantes. 

Este es el [cuaderno en Google Colab](https://colab.research.google.com/drive/1LbAAscVU_HIuAfz3lz61pjEbeHMfEn4z?usp=sharing)

## 3. Modelado y evaluación 

Se utilizaron tres algoritmos diferentes de clasificación (Árbol de decisión, KNN y otro). Se presentaron las métricas de evaluación respectivas junto a la matriz de confusión con el fin de determinar el mejor modelo para esta labor dados los datos. 

## 4. Resultados 

Se hizo una descripción de los resultados obtenidos para escoger el mejor modelo. También se hizo un análisis de las palabras identificadas.

Estos son los [datos de prueba compartidos](https://drive.google.com/drive/u/0/home)

Este es el [video del proyecto](https://www.youtube.com/feed/library)

## 5. Mapa de actores relacionado con el producto de datos creado

Se analizó el rol, el tipo de actor, el beneficio y el riesgo de nueve actores relacionados al proyecto. A grandes rasgos, se incluyeron la UNFPA, el PNUD, la ONU, las entidades públicas, las ONGs,  las empresas donantes del sector privado y los ciudadanos colombianos. 

## 6. Trabajo en equipo 

Se registraron los roles y las tareas realizadas por cada integrante. Adicionalmente, se documentaron las reuniones de grupo a lo largo del proyecto