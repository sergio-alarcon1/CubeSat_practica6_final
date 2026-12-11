# Informe de verificación de PCB3 COMMS

**CubeSat UD34 · Equipo 7 · Práctica 6 · Revisión 1.0**  
**6 de diciembre de 2026, hora de Bogotá. Altium Designer 26.9.1 (10).**

El DRC ampliado dio **18 violaciones activas**, todas por puntos de prueba, y **8 excepciones persistentes** de serigrafía de U1. El MPN guardado de F1 corresponde a **125 mA** y entra en conflicto con los **1,25 A** solicitados. El ZIP de cotización conserva tres trazos de Top Overlay de U1 que cruzan el borde. La liberación de fabricación y ensamblaje queda pendiente de esos hallazgos. Alcance académico de diseño e integración preliminar.

## Estado de ejecución

| Tarea | Estado | Resultado |
|---|---|---|
| 1. Respaldo y restricciones | COMPLETADA | Copia de 52 archivos verificada por SHA‑256 y copia de los dos miembros externos. |
| 2. Geometría, inventario y reglas | PARCIAL | Geometría, stackup, alturas del STEP, fijaciones, redes y reglas comprobados. Color y acabado de fabricación pendientes. |
| 3. DRC definitivo | COMPLETADA | Dos corridas nativas. La ampliada ejecutó 31 comprobaciones y devolvió 18 activas y 8 excepciones. |
| 4. Integridad de señal y potencia | PARCIAL | Geometría, retornos, paralelismo y estimaciones analíticas calculados. Flancos, transitorios y temperatura pendientes de ensayo. |
| 5. STEP | COMPLETADA | AP214 reabierto en Open CASCADE. Preserva placa y 14 grupos de componentes, incluido el SMA. |
| 6. Gerber X2 | COMPLETADA | Ocho imágenes y un perfil cerrado verificados. Serigrafía exterior reportada. |
| 7. NC Drill | COMPLETADA | PTH/NPTH, tabla y plano. Se conciliaron 66 perforaciones. |
| 8. BOM | PARCIAL | CSV y XLSX conciliados. F1 y confirmación del MPN de C1 pendientes. |
| 9. Pick and Place | COMPLETADA | CSV nativo y tabla combinada con centros, coordenadas de referencia y SMD/THT. |
| 10. Draftsman | PARCIAL | Dos editables y sus PDF nativos. Cotas y notas completas en el PDF complementario. |
| 11. OutJob | PARCIAL | Siete contenedores guardados desde Altium. Generación de Pick and Place comprobada. Pendiente la ejecución del conjunto completo con OutJob. |
| 12. Carpetas y ZIP | COMPLETADA | Estructura solicitada y ZIP con ocho Gerber X2 y dos Excellon. |
| 13. Informe y verificación de archivos | COMPLETADA | Se verificaron rutas absolutas y tamaños positivos. |

## Proyecto y respaldo

El respaldo previo está en **C:\Users\Public\Documents\Altium\PCB3_COMMS_Respaldo_20261206_121717**. Incluye el historial y el DRC anterior. La carpeta **_Referencias_del_proyecto** contiene solo el esquemático y la biblioteca externos que PCB3_COMMS.PrjPcb declara como miembros. El DRC y los exportadores actualizaron las salidas habituales de Altium. Los Draftsman y el OutJob nuevos quedaron asociados al proyecto abierto en la sesión. La definición de proyecto guardada y los tres documentos de diseño conservan sus hashes iniciales.

| Documento guardado | SHA-256 igual al respaldo |
| --- | --- |
| C:\Users\Public\Documents\Altium\PCB3_COMMS\COMMS.PcbDoc | D64B57A495F4F48A46E1B3B461427DF9616BA3FB598CF7E512A20A11BAB72F23 |
| C:\Users\Public\Documents\Altium\PCB3_COMMS\PCB3_COMMS.PrjPcb | DE7EDA2894E435FB45B7747ABEDD0A8B455152F11C5E0C0042E0F7D1729317AF |
| C:\Users\Public\Documents\Altium\p6_v07_Arias_Jimenez\Libraries\E22_archivos_para_Altium\COMMS.SchDoc | 94A1FD54A07F05F04A4EA8EBB8FED3CFB42D1C7F9DBD9BA5A5F32744E1F1DD55 |
| C:\Users\Public\Documents\Altium\p6_v07_Arias_Jimenez\Libraries\E22_archivos_para_Altium\COMM-TH_E22-400T30D.PcbLib | C283651D177430E88DF6B9C406BCB072AF59979DC0E1E73AB672811246E0A0AF |

## Perfil, mecánica y perforaciones

