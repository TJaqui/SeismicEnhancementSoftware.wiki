**Ned** permite atenuar el ruido y mejorar datos sísmicos tri-dimensionales (3D) a partir de un método basado en aprendizaje dinámico guiado. La mejora de los datos sísmicos resalta con mayor detalle las características sísmicas, facilitando la interpretación geológica en la identificación de estructuras como fallas, pliegues y cambios estratigráficos.

## 📌 Nota

Los datos no deben tener espacios sin información, de ser así debe rellenarlos con cero.

## Funcionalidades

Este documento describe las funcionalidades de la interfaz gráfica del software, proporcionando una guía paso a paso para cargar, visualizar, mejorar y guardar datos sísmicos en formato **`.segy`**.

## 1️⃣ Cargar los datos sísmicos
En la parte superior izquierda de la ventana principal se encuentra el botón **Open**.

![](https://github.com/TJaqui/SeismicEnhancementSoftware/blob/wiki/wiki/main_window.png)


### Pasos:
1. Dar click en el botón **Open**.
2. El explorador de archivos se abrirá predeterminadamente en el disco local (C:). Allí se podrá seleccionar el archivo en formato **`.segy`** para su procesamiento.
3. El sistema le pedirá que seleccione el tipo de dato:
   - **2D:** Dato sísmico bi-dimensional.
   - **3D:** Dato sísmico tri-dimensional.

Para este caso marcar la opción **`3D`** seguido del botón **`ok`** para confirmar su selección.

![](https://github.com/TJaqui/SeismicEnhancementSoftware/blob/wiki/wiki/data_type_3D.png)

## 2️⃣ Visualización de los datos sísmicos
Después de cargar los datos, estos se presentan como un cubo en función del tiempo (o profundidad), **Iline** cuya es una dirección horizontal y una dirección perpendicular a esta llamada **Crossline**.

### Modos de visualización disponibles:

- **Iline**: Corresponde a las líneas sísmicas en la dirección principal de adquisición. Son secciones verticales que siguen esa dirección principal.

- **Crossline**: Son líneas sísmicas perpendiculares a las inlines. También forman secciones verticales, pero en la dirección cruzada.

De manera predeterminada **Iline** se establece en 100 y **Crossline** en 300. En la parte superior se encunetran estos valores, donde para editarlos se puede escribir la coordenada clickeando el número. De la misma manera, con las flechas se pueden incrementar estos valores.

![](https://github.com/TJaqui/SeismicEnhancementSoftware/blob/wiki/wiki/seismic_data.png)

Para ver los cambios en el modo de visualizaión se debe marcar el cuadro correspondiente.

## 3️⃣ Mejoramiento de los datos sísmicos

Con **Enhance data**, se ejecuta el algoritmo de **aprendizaje guiado dinámico** sobre los valores previamente seleccionados. 

Este proceso:

- Atenúa el ruido de los datos. 
- Resalta las amplitudes de los datos. 

Si se desea mejorar una sección en específico se debe dar click en **Enhance data** y seleccionar la opción **Section of Cube**. Allí se podrá limitar los datos sísmicos para obtener un mejoramiento de la sección delimitada.

![](https://github.com/TJaqui/SeismicEnhancementSoftware/blob/wiki/wiki/data_ranges.png)

## 4️⃣ Fine-tuning

El botón **Adapt to data** permite realizar un "fine-tuning" del modelo de mejoramiento cuando el resultado no ha logrado atenuar satisfactoriamente ciertas zonas con alto contenido de ruido.

- Seleccionar un rango específico de los datos sísmicos donde el modelo requiere ajuste (x from, y from).
- Realizar una adaptación localizada del modelo basada en las características de ruido presentes en ese segmento.
- Se deben esablecer los híper-parámetros que se usarán para el "fine-tuning". 

Los valores por defecto se muestran en la imagen.

![](https://github.com/TJaqui/SeismicEnhancementSoftware/blob/wiki/wiki/adapt_to_data.png)

## 5️⃣ Guardar los datos sísmicos mejorados

Para exportar los datos mejorados:

1. Haz clic en **Save file**.
2. Selecciona la ubicación y el nombre del archivo de salida.
3. El archivo se guardará en formato **`.segy`**.

## 6️⃣ Comparación: Original vs Mejorado

El software incluye una opción para visualizar:
- **Seismic field** → Dato original.
- **Seismic field – enhancement** → Dato mejorado.

Esto permite una comparación directa para validar los cambios generados por el proceso de mejoramiento.

📌 *Este documento forma parte de la documentación oficial del **Seismic Enhancement Software** y podrá actualizarse en futuras versiones.*

