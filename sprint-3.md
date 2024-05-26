## Arquitectura de la aplicación
### Objetivos de la Arquitectura:

* Diseño de arquitectura de acuerdo con la planeación del equipo.
* Incluir Diagramas de clases, paquetes y componentes para las HU definidas.

### Vista de Clases

![class-diagram-vynils](https://github.com/asmeneses/FrontVynils/assets/142367201/3dad8165-5d25-4736-ae3d-d80f23b1a825)

### Vista de Paquetes

![image](https://github.com/asmeneses/FrontVynils/assets/98101876/fae59a7b-885f-49bb-9194-05d6b527e880)

### Vista de Componentes

![image](https://github.com/asmeneses/FrontVynils/assets/98101876/a8df975d-bf1b-4d6c-be8c-f45a8c6ed5ba)

## [Estrategia de Pruebas Final](https://uniandes-my.sharepoint.com/:b:/g/personal/a_menesess_uniandes_edu_co/Ed3TkMNjU8hNpduLKPJkAnwBT5oMV6ZAvhiZr4k7r288qA?e=ekoVYB)

## Reunión Semana 7
### Asistentes:

* Alex Meneses
* Andersen Castañeda

### Temas Tratados:

**Implementación de las HU del tercer Sprint:**
* En base a las tareas para la implementación de las HU del tercer sprint se continua con la implementación redefiniendo responsabilidades, y con los cambios que se han presentado en el equipo de trabajo, se hace revisión de avances y dudas en el equipo.

**Planificar actividades**
* Se revisa los avances del equipo, lo que quedo pendiente del sprint anterior y se reasignan actividades para completar las actividades pendientes y se distribuyen las actividades del presente sprint para completar las HU seleccionadas en base al tamaño del equipo a como se va avanzando en el desarrollo del presente sprint.

**Tablero del Proyecto:**
* Se ajusta el tablero con los cambios y se van moviendo los estados de cada tarea en base a como se vaya avanzando con su implementación y se va modificando acorde a las tareas nuevas que se vayan presentando.


***


## Reunión Semana 8
### Asistentes:

* Alex Meneses
* Andersen Castañeda

### Temas Tratados:

**Finalizar Implementación de las HU del tercer Sprint:**
* En base a las tareas para la implementación de las HU del tercer sprint se continua con la implementación de las actividades restantes, y con los cambios que se han presentado en el equipo de trabajo, se hace revisión de avances y dudas en el equipo y se finaliza con la implementación de código junto con las pruebas e2e.

**Planificar actividades**
* Se revisa los avances, Se planea en base a lo que hace falta de la rubrica de calificación para tener la entrega lo mas completa posible.

**Tablero del Proyecto:**
* Se mueven las tareas faltantes a estados de completado y se cierran en su totalidad.


***


## Micro-optimizaciones
### Optimización de ViewModel en Android Compose mediante Singleton Caching
En este proyecto, se implementaron micro-optimizaciones mediante el uso de la técnica de singleton caching para los ViewModel en Android Compose. Esta optimización tiene varios beneficios clave para el rendimiento y la estabilidad de la aplicación.


### Descripción
Singleton Caching implica la reutilización de instancias de ViewModel en lugar de crear nuevas instancias cada vez que una vista las requiere.
Al mantener una única instancia de cada ViewModel durante el ciclo de vida de la aplicación, se logran las siguientes ventajas:

1. **Reducción de la Fragmentación de Memoria**: Al evitar la creación repetida de ViewModel, se minimiza la fragmentación de memoria, lo cual es crucial para aplicaciones de gran escala donde la eficiencia de la memoria es un factor determinante.

2. **Disminución del Overhead de Asignación de Memoria**: La reutilización de instancias de ViewModel reduce significativamente el overhead asociado con la asignación de memoria, mejorando el rendimiento global de la aplicación.

3. **Mejora en la Fluidez de Transiciones entre Vistas**: Las vistas que consumen los ViewModel pueden acceder a datos ya instanciados y preparados, lo que facilita transiciones más suaves y rápidas entre diferentes partes de la interfaz de usuario.

### Implementación
La implementación de esta técnica se realizó siguiendo estos pasos:

1. **Creación de una instancia única (Singleton) para ViewModel**: Se diseñó un mecanismo para asegurar que cada ViewModel se instancie una sola vez y se almacene en caché para su reutilización.

2. **Gestión del Ciclo de Vida**: Se implementaron controles para garantizar que los ViewModel sean creados y destruidos en los momentos apropiados, alineados con el ciclo de vida de la aplicación, para evitar fugas de memoria.

3. **Integración con la Arquitectura de Compose**: La estrategia se integró de manera fluida con la arquitectura de Android Compose, asegurando que las vistas puedan acceder a los ViewModel en cualquier momento sin complicaciones adicionales.

<img width="448" alt="Captura de pantalla 2024-05-24 a la(s) 10 13 27 p m" src="https://github.com/asmeneses/FrontVynils/assets/142438341/2b2962d9-650f-44c8-8f17-d85577ed0461"> <img width="634" alt="Captura de pantalla 2024-05-24 a la(s) 10 11 30 p m" src="https://github.com/asmeneses/FrontVynils/assets/142438341/2d53877f-b5dd-40d9-833f-d3d1a1782dd6">

### Resultados (Perfilamiento y análisis desempeño)
Esta optimización ha permitido una mejora notable en el desempeño de la aplicación, proporcionando una experiencia de usuario más fluida y reduciendo el consumo de recursos del sistema. La técnica de singleton caching para los ViewModel se ha convertido en un componente esencial para garantizar la escalabilidad y eficiencia de la aplicación.

1. Bajo consumo de CPU
2. Bajo consumo de Memoria RAM
3. Bajo consumo de Energía

<img width="1490" alt="Captura de pantalla 2024-05-24 a la(s) 9 57 33 p m" src="https://github.com/asmeneses/FrontVynils/assets/142438341/a2e92ca3-b49e-4eaa-91c4-428379cb01cd">
<img width="1491" alt="Captura de pantalla 2024-05-24 a la(s) 9 57 51 p m" src="https://github.com/asmeneses/FrontVynils/assets/142438341/d5773a11-3788-4742-b303-6a71911b3aad">


### Conclusión
El uso de singleton caching para los ViewModel en Android Compose es una estrategia eficaz para mejorar el rendimiento de las aplicaciones, especialmente en términos de manejo de memoria y fluidez en la interfaz de usuario. Esta técnica debe considerarse en cualquier proyecto que requiera un alto rendimiento y una experiencia de usuario optimizada.


***


## Diseño de la Aplicación
### Optimización del Repository mediante Interface Segregation e Inyección de Dependencias
En este proyecto, se optimizó la capa de Repository implementando una estrategia de **Interface Segregation** junto con **Inyección de Dependencias**. Esta combinación de técnicas no solo mejora la arquitectura del código, sino que también facilita enormemente el proceso de pruebas unitarias y de integración.

### Descripción
Interface Segregation y Inyección de Dependencias son principios de diseño que ayudan a crear sistemas más mantenibles y testables.

### Implementación
La implementación de estas técnicas se llevó a cabo de la siguiente manera:

1. **Creación de Interfaces Específicas**: Se definieron interfaces para las diferentes operaciones del Repository. Por ejemplo, una interfaz para operaciones de lectura y otra para operaciones de escritura.

<img width="410" alt="Captura de pantalla 2024-05-24 a la(s) 10 39 43 p m" src="https://github.com/asmeneses/FrontVynils/assets/142438341/6cb57147-a4b7-4565-8c50-7c38bd5f6b72"> <img width="527" alt="Captura de pantalla 2024-05-24 a la(s) 10 40 07 p m" src="https://github.com/asmeneses/FrontVynils/assets/142438341/10466f1c-a3ab-43dd-8437-7b55b2fcaf2d">

>
2. **Inyección de Dependencias**: Se utilizó el sistema tradicional de pasar las dependencias en el constructor para gestionar las instancias de los Repository. Esto permite que los componentes que dependen de un Repository reciban una implementación adecuada sin conocer los detalles de su creación.

<img width="505" alt="Captura de pantalla 2024-05-24 a la(s) 10 42 10 p m" src="https://github.com/asmeneses/FrontVynils/assets/142438341/ba05895f-a8ce-43dd-b02f-e572ed868d68"> <img width="536" alt="Captura de pantalla 2024-05-24 a la(s) 10 42 25 p m" src="https://github.com/asmeneses/FrontVynils/assets/142438341/3aee2003-ff2a-42d4-8a15-d03921e5f91c">

>
3. **Facilitación de Pruebas**: La combinación de estas técnicas hace que las pruebas sean más fáciles y eficientes. Al definir interfaces específicas, es posible crear mocks o stubs que implementen estas interfaces. Durante las pruebas, se pueden inyectar estos mocks en lugar de las implementaciones reales, permitiendo que los tests utilicen datos simulados en lugar de datos del backend.

### Beneficios
1. **Mejor Mantenibilidad**: Las interfaces pequeñas y específicas hacen que el código sea más fácil de entender y mantener.

2. **Alta Testabilidad** : La inyección de dependencias y la capacidad de usar mocks facilitan la creación de pruebas unitarias y de integración.

3. **Desacoplamiento**: Los componentes están menos acoplados entre sí, lo que mejora la modularidad y la flexibilidad del sistema.

4. **Eficiencia en el Desarrollo**: Al poder probar componentes individuales de manera aislada, se reduce el tiempo de desarrollo y se incrementa la calidad del código.

### Conclusión
La implementación de Interface Segregation e Inyección de Dependencias en la capa de Repository no solo mejora la estructura y mantenibilidad del código, sino que también facilita enormemente el proceso de pruebas. Estas técnicas son esenciales para desarrollar aplicaciones escalables, testables y fáciles de mantener.

## Pruebas
Se realizaron pruebas e end to end con el fin de revisar la integración de todos los componentes de la aplicación

https://github.com/asmeneses/FrontVynils/assets/142438341/c739aa07-ff26-46ab-9e71-c32d73183cfa

***

## Análisis de Accesibilidad

Para el análisis de accesibilidad de la aplicación, se inicio la inspección del código desde el "Code inspector" de Android Studio donde se evidencia que la sección de "Android Lint" no muestra errores, precauciones o sugerencias por aplicar al proyecto como se evidencia a continuación:

<img src="https://github.com/asmeneses/FrontVynils/assets/142367201/d4f86af6-6da4-444c-ac81-15a0ac1ca9da" alt="Code inspector" width="700" />

Por otro lado en el análisis obtenido con _Accessibility Scanner_ ejecutado desde un dispositivo Android nos arrojo algunas pocas mejoras visuales de contraste como la siguiente (primera imagen), donde la relación de contraste entre el color del botón y la letra dentro de este no era la más apropiada, por lo que se realizo la mejora sugerida y se corrigió el contraste haciendo el color del botón un poco mas oscuro sin llegar a afectar el contraste con el fondo de la aplicación, y al ejecutar nuevamente el análisis de accesibilidad, observamos que esta sugerencia desaparece (segunda imagen).

<img src="https://github.com/asmeneses/FrontVynils/assets/142367201/2b986a13-90d9-4de9-9611-31785d24b2f0" alt="Contrast1" width="335" />
<img src="https://github.com/asmeneses/FrontVynils/assets/142367201/b7b54277-7867-489e-891f-c5b3ee6732c5" alt="Contrast" width="365" />

Se obtuvieron sugerencias como la siguiente imagen con los botones en cuanto al tamaño del elemento clickeable, lo cual parece un poco extraño ya que la totalidad del botón es funcional y clickeable como se puede evidenciar en pruebas realizadas por lo que se omitió este tipo de advertencias.

<img src="https://github.com/asmeneses/FrontVynils/assets/142367201/4aff582f-660d-4ce1-b3b0-ec879a62dd84" alt="Button" width="350" />

Se corrigieron otros posibles problemas de accesibilidad de contraste que no aparecieron en la aplicación utilizada como el contraste de la letra en la vista de detalle de artista o de coleccionista, donde se evidencia que el color de la letra presenta problemas de contraste como se evidencia en la primera imagen, en la versión corregida (segunda imagen), el contraste de la letra con el fondo de la aplicación mejora significativamente evitando problemas de accesibilidad de contraste.

<img src="https://github.com/asmeneses/FrontVynils/assets/142367201/b5dbb125-08e0-4a7a-826e-72203ab20bf6" alt="Contrast3" width="350" />
<img src="https://github.com/asmeneses/FrontVynils/assets/142367201/760809c5-435a-4236-b116-06c90ebe14cb" alt="Contrast4" width="350" />


Finalmente en comparación a la prueba de accesibilidad realizada la primera vez, se lograron corregir o mejorar 21 sugerencias de accesibilidad como se observa en el historial de resultados de la aplicación, mejorando así un 84% la accesibilidad de la aplicación.

<img src="https://github.com/asmeneses/FrontVynils/assets/142367201/e8e198e5-889d-4686-b35a-ebb1d9944fdc" alt="Accessibility result" width="600" />

***

## Grafica de velocidad del equipo

|   Fechas   | Puntos de HU Planeados | Puntos de HU realizados |
|:----------:|:----------------------:|:-----------------------:|
| 13/05/2024 | 8                      | 8                       |
| 14/05/2024 | 8                      | 8                       |
| 15/05/2024 | 7                      | 8                       |
| 16/05/2024 | 7                      | 7                       |
| 17/05/2024 | 6                      | 7                       |
| 18/05/2024 | 5                      | 6                       |
| 19/05/2024 | 5                      | 5                       |
| 20/05/2024 | 4                      | 4                       |
| 21/05/2024 | 3                      | 3                       |
| 22/05/2024 | 2                      | 3                       |
| 23/05/2024 | 1                      | 1                       |
| 24/05/2024 | 1                      | 0                       |
| 25/05/2024 | 0                      | 0                       |

![image](https://github.com/asmeneses/FrontVynils/assets/142367201/b38f20c9-f8b0-44ac-b035-db30959e53bd)

### Conclusiones

El análisis de la velocidad del equipo sugiere que:

* Planeación Efectiva: En general, la planificación fue bastante buena, con la mayoría de los días cumpliendo o superando los puntos planeados.
* Rendimiento del Equipo: El equipo mostró un rendimiento sólido al inicio y mantuvo una consistencia notable en la entrega de puntos de HU, lo que refleja una buena coordinación y manejo del trabajo.
* Ajustes y Adaptaciones: La disminución gradual de puntos planeados indica una capacidad de adaptación del equipo, ajustando las expectativas conforme avanzaba el sprint.

Finalmente se logro dar cierre al sprint de manera satisfactoria, el equipo logro coordinar sus tareas de mejor manera que en los Sprint anteriores, así como organizarse para completar la implementación de las HU propuestas en el tiempo estipulado del Sprint.