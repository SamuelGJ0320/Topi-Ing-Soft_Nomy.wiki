## **Normalización de modelos**

Se aplicó el patrón de diseño Normalización de modelos usando herencia con modelos abstractos de Django.

Se identificó que los modelos Review y Reservation compartían campos comunes (restaurant, user, created_at). Para evitar duplicación de código y mejorar la mantenibilidad del proyecto, se creó un modelo base llamado RestaurantInteraction, del cual ambos modelos heredan.

Permitiendo tener una arquitectura más limpia y coherente, reutilizar lógica futura, facilitar cambios estructurales que impacten múltiples modelos relacionados.


## **Vistas CRUD**

Se implementó el patrón de diseño Vistas CRUD con controladores utilizando las vistas genéricas basadas en clases (Class-Based Views) de Django.

Este patrón mejora la organización del código, separa cada acción del ciclo CRUD en clases distintas, facilita la reutilización y mantiene la coherencia arquitectónica del proyecto.

Además, se personalizó el método form_valid() para asociar automáticamente al usuario autenticado con cada review, cumpliendo principios de responsabilidad y seguridad.