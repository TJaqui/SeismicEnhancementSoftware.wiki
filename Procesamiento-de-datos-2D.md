**Ned** permite atenuar el ruido y mejorar datos sísmicos bi-dimensionales (2D) a partir de un método basado en aprendizaje dinámico guiado. La mejora de los datos sísmicos resalta con mayor detalle las características sísmicas, facilitando la interpretación geológica en la identificación de estructuras como fallas, pliegues y cambios estratigráficos.

## Funcionalidades

Este documento describe las funcionalidades de la interfaz gráfica del software, proporcionando una guía paso a paso para cargar, visualizar, mejorar y guardar datos sísmicos en formato **`.segy`**.

## 1️⃣ Cargar datos sísmicos

Al iniciar el software en la ventana principal se encuentra el botón **Open**.  

![main_window](https://github.com/TJaqui/SeismicEnhancementSoftware/blob/main/wiki/start.JPG)

### Pasos:
1. Dar click en el botón **Open**.
2. El sistema le pedirá seleccionar el tipo de dato:
   - **2D:** Dato sísmico bi-dimensional.
   - **3D:** Dato sísmico tri-dimensional.
Para este caso marcar la opción `2D` seguido del botón `ok` para confirmar su selección.

![2D_data](https://github.com/TJaqui/SeismicEnhancementSoftware/blob/main/wiki/select_mode.JPG)

3. El explorador de archivos se abrirá predeterminadamente en el disco local (C:). Allí se podrá seleccionar el archivo en formato `.segy` para su procesamiento.

## 2️⃣ Visualización de los datos sísmicos

Después de cargar los datos, estos se presentan como una imagen en función del tiempo (o profundidad) y el número de traza. 

### Modos de visualización disponibles:

- **Seismic (color):**
  - Amplitudes altas: Rojos y amarillos 
  - Amplitudes bajas: Azules y violetas 

- **Gray (escala de grises):**
  - Amplitudes altas: gris claro / blanco
  - Amplitudes bajas: gris oscuro / negro

- **Viridis:**
  - Amplitudes altas: Amarillo y verde claro
  - Amplitudes bajas: Azul oscuro y morado 

![Despliegue_view](https://github.com/TJaqui/SeismicEnhancementSoftware/blob/main/wiki/view.JPG)

## 3️⃣ Mejoramiento de los datos sísmicos

Con **`Enhance`**, se ejecuta el algoritmo de **aprendizaje guiado dinámico** sobre los valores previamente seleccionados. 

Este proceso:

- Atenúa el ruido de los datos. 
- Resalta las amplitudes de los datos.

![Enhance_data](https://github.com/TJaqui/SeismicEnhancementSoftware/blob/main/wiki/enhance2d.JPG)

Al hacer click en **`Pick in the canvas`**, se puede seleccionar el área en la que se ejecutará el algoritmo de **aprendizaje guiado dinámico**. 

![Pick_canvas](https://github.com/TJaqui/SeismicEnhancementSoftware/blob/main/wiki/pick_in_canvas.JPG)

## 4️⃣ *Fine-tuning*

El botón **`Adapt to data`** permite realizar un "fine-tuning" del modelo de mejoramiento cuando el resultado no ha logrado atenuar satisfactoriamente ciertas zonas con alto contenido de ruido.

- Seleccionar un rango específico de los datos sísmicos donde el modelo requiere ajuste (x from, y from).
- Realizar una adaptación localizada del modelo basada en las características de ruido presentes en ese segmento.
- Se deben establecer los híper-parámetros que se usarán para el "fine-tuning".

![Fine_tuning](https://github.com/TJaqui/SeismicEnhancementSoftware/blob/main/wiki/adapt_data.JPG)

## 5️⃣ Guardar datos sísmicos mejorados

Para exportar los datos mejorados:

1. Haz clic en **Save file**.
2. Selecciona la ubicación y el nombre del archivo de salida.
3. El archivo se guardará en formato **`.segy`**.

![Save_data](https://github.com/TJaqui/SeismicEnhancementSoftware/blob/main/wiki/save_data.JPG)

## 6️⃣ Comparación: Original vs Mejorado vs Diferencia

El software incluye una opción para visualizar:

- **Seismic field** → Dato original.
- **Seismic field – enhancement** → Dato mejorado.
- **Seismic field – Difference** → Diferencia.

![Data_view](https://github.com/TJaqui/SeismicEnhancementSoftware/blob/main/wiki/data_view2d.JPG)

Esto permite una comparación directa para validar los cambios generados por el proceso de mejoramiento.
 
📌 Este documento forma parte de la documentación oficial del *Seismic Enhancement Software* y podrá actualizarse en futuras versiones.