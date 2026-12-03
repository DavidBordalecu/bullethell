# Documento de Diseño (DM) — Malvinas Bullet Hell

## 1. Visión y Pilares
- **Perspectiva:** *Top-down* (cenital) con lectura clara de altura mediante sombras desplazadas sobre el mar, islas y nubosidad.
- **Estructura de campaña:** Árbol/pirámide de rutas ramificadas estilo *Darius*, donde el jugador elige el siguiente sector tras superar la zona/jefe actual, alterando amenazas, clima, densidad de balas y trayectoria de campaña.
- **Núcleo *bullet hell*:**
  - Movimiento estándar + modo de precisión/foco (reduce velocidad, concentra disparo y revela el *hitbox* exacto).
  - Contramedidas / maniobra evasiva para despejar patrones cerrados o sobrevivir a bloqueos.
  - Combate contra escuadrillas, baterías costeras/antiaéreas y **jefes navales multiparte** con módulos destructibles (radares, lanzadores, cañones, casco/núcleo).

## 2. Aeronaves y Roles Jugables (Por Definir en Balance)
- **Cazabombarderos ligeros (ej. A-4B / A-4Q Skyhawk):** Maniobrabilidad equilibrada, bombas de caída libre / cohetes y buen desempeño en ataques rasantes.
- **Cazas de ataque / interceptores (ej. Dagger):** Alta velocidad de desplazamiento y ráfagas sostenidas para pasadas rápidas.
- **Ataque naval de largo alcance / misilístico (ej. Super Étendard):** Perfil especializado en objetivos navales de alto valor y ventanas de disparo precisas.
- **Apoyo / infiltración (ej. C-130 Hércules / Fokker F-28):** Enfoque en misiones o tramos de evasión, supervivencia bajo radar, carga/evacuación y esquiva de interceptores.

## 3. Mapa de Misiones y Bifurcaciones (Estilo *Darius*)

### Sector Inicial / Temprano
- **Operación "Aries 82" y el Puente Aéreo (2 abr – 13 jun):** Etapa de infiltración a baja cota, oscuridad/niebla, patrullas de intercepción y esquiva de radar/DCA. Punto de partida o ruta de suministro/evacuación que abre accesos hacia el teatro marítimo.
- **Bautismo de Fuego — Escuadrilla "Torno" (1 may):** Asalto de alta velocidad contra unidades de bombardeo costero (referencia: HMS Glamorgan, HMS Arrow, HMS Alacrity). Patrones de fuego antiaéreo y cañoneo naval; bifurcación hacia ataque naval de precisión o combate en estrechos.

### Sector Medio — Ataque Naval y Estrechos
- **Hundimiento del HMS Sheffield (4 may):** Misión centrada en ventana de adquisición de blanco (guía/exploración tipo Neptune) y asalto con misil antibuque (Exocet AM-39) a través de cortinas defensivas y escoltas.
- **Batalla de San Carlos (21 may):** Corredor estrecho con alta densidad de fuego antiaéreo desde múltiples buques y posiciones en tierra (referencia: asalto a HMS Ardent y flota de desembarco). Alto riesgo y alta intensidad de patrones cruzados.

### Sector Avanzado — Caza de Alta Tensión y Reconocimiento Crítico
- **Hundimiento del HMS Coventry (25 may):** Ataque en pareja/sección contra defensa antiaérea combinada (referencia: duplas de A-4B "Zeus" y "Vulcano" frente a HMS Broadsword y HMS Coventry al norte de isla Borbón). Exige sincronización, lectura de patrones alternados y pasadas limpias.
- **SS Atlantic Conveyor y Bahía Agradable (25 may y 8 jun):** Doble hito operativo:
  - *Golpe al portacontenedores (25 may):* Neutralización de objetivo logístico clave (Exocet / ataque naval) bajo cobertura defensiva.
  - *Bahía Agradable (8 jun):* Oleadas coordinadas de ataque (referencia: escuadrillas **Dogo**, **Mastín**, **Perro** y **Gato** contra *Sir Galahad* y *Sir Tristram*) con fuego antiaéreo concentrado y objetivos múltiples.
- **Vuelo de Exploración "Tiza" (1 jun):** Misión de reconocimiento sin escolta (referencia: TC-63 al norte de las islas) enfocada en supervivencia, detección y evasión frente a cazas interceptores (Sea Harrier) con margen mínimo de error.

## 4. Diseño de Jefes Multiparte (Estilo *Darius*)
Cada gran unidad naval o formación clave se divide en sub-sistemas independientes:
- **Sistemas defensivos/ofensivos:** Torres antiaéreas, lanzadores de misiles, radares. Destruirlos reduce o altera patrones de balas y otorga bonificaciones/puntuación.
- **Cuerpo principal:** Mantiene patrones base y cambia de fase al perder módulos o alcanzar umbrales de vida.

## 5. Dirección de Arte y Audio
- **Visual:** Sprites *top-down* coherentes (se definirá entre pixel art o 2D ilustrado), contraste fuerte entre proyectiles enemigos y el Atlántico Sur/islas, y un *hitbox* del jugador inequívoco.
- **Audio:** Bandas sonoras atmosféricas/sintéticas o percusivas de tensión combinadas con efectos de motores, alertas de radar, disparos y explosiones.

## 6. Hoja de Ruta General (Sin Código Aún)
1. **Maquetación y GDD (Actual):** Cerrar grafo exacto de rutas estilo *Darius*, tabla de misiones y fichas de aviones/jefes.
2. **Prototipo Técnico / Vertical Slice:** Un tramo jugable completo con movimiento, foco, *pool* de balas, 1 oleada y 1 jefe multiparte.
3. **Expansión de Campaña:** Integrar las misiones históricas seleccionadas, bifurcaciones de ruta y variantes climáticas/horarias.
4. **Pulido y Steam:** Balance de dificultad, soporte de mando, logros/guardado y empaquetado para Linux/Windows.
