## Baseline Expansion
Check if for phototype V and VI, the 100% accuracy is due to sheer coincidence or is it correctly classifying in the train set.
 - check class of the phototype instances
 - class distribution difference in train set and val set/test set

Check class per age range.
 - bar chart for y is accuracy and x is class and bar color is age range

> ✅ Hecho: está en la memoria, sección «Evaluación» del baseline (figuras `revision_fototipos56_*` y `revision_accuracy_clase_edad`).

## prt 2. aprendizaje con datos limitados

**Entrega: 2 de diciembre.** Requisitos del enunciado para el apto: (1) técnicas con ≥5 puntos, una de nivel 2–3 y dos apartados
(ya cumplido); (2) hipótesis, resultado e interpretación de cada técnica; (3) métricas balanceadas y curva con distintos K;
(4) tabla o figura comparativa; (5) conclusión.

### Estado

- Todos los experimentos están hechos. Lucas reejecutó `02_U3_datos_limitados.ipynb` entero el 30-nov en su portátil (RTX 4060)
  y añadió la sección **6.3 DermLIP** (CLIP preentrenado con datos de dermatología). Es la mejor técnica de la U3:
  macro-F1 del dermatoscopio 0.707 frente a 0.625 del baseline, y del móvil 0.277 frente a 0.162.
- ⚠️ Esos cambios (notebook, `memoria/images/` regeneradas y `u3_dermlip.png`) están **sin subir**.
- ⚠️ Las tablas de la memoria tienen las cifras de la ejecución de Iván y las figuras son las de la ejecución de Lucas.
  Difieren en milésimas.

### Decisión tomada

- [x] Elegir qué ejecución es la oficial. Propuesta: la de Lucas, que es la única con DermLIP. Pasar a ella todas las cifras de la U3.
      La sección del baseline se deja como se entregó, con una nota: los números varían unas centésimas entre ejecuciones
      (CLIP 0.613/0.636 y DINOv2 0.629/0.600 en test), y en la U3 el baseline se reentrena en el notebook (0.625).

### Notebook

- [x] Escribir la interpretación de **6.3 DermLIP**.
- [x] Escribir la **conclusión de la unidad** (sección 8).
- [x] Actualizar las cifras de las interpretaciones a la ejecución de Lucas (casi todo cambia en las milésimas).
- [x] Corregir la interpretación del t-SNE: con la ejecución de Lucas, el mejor linear probe en test es CLIP (0.636) y no DINOv2.

### Memoria: imprescindible para el apto

- [x] **Curva de 1 a 20 melanomas**: la sección está a medias (se corta en «La idea de esta curva es estudiar el renidmiento…»).
- [x] **DermLIP**: añadir la sección (qué es, hipótesis, resultados, silueta, interpretación). Avisar de que no consta
      que Derm1M excluya HAM10000 ni PAD-UFES-20.
- [x] **Tabla y figura comparativa** de todas las técnicas frente al baseline (`u3_comparacion.png`).
- [x] **Conclusión de la unidad.**
- [x] **Hipótesis, resultado e interpretación** en cada técnica:
  - [x] CE ponderada: falta la hipótesis.
  - [x] Focal: falta la hipótesis y la frase final se corta en «Pero estos resultados».
  - [x] Ajuste de logits: ampliar la interpretación (τ = 0 porque la macro-F1 penaliza reequilibrar; en el móvil sí ayudaría).
  - [x] Batches balanceados: hacer explícita la hipótesis y ampliar la interpretación.
  - [x] **Mixup: la conclusión está mal.** Dice que empeora y es la única técnica con CLIP que mejora la macro-F1
        (0.625 → 0.642). Falta explicar el control sin mezclar (0.621).
  - [x] t-SNE: añadir la hipótesis y la tabla de silueta (clases, mel vs nv, dominio).
  - [x] CLIP zero-shot: añadir el resultado en el móvil (accuracy 0.349 frente a 0.166; con 5 clases, empate con el baseline).

### Memoria: correcciones menores

- [x] Focal: *p* es la probabilidad que el modelo da a la clase correcta, no la frecuencia de la clase (líneas 729–731).
- [x] Focal: la memoria dice que «deberíamos seleccionar la Focal-loss», pero en validación empata con la CE ponderada.
      Poner lo mismo que el notebook (con un empate, la opción más simple).
- [x] CE ponderada: cambiar «pierde F1 en train» por «en el test del dermatoscopio» (líneas 724–725).
- [x] Mixup: el pie de la figura de resultados está copiado de la anterior («Muestra de 6 imágenes»).
- [x] Añadir DermLIP a la lista de técnicas del principio de la sección (líneas 654–674).
- [x] Actualizar las tablas de la U3 a las cifras de la ejecución oficial.

### Opcional (si sobra tiempo)

- [ ] Zero-shot de DermLIP con las plantillas y los nombres de clase del artículo, eligiendo con la validación. En el artículo
      da 0.68 de accuracy en HAM10000 y aquí 0.16: hay que ver si el problema son los prompts o las imágenes a 128 px.
- [ ] Repetir mixup y el linear probe de DermLIP con 5 semillas, para dar media ± desviación.

### Cierre

- [x] Recompilar `memoria.pdf` (2-dic, 27 páginas, sin avisos de LaTeX).
- [x] Commit y push del notebook, las figuras y la lista (7d6a5db).
- [ ] Commit y push de la memoria y el PDF.
