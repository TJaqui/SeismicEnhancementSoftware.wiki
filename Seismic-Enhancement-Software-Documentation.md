Welcome to the SeismicEnhancementSoftware wiki!

The software allows for noise attenuation and enhancement of two-dimensional (2D) and three-dimensional (3D) seismic images through a method based on dynamic guided learning. The enhancement of seismic images more effectively highlights seismic features, facilitating geological interpretation in the identification of structures such as faults, folds, and stratigraphic changes.

## Funcionalities

This document describes the functionalities of the software's graphical interface, providing a step-by-step guide for loading, visualizing, enhancing, and saving seismic data in SEGY format.

## 1️⃣ Load Seismic Data

In the top-left corner of the main window, you'll find the **`Open`** button.

### Steps:
1. Click on **Open**.
2. A file explorer will open for you to select a file in **SEGY** format.
3. The system will prompt you to select the data type:
   - **2D:** Two-dimensional seismic data.
   - **3D:** Three-dimensional seismic data.

## 2️⃣ Seismic Data Visualization

After loading the data, it is displayed as an image based on time (or depth) and trace number.

### Available visualization modes:

- **Seismic (color):**
  - High amplitudes: Reds and yellows
  - Low amplitudes: Blues and violets

- **Gray (grayscale):**
  - High amplitudes: Light gray / white
  - Low amplitudes: Dark gray / black

- **Wiggle:**
  - Displays individual traces as wiggle curves.

## 3️⃣ Adapting and Selecting the Seismic Image Range

The **`Adapt to data`** button allows you to:

- Select a **range of traces** or the entire image for enhancement.
- Choose a **set of specific parameters** for the enhancement process.


## 4️⃣ Seismic Data Enhancement

By clicking **`Enhance data`**, the **guided dynamic learning** algorithm is executed on the previously selected range.

This process:

- Reduces noise in the image.
- Highlights amplitude contrasts.


## 5️⃣ Save Enhanced Seismic Data

To export the enhanced data:

1. Click on **`Save file`**.
2. Choose the location and name for the output file.
3. The file will be saved in **SEGY** format.

## 6️⃣ Comparison: Original vs Enhanced

The software includes an option to visualize:
- **`Seismic field`** → Original data.
- **`Seismic field – enhancement`** → Enhanced data.

This enables a direct comparison to validate the changes made by the enhancement process.


📌 *This document is part of the official project documentation and may be updated in future versions of the software.*
