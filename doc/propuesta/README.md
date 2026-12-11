# Propuesta de trabajo práctico, Cargador Li-ion TP4056 (réplica)

Documentación de la propuesta acordada para el TP integrador de **DCI (CESE, FIUBA)**, cursada OCT–NOV–DIC 2026.

## Modalidad y referencia principal

| Campo                         | Valor                                                                                                                                                                 |
|-------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Modalidad**                 | **Réplica** (rediseño en KiCad 10 de un cargador monocelda conocido)                                                                                                  |
| **Repositorio de referencia** | [Cyclone-92/TP4056-LiPo-charger-with-DW01A-and-FS8205A-MOSFET-protection](https://github.com/Cyclone-92/TP4056-LiPo-charger-with-DW01A-and-FS8205A-MOSFET-protection) |
| **Proyecto propio (KiCad)**   | `pcb/battery-charger/` en este repositorio                                                                                                                            |

El diseño original de Cyclone-92 combina:

- **TP4056**: carga lineal CC/CV hasta ~1 A para una celda Li-ion/LiPo (4,2 V).
- **DW01A**: IC de protección (sobrecarga, sobredescarga, sobrecorriente).
- **FS8205A**: par de MOSFET N de canal doble en el camino de batería, gobernados por el DW01A.

Referencias complementarias (misma topología, explicación didáctica):

- [Mischianti - Li-po battery charger with TP4056](https://mischianti.org/tp4056-lipo-battery-charger-high-resolution-pinout-datasheet-and-specs/)

## Objetivo del circuito

Construir una **placa de carga y protección para una celda 18650** (3,7 V nominal), alimentada desde **USB 5 V**, con:

- Indicación de estado de carga (LEDs en `CHRG` / `STDBY` del TP4056).
- Protección de pack en el terminal negativo (`BAT−`) mediante DW01A + FS8205A.
- Salida de celda accesible en redes globales `BAT+` y `BAT−` (holder 18650 en el diseño propio).

## Adaptaciones respecto al original (Cyclone-92 )

| Aspecto             | Referencia Cyclone-92            | Este TP                                                             |
|---------------------|----------------------------------|---------------------------------------------------------------------|
| Conector de entrada | Micro-USB / pads según su módulo | **USB-C receptáculo**, solo **VBUS + GND** (CC sin uso, `NC`)       |
| Pasivos             | Según su BOM                     | **0805**, homogeneizados                                            |
| Software            | KiCad (versión del autor)        | **KiCad 10**, esquemático por bloques funcionales                   |
| Celda               | Pads para cables                 | **Porta pilas 18650** Keystone 1042, en la cara superior            |
| Huellas / 3D        | Según su repo                    | Bibliotecas de KiCad, modelos 3D en `pcb/battery-charger/3dmodels/` |
| Mecánica            | Sin agujeros ni fiduciales       | 4 agujeros M3 y 4 fiduciales                                        |

El esquemático KiCad de referencia se guardó en este directorio como `referencia-cyclone92.kicad_sch` (copia tomada del
repositorio citado en la fecha de armado de esta carpeta).

## Imágenes del circuito / módulo de referencia

Vistas tomadas del repositorio Cyclone-92 (atribución al autor original; uso académico como documentación de réplica):

| Vista                     | Archivo local                                                                  |
|---------------------------|--------------------------------------------------------------------------------|
| Placa, frente (render 3D) | [imagenes-referencia/Front_3D_View.jpg](imagenes-referencia/Front_3D_View.jpg) |
| Placa, dorso (render 3D)  | [imagenes-referencia/Back_3D_View.jpg](imagenes-referencia/Back_3D_View.jpg)   |
| Esquemático (captura)     | [imagenes-referencia/Schematic.jpg](imagenes-referencia/Schematic.jpg)         |

### Vista rápida

![Esquemático de referencia](imagenes-referencia/Schematic.jpg)

## Esquemático de referencia (archivo)

- [TP4056-battery-charger-module-schema.pdf](TP4056-battery-charger-module-schema.pdf), esquemático declarado en el
  formulario (Mischianti).
- [referencia-cyclone92.kicad_sch](referencia-cyclone92.kicad_sch), esquemático KiCad del proyecto Cyclone-92 (solo
  de referencia, el diseño entregable es `pcb/battery-charger/`).

## Corriente de carga programada

En el diseño propio, **R3 = 1,2 kΩ** en `PROG` del TP4056 (orden de magnitud ~1 A según hoja de datos).