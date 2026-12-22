# Revisión de parámetros pendientes

Esta revisión incorpora información del manual sin asumir que una conversión entre escala de panel y bytes del equipo sea lineal.

- En el JV-2080, ocho sensibilidades de velocidad muestran extremos −100 y +150 en las tablas. La versión anterior asignaba un paso de 2 sin evidencia suficiente. El paso y la transformación se marcan como desconocidos y se desactiva la escritura de esos bindings hasta verificar la tabla completa.
- En Master Tune del JV-2080 se añaden los extremos 427,4 y 452,6 Hz de la p. 188. Los valores intermedios siguen pendientes.
- En el JD-08 se estructuran los extremos de varios controles de ecualización y efectos, afinación general, tiempos de delay, chorus y phaser. El paso y la codificación siguen pendientes.
- En el JD-08 se incorporan valores especiales documentados para velocity REAL, gate tie, canal OFF, LFO delay REL y aftertouch. No se asignan equivalencias MIDI o SVD sin pruebas.
- En el D-110 se mantiene pendiente la lectura precisa de los extremos de frecuencia de Master Tune por la calidad del escaneo.

Los tres archivos siguen siendo borradores. Esta revisión inicial no agotó el cotejo ni incluyó una comprobación física. Para el trabajo posterior, véanse [EFX del JV-2080](../../models/roland/jv-2080/EFX.md) y [cotejo del D-110 y JD-08](cotejo-d110-jd08.md). Las pruebas necesarias y el alcance previo se conservan en [los catálogos](catalogos.md).
