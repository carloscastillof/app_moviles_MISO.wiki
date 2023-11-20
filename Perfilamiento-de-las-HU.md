### Perfilamiento de las HU 🤳🏽
| HU Perfilamiento | Nombre | Descripción | Consumo de Memoria | Consumo CPU | Energy | Dispositivo | Video |
|------------------------|--------------|-----------------|-------------|-------------|-------------|-------------|-------------|
| [HU003](HU003)  | Consultar el listado de artistas | El usuario accede a la función "Consultar el listado de artistas" desde la interfaz de la aplicación. Durante esta acción, se realizará un perfilamiento utilizando el profiler de Android Studio para analizar las métricas de CPU, memoria y batería. Se busca evaluar cómo la carga de la lista de artistas impacta en el rendimiento del dispositivo, identificando posibles cuellos de botella y optimizaciones necesarias. Se prestará especial atención a la eficiencia en la recuperación y presentación de datos. |  | |  | Xiaomi Redmi Note 9S | |
| [HU004](HU004)  | Consultar la información detallada de un artista | El usuario selecciona un artista desde el listado y accede a la función "Consultar la información detallada de un artista". Durante esta acción, se utilizará el profiler de Android Studio para analizar las métricas de CPU, memoria y batería. El objetivo es evaluar la eficiencia en la carga y visualización de la información detallada del artista. Se prestará especial atención a la gestión de memoria y al rendimiento de la interfaz de usuario al mostrar datos complejos. |  
<img width="1465" alt="image" src="https://github.com/carloscastillof/app_moviles_MISO/assets/7544519/123577a0-e5e9-4a6f-81e3-41a78785cad0">

| 
<img width="1433" alt="image" src="https://github.com/carloscastillof/app_moviles_MISO/assets/7544519/71c22dfc-41c2-4dff-81ba-0c7878601f94">
| 
<img width="1465" alt="image" src="https://github.com/carloscastillof/app_moviles_MISO/assets/7544519/3a035ad8-30f6-4964-92df-2c61fad0632f">
 | Pixel 7 Pro | |
| [HU007](HU007)  | Crear un álbum | El usuario utiliza la función "Crear un álbum" llenando el formulario correspondiente. Durante este proceso, se realizará un perfilamiento con el profiler de Android Studio para analizar las métricas de CPU, memoria y batería. El objetivo es evaluar el impacto en el rendimiento del dispositivo durante la creación de un álbum, identificando posibles ineficiencias en el manejo de datos, así como la eficiencia en la gestión de recursos durante la operación de escritura en la base de datos y la actualización de la interfaz de usuario. |  |  |  | Pixel 7Pro | | 

### Consideraciones
En cada uno de los escenarios mencionados, se realizará una variante con inyección de datos. Esto implica simular situaciones en las que la cantidad de datos es considerablemente mayor de lo habitual, permitiendo evaluar cómo la aplicación maneja la carga adicional. Se analizarán las métricas de CPU, memoria y batería para identificar posibles problemas de rendimiento y la capacidad de la aplicación para escalar eficientemente con volúmenes variables de datos.