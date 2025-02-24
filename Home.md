# 📄 Informe de Cobertura y Pruebas - Pool Object

## 📌 Objetivos
Este informe documenta el proceso de pruebas unitarias sobre la implementación del patrón **Object Pool**, siguiendo los principios de integración continua y trabajo colaborativo.

## 📝 Enunciado
En la práctica se va simular un pequeño desarrollo de un producto software para realizar mediciones sobre él. El objetivo es establecer un caso de estudio dummy que sirva para caracterizar y evaluar tanto el producto 
desarrollado como el proceso colaborativo seguido. En concreto el **producto software es un código de test y el proceso es el análisis de la cobertura de pruebas en el tiempo**.

(a)  Descripción del caso de estudio
Dado un código de ejemplo del patrón diseño creacional Pool Object, se debe crear una batería de pruebas tal que las coberturas de sus clases sean del 100%. El código de las clases se puede obtener en el repositorio 
https://github.com/clopezno/poolobject. La batería de pruebas JUnit debe estar contenida en la clase test.java.ubu.gii.dass.c01.ReuseblePoolTest.java.

## 🏠 Dirección del Repositorio (Fork)
🔗 [Repositorio del equipo](https://github.com/Esti-D/DASS_GRUPO_LAAE)

## 🔹 Trabajo en equipo
✅ Se ha realizado trabajo en equipo distribuyendo las pruebas de la siguiente manera:
| **Colaborador** | **Prueba Implementada** |
|---------------|----------------------|
| @Adrian Zamora | `testGetInstance()` |
| @Ahmad Marie Pascual | `testAcquireReusable()` |
| @Luis Ignacio de Luna | `testReleaseReusable()` |
| @Ahmad Marie Pascual | Modificación `testReleaseReusable()` |
| @Adrian Zamora | `clase ReusableTest()` |
| @Estíbalitz Díez | `Workflows` |

Cada colaborador trabajó en una **rama separada**, subió sus cambios con `Pull Requests` y siguió buenas prácticas de desarrollo colaborativo.
- Nº issues: [5 closed](https://github.com/Esti-D/DASS_GRUPO_LAAE/issues?q=is%3Aissue%20state%3Aclosed)
- Nº pull request: [5](https://github.com/Esti-D/DASS_GRUPO_LAAE/pulls?q=is%3Apr+is%3Aclosed)
- insights - Constributors: [enlace gráfica](https://github.com/Esti-D/DASS_GRUPO_LAAE/graphs/contributors?from=23%2F11%2F2024)

## 🔍 Calidad de las pruebas
📌 **Criterios de calidad**:
- **Cobertura:** 📊 `100%` alcanzado en Codecov ([Ver Reporte](https://app.codecov.io/gh/Esti-D/DASS_GRUPO_LAAE))
- **Correctitud:** Todos los tests pasan en **GitHub Actions**
- **Legibilidad:** Se usaron nombres descriptivos y `@DisplayName`

## ⏳ Esfuerzo invertido
| **Actividad** | **Tiempo Estimado** |
|-------------|------------------|
| Configuración de entorno | 1h |
| Implementación de pruebas | 3h |
| Revisión de código | 2h |
| Documentación y Wiki | 1.5h |
**Total:** 7.5 horas por colaborador.

Número de commits por colaborador

![image](https://github.com/user-attachments/assets/8675d01e-3e9c-4e78-9855-0db2ef1dccef)


## 🐞 Número de fallos encontrados 
- **Errores detectados:** 3  
- **Correcciones realizadas:** Ajuste en la lógica de: ['testRealeseReusable'](https://github.com/Esti-D/DASS_GRUPO_LAAE/issues/7), ['classe ReusableTest()'](https://github.com/Esti-D/DASS_GRUPO_LAAE/issues/8) y ['Workflows'](https://github.com/Esti-D/DASS_GRUPO_LAAE/actions).

## 🔄 Integración Continua
🔹 Se utilizó <strong>GitHub Actions</strong> para correr los tests en cada <a href="https://github.com/Esti-D/DASS_GRUPO_LAAE/actions">commit</a>.

🔹 **[Codecov](https://app.codecov.io/gh/Esti-D/DASS_GRUPO_LAAE)** generó reportes de cobertura automáticamente.  
🔹 No hubo fallos en la ejecución de `JUnit`. 
[(1)](https://github.com/Esti-/DASS_GRUPO_LAAE/blob/master/src/test/java/ubu/gii/dass/c01/ReusablePoolTest.java)   [(2)](https://github.com/Esti-D/DASS_GRUPO_LAAE/blob/master/src/test/java/ubu/gii/dass/c01/ReusableTest.java)

## 📌 Conclusión
El proyecto cumplió los objetivos, asegurando la calidad del código con **pruebas unitarias bien estructuradas** y una **colaboración eficiente** en GitHub. 
[Insights : Pulse](https://github.com/Esti-D/DASS_GRUPO_LAAE/pulse/monthly)
