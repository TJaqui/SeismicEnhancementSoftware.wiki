La siguiente wiki contiene el manual de usuario para la interfaz de procesamiento de datos sísmicos **Ned** y su correspondiente uso.

Para utilizar en Windows:

Clone el repositorio 

```
git init
git clone https://github.com/TJaqui/SeismicEnhancementSoftware
```

Replique el ambiente con Anaconda:

```
conda env create -f environment_clean.yml
```

Ejecute el main desde el ambiente creado:

```
python main.py
```

Para utilizar en Ubuntu:

Clone el repositorio 

```
git init
git clone https://github.com/TJaqui/SeismicEnhancementSoftware
```

Replique el ambiente con Anaconda:

```
conda env create -f environment_clean.yml
```

Instale las siguientes dependencias:

```
sudo apt update

sudo apt install libxcb-icccm4 libxcb-image0 libxcb-keysyms1 libxcb-randr0 libxcb-xfixes0 \
                 libxcb-shape0 libxcb-sync1 libxcb-xinerama0 libxcb-render-util0 \
                 libxrender1 libxi6 libxkbcommon-x11-0


sudo apt install libxcb-xinerama0 libxcb-xinerama0-dev libxkbcommon-x11-0 \
                 libxcb1 libxcb1-dev libxcb-render0 libxcb-render0-dev \
                 libxcb-shape0 libxcb-shape0-dev libxcb-shm0 libxcb-shm0-dev
```

Ejecute el siguiente comando: 
```
export QT_QPA_PLATFORM=wayland
```

Ejecute el main desde el ambiente creado:

```
python main.py
```


En detalle, esta wiki contiene:
- Ejecución en linux.
- Procesamiento de datos 2D.
- Procesamiento de datos 3D.