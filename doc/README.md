# Documentación del diseño

Cargador Li-ion TP4056 con protección DW01A / FS8205A (réplica). Proyecto KiCad en `pcb/battery-charger/`.

* [propuesta/README.md](propuesta/README.md): propuesta, circuito de referencia y adaptaciones respecto al original.
* [fabricantes.md](fabricantes.md): fabricantes locales y tabla comparativa de límites de fabricación.
* Licencia: CERN-OHL-S-2.0, ver [LICENSE](../LICENSE) en la raíz del repositorio.

## Justificación de las decisiones de diseño

### Placa doble faz

* Con dos caras, los cruces se resuelven con vías en lugar de puentes de alambre, suele ser mas simple de rutear.
* Permite relleno de GND en las dos caras: retorno de corriente corto y disipación del TP4056, que trabaja con hasta 1
  A.

### Tamaño de la placa

La placa mide 116 × 60 mm (unos 70 cm²), por encima de la referencia de 5 cm² del enunciado, que es un criterio
flexible. El módulo original no tiene porta pilas, y la celda se conecta con cables. En este diseño la celda va en un
porta pilas Keystone 1042 para 18650, cuya huella ocupa unos 88 × 22 mm por sí sola. El resto de la superficie aloja el
circuito, los cuatro agujeros M3 y los fiduciales con margen al borde.

### Símbolo propio del FS8205A

Las bibliotecas de KiCad no tienen un símbolo para el FS8205A. El símbolo `FS8205`
está en la biblioteca del proyecto `pcb/battery-charger/battery-charger.kicad_sym`, con los pines según la hoja de datos
([info/FS8205A.pdf](../info/FS8205A.pdf)). La huella es la estándar de KiCad, `Package_TO_SOT_SMD:SOT-23-6`. Es el
único símbolo que no viene de las bibliotecas de KiCad.

### Huellas modificadas (J1 y U1)

Todas las huellas son de las bibliotecas de KiCad. Dos se modificaron en la placa, y por eso el DRC muestra dos
advertencias `lib_footprint_mismatch`, esperadas:

* **U1, TP4056**: las vías térmicas del pad central pasaron de
  0,5 / 0,2 mm a 0,6 / 0,3 mm. E. Mayer perfora desde 0,25 mm, así que no puede hacer un agujero de 0,2 mm. Con 0,3 mm
  queda dentro de su rango, y la corona de 0,15 mm es su mínimo.
* **J1, USB-C**: las dos líneas laterales de serigrafía se
  acortaron 0,2 mm en cada punta. En la huella original pisan la abertura de máscara de los pads del blindaje, y esa
  parte de la serigrafía no se imprimiría.

Los cambios se hicieron solo en la placa, sin crear una biblioteca de huellas propia, para seguir usando las bibliotecas
de KiCad.
