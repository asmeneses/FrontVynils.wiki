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

<img width="448" alt="Captura de pantalla 2024-05-24 a la(s) 10 13 27 p m" src="https://github.com/asmeneses/FrontVynils/assets/142438341/2b2962d9-650f-44c8-8f17-d85577ed0461">
<img width="634" alt="Captura de pantalla 2024-05-24 a la(s) 10 11 30 p m" src="https://github.com/asmeneses/FrontVynils/assets/142438341/2d53877f-b5dd-40d9-833f-d3d1a1782dd6">

### Resultados (Perfilamiento y análisis desempeño)
Esta optimización ha permitido una mejora notable en el desempeño de la aplicación, proporcionando una experiencia de usuario más fluida y reduciendo el consumo de recursos del sistema. La técnica de singleton caching para los ViewModel se ha convertido en un componente esencial para garantizar la escalabilidad y eficiencia de la aplicación.

1. Bajo consumo de CPU
2. Bajo consumo de Memoria RAM
3. Bajo consumo de Energía

<img width="1490" alt="Captura de pantalla 2024-05-24 a la(s) 9 57 33 p m" src="https://github.com/asmeneses/FrontVynils/assets/142438341/a2e92ca3-b49e-4eaa-91c4-428379cb01cd">
<img width="1491" alt="Captura de pantalla 2024-05-24 a la(s) 9 57 51 p m" src="https://github.com/asmeneses/FrontVynils/assets/142438341/d5773a11-3788-4742-b303-6a71911b3aad">


### Conclusión
El uso de singleton caching para los ViewModel en Android Compose es una estrategia eficaz para mejorar el rendimiento de las aplicaciones, especialmente en términos de manejo de memoria y fluidez en la interfaz de usuario. Esta técnica debe considerarse en cualquier proyecto que requiera un alto rendimiento y una experiencia de usuario optimizada.