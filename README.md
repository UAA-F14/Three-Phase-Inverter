# Three Phase Inverter

This project implements a three-phase inverter circuit using power electronics components. The design allows for the conversion of DC power to three-phase AC power, which is commonly used in industrial applications and motor drives.


## Technical Specifications


<table>
  <tr>
    <th align="center">Schematic Render</th>
    <th align="center">PCB 3D Render</th>
  </tr>
  <tr>
    <td align="center">
      <img src="design/MOTOR_TRIFASICO/exports/PCB_schematic.png" width="420" alt="KiCad schematic">
    </td>
    <td align="center">
      <img src="design/MOTOR_TRIFASICO/exports/PCB_3D.png" width="420" alt="KiCad PCB 3D render">
    </td>
  </tr>
</table>


<table>
  <tr>
    <th align="center">Top Copper</th>
    <th align="center">Bottom Copper</th>
  </tr>
  <tr>
    <td align="center">
      <img src="design/MOTOR_TRIFASICO/exports/PCB_top.svg" width="420" alt="Top copper routing">
    </td>
      <td align="center">
      <img src="design/MOTOR_TRIFASICO/exports/PCB_bottom.svg" width="420" alt="Bottom copper routing">
    </td>

  </tr>
</table>

## Directory structure
```

├── code
│   ├── image.png
│   ├── readme.md
│   └── THREE_PHASE_INVERTER
│       ├── Core
│       │   ├── Inc
│       │   │   ├── main.h
│       │   └── Src
│       │       ├── main.c
│       │       ├── syscalls.c
│       │       ├── sysmem.c
│       │       └── system_stm32h5xx.c
├── design
│   ├── KicadLib
│   │   ├── Motor_3Phase.kicad_sym
│   │   └── STM32-Pill
│   ├── MOTOR_TRIFASICO
│   │   ├── MOTOR_TRIFASICO.kicad_pcb
│   │   ├── MOTOR_TRIFASICO.kicad_pro
│   │   ├── MOTOR_TRIFASICO.kicad_sch
│   │   ├── README.md
│   │   └── sym-lib-table
│   ├── MOTOR_TRIFASICO_RevE_referencia.png
│   └── Xport.py
└── README.md
```



## Credit
Built as coursework with 
- [Das Reyes (DasReyxr)](https://github.com/DasReyxr) 
- [Kevin Lara (Gyonyu)](https://github.com/Gyonyu) 
- [Iker Garcia (IKGB105)](https://github.com/IKGB105)


## Template
```
mkdir code design doc scripts sim src
```

```
tree >> README.md
```
