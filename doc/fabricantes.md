# Fabricantes locales y límites de fabricación

La placa es doble faz con agujeros metalizados.

Datos tomados de la información técnica publicada por cada fabricante (consulta: 11/12/2026).

| Fabricante             | Ubicación                   | Fuente                                                                                                                                  |
|------------------------|-----------------------------|-----------------------------------------------------------------------------------------------------------------------------------------|
| Ernesto Mayer S.A.     | Florida Oeste, Buenos Aires | [Información técnica](https://mayerpcb.com/informacion-tecnica.php) y [estándares (PDF)](https://mayerpcb.com/descargas/estandares.pdf) |
| JCV Circuitos Impresos | Munro, Buenos Aires         | [Parámetros de diseño](http://www.jcvcircuitos.com.ar/services.html)                                                                    |
| Eleprint               | CABA                        | [Información técnica](https://eleprint.com.ar/informacion-tecnica/)                                                                     |

## Tabla comparativa (mínimos, doble faz, cobre 1 oz)

| Parámetro                         | Mayer                  | JCV                           | Eleprint             | Más restrictivo   |
|-----------------------------------|------------------------|-------------------------------|----------------------|-------------------|
| Ancho mínimo de pista             | 0,125 mm (recom. 0,15) | 0,2 mm (estándar 0,5)         | 0,25 mm              | **0,25 mm**       |
| Separación mínima general         | 0,125 mm (recom. 0,15) | 0,2 mm (estándar 0,5)         | 0,25 mm              | **0,25 mm**       |
| Separación a planos / polígonos   | 0,15 mm (recom. 0,2)   | 0,2 mm                        | 0,3 mm               | **0,3 mm**        |
| Vía mínima (diámetro / agujero)   | 0,7 / 0,4 mm           | agujero 0,5 mm (estándar 0,7) | 1,27 / 0,7 mm        | **1,27 / 0,7 mm** |
| Corona mínima de vía              | 0,15 mm (recom. 0,25)  | 0,55 mm (estándar 0,7) (1)    | 0,3 mm               | ver (1)           |
| Agujero mínimo                    | 0,25 mm                | 0,5 mm                        | 0,7 mm               | **0,7 mm**        |
| Cobre a borde de placa            | 0,3 mm                 | 0,2 mm (estándar 0,3)         | 0,38 mm (recom. 0,4) | **0,4 mm**        |
| Serigrafía: trazo / altura mínima | 0,125 mm / 0,8 mm      | 0,2 mm / 1,2 mm               | 0,15 mm / 1,3 mm     | **0,2 / 1,3 mm**  |

## Comparación con el diseño actual

| Parámetro                | Diseño actual                        | Cumple con los tres                                       |
|--------------------------|--------------------------------------|-----------------------------------------------------------|
| Ancho de pista           | 0,5 mm (señales) y 1,0 mm (potencia) | Sí                                                        |
| Separación general       | 0,2 mm                               | No, Eleprint pide 0,25 mm                                 |
| Separación a planos      | 0,2 mm                               | No, Eleprint pide 0,3 mm                                  |
| Vías                     | 0,9 / 0,4 mm                         | Solo Mayer. JCV pide agujero de 0,5 y Eleprint 1,27 / 0,7 |
| Vías térmicas del TP4056 | 0,6 / 0,3 mm                         | Solo Mayer                                                |
| Cobre a borde            | 0,5 mm                               | Sí                                                        |
| Serigrafía               | trazo 0,15 mm, altura 0,8 a 2,0 mm   | No, JCV pide trazo 0,2 y Eleprint altura 1,3 mm           |