- **Sustrato con extensiones:** 55,7530 × 42,9006 mm. El perfil presenta 15 segmentos rectos, dos recortes principales y el chaflán diagonal del recorte inferior. El perfil Gerber tiene un único lazo cerrado y coincide con los 15 vértices de Altium con discrepancia máxima de redondeo inferior a 0,000015 mm.
- **Área dentro del perfil:** 1947,829616 mm². Al restar las áreas circulares nominales de las 66 perforaciones quedan 1918,11979 mm² de área proyectada. La estadística rápida de 2391,8372 mm² corresponde al rectángulo envolvente.
- **Origen:** (0, 0) mm para fabricación y montaje, en el vértice inferior izquierdo. En coordenadas globales de Altium se encuentra en (1000, 1000) mil, o (25,4 / 25,4) mm.
- **Envolvente del conjunto STEP:** 68,1736 × 42,9010 × 22,5000 mm. El SMA llega unos 12,4206 mm más allá del extremo derecho del sustrato. La envolvente del coaxial y su radio de curvatura dependen de la integración mecánica.
- **Alturas sobre las caras:** 13,0000 mm por la cara superior, correspondientes al modelo de C1, y 7,9000 mm por debajo de la inferior, correspondientes al modelo de U1. Los 14 componentes están colocados en Top. La cota inferior incluye salientes de terminales y cuerpos de los modelos.
- El STEP se abrió en Open CASCADE. Contiene un ensamble PCB con un cuerpo Board y 14 grupos con designadores, incluidos C1, J201, J202 y U1 con SMA integrado. Los tres cilindros NPTH de Ø 2,2 mm aparecen en Board. El STEP redondea algunas dimensiones a micras. Usar Gerber y Excellon para las cotas de fabricación.
- C2–C5 se representan mediante extrusiones. U1 usa un modelo de familia E22/E32 compartido. C1, F1 y R1/R2 tienen modelos geométricos con nombres de referencias eléctricas diferentes de las requeridas o descritas. Los demás cuerpos 3D estaban embebidos. [EBYTE E22-400T30D](https://www.ebyte.com/product/934.html)

| Agujero | X relativa mm | Y relativa mm | X global mm | Y global mm | Ø mm | Tipo |
|---|---:|---:|---:|---:|---:|---|
| MH1 | 3,3528 | 39,8272 | 28,7528 | 65,2272 | 2,2000 | NPTH |
| MH2 | 51,9684 | 39,9542 | 77,3684 | 65,3542 | 2,2000 | NPTH |
| MH3 | 52,0954 | 7,7216 | 77,4954 | 33,1216 | 2,2000 | NPTH |

Los Excellon usan mm, formato 4:4 y origen relativo. Gerber X2 usa mm, formato 4:5 y el mismo origen. Se cruzaron MH1, MH2 y MH3 con los tres taladros del Excellon NPTH. PTH incluye T01 Ø 0,3048 mm × 40, T02 Ø 0,8000 mm × 2, T03 Ø 0,9000 mm × 15, T04 Ø 1,0000 mm × 2 y T05 Ø 1,0200 mm × 4. NPTH contiene T06 Ø 2,2000 mm × 3. Todos son circulares y pasantes.

## Stackup e inventario

| Capa física | Material | Espesor mm | εr guardada |
|---|---|---:|---:|
| Top Solder | Solder Resist | 0,0101600 | 3,500 |
| Top Layer | Cobre | 0,0355600 | |
| Dielectric 1 | FR‑4 | 1,5085568 | 4,800 |
| Bottom Layer | Cobre | 0,0355600 | |
| Bottom Solder | Solder Resist | 0,0101600 | 3,500 |
| **Total** | | **1,5999968** | |

Núcleo y cobres suman 1,5796768 mm. Top/Bottom Overlay y Top/Bottom Paste son capas de documentación/proceso sin espesor registrado. Los 1,4 mil de cobre por cara corresponden al nominal de 1 oz. Draftsman muestra las máscaras en verde en su leyenda. El color verde de fabricación y el acabado ENIG son requisitos aún por confirmar con el fabricante.

| Objeto | Cantidad |
|---|---:|
| Componentes | 14 (8 SMD, 6 THT) |
| Pads | 45 (42 de componentes, 3 NPTH libres) |
| Redes nombradas en PCB | 9 |
| Segmentos de pista en cobre con red | 90 (todos en Top) |
| Objetos Track totales | 291 (201 en capas no conductoras) |
| Vías | 40 GND pasantes Top–Bottom |
| Polígonos | 2 (GND_TOP y GND_BOTTOM) |
| Conexiones pendientes de enrutamiento | 0 |

Vías de Ø exterior **0,7112 mm** y taladro **0,3048 mm**, con anillo radial geométrico de **0,2032 mm**. El taladro y la asignación de capas confirman que son pasantes. La clasificación «enterrada» del resumen rápido de Electronics AI fue inconsistente con esa evidencia.

| Clase | Redes |
|---|---|
| GROUND | GND |
| DIGITAL_SIGNALS | UART_COMMS_TX, UART_COMMS_RX, AUX_COMMS, RAD_M0, RAD_M1 |
| POWER_3V3 | 3V3_CFG |
| POWER_5V | 5V_SYS, 5V_RAD |
| All Nets | Superclase de las nueve redes |

## Paridad esquemático–PCB y BOM

Electronics AI compiló los componentes y se cruzaron 14 designadores y 42 pares pin/pad. Coinciden las **37 asignaciones de red funcionales**. U1.8–U1.11 (EH) y U2.4 (NC) tienen cada uno una red implícita de un solo pin en el esquemático y un pad sin red en PCB. Confirmar con el dibujo mecánico del módulo la función de EH. El compilador mostró **Net 5V_RAD has no driving source** y avisos de objetos fuera de rejilla. La ruta J202–F1–U1/U2 existe en la netlist y el cobre. Queda pendiente revisar la intención y los tipos eléctricos que provocan el mensaje ERC.

- **F1.** Comment y Description indican 1,25 A. Manufacturer Part Number **0451.125MRL**, Fuse Current **0.125A**, Value **1.7Ω** y modelo 3D corresponden al componente de 125 mA. La referencia SMD requerida de 1,25 A es **04511.25MRL**. La BOM registra el MPN guardado y resalta el requerido en la columna MPN de revisión. [Littelfuse serie 451/453](https://www.littelfuse.com/assetdocs/fuse-451-and-453-datasheet?assetguid=533cd5cc-956c-4243-867f-6ab5a62f6ba1) · [Referencia de 1,25 A](https://www.mouser.com/en/ProductDetail/Littelfuse/04511.25MRL)
- **C1.** El símbolo asigna pin 1 cátodo a GND y pin 2 ánodo a 5V_RAD. En Top a 180°, el pad cuadrado 1 es GND y el circular 2 es 5V_RAD. Paso medido de 3,5000 mm. Su STEP Panasonic EEUFK1V181 representa un FK-A de 180 µF/35 V con tamaño nominal Ø8 × 11,5 mm. El Panasonic EEUFR1A471 coincide con 470 µF/10 V y con las especificaciones guardadas de tamaño, paso, 950 mA y 56 mΩ. Se propone como candidato porque el componente del esquemático carece de MPN comercial en los parámetros leídos. En la pieza física la franja negativa debe quedar en el pad 1. [Panasonic FR-A EEUFR1A471](https://na.industrial.panasonic.com/products/capacitors/aluminum-electrolytic-capacitors/lineup/aluminum-electrolytic-capacitors-radial-lead-type/series/83367/model/83627) · [Panasonic FK-A EEUFK1V181](https://industrial.panasonic.com/content/data/CP/PDF/S_Alm_A_cap_catalog_am.pdf#page=53)
- La BOM deja vacíos fabricante, MPN o proveedor cuando faltan datos de soporte. Para los JST se usó la referencia consignada en Comment. El proveedor y número de proveedor de U1 provienen del esquemático. Se excluyeron los tres agujeros libres y los demás objetos de PCB.
- El CSV de posicionamiento combinado conserva Center-X/Center-Y nativos y Ref X/Ref Y en mm. Las dos parejas están referidas al mismo origen. Las 14 rotaciones y capas coinciden con la salida nativa. Confirmar la convención de giro y punto de toma en la máquina.

## DRC y reglas

| Corrida | Hora de Bogotá | Comprobaciones ejecutadas | Activas | Excepciones | Avisos DRC |
|---|---|---:|---:|---:|---:|
| Configuración Batch guardada | 12:19:30 | 22 | 0 | 8 | 0 |
| Batch ampliado | 12:47:51 | 31 | **18** | **8** | 0 |

Para la segunda corrida activé temporalmente las comprobaciones Batch Component Clearance, Differential Pairs Routing, Layer Pairs, Routing Layers, Routing Via Style y las cuatro comprobaciones de estilo/uso de los testpoints de fabricación y ensamblaje. El PcbDoc guardado conserva sus reglas, prioridades, consultas y excepciones. El motor solo enumera instancias con comprobación aplicable. El inventario también incluye reglas de configuración del trazador y del editor.

**FabricationTestPointUsage** exige un testpoint de fabricación por red y reportó nueve faltantes. **AssemblyTestPointUsage** exige uno de ensamblaje por red y reportó otros nueve faltantes. Las nueve redes de la tabla de clases están afectadas por ambas reglas. Se conservaron todas como activas. Clearance, cortos, redes sin completar, geometría de vías, pares de capas, máscara, anillo anular, Component Clearance y altura dieron cero en el DRC ampliado.

### Excepciones de Board Outline Clearance

Se cruzaron los ocho índices almacenados en WaivedViolations con líneas reales de **Top Overlay de U1**, cada una sin red. La restricción aplicable es **20 mil = 0,508 mm** según los parámetros guardados y la comparación de Altium. El descriptor genérico de la regla muestra Gap=0mm. En cobre exportado medí una separación mínima de 0,50798 mm en ambas caras, consistente con la resolución CAM, y cero área de cobre fuera del perfil.

| Índice Track | Inicio X/Y (mm) | Final X/Y (mm) | Ancho mm | Área fuera mm² |
| --- | --- | --- | --- | --- |
| 102 | (12,4953 / 10,9870) | (55,4952 / 10,9870) | 0,254 | 0,00000 |
| 103 | (55,4952 / 10,9870) | (55,4952 / 12,8870) | 0,254 | 0,00000 |
| 104 | (55,4952 / 12,8870) | (67,9952 / 12,8870) | 0,254 | 3,13484 |
| 105 | (67,9952 / 12,8870) | (67,9952 / 19,0870) | 0,254 | 1,62543 |
| 106 | (55,4952 / 19,0870) | (67,9952 / 19,0870) | 0,254 | 3,13484 |
| 107 | (55,4952 / 19,0870) | (55,4952 / 34,9870) | 0,254 | 0,00000 |
| 108 | (12,4953 / 34,9870) | (55,4952 / 34,9870) | 0,254 | 0,00000 |
| 110 | (55,4952 / 12,8870) | (55,4952 / 19,0870) | 0,254 | 0,00000 |

La serigrafía superior fuera de la placa ocupa aproximadamente **7,787 mm²** y llega a X=68,1222 mm. Tres líneas de la silueta del SMA cruzan el perfil. La serigrafía inferior quedó dentro del contorno. El ZIP conserva la serigrafía superior tal como la produjo Altium.

### Inventario de reglas habilitadas

La columna Batch inicial describe la selección guardada por tipo. El fichero Reglas_PCB.csv agrega los parámetros nativos por subtipo a los valores mostrados aquí. Los informes DRC indican la cobertura efectiva.

| Regla | Prioridad | Consulta 1 | Consulta 2 | Batch inicial | Restricción |
| --- | --- | --- | --- | --- | --- |
| BoardOutlineClearance | 1 | All | All | Sí | Separación efectiva de 20 mil (0,508 mm). Scope All. Véase el DRC. |
| AnnularRing_Pads | 1 | IsPad | All | Sí | Minimum Annular Ring (Minimum=0.203mm) (IsPad) |
| AnnularRing_Vias | 2 | IsVia | All | Sí | Minimum Annular Ring (Minimum=0.152mm) (IsVia) |
| Clearance_Polygon | 1 | InPolygon | All | Sí | Clearance Constraint (Gap=0.2mm) (InPolygon),(All) |
| Width_Power_5V | 1 | InNetClass('POWER_5V') | All | Sí | Width Constraint (Min=0.5mm) (Max=2mm) (Preferred=1mm) (InNetClass('POWER_5V')) |
| Width_Power_3V3 | 2 | InNetClass('POWER_3V3') | All | Sí | Width Constraint (Min=0.25mm) (Max=1mm) (Preferred=0.5mm) (InNetClass('POWER_3V3')) |
| Width_Digital | 3 | InNetClass('DIGITAL_SIGNALS') | All | Sí | Width Constraint (Min=0.2mm) (Max=0.4mm) (Preferred=0.25mm) (InNetClass('DIGITAL_SIGNALS')) |
| Width_GND | 4 | InNetClass('GROUND') | All | Sí | Width Constraint (Min=0.25mm) (Max=2mm) (Preferred=0.5mm) (InNetClass('GROUND')) |
| ComponentClearance | 1 | All | All | — | Component Clearance Constraint ( Horizontal Gap = 0.25mm, Vertical Gap = 0.254mm ) (All),(All)  |
| HoleToHoleClearance | 1 | All | All | Sí | Hole To Hole Clearance (Gap=0.5mm) (All),(All) |
| Clearance | 2 | All | All | Sí | Clearance Constraint (Gap=0.2mm) (All),(All) |
| Width_Default | 5 | All | All | Sí | Width Constraint (Min=0.2mm) (Max=0.5mm) (Preferred=0.25mm) (All) |
| Schematic Supply Nets | 1 | InNet('GND') | All | — | Supply Net(s)(InNet('GND')) |
| UnpouredPolygon | 1 | All | All | Sí | Modified Polygon (Allow modified: No), (Allow shelved: No) |
| NetAntennae | 1 | All | All | Sí | Net Antennae (Tolerance=0mm) (All) |
| SilkToBoardRegionClearance | 1 | All | All | — | Silk primitive without silk layer |
| SilkToSilkClearance | 1 | All | All | Sí | Silk to Silk (Clearance=0.152mm) (All),(All) |
| SilkToSolderMaskClearance | 1 | IsPad | All | Sí | Silk To Solder Mask (Clearance=0.152mm) (IsPad),(All) |
| MinimumSolderMaskSliver | 1 | All | All | Sí | Minimum Solder Mask Sliver (Gap=0.102mm) (All),(All) |
| DiffPairsRouting | 1 | All | All | — | Differential Pairs Uncoupled Length using the Gap Constraints (Min=0.254mm) (Max=0.254mm) (Prefered=0.254mm)  and Width Constraints (Min=0.381mm) (Max=0.381mm) (Prefered=0.381mm) (All) |
| Fanout_BGA | 1 | IsBGA | All | — | Fanout Control Rule ( (IsBGA) ) |
| Fanout_LCC | 2 | IsLCC | All | — | Fanout Control Rule ( (IsLCC) ) |
| Fanout_SOIC | 3 | IsSOIC | All | — | Fanout Control Rule ( (IsSOIC) ) |
| Fanout_Small | 4 | (CompPinCount < 5) | All | — | Fanout Control Rule ( ((CompPinCount < 5)) ) |
| Fanout_Default | 5 | All | All | — | Fanout Control Rule ( (All) ) |
| HoleSize | 1 | All | All | Sí | Hole Size Constraint (Min=0.025mm) (Max=2.54mm) (All) |
| LayerPairs | 1 | All | All | — | Pads and Vias to follow the Drill pairs settings |
| Height | 1 | All | All | Sí | Height Constraint (Min=0mm) (Max=25.4mm) (Prefered=12.7mm) (All) |
| AssemblyTestpoint | 1 | All | All | — | Assembly Testpoint Style (Under Component=Yes) (All) |
| AssemblyTestPointUsage | 1 | All | All | — | Assembly Testpoint Usage (Valid =One Required, Allow multiple per net=No) (All) |
| FabricationTestpoint | 1 | All | All | — | Fabrication Testpoint Style (Under Component=Yes) (All) |
| FabricationTestPointUsage | 1 | All | All | — | Fabrication Testpoint Usage (Valid =One Required, Allow multiple per net=No) (All) |
| RoutingTopology | 1 | All | All | Sí | Routing Topology Rule(Topology=Shortest) (All) |
| SolderMaskExpansion | 1 | All | All | — | Solder Mask Expansion (Expansion =0.051mm) (All) |
| PasteMaskExpansion | 1 | All | All | — | Paste Mask Expansion (Expansion =0mm) (All) |
| RoutingVias | 1 | All | All | — | Routing Via (MinHoleWidth=0.305mm) (MaxHoleWidth=0.406mm) (PreferredHoleWidth=0.305mm) (MinWidth=0.711mm) (MaxWidth=0.813mm) (PreferedWidth=0.711mm) (All) |
| RoutingCorners | 1 | All | All | — | Routing Corners (Style=45-Degree) (Min Setback=2.54mm) (Max Setback=2.54mm) (All) |
| RoutingLayers | 1 | All | All | — | Routing Layers(All) |
| RoutingPriority | 1 | All | All | — | TRoutingPriorityRule(Priority=0) (All) |
| PolygonConnect | 1 | All | All | — | Polygon Connect Rule(Relief Connect )(Conductor Width=0.305mm) (Relief Angle=90 Angle) (Entries=4) (Air Gap Width=0.203mm) (All),(All) |
| PlaneClearance | 1 | All | All | — | Power Plane Clearance (Clearance =0.508mm) (All) |
| PlaneConnect | 1 | All | All | Sí | Power Plane Connect Rule(Relief Connect )(Expansion=0.508mm) (Conductor Width=0.254mm) (Air Gap=0.254mm) (Entries=4) (All) |
| UnRoutedNet | 1 | All | All | Sí | Un-Routed Net Constraint ( (All) ) |
| ShortCircuit | 1 | All | All | Sí | Short-Circuit Constraint (Allowed=No) (All),(All) |

## Integridad de señales

Las longitudes se calcularon con coordenadas nativas de precisión inferior al mil y se contrastaron con Electronics AI. Las pistas digitales están en Top, sin cambios de capa y con ancho de 0,250 mm. M0 y M1 incluyen ramales. El retardo se estimó como microstrip sobre FR-4 con εr=4,8, h=1,50856 mm y εef≈3,18, que da una velocidad aproximada de 0,168 mm/ps. Es una estimación de propagación por longitud total sin carga, máscara ni discontinuidades. La RF de 436,125 MHz se transmite por el SMA integrado y el coaxial de 50 Ω. UART, AUX, M0 y M1 corresponden a la interfaz digital. Se evaluaron su geometría y retorno sin asignarles una impedancia de 50 Ω o un requisito de igualación. [EBYTE E22-xxxT30x](https://www.ebyte.com/Uploadfiles/Files/2024-10-9/202410917046106.pdf#page=7)

| Red | Capa | Segmentos | Ancho mm | Longitud mm | Retardo estimado ps |
| --- | --- | --- | --- | --- | --- |
| UART_COMMS_TX | Top | 3 | 0,250 | 9,545 | 56,8 |
| UART_COMMS_RX | Top | 3 | 0,250 | 9,529 | 56,7 |
| RAD_M1 | Top | 8 | 0,250 | 9,188 | 54,7 |
| RAD_M0 | Top | 8 | 0,250 | 12,407 | 73,8 |
| GND | Top | 17 | 0,500 | 8,159 | — |
| AUX_COMMS | Top | 3 | 0,250 | 9,512 | 56,6 |
| 5V_SYS | Top | 2 | 1,000 | 5,192 | — |
| 5V_RAD | Top | 29 | 1,000 | 47,689 | — |
| 3V3_CFG | Top | 17 | 0,500 | 68,643 | — |

La menor separación borde a borde entre pistas digitales es **0,860 mm** entre M0 y M1, cerca de JP1/JP2 y sus pull-downs. Entre J201 y U1 se observaron dos tramos paralelos largos. UART TX/RX comparten **7,953 mm** a **2,250 mm**, y RX/AUX **7,993 mm** a **2,250 mm**. En accesos de esas parejas la separación mínima baja a 1,603 y 1,617 mm, respectivamente. El mayor paralelo M0/M1 dentro de 3 mm de separación proyecta 1,525 mm a una separación de 1,900 mm. Las pistas acceden a pads con giros y estrechamientos efectivos en la transición de la geometría. La magnitud de diafonía depende también de flancos, carga, retornos y terminación.

### Planos y recorrido bajo U1

- Se reconstruyó cada imagen de cobre respetando la polaridad Gerber. La mayor región conectada mide unos **1463,97 mm² arriba** y **1648,10 mm² abajo**. Las dos incluyen los centros de las 40 vías GND y los centros de los pads GND en planta. Altium asigna ambos polígonos a GND con relleno sólido y retirada de cobre muerto. El Gerber y el Excellon respaldan la continuidad geométrica de las regiones principales que enlazan las vías.
- Se identificaron unas **28 vías de stitching bajo el cuerpo de U1**, usando el rectángulo proyectado de 43 × 24 mm. Las otras 12 quedan fuera, incluida la zona de entrada y el desacoplo. Ninguna vía pertenece a una señal o a una alimentación de 5 V/3,3 V.
- La proyección del eje de cada pista digital pierde solape con la región inferior GND durante unos **2,11–2,19 mm** en total por red, principalmente en accesos a pads y sus antipads. El GND inferior sigue conectado lateralmente. Esta proyección identifica desvíos posibles del retorno y no mide su trayectoria física.
- Bajo la proyección del cuerpo de U1 hay segmentos en Top de **1,717 mm TX**, **1,701 mm RX**, **1,684 mm AUX**, **1,324 mm M0**, **1,769 mm M1** y **10,320 mm de 5V_RAD**. La referencia inferior cubre la zona central. Verificar al montar que los terminales del módulo y su cara inferior respeten la separación frente al cobre, la máscara y las fijaciones.

## Integridad de potencia

J202.1 alimenta 5V_SYS. F1 conecta 5V_SYS con 5V_RAD. C1–C4 desacoplan 5V_RAD, que llega a U1.6 y U2.1/3. C5 desacopla 3V3_CFG, que U2 suministra a JP1/JP2. J202.2 y U1.7 son retornos GND. El TLV755P tiene especificación de salida de 500 mA. Se aplicaron los **800 mA al recorrido de 5 V hacia U1**. La corriente real de 3V3_CFG depende de su carga. [Texas Instruments TLV75533PDBVR](https://www.ti.com/product/TLV755P/part-details/TLV75533PDBVR)

### Resistencia, caída y pérdida de las pistas

Se aplicó R=ρL/(wt), con cobre de 35,56 µm y ρ=1,724×10⁻⁸ Ω·m a 20 °C. Se usaron V=IR y P=I²R. Las longitudes aproximan las uniones de ejes de pistas con terminales y pad. El cálculo excluye F1, conectores, terminales, vías, el retorno y los polígonos. Los recorridos a U2 y los lazos locales se muestran geométricamente. No se les atribuyó una carga de 800 mA.

| Tramo de cobre | Longitud mm | R mΩ | Caída a 0,8 A mV | Pérdida a 0,8 A mW |
| --- | --- | --- | --- | --- |
| J202.1–F1.1 | 5,192 | 2,517 | 2,014 | 1,611 |
| F1.2–U1.6 | 20,335 | 9,859 | 7,887 | 6,309 |
| F1.2–U2.1 | 18,509 | 8,973 | — | — |
| C1.2–U1.6 | 14,787 | 7,169 | — | — |
| C2.2–U1.6 | 4,296 | 2,083 | — | — |
| C3.2–U1.6 | 9,230 | 4,475 | — | — |
| C4.2–U2.1 | 2,386 | 1,157 | — | — |
| C5.2–U2.5 | 5,216 | 5,057 | — | — |
| U2.5–JP1.1 | 62,688 | 60,784 | — | — |
| U2.5–JP2.1 | 66,039 | 64,034 | — | — |

Desde J202.1 hasta U1.6, los dos tramos separados por F1 suman unos **12,38 mΩ, 9,90 mV y 7,92 mW** a 800 mA, tomando el tramo entero de 5V_SYS de 5,192 mm y los 20,335 mm calculados de F1.2 a U1.6. El fusible real y la impedancia de la fuente pueden dominar el presupuesto de caída en TX.

### Posición del desacoplo y lazos aproximados

La estimación suma el largo de pista en el trayecto de ida y la distancia recta entre los pads GND de retorno como límite geométrico idealizado. El cobre de retorno se distribuye por la superficie, por lo que no se infiere inductancia ni caída total de los lazos.

| Capacitor y carga | Ida mm | Separación GND mm | Lazo geométrico mm |
| --- | --- | --- | --- |
| C1 / U1 | 14,787 | 13,316 | 28,103 |
| C2 / U1 | 4,296 | 4,553 | 8,849 |
| C3 / U1 | 9,230 | 4,702 | 13,931 |
| C4 / U2 | 2,386 | 4,047 | 6,433 |
| C5 / U2 | 5,216 | 3,318 | 8,534 |

C2 es el desacoplo más cercano por recorrido hacia U1. C3 comparte su zona local. C1 queda junto a la zona de entrada/fusible y llega al pad de alimentación de U1 por unos 14,8 mm de pista. C4 y C5 rodean el regulador. Se inspeccionaron los retornos de sus pads de GND y las vías cercanas. No se realizaron simulaciones SPICE, térmicas, de forma de onda o electromagnéticas, ni ensayos de banco.

## Comprobaciones de fabricación y documentación

- **Gerber X2.** Se revisaron los atributos de función, unidades, origen, contorno exterior y capas. El ZIP contiene solamente cobre Top/Bottom, máscara Top/Bottom, serigrafía Top/Bottom, Top Paste, COMMS_Profile.gbr y dos Excellon. Altium puede generar Gerber auxiliares de taladro. Esas representaciones gráficas se excluyeron del ZIP para evitar duplicidades con los Excellon. [Salidas de fabricación de Altium](https://www.altium.com/documentation/altium-designer/preparing-for-manufacture/output-jobs/fabrication-data)
- **NC Drill.** Se conciliaron los dos Excellon con COMMS.DRR, COMMS.LDP y los centros de los NPTH. El PDF de perforaciones muestra el perfil y la tabla dimensional.
- **Draftsman.** Los editables incluyen vistas superior, inferior e isométrica de ensamblaje, plano y tabla de taladros y leyenda de stackup. Los PDF nativos conservan notas de ejemplo y campos de cajetín de las plantillas de Altium. El PDF Planos_verificados reutiliza las vistas nativas y añade identificación, dimensiones, fijaciones y notas verificadas. [Draftsman de Altium](https://www.altium.com/documentation/altium-designer/draftsman)
- **OutJob.** Guardado desde el editor de Altium con siete contenedores. Las tres fuentes de placa y planos se resolvieron en la sesión. Se revisó en pantalla la configuración de Gerber X2 y NC Drill y se generó con éxito Pick Place for COMMS.csv desde Generate content. El ZIP, la BOM anotada y el PDF complementario resultan de la revisión y se actualizan aparte de la generación nativa.

## Pasos manuales restantes y límites de Electronics AI

1. **PENDIENTE DE VERIFICACIÓN — puntos de prueba.** Abre DRC_Ampliado_COMMS.html y revisa Fabrication Testpoint Usage y Assembly Testpoint Usage. En Altium, abre View > Panels > PCB Rules and Violations para localizar las nueve incidencias de cada tipo. Si el plan de prueba requiere acceso en las dos fases, evalúa en Tools > Testpoint Manager qué pad físico por red cumple los criterios y registra la selección en una revisión autorizada. Repite Tools > Design Rule Check con las cuatro comprobaciones Batch de la categoría Testpoint marcadas y con las demás aplicables. [Configuración del DRC](https://www.altium.com/documentation/altium-designer/pcb/drc/setting-up-running)
2. **PENDIENTE DE VERIFICACIÓN — F1, C1 y ERC.** En COMMS.SchDoc abre Properties > Parameters de F1 y cruza Manufacturer Part Number, Fuse Current y Value con la ficha de 04511.25MRL. Para C1, revisa Properties > Models, contrasta el MPN comercial con EEUFR1A471 y la franja negativa con el pad 1. Confirma la función de EH en el dibujo de U1. Ejecuta Project > Validate PCB Project y revisa en el panel Messages el diagnóstico de 5V_RAD y los avisos fuera de rejilla. Cualquier corrección de diseño queda para una revisión posterior.
3. **PENDIENTE DE VERIFICACIÓN — acabado y ajuste mecánico.** Abre los ocho Gerber y ambos Excellon en CAMtastic y conserva el perfil único. Comprueba los tres NPTH, la alineación y los tres trazos de Top Overlay que cruzan el borde. En una futura cotización, confirma máscara verde, ENIG, 1,6 mm y 1 oz, junto con el tratamiento de la serigrafía fuera de placa. En CAD mecánico coloca el STEP con el coaxial real y revisa el margen por debajo de U1 y por encima de C1. Ajusta el punto de toma y la convención de giro del Pick and Place al equipo.
4. **NO SOPORTADA como automatización fiable de extremo a extremo por Electronics AI — STEP, Gerber/NC Drill y edición Draftsman.** Se completaron las exportaciones mediante Altium. Para repetirlas, en COMMS.PcbDoc usa File > Export > STEP 3D con todos los cuerpos y agujeros, dejando Export As Single Part desmarcado. Usa File > Fabrication Outputs > Gerber X2 Files y selecciona perfil, dos cobres, dos máscaras, dos leyendas y pasta superior. Para perforaciones, usa File > Fabrication Outputs > NC Drill Files, Millimeters, 4:4, Reference to relative origin y archivos separados para agujeros no metalizados. En Draftsman usa File > Export to PDF. [Exportación mecánica de Altium](https://www.altium.com/documentation/altium-designer/design-tools-interfacing/mechanical-data-import-export)
5. **PARCIAL — ejecución completa del OutJob y edición de las notas.** Tras volver a abrir la definición guardada, usa Projects > PCB3_COMMS.PrjPcb > Add Existing to Project y selecciona los dos PCBDwf de 05_Draftsman y el OutJob de Entregables. Abre el OutJob, comprueba las fuentes, selecciona cada contenedor y usa Generate content. Si mueves el proyecto, corrige las rutas locales mediante Change. Conserva la revisión de BOM y el ZIP con los ocho Gerber y dos Excellon requeridos. Para incorporar al editable las cotas del PDF complementario, usa Place > Linear Dimension y Place > Ordinate Dimensions. Sustituye el texto de plantilla y el cajetín mediante Properties > Note Description y los campos de documento. [Flujo de OutJob](https://www.altium.com/documentation/altium-designer/preparing-for-manufacture/output-jobs)
6. **PENDIENTE DE VERIFICACIÓN — SI y PI físicas.** Mide los flancos de UART y las tensiones 5V_SYS, 5V_RAD y 3V3_CFG durante una ráfaga del transmisor con carga representativa. Registra mínimos de tensión, corriente y temperatura. Para simular acoplamiento, usa modelos de emisor/receptor y una extracción de cobre que incluya antipads y retornos. La auditoría de cobre de Electronics AI tuvo cobertura parcial de regiones, pads y contorno. Se contrastó con Gerber, Excellon, STEP y los datos guardados en PcbDoc.

## Archivos generados y tamaños

Todas las rutas de la tabla existen y tienen tamaño positivo. El ZIP se reabrió, se verificó mediante CRC, y cada entrada se comparó byte a byte con su archivo de entrega.

| Ruta absoluta | Tamaño (bytes) |
| --- | --- |
| C:\Users\Public\Documents\Altium\PCB3_COMMS\Entregables\01_DRC\Design Rule Check - COMMS.drc | 7540 |
| C:\Users\Public\Documents\Altium\PCB3_COMMS\Entregables\01_DRC\Design Rule Check - COMMS.html | 24760 |
| C:\Users\Public\Documents\Altium\PCB3_COMMS\Entregables\01_DRC\DRC_Ampliado_COMMS.drc | 10328 |
| C:\Users\Public\Documents\Altium\PCB3_COMMS\Entregables\01_DRC\DRC_Ampliado_COMMS.html | 42093 |
| C:\Users\Public\Documents\Altium\PCB3_COMMS\Entregables\02_STEP\UD34_PCB3_COMMS_REV1.0.step | 7885298 |
| C:\Users\Public\Documents\Altium\PCB3_COMMS\Entregables\03_Gerber\COMMS_Copper_Signal_Bot.gbr | 34244 |
| C:\Users\Public\Documents\Altium\PCB3_COMMS\Entregables\03_Gerber\COMMS_Copper_Signal_Top.gbr | 40969 |
| C:\Users\Public\Documents\Altium\PCB3_COMMS\Entregables\03_Gerber\COMMS_Legend_Bot.gbr | 4521 |
| C:\Users\Public\Documents\Altium\PCB3_COMMS\Entregables\03_Gerber\COMMS_Legend_Top.gbr | 103470 |
| C:\Users\Public\Documents\Altium\PCB3_COMMS\Entregables\03_Gerber\COMMS_Paste_Top.gbr | 1408 |
| C:\Users\Public\Documents\Altium\PCB3_COMMS\Entregables\03_Gerber\COMMS_Profile.gbr | 623 |
| C:\Users\Public\Documents\Altium\PCB3_COMMS\Entregables\03_Gerber\COMMS_Soldermask_Bot.gbr | 2588 |
| C:\Users\Public\Documents\Altium\PCB3_COMMS\Entregables\03_Gerber\COMMS_Soldermask_Top.gbr | 3672 |
| C:\Users\Public\Documents\Altium\PCB3_COMMS\Entregables\04_NC_Drill\COMMS-NonPlated.TXT | 165 |
| C:\Users\Public\Documents\Altium\PCB3_COMMS\Entregables\04_NC_Drill\COMMS-Plated.TXT | 955 |
| C:\Users\Public\Documents\Altium\PCB3_COMMS\Entregables\04_NC_Drill\COMMS.DRR | 1749 |
| C:\Users\Public\Documents\Altium\PCB3_COMMS\Entregables\04_NC_Drill\COMMS.LDP | 273 |
| C:\Users\Public\Documents\Altium\PCB3_COMMS\Entregables\04_NC_Drill\Coordenadas_NPTH.csv | 214 |
| C:\Users\Public\Documents\Altium\PCB3_COMMS\Entregables\04_NC_Drill\UD34_PCB3_COMMS_REV1.0_Plano_perforaciones.pdf | 37001 |
| C:\Users\Public\Documents\Altium\PCB3_COMMS\Entregables\05_Draftsman\UD34_PCB3_COMMS_REV1.0_Ensamblaje.PCBDwf | 1197826 |
| C:\Users\Public\Documents\Altium\PCB3_COMMS\Entregables\05_Draftsman\UD34_PCB3_COMMS_REV1.0_Ensamblaje.pdf | 556681 |
| C:\Users\Public\Documents\Altium\PCB3_COMMS\Entregables\05_Draftsman\UD34_PCB3_COMMS_REV1.0_Fabricacion.PCBDwf | 682195 |
| C:\Users\Public\Documents\Altium\PCB3_COMMS\Entregables\05_Draftsman\UD34_PCB3_COMMS_REV1.0_Fabricacion.pdf | 351581 |
| C:\Users\Public\Documents\Altium\PCB3_COMMS\Entregables\05_Draftsman\UD34_PCB3_COMMS_REV1.0_Planos_verificados.pdf | 596338 |
| C:\Users\Public\Documents\Altium\PCB3_COMMS\Entregables\06_BOM\UD34_PCB3_COMMS_REV1.0_BOM.csv | 2267 |
| C:\Users\Public\Documents\Altium\PCB3_COMMS\Entregables\06_BOM\UD34_PCB3_COMMS_REV1.0_BOM.xlsx | 5937 |
| C:\Users\Public\Documents\Altium\PCB3_COMMS\Entregables\07_Pick_and_Place\Pick Place for COMMS.csv | 2246 |
| C:\Users\Public\Documents\Altium\PCB3_COMMS\Entregables\07_Pick_and_Place\Status Report.Txt | 396 |
| C:\Users\Public\Documents\Altium\PCB3_COMMS\Entregables\07_Pick_and_Place\UD34_PCB3_COMMS_REV1.0_Posiciones.csv | 1397 |
| C:\Users\Public\Documents\Altium\PCB3_COMMS\Entregables\08_Cotizaciones\UD34_PCB3_COMMS_REV1.0_JLCPCB.zip | 57234 |
| C:\Users\Public\Documents\Altium\PCB3_COMMS\Entregables\09_Revision_Tecnica\Pistas_por_red.csv | 5714 |
| C:\Users\Public\Documents\Altium\PCB3_COMMS\Entregables\09_Revision_Tecnica\Reglas_PCB.csv | 13777 |
| C:\Users\Public\Documents\Altium\PCB3_COMMS\Entregables\09_Revision_Tecnica\Stackup_Altium.csv | 161 |
| C:\Users\Public\Documents\Altium\PCB3_COMMS\Entregables\09_Revision_Tecnica\Stackup_verificado.csv | 292 |
| C:\Users\Public\Documents\Altium\PCB3_COMMS\Entregables\UD34_PCB3_COMMS_REV1.0.OutJob | 17802 |
| C:\Users\Public\Documents\Altium\PCB3_COMMS\Entregables\09_Revision_Tecnica\UD34_PCB3_COMMS_REV1.0_Informe_final.md | 34219 |
