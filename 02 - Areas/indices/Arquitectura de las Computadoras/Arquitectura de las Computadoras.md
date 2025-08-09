### Arquitectura de Computadoras

**Arquitectura de Computadoras** es una disciplina fundamental que se enfoca en el **diseño y la organización fundamental de los componentes de una computadora**, así como en la interacción entre ellos para lograr un procesamiento eficiente de la información. Su estudio permite comprender cómo el hardware y el software trabajan en conjunto para ejecutar tareas y resolver problemas complejos. A diferencia de los algoritmos que se centran en la secuencia de instrucciones para resolver problemas, la Arquitectura se adentra en la **estructura física y funcional de la máquina** que ejecuta esas instrucciones, y cómo se organiza la información dentro de ella.

---

## Unidad 1: Introducción a la Arquitectura de Computadoras
- **Concepto clave**: Fundamentos teóricos de las computadoras modernas basados en el modelo von Neumann y su implementación práctica.
- Enlace: [[Introducción a la Arquitectura de Computadoras]]
- Temario:
    - **Arquitectura de von Neumann**:
        > Modelo estructural que define los cinco componentes esenciales de toda computadora moderna:
        - **CPU**: Unidad de proceso central compuesta por Unidad de Control (coordina operaciones), ALU (realiza cálculos), y registros (almacenamiento temporal)
        - **Memoria**: Almacena programas y datos mediante RAM (volátil) y ROM (no volátil)
        - **Unidad E/S**: Gestiona la comunicación con dispositivos externos (teclados, monitores, etc.)
        - **Buses**: Canales de comunicación que transportan datos (bus de datos), direcciones (bus de direcciones) y señales de control (bus de control)
        - **Programa almacenado**: Conjunto de instrucciones almacenadas en memoria que la CPU ejecuta secuencialmente
        
    - **Ciclo de máquina**:
        > Proceso fundamental que realiza la CPU para ejecutar cada instrucción:
        - **Fetch**: Fase de búsqueda donde se obtiene la instrucción de la memoria y se carga en el Registro de Instrucciones (IR)
        - **Execute**: Fase de ejecución donde se decodifica y ejecuta la instrucción, accediendo a operandos si es necesario
        
    - **Máquinas síncronas vs. asíncronas**:
        > Diferencias en la gestión del tiempo de ejecución:
        - **Síncronas**: Operan con un reloj maestro que sincroniza todas las operaciones (ventaja: simplicidad de diseño)
        - **Asíncronas**: Operan sin reloj global, completando acciones cuando están listas (ventaja teórica: mayor velocidad)
        
    - **Máquina Elemental BLUE**:
        > Modelo didáctico que implementa la arquitectura von Neumann:
        - Arquitectura de 16 bits con memoria de 4K palabras (4096 posiciones)
        - Bus único multiplexado para datos y direcciones
        - Juego de 16 instrucciones básicas con formato fijo
        - Consola física con interruptores y luces para operación manual

---

## Unidad 2: Representación Numérica y Codificación
- **Concepto clave**: Sistemas y métodos para representar información numérica, textual y de control en formatos digitales.
- Enlace: [[Representación Numérica y Codificación]]
- Temario:
    - **Sistemas de numeración**:
        > Fundamentos matemáticos para representar valores:
        - **Sistema posicional**: Valor determinado por posición de dígitos (ej: decimal, binario, hexadecimal)
        - **Confiabilidad y Costo del Sistema binario**:
        - **Conversión entre bases**: Métodos para transformar representaciones (división/multiplicación sucesiva)
        
    - **Representación de enteros**:
        > Métodos para valores positivos y negativos:
        - **Complemento a 2**: Sistema preferido en computación por tener un solo cero y simplificar operaciones aritméticas
        - **Signo-magnitud**: Bit más significativo indica signo (0=positivo, 1=negativo)
    - **Punto fijo:**
    - **Punto flotante**:
        > Representación para números reales basada en notación científica:
        - **IEEE 754**: Estándar que divide el número en signo, exponente (sesgado) y mantisa (normalizada)
        - **Operaciones**: Requieren alineación de exponentes y normalización de resultados
        
    - **Códigos binarios**:
        > Sistemas para representar información no numérica:
        - **BCD**: Representación decimal codificada en binario (8421, Exceso-3, Aiken)
        - **ASCII**: Código estándar para caracteres alfanuméricos y de control (7/8 bits)
        - **Gray**: Código donde adyacentes difieren en 1 bit, ideal para sensores
        
    - **Detección/corrección de errores**:
        > Mecanismos para garantizar integridad de datos:
        - **Paridad**: Bit adicional que detecta errores simples (par/impar)
        - **Hamming**: Código corrector que identifica y repara errores de 1 bit
        
    - **Cifrado**:
        > Técnicas para proteger información:
        - **Sustitución**: Reemplazo de caracteres por otros según clave
        - **Permutación**: Reorganización del orden de caracteres
    - **Códigos de Barras**:

