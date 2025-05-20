¡Bienvenido a la wiki de SeismicEnhancementSoftware!

Este software permite la atenuación de ruido y el mejoramiento de imágenes sísmicas bidimensionales (2D) y tridimensionales (3D) mediante un método basado en aprendizaje guiado dinámico. El mejoramiento de las imágenes sísmicas resalta de manera más efectiva las características sísmicas, facilitando la interpretación geológica en la identificación de estructuras como fallas, pliegues y cambios estratigráficos.

## Funcionalidades

En este documento se describen las funcionalidades de la interfaz gráfica del software, explicando paso a paso el flujo de trabajo para cargar, visualizar, mejorar y guardar datos sísmicos 2D en formato SEGY. 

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

## 3️⃣ Mejoramiento de los datos sísmicos

Con **Enhance data**, se ejecuta el algoritmo de **aprendizaje guiado dinámico** sobre el rango previamente seleccionado. 

Este proceso:

- Atenúa el ruido de la imagen. 
- Resalta las amplitudes de la imagen. 

## 4️⃣ *Fine-tuning* con `Adapt to data`

El botón **`Adapt to data`** permite realizar un **fine-tuning** del modelo de mejoramiento cuando el resultado no ha logrado atenuar satisfactoriamente ciertas zonas con alto contenido de ruido.

- Seleccionar un **rango específico de la imagen** sísmica donde el modelo requiere ajuste.
- Realizar una **adaptación localizada** del modelo basada en las características de ruido presentes en ese segmento.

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