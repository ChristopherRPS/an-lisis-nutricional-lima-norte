# 🌱 **Predicción del Estado Nutricional en Niños de Lima Norte**

### *Proyecto de BI + Machine Learning | INS – CENAN | 2024*

Este proyecto implementa una solución completa de **Inteligencia de Negocios, Análisis de Datos y Machine Learning** para analizar y predecir el estado nutricional de niños menores de 5 años en Lima Norte utilizando datos del SIEN (INS/CENAN).

Incluye:  
✔ Limpieza y preparación de datos  
✔ Construcción de ETL profesional (SSIS)  
✔ Modelo estrella en SQL Server  
✔ Machine Learning con Random Forest  
✔ Dashboards en Power BI  
✔ Predicción de casos futuros por distrito

***

# 📌 **Índice**

*   📘 Descripción del Problema
*   📊 Dataset Utilizado
*   🛠 Tecnologías Usadas
*   🤖 Modelo Predictivo
*   📂 Estructura del Repositorio
*   ▶️ Cómo Reproducir el Proyecto
*   📈 Resultados Principales
*   👨‍💻 Autor

***

# 📘 **Descripción del Problema**

La **desnutrición crónica infantil** es un desafío crítico en Lima Norte. Según datos del SIEN, muchos niños presentan **talla baja para su edad**, lo cual afecta su desarrollo cognitivo, emocional y físico.

Instituciones como el **INS** y **CENAN** necesitan herramientas que permitan:

*   Analizar el estado nutricional por distrito
*   Formular estrategias basadas en datos
*   Identificar patrones de riesgo
*   Predecir casos futuros
*   Mejorar la asignación de recursos y programas sociales

Este proyecto implementa un pipeline completo para lograrlo.

***

# 📊 **Dataset Utilizado**

📌 **Fuente oficial del Gobierno del Perú – Datos Abiertos**

**Dataset:** “Niños LIMA DIRIS NORTE (SIEN)”  
🔗 <https://www.datosabiertos.gob.pe/dataset/sien-sistema-de-informaci%C3%B3n-del-estado-nutricional-de-ni%C3%B1os-y-gestantes-per%C3%BA-inscenan-23>

⚠️ *El dataset NO se sube directamente al repositorio por motivos de privacidad.  
Debe descargarse desde la fuente oficial.*

***

# 🛠 **Tecnologías Usadas**

### 🗄 **ETL y Base de Datos**

*   SQL Server 2022
*   Integration Services — *SSIS (Visual Studio 2022)*
*   Modelo estrella (*Dim_Ubicacion, Dim_Tiempo, Dim_TiposDiagnosticos, Fact_Atencion*)

### 🐍 **Análisis y Machine Learning**

*   Python
*   Jupyter Lab
*   Librerías:
    *   pandas
    *   numpy
    *   scikit-learn
    *   matplotlib
    *   seaborn

### 📊 **Visualización**

*   Power BI Desktop

***

# 🤖 **Modelo Predictivo: Random Forest**

El objetivo del modelo es **predecir el riesgo de desnutrición crónica (Dx\_TE)** en función de variables antropométricas, geográficas y sociales.

### 📌 *Variables independientes (X):*

*   EdadMeses
*   Peso
*   Talla
*   Distrito
*   Juntos / SIS / Qaliwarma
*   Suplementación
*   Consejería

### 🎯 *Variable dependiente (Y):*

*   Dx\_TE (transformada en variable binaria)

***

# 📈 **Resultados Principales**

El modelo predijo los distritos con mayor riesgo de desnutrición crónica proyectados para 2025:

| Distrito          | Casos Predichos |
| ----------------- | --------------- |
| **Comas**         | 593             |
| **Puente Piedra** | 522             |
| **Los Olivos**    | 427             |
| **Independencia** | 399             |
| **Rímac**         | 380             |

Estos resultados permiten priorizar intervenciones en los distritos más críticos.

***

# 📂 **Estructura del Repositorio**

    nutricion-lima-norte/
    │
    ├── README.md               
    │
    ├── notebooks/             
    │
    ├── sql/                   
    │
    ├── etl_ssis/              
    │
    ├── powerbi/ 
    

***

# ▶️ **Cómo Reproducir el Proyecto**

### **1️⃣ Descargar dataset desde la fuente oficial**

(link en sección Dataset)

### **2️⃣ Instalar dependencias**

```bash
pip install pandas numpy scikit-learn matplotlib seaborn
```

### **3️⃣ Ejecutar Notebooks en este orden**

1.  01\_exploracion.ipynb
2.  02\_limpieza.ipynb
3.  03\_randomforest.ipynb
4.  04\_predicciones.ipynb

### **4️⃣ Ejecutar scripts SQL**

Ubicados en `/sql/`.

### **5️⃣ Abrir proyecto SSIS**

Abrir el archivo `.sln` en `/etl_ssis/`.

### **6️⃣ Abrir dashboard Power BI (opcional)**

Archivo `.pbix` en `/powerbi/`.

***

# 👨‍💻 **Autor**

**Christopher Robert Pérez Silva**  
Programa de Desarrollo de Sistemas de Información  
EESTP Zegel – 2024