---

## Unidad 3: Circuitos Digitales
- **Concepto clave**: Bloques fundamentales para construcción de sistemas digitales mediante lógica booleana.
- Enlace: [[Circuitos Digitales]]
- Temario:
    - **Álgebra de Boole**:
        > Base matemática para diseño de circuitos digitales:
        - **Postulados**: Conjunto de axiomas que definen operaciones AND, OR, NOT
        - **Teoremas**: Leyes de dualidad, De Morgan y simplificación
        
    - **Funciones lógicas**:
        > Representación de comportamientos digitales:
        - **Tablas de verdad**: Lista completa de entradas/salidas posibles
        - **Formas canónicas**: Expresión como suma de minterms o producto de maxterms
        
    - **Minimización**:
        > Optimización de circuitos para reducir complejidad:
        - **Mapas de Karnaugh**: Método gráfico para agrupar términos y simplificar funciones

    - **Compuertas lógicas**:
        > Implementación física de operadores booleanos:
        - **Básicas**: AND, OR, NOT (implementan multiplicación, suma y negación lógica)
        - **Compuestas**: NAND, NOR, XOR (combinaciones de básicas con propiedades especiales)
    - **Sistemas Digitales Combinacionales**:
		- **Sistemas Digitales Combinacionales MSI**:
    - **Circuitos combinacionales**:
        > Sistemas sin memoria donde salidas dependen solo de entradas actuales:
        - **Multiplexores**: Seleccionan una de múltiples entradas
        - **Decodificadores**: Activan una salida específica según código de entrada
        - **Sumadores**: Realizan operaciones aritméticas binarias
        
    - **Circuitos secuenciales**:
        > Sistemas con memoria que recuerdan estados anteriores:
        - **Biestables**: Elementos básicos de memoria (SR, JK, D, T)
        - **Registros**: Conjunto de biestables para almacenar palabras binarias
        - **Contadores**: Secuenciadores que generan patrones cíclicos

    - **Multiplicación y División Binaria**:
---

## Unidad 4: Memorias Electrónicas
- **Concepto clave**: Tecnologías y métodos para almacenamiento temporal y permanente de información.
- Enlace: [[Memorias Electrónicas]]
- Temario:
    - **Parámetros clave**:
        > Características para evaluar desempeño:
        - **Capacidad**: Cantidad de información almacenable (bits/bytes/palabras)
        - **Tiempo de acceso**: Retardo para leer/escribir datos
        - **Volatilidad**: Conserva información sin energía (ROM) o la pierde (RAM)
        
    - **RAM (Random Access Memory)**:
        > Memoria de lectura/escritura volátil:
        - **SRAM**: Implementada con biestables (rápida pero cara)
        - **DRAM**: Usa capacitores (alta densidad, requiere refresco periódico)
        
    - **ROM (Read-Only Memory)**:
        > Memoria no volátil para datos permanentes:
        - **PROM**: Programable una vez por usuario
        - **EPROM**: Borrable con luz ultravioleta
        - **Flash**: Borrable eléctricamente en bloques
        
    - **Organización de memoria**:
        > Técnicas para expandir capacidad:
        - **Extensión de palabra**: Conectar chips en paralelo para aumentar ancho de bus
        - **Extensión de capacidad**: Usar decodificadores para direccionar más posiciones
        
    - **Memorias especializadas**:
        > Para aplicaciones específicas:
        - **Registros de Desplazamiento**
        - **FIFO**: First-In First-Out (memoria cola para buffers)
        - **LIFO**: Last-In First-Out (memoria pila para llamadas a subrutinas)
        
