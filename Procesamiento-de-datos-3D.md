**Ned** permite atenuar el ruido y mejorar datos sísmicos tri-dimensionales (3D) a partir de un método basado en aprendizaje dinámico guiado. La mejora de los datos sísmicos resalta con mayor detalle las características sísmicas, facilitando la interpretación geológica en la identificación de estructuras como fallas, pliegues y cambios estratigráficos.

## 📌 Nota

Los datos no deben tener espacios sin información, de ser así debe rellenarlos con cero.

## Funcionalidades

Este documento describe las funcionalidades de la interfaz gráfica del software, proporcionando una guía paso a paso para cargar, visualizar, mejorar y guardar datos sísmicos en formato **`.segy`**.

## 1️⃣ Cargar los datos sísmicos
Al iniciar el software en la ventana principal se encuentra el botón **Open**. 

![main_window](https://github.com/TJaqui/SeismicEnhancementSoftware/blob/main/wiki/start.JPG)

### Pasos:
1. Dar click en el botón **Open**.
2. El explorador de archivos se abrirá predeterminadamente en el disco local (C:). Allí se podrá seleccionar el archivo en formato **`.segy`** para su procesamiento.
3. El sistema le pedirá que seleccione el tipo de dato:
   - **2D:** Dato sísmico bi-dimensional.
   - **3D:** Dato sísmico tri-dimensional.

Para este caso marcar la opción **`3D`** seguido del botón **`ok`** para confirmar su selección.

![3D_data](https://github.com/TJaqui/SeismicEnhancementSoftware/blob/main/wiki/select_mode3d.JPG)

## 2️⃣ Visualización de los datos sísmicos
Después de cargar los datos, estos se presentan como un cubo en función del tiempo (o profundidad), **Iline** cuya es una dirección horizontal y una dirección perpendicular a esta llamada **Crossline**.

### Modos de visualización disponibles:

- **Iline**: Corresponde a las líneas sísmicas en la dirección principal de adquisición. Son secciones verticales que siguen esa dirección principal.

- **Crossline**: Son líneas sísmicas perpendiculares a las inlines. También forman secciones verticales, pero en la dirección cruzada.

De manera predeterminada **Iline** se establece en 100 y **Crossline** en 300. En la parte superior se encunetran estos valores, donde para editarlos se puede escribir la coordenada clickeando el número. De la misma manera, con las flechas se pueden incrementar estos valores.

![](https://github.com/TJaqui/SeismicEnhancementSoftware/blob/wiki/wiki/seismic_data.png)

Para ver los cambios en el modo de visualizaión se debe marcar el cuadro correspondiente.

## 3️⃣ Mejoramiento de los datos sísmicos

Con **`Enhance`**, se ejecuta el algoritmo de **aprendizaje guiado dinámico** sobre los valores previamente seleccionados. 

Este proceso:

- Atenúa el ruido de los datos. 
- Resalta las amplitudes de los datos.

![Enhance_data](https://github.com/TJaqui/SeismicEnhancementSoftware/blob/main/wiki/enhance3d.JPG)

Al hacer click en **`Pick in the canvas`**, se puede seleccionar el área en la que se ejecutará el algoritmo de **aprendizaje guiado dinámico**. 

![Pick_canvas](https://github.com/TJaqui/SeismicEnhancementSoftware/blob/main/wiki/pick_in_canvas.JPG)

## 4️⃣ Fine-tuning

El botón **Adapt to data** permite realizar un "fine-tuning" del modelo de mejoramiento cuando el resultado no ha logrado atenuar satisfactoriamente ciertas zonas con alto contenido de ruido.

- Seleccionar un rango específico de los datos sísmicos donde el modelo requiere ajuste (x from, y from).
- Realizar una adaptación localizada del modelo basada en las características de ruido presentes en ese segmento.
- Se deben esablecer los híper-parámetros que se usarán para el "fine-tuning". 

Los valores por defecto se muestran en la imagen.

![Fine_tuning](https://github.com/TJaqui/SeismicEnhancementSoftware/blob/main/wiki/adapt_data.JPG)

## 5️⃣ Guardar los datos sísmicos mejorados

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

![Data_view](https://github.com/TJaqui/SeismicEnhancementSoftware/blob/main/wiki/data_view3d.JPG)

Esto permite una comparación directa para validar los cambios generados por el proceso de mejoramiento.

📌 *Este documento forma parte de la documentación oficial del **Seismic Enhancement Software** y podrá actualizarse en futuras versiones.*

