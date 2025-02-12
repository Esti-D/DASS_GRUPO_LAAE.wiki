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

## 🐞 Número de fallos encontrados 
- **Errores detectados:** 3  
- **Correcciones realizadas:** Ajuste en la lógica de `testRealeseReusable()', `classe ReusableTest()` y 'Workflows'.

## 🔄 Integración Continua
🔹 Se utilizó **GitHub Actions** para correr los tests en cada `commit`.  
🔹 **Codecov** generó reportes de cobertura automáticamente.  
🔹 No hubo fallos en la ejecución de `JUnit`.

## 📌 Conclusión
El proyecto cumplió los objetivos, asegurando la calidad del código con **pruebas unitarias bien estructuradas** y una **colaboración eficiente** en GitHub. 
