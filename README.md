# Proyecto Final VLSI — Sintetizador musical

Sintetizador musical digital desarrollado en VHDL con Quartus Prime
para la tarjeta FPGA DE10-Lite, como proyecto final de Diseño Digital VLSI.

## Autores

- Carlos Fernando Carballido Carrillo
- Raúl Haziel Sánchez Soperanes

## Descripción

Nuestro proyecto permite tocar 24 notas musicales mediante dos
teclados matriciales de 4×4.

La FPGA detecta las teclas, genera las señales de sonido y controla
sus características. La salida pasa por un filtro y un amplificador
para escucharse en una bocina.

## Funciones

- 24 notas musicales distribuidas en dos octavas.
- Selección de onda cuadrada o triangular.
- Control de volumen.
- Metrónomo con velocidades de 60, 90, 120 y 150 BPM.
- Grabación y reproducción de secuencias de hasta 64 eventos.
- Visualización del estado del sistema mediante LED y displays.

La memoria guarda las notas, los silencios y sus duraciones.
Las secuencias se pierden al apagar o reiniciar el sistema.

## Materiales utilizados

- Tarjeta FPGA DE10-Lite.
- Dos teclados matriciales de 4×4.
- Protoboard.
- Cables y jumpers de conexión.
- Resistencias y capacitores para el filtro de audio.
- Amplificador PAM8403.
- Fuente para protoboard MB102.
- Bocina de 8 Ω.
- Cable USB para programar la tarjeta.
- Base para colocar y organizar el montaje.

## Contenido del repositorio

- **Avance inicial:** planteamiento del proyecto y diagrama de bloques.
- **Reporte final:** explicación del diseño, materiales, desarrollo y resultados.
- **Proyecto de Quartus:** código VHDL y archivos de configuración.
- **Respaldo QAR:** archivo del proyecto para restaurarlo en Quartus Prime.
- **Video demostrativo:** explicación y demostración del funcionamiento.
- **Diagrama de bloques:** como funciona internamente todo el proyecto.

## Cómo abrir el proyecto

### Desde los archivos del proyecto

1. Descargar y descomprimir el proyecto.
2. Abrir Quartus Prime.
3. Seleccionar **File → Open Project**.
4. Abrir el archivo `.qpf`.
5. Compilar el proyecto.

### Desde el respaldo QAR

1. Abrir Quartus Prime.
2. Seleccionar **Project → Restore Archived Project**.
3. Elegir el archivo `.qar`.
4. Seleccionar una carpeta de destino y restaurar el proyecto.

Para probarlo físicamente se necesita la DE10-Lite y el montaje
externo conectado de acuerdo con la documentación.

## Video demostrativo

[Ver demostración del sintetizador VLSI en YouTube](https://youtu.be/kdPtUnYno_g)

## Lo que aprendimos

Con este proyecto relacionamos lo visto en clase con un sistema físico.
Trabajamos con máquinas de estados, lectura de teclados, generación de
señales, memoria y salida de audio.

También aprendimos a revisar el cableado y a probar cada parte por
separado antes de integrar el sistema completo.
