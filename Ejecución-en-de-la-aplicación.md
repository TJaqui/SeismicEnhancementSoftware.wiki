## :floppy_disk: Ejecución del proyecto en Windows

Esta sección explica cómo ejecutar el software **Ned** en Windows, garantizando que todas las dependencias estén correctamente instaladas para su uso completo.

---

### 1️⃣ Clonar el repositorio

Para obtener el código fuente, utiliza el siguiente comando:

```bash
git clone https://github.com/TJaqui/SeismicEnhancementSoftware
cd SeismicEnhancementSoftware
```
---

### 2️⃣ Crear entorno Conda

El entorno de Python debe configurarse utilizando Anaconda:

```bash
conda env create -f environment_clean.yml
conda activate graph
```

Esto instalará todas las dependencias de Python requeridas por el proyecto.

### 3️⃣ Ejecutar la aplicación

Una vez configurado el entorno, ejecuta el programa con:

```bash
python main.py
```

## 🐧 Ejecución del proyecto en Linux

Esta sección explica cómo ejecutar el software **Ned** en sistemas Linux, garantizando que todas las dependencias estén correctamente instaladas para su uso completo.

---

### 1️⃣ Clonar el repositorio

Para obtener el código fuente, utiliza el siguiente comando:

```bash
git clone https://github.com/TJaqui/SeismicEnhancementSoftware
cd SeismicEnhancementSoftware
```
---

### 2️⃣ Crear entorno Conda

El entorno de Python debe configurarse utilizando Anaconda:

```bash
conda env create -f environment_clean.yml
conda activate graph
```

Esto instalará todas las dependencias de Python requeridas por el proyecto.

---

### 3️⃣ Instalar dependencias del sistema

El sistema requiere bibliotecas específicas para que PyQt funcione correctamente. Instálalas con:

```bash
sudo apt update
sudo apt install libxcb-icccm4 libxcb-image0 libxcb-keysyms1 libxcb-randr0 libxcb-xfixes0 \
                 libxcb-shape0 libxcb-sync1 libxcb-xinerama0 libxcb-render-util0 \
                 libxrender1 libxi6 libxkbcommon-x11-0

sudo apt install libxcb-xinerama0 libxcb-xinerama0-dev libxkbcommon-x11-0 \
                 libxcb1 libxcb1-dev libxcb-render0 libxcb-render0-dev \
                 libxcb-shape0 libxcb-shape0-dev libxcb-shm0 libxcb-shm0-dev
```

---

### 4️⃣ Configurar variable de entorno Qt

Para que la interfaz Qt funcione correctamente, exporta la siguiente variable:

```bash
export QT_QPA_PLATFORM=wayland
```

> Alternativamente, puedes usar `xcb` si encuentras errores con Wayland:
>
> ```bash
> export QT_QPA_PLATFORM=xcb
> ```

---

### 5️⃣ Ejecutar la aplicación

Una vez configurado el entorno, ejecuta el programa con:

```bash
python main.py
```

---

### 📌 Notas adicionales

- Verifica que `main.py` esté en la raíz del proyecto.
- Asegúrate de activar el entorno Conda cada vez antes de ejecutar.
- Puedes agregar `export QT_QPA_PLATFORM=wayland` a tu archivo `~/.bashrc` o `~/.zshrc` para que se aplique automáticamente en cada terminal.

---

Esta sección forma parte del manual de instalación para usuarios Linux del software **Ned**.
