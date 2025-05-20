Welcome to the SeismicEnhancementSoftware wiki!

The software allows for noise attenuation and enhancement of two-dimensional (2D) and three-dimensional (3D) seismic images through a method based on dynamic guided learning. The enhancement of seismic images more effectively highlights seismic features, facilitating geological interpretation in the identification of structures such as faults, folds, and stratigraphic changes.

## Funcionalidades

En este documento se describen las funcionalidades de la interfaz gráfica del software, explicando paso a paso el flujo de trabajo para cargar, visualizar, mejorar y guardar datos sísmicos en formato SEGY. 

## 1️⃣ Cargar datos sísmicos

En la parte superior izquierda de la ventana principal se encuentra el botón **Open**.  

### Pasos:
1. Haz clic en **Open**.
2. Se abre el explorador de archivos para seleccionar un archivo en formato **SEGY**. 
3. El sistema te pedirá seleccionar el tipo de datos:
   - **2D:** Datos sísmicos bidimensionales.
   - **3D:** Datos sísmicos tridimensionales.

## 2️⃣ Visualización de los datos sísmicos

Después de cargar los datos, estos se presentan como una imagen en función del tiempo (o profundidad) y el número de traza. 

### Modos de visualización disponibles:

- **Seismic (color):**
  - Amplitudes altas: Rojos y amarillos 
  - Amplitudes bajas: Azules y violetas 

- **Gray (escala de grises):**
  - Amplitudes altas: gris claro / blanco
  - Amplitudes bajas: gris oscuro / negro

- **Wiggle:**
  - Muestra las trazas individuales en formato de curva. 

## 3️⃣ Adaptación y selección de rango de la imagen sísmica 

El botón **Adapt to data** permite:

- Seleccionar un **rango de trazas** o la imagen completa para realizar el mejoramiento. 
- Elegir el **conjunto de parámetros** específicos para el mejoramiento. 

## 4️⃣ Mejoramiento de los datos sísmicos

Con **Enhance data**, se ejecuta el algoritmo de **aprendizaje guiado dinámico** sobre el rango previamente seleccionado. 

Este proceso:

- Atenúa el ruido de la imagen. 
- Resalta las amplitudes de la imagen. 

## 5️⃣ Guardar datos sísmicos mejorados

Para exportar los datos mejorados:

1. Haz clic en **Save file**.
2. Selecciona la ubicación y el nombre del archivo de salida.
3. El archivo se guardará en formato **SEGY**.

## 6️⃣ Comparación: Original vs Mejorado

El software incluye una opción para visualizar:
- **Seismic field** → Dato original.
- **Seismic field – enhancement** → Dato mejorado.

Esto permite una comparación directa para validar los cambios generados por el proceso de mejoramiento.
 
📌 *Este documento es parte de la documentación oficial del proyecto y puede actualizarse con futuras versiones del software.*