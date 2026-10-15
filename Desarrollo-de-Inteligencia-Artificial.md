## Materia: Desarrollo de Inteligencia Artificial

## Grupo

**ProCoders**

- Francisco Toro
- Daniel Nicolás Paez
- Juan Pablo Sánchez Brandán
- Juan Ignacio Gioda
- Nahuel Argandoña

**Docente:** Sol del Valle Figueroa

---

## Proyecto: análisis del burnout en desarrolladores de software

Trabajo final de la materia. Usamos un dataset de 7 000 registros sobre hábitos laborales y de descanso de desarrolladores para estimar el nivel de estrés (escala 0 a 100).

**Pregunta central:** ¿qué tan bien podemos estimar el estrés a partir de hábitos de trabajo y descanso, y qué factores pesan más?

**Resultado principal:** un modelo de regresión lineal explica cerca del 83 % de la variabilidad del estrés en datos de prueba, con un error típico de unos 10 puntos. Los modelos de árboles y Random Forest no lo superaron.

---

## Entregables y links

| Entregable | Link |
|---|---|
| Notebook (Google Colab) | [Abrir notebook](https://colab.research.google.com/drive/1YymcGoV2PEVJPE0hnplOqUVwzwjEbHqb?usp=sharing) |
| Modelo ABP (HAY QUE HACER) | [Ver documento](https://docs.google.com/document/d/1hVy1IcTM0J3o7KHr_qGLWGIWzcVqK-Vi/edit?usp=sharing) |
| Repositorio del proyecto | [Ver repositorio](https://github.com/ISPC-ProCoders-2026/devAi) |
| Poster (HAY QUE HACER) | [Ver documento](https://docs.google.com/document/d/1hVy1IcTM0J3o7KHr_qGLWGIWzcVqK-Vi/edit?usp=sharing) |

---

## Contenido del notebook

1. Librerías y configuración
2. Comprensión y calidad de los datos
3. Análisis exploratorio (EDA)
4. Regresión lineal (scikit-learn y statsmodels)
5. Árboles de decisión y Random Forest
6. Optimización y validación final
7. Por qué usamos scikit-learn y statsmodels
8. Justificación: por qué el proyecto no se integra a PintaEbook
9. Conclusiones

---

## Cómo ejecutarlo

- **En Google Colab:** abrir el enlace del notebook y ejecutar **Entorno de ejecución → Ejecutar todo**. El dataset se lee directamente desde el repositorio, sin configuración adicional.
- **En local:** ver la sección "Cómo ejecutarlo en local" del README del repositorio.

---

## Notas

- Las salidas del notebook ya están guardadas, así que se pueden revisar sin ejecutarlo.
