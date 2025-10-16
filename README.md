# 🧠 Reconsight — Autoencoder y Denoising Autoencoder con MNIST

**Reconsight** es un proyecto que implementa y compara dos modelos de redes neuronales autoencoder aplicados al dataset **MNIST** de dígitos manuscritos.  
El objetivo es **aprender representaciones comprimidas** de las imágenes y **reconstruirlas**, incluso cuando presentan ruido.

---

## 🚀 Descripción General

Este trabajo explora dos enfoques:

1. **Autoencoder básico:**  
   Aprende a reconstruir imágenes comprimidas sin ruido.  
2. **Denoising Autoencoder:**  
   Aprende a eliminar ruido de las imágenes antes de reconstruirlas, mejorando la robustez del modelo.

Ambos modelos fueron desarrollados en **Python** utilizando **TensorFlow** y **Keras**, e incluyen un análisis comparativo visual y cuantitativo.

---

## 🧩 Características principales

- Entrenamiento y validación de modelos Autoencoder y Denoising Autoencoder  
- Visualización de reconstrucciones (*imagen original vs reconstruida*)  
- Comparación del error medio cuadrático (MSE)  
- Gráficos de pérdidas (entrenamiento y validación)  
- Evaluación visual de la eliminación de ruido  

---

## 🧰 Tecnologías utilizadas

- Python 3.x  
- TensorFlow / Keras  
- NumPy  
- Matplotlib  
- Scikit-learn  

---

## 📊 Resultados

El modelo **Denoising Autoencoder** logra una reconstrucción más limpia frente a imágenes con ruido, mientras que el **Autoencoder básico** ofrece mejor compresión sobre datos sin alteraciones.

Ejemplo de comparación visual:

| Imagen Original | Imagen con Ruido | Reconstrucción (Denoising) |
|-----------------|------------------|-----------------------------|
| 🟦              | 🔸               | ✅ Limpia y legible         |

*(Nota: puedes reemplazar esta tabla con tus propias imágenes generadas desde el script)*

---

## 🧪 Ejecución

### 1️⃣ Clonar el repositorio
```bash
git clone https://github.com/Rudeluy/Reconsight.git
cd Reconsight