---
## Unidad 5: Arquitectura Básica (Máquina Elemental BLUE)
- **Concepto clave**: Implementación práctica del modelo von Neumann mediante una máquina elemental didáctica.
- Enlace: [[Máquina Elemental (BLUE)]]
- Temario:
    - **Componentes de la CPU**:
        > Estructura interna del procesador BLUE:
        - **Registros**: ACC (acumulador para resultados), PC (contador programa que apunta a siguiente instrucción), IR (almacena instrucción actual), MAR (dirección memoria), MBR (buffer datos memoria)
        - **ALU**: Realiza operaciones aritméticas (suma en complemento a 2) y lógicas (AND, OR, XOR, NOT) con detección de overflow
        - **Unidad de Control**: Genera señales de sincronización para coordinar todos los componentes (implementada como cableada o microprogramada)
        
    - **Consola y dispositivos**:
        > Interfaz para interacción humana y periféricos:
        - **Consola**: Llaves para entrada manual de datos (SR), pulsadores (START, STOP, RESET) y luces indicadoras de estado
        - **Periféricos**: Hasta 64 dispositivos externos manejados mediante instrucciones INP/OUT
        
    - **Juego de instrucciones (ISA)**:
        > Conjunto de operaciones máquina disponibles:
        - **Transferencia datos**: LDA (cargar AC desde memoria), STA (almacenar AC en memoria)
        - **Aritméticas/Lógicas**: ADD (sumar), AND (y lógico), XOR (o exclusivo), NOT (complemento)
        - **Control flujo**: JMP (salto incondicional), JMA (salto si AC negativo), SRJ (salto a subrutina)
        - **Operaciones especiales**: RAL (rotación izquierda), CSA (copiar llaves a AC)
        
    - **Ciclo de máquina**:
        > Proceso detallado de ejecución de instrucciones:
        - **Fetch**: Fase donde se carga la instrucción apuntada por PC en IR y se incrementa PC
        - **Execute**: Fase donde se decodifica y ejecuta la instrucción (puede requerir acceso adicional a memoria para operandos)
        
    - **Flujo de información**:
        > Comunicación entre componentes mediante buses:
        - **Bus común multiplexado**: Transporta datos y direcciones en diferentes momentos
        - **Bus de control**: Transmite señales de sincronización y operación
        
    - **Unidad de Control**:
        > Mecanismos de implementación:
        - **Cableada**: Circuitos combinacionales y secuenciales para generar señales de control
        - **Microprogramada**: ROM interna que almacena microinstrucciones (cada macroinstrucción se ejecuta mediante varias microinstrucciones)
    - **Unidad Aritmética y Lógica (ALU) de BLUE**: 

---

## Unidad 6: Arquitectura Convencional
- **Concepto clave**: Extensiones al modelo básico para mejorar eficiencia, programabilidad y manejo de recursos.
- Enlace: [[Arquitectura Convencional]]
- Temario:
    - **Formatos de instrucción**:
        > Estructuras para codificar operaciones:
        - **Tres direcciones**: Especifica dos operandos y un destino (ej: ADD R1,R2,R3)
        - **Cuatro direcciones**: Incluye explícitamente dirección de próxima instrucción
        
    - **Modos de direccionamiento**:
        > Métodos flexibles para acceder a operandos:
        - **Inmediato**: El operando está contenido en la propia instrucción
        - **Directo**: La instrucción contiene directamente la dirección del operando
        - **Indirecto por registro**: Un registro contiene la dirección del operando
        - **Indexado**: La dirección efectiva se calcula como dirección base + contenido de registro índice
        
    - **Máquina Elemental Indexada (MEI)**:
        > Extensión de la BLUE con nuevas capacidades:
        - **Registros índice**: RIF (índice fuente), RID (índice destino) para cálculos de direcciones
        - **Registro base (RB)**: Permite reubicación dinámica de programas en memoria
        - **Sumador direcciones**: Circuito dedicado para cálculo rápido de direcciones efectivas
        
    - **Sistema de interrupciones**:
        > Mecanismo para atención asíncrona de eventos externos:
        - **Ciclo de interrupción**: Guarda contexto actual, identifica dispositivo, ejecuta rutina de servicio
        - **Vectores vs polling**: Métodos para identificar el dispositivo que generó la interrupción
        - **Máscaras**: Permiten habilitar/deshabilitar interrupciones específicas
        - **Anidamiento**: Manejo jerárquico mediante pila (LIFO)
        
    - **Microprocesador Intel 8088**:
        > Ejemplo de arquitectura convencional real:
        - **Memoria segmentada**: Direcciones físicas de 20 bits formadas por selector de segmento y offset
        - **Registros**: 16 bits para datos (AX,BX,CX,DX), segmento (CS,DS,SS,ES), punteros (IP,SP)
        - **Modos direccionamiento**: Avanzados con múltiples registros base e índices

---

## Unidad 7: Arquitectura Avanzada
- **Concepto clave**: Técnicas para mejorar rendimiento superando limitaciones físicas mediante paralelismo y optimizaciones.
- Enlace: [[Arquitectura Avanzada]]
- Temario:
    - **Pipeline**:
        > Paralelismo a nivel de instrucción:
        - **Segmentación**: División del ciclo de instrucción en etapas superpuestas (fetch, decode, execute, write-back)
        - **Riesgos**: Conflictos por datos, control o recursos que reducen eficiencia
        - **Predicción de saltos**: Técnicas estáticas (siempre tomar/no tomar) y dinámicas (historial) para minimizar penalizaciones
        
    - **Memoria caché**:
        > Jerarquía de memoria para reducir tiempos de acceso:
        - **Principio de localidad**: Temporal (reuso de datos) y espacial (datos cercanos)
        - **Políticas de mapeo**: Directo, asociativo y asociativo por conjuntos
        - **Políticas de escritura**: Write-through (inmediato a memoria) y write-back (diferido)
        
    - **DMA (Acceso Directo a Memoria)**:
        > Transferencia directa periférico-memoria sin CPU:
        - **Controlador DMA**: Gestiona transferencias mediante "robo de ciclos" del bus
        - **Ventajas**: Libera CPU para procesamiento útil durante transferencias
        
    - **Arquitecturas CISC vs RISC**:
        > Filosofías de diseño contrastantes:
        - **CISC**: Instrucciones complejas, múltiples modos direccionamiento, microcódigo (ej: Intel x86)
        - **RISC**: Instrucciones simples y rápidas, arquitectura load/store, muchos registros (ej: ARM)
        
    - **Procesadores superescalares**:
        > Ejecución simultánea de múltiples instrucciones:
        - **Unidades paralelas**: Múltiples ALUs y unidades especializadas
        - **Planificación dinámica**: Hardware para detectar instrucciones independientes
	- **Pentium**:

---

## Unidad 8: Entradas y Salidas (E/S)
- **Concepto clave**: Mecanismos para comunicación entre computadora y dispositivos externos.
- Enlace: [[Entradas y Salidas (E/S)]]
- Temario:
    - **Módulos de E/S**:
        > Interfaces especializadas para gestión de periféricos:
        - **Funciones esenciales**: Control y temporización, buffering de datos, conversión de protocolos, detección de errores
        - **Clasificación**: Por sentido de transferencia (entrada, salida, bidireccional)
        
    - **Canales y procesadores de E/S**:
        > Sistemas avanzados para descargar trabajo de la CPU:
        - **Canales**: Hardware especializado con instrucciones propias de E/S
        - **Procesadores de E/S**: CPUs dedicadas para gestión completa de periféricos
        
    - **Técnicas de transferencia**:
        > Métodos para sincronización CPU-periféricos:
        - **E/S programada**: CPU sondea activamente el estado del dispositivo (simple pero ineficiente)
        - **E/S por interrupciones**: Dispositivo notifica a CPU cuando está listo (más eficiente)
        - **DMA**: Transferencia directa memoria-periférico sin intervención CPU (para grandes bloques)
        
    - **Señales y transmisión**:
        > Fundamentos físicos de comunicación digital:
        - **Señalización digital**: Codificación binaria (NRZ, NRZI, Manchester)
        - **Transmisión serie síncrona**: Tramas con cabecera de control, datos y checksum
        
    - **Medios físicos**:
        > Soporte para transmisión de datos:
        - **Par trenzado**: Cable económico para distancias cortas (categorías UTP/STP)
        - **Fibra óptica**: Medio de alta velocidad y larga distancia mediante pulsos de luz
        
    - **Interfaces estándar**:
        > Protocolos populares para conexión:
        - **USB (Universal Serial Bus)**: Plug-and-play para hasta 127 dispositivos con transferencia de datos y energía
        - **PCIe (Peripheral Component Interconnect Express)**: Alta velocidad para tarjetas de expansión