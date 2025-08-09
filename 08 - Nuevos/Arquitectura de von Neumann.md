---
date: 2025-07-15T14:50
Status: 
tags: []
---
**Etiquetas**: [[Introducción a la Arquitectura de Computadoras]]

# Arquitectura de von Neumann

![[ArquitecturaDeVonNeumann.png]]

> Propuesta por **John von Neumann** (1945), define **cinco bloques funcionales** que, juntos, **son** una computadora.


```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#f4f1e8','primaryTextColor':'#1b1b1b','primaryBorderColor':'#8a0303','lineColor':'#8a0303','secondaryColor':'#e8e4d7','tertiaryColor':'#f4f1e8'}}}%%
graph TD
    subgraph HARDWARE
        CPU[CPU⚙️ Procesa]
        MEM[Memoria🗃️ Almacena]
        IO[E/S↔️ Comunica]
        BUS[Bus🚌 Transporta]
    end
    SW[Programa Almacenado📜 Instrucciones + Datos]
    CPU <-->|Direcciones / Datos / Control| BUS
    BUS <--> MEM
    BUS <--> IO
    SW -.->|reside en| MEM
```

### Los 5 pilares

| Bloque                  | Rol                 | Detalle de oro                                                                               |
| ----------------------- | ------------------- | -------------------------------------------------------------------------------------------- |
| **CPU**                 | *Dirige y calcula*  | ALU + UC + Registros (ACC, PC, IR, …)                                                        |
| **Memoria**             | *Biblioteca viva*   | RAM (volátil) + ROM (firmware). Direcciones lineales.                                        |
| **E/S**                 | *Puente*            | Teclado, disco, red… intercambio síncrono o por interrupción.                                |
| **Bus**                 | *Autopista interna* | Un bus común multiplexado transporta datos, direcciones y señales de control en turnos.      |
| **Programa almacenado** | *El alma*           | Instrucciones y datos **residen en la misma memoria**; la CPU lee y ejecuta secuencialmente. |



---
#### Vease también o relacionado

#### Referencias