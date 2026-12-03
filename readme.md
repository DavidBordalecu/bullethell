# Malvinas Bullet Hell (Título Provisional)

> *Bullet hell* *top-down* con campaña ramificada estilo *Darius* ambientado en las operaciones aéreas y aeronavales del Atlántico Sur (1982).

## Estado del Proyecto
- **Fase actual:** Maquetación, diseño de campaña y arquitectura base (sin código de producción aún).
- **Motor objetivo:** Godot 4 (exportación prevista para Steam en Linux y Windows).
- **Entorno de desarrollo:** Arch Linux + OpenCode.

## Concepto
Un juego de disparos *top-down* que combina la densidad de patrones, precisión de *hitbox* y ritmo del *bullet hell* con la tensión de volar a ras del agua sobre el Atlántico Sur, atravesar defensas antiaéreas y elegir rutas tácticas entre misiones inspiradas en operaciones históricas de la aviación argentina.

## Rutas y Misiones Clave (Base de Campaña)
1. **Operación "Aries 82" y el Puente Aéreo** *(2 de abril – 13 de junio)*: Infiltración nocturna y a ras de ola en C-130 Hércules / Fokker F-28 burlando el cerco para suministro y evacuación.
2. **Bautismo de Fuego — Escuadrilla "Torno"** *(1 de mayo)*: Ataque inicial de Dagger contra unidades de superficie que cañonean Puerto Argentino (HMS Glamorgan, HMS Arrow, HMS Alacrity).
3. **Ataque al HMS Sheffield — 2.ª Escuadrilla Aeronaval** *(4 de mayo)*: Exploración Neptune y lanzamiento de misiles Exocet AM-39 desde Super Étendard.
4. **Batalla de San Carlos** *(21 de mayo)*: Oleadas conjuntas de A-4 Skyhawk, Dagger y A-4Q sobre el estrecho; asalto a la fragata HMS Ardent y escoltas bajo fuego antiaéreo intenso.
5. **Hundimiento del HMS Coventry — Escuadrillas "Zeus" y "Vulcano"** *(25 de mayo)*: Ataque en pareja de A-4B Skyhawk contra la dupla HMS Broadsword / HMS Coventry al norte de la isla Borbón.
6. **SS Atlantic Conveyor y Bahía Agradable** *(25 de mayo y 8 de junio)*: Golpe Exocet de Super Étendard al portacontenedores y oleadas de las escuadrillas **Dogo**, **Mastín**, **Perro** y **Gato** sobre los buques de desembarco *Sir Galahad* y *Sir Tristram*.
7. **Vuelo de Exploración "Tiza"** *(1 de junio)*: Reconocimiento visual sin escolta del TC-63 al norte de las islas frente a patrullas de Sea Harrier.

## Estructura Planificada del Repositorio
```text
.
├── README.md
├── DESIGN.md
├── AGENTS.md          # Reglas de trabajo para OpenCode (por crear al iniciar código)
├── docs/              # Notas históricas, bocetos de rutas y referencias visuales
├── design/            # Esquemas de niveles, oleadas y jefes multiparte (datos/JSON o .tres)
├── art/               # Sprites top-down, piezas de buques, paletas y shaders
└── audio/             # Música y efectos de sonido
```

## Licencia
Por definir antes del primer lanzamiento público / página de Steam.
