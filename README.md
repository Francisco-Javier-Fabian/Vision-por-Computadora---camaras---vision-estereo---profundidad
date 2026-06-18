# 📸 Vision por Computadora: Cámaras, Visión Estéreo y Profundidad

## Asignatura: Visión por Computadora

---

## 📌 Objetivos
* Comprender el modelo *pinhole* de cámara y la proyección perspectiva[cite: 9].
* Diferenciar los sistemas de coordenadas: mundo, cámara, imagen y píxel[cite: 10].
* Comprender la relación matemática y geométrica entre par estéreo, correspondencias, disparidad y profundidad[cite: 11].
* Detectar puntos característicos en un par estéreo mediante **ORB** (*Oriented FAST and Rotated BRIEF*)[cite: 12, 206].
* Encontrar correspondencias entre imágenes usando descriptores binarios y un comparador de fuerza bruta (`BFMatcher`)[cite: 13, 58].
* Generar y analizar un mapa de disparidad utilizando el algoritmo **StereoBM** de OpenCV[cite: 14, 61].
* Estimar profundidad de manera elemental a partir de la fórmula fundamental $Z = \frac{f \cdot B}{d}$[cite: 15, 220].
* Analizar las limitaciones prácticas de los enfoques de visión estéreo basados en emparejamiento local[cite: 15, 224].

---

## 📂 Estructura del Repositorio

* 📄 `README.md` - Informe completo del Trabajo Práctico (este archivo).
* `TP4_Unidad4_camaras_estereo.py` - Script principal en Python optimizado y comentado para su ejecución.
* 📷 `TP4_left.png` - Imagen sintética del canal izquierdo (Par estéreo provisto).
* 📷 `TP4_right.png` - Imagen sintética del canal derecho (Par estéreo provisto).
* 📁 `resultados/` - Carpeta con las visualizaciones exportadas automáticamente por el script:
  * `TP4_resultado_keypoints_izquierda.png` 
  * `TP4_resultado_keypoints_derecha.png` 
  * `TP4_resultado_correspondencias.png` 
  * `TP4_resultado_disparidad.png` 

---

## 🛠️ Requisitos e Instalación

Para ejecutar el código de este práctico, es necesario contar con Python 3 instalado junto con las siguientes bibliotecas de procesamiento visual y numérico:

```bash
pip install opencv-python numpy matplotlib
