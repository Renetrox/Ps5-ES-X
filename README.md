<img width="1366" height="768" alt="ps5" src="https://github.com/user-attachments/assets/40e7d8c6-4c25-4a23-ae9c-5351b741acb0" />


## Colecciones y carátulas de respaldo

**TEST (2026-11-27):** nombre del sistema sobre la carátula genérica habilitado
para pruebas en `main`. XML y recursos verificados; pendiente de validación visual
en ES-X, especialmente con nombres largos y ambos layouts.

Los metadatos por sistema son opcionales para que las colecciones sin descripción
conserven el diseño. El carrusel de sistemas utiliza `_default_sys.png` cuando
falta una carátula. En ese caso muestra el nombre del sistema sobre la carpeta
blanca de respaldo, como Riescade, sin superponer nombres en las carátulas propias.
Este comportamiento es común a todos los layouts y requiere una versión de ES-X
con soporte para `showFallbackName`. Los logos pequeños conservan sus imágenes de respaldo sin
nombres superpuestos; los carruseles de juegos mantienen su configuración original.
Las animaciones y videos del más jugado se conservan.

Los layouts seleccionables siguen siendo Batman y Particles. Después de actualizar,
vuelve a aplicar tu layout para copiar su plantilla al XML activo.
