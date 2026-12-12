# Entrega-Evaluada-5-Examen.-Prototipo-f-sico-4-11-dic-
 Prototipo físico final, el flujo agéntico y la evolución del proceso de diseño
# Puente-agente: diseño agéntico de un puente peatonal modular impreso en FDM

Proyecto académico (UAI, MID). Un agente (Claude Code) y una persona diseñan juntos un puente peatonal
modular. Se modela en Rhino 8 + Grasshopper y se imprime en FDM (Bambu Lab).

> **Prototipo académico. No es un puente certificado.** Las cifras de resistencia son estimaciones con
> fórmulas simples. Las del P2 al P4 no pasaron por el pórtico 3D del motor. El agente no decide la
> seguridad estructural.

---

## 1. Prototipos y archivos

| Prototipo | Código (fuente de la geometría) | Cómo verlo en Rhino | Estado |
|---|---|---|---|
| Línea base | `puente_agente/` (motor) + `specs/maqueta_pla_100kg.json` (variante `pla100_h110`) | `grasshopper/crear_definicion_gh.py` | Digital, no impreso |
| P1 | `specs/` variante `mod_n5_L70_h40` (motor) | `grasshopper/crear_definicion_gh.py` | Impreso en H2S y ensayado (20 kg) |
| P2 | `grasshopper/puente_idea.py` | `grasshopper/crear_idea_gh.py` → `puente_idea.gh` | Impreso en X1C; no se pudo armar |
| P3 | `grasshopper/puente_p3.py` | `grasshopper/crear_p3_gh.py` → `puente_p3.gh` | Impreso en H2S; sin ensayar |
| **P4 (final)** | `grasshopper/puente_p4.py` | `grasshopper/crear_p4_gh.py` → `puente_p4.gh` | Para imprimir en 1 cama H2S |

Los STL se exportan desde Rhino: botón **Bake** en la salida `impresion` y luego `_Export` a STL.
La salida `impresion` ya trae las piezas orientadas en la cama.

Otros documentos:
- `Docs/tabla_evaluacion_final.md`: tabla de la línea base frente a P1–P4, con las metas cumplidas.
- `Docs/Informe_iteracion1_prototipo1.pdf`, `Docs/Informe_entrega3_prototipo2.pdf`: informes anteriores.
- `Docs/STATUS.md`: registro de todas las versiones. `Docs/decisions.md`: decisiones (ADR).
- Figuras: `Docs/figuras_it3/` (P2), `Docs/figuras_p3/`, `Docs/figuras_p4/`.

---

## 2. Flujo agéntico (el que se usó en la práctica)

El diagrama planificado al inicio era lineal: leer parámetros → JSON → validar → optimizar cercha →
racionalizar → verificar → Rhino → imprimir. Sirvió para la línea base y para el P1. Desde el P2 dejó de
funcionar: optimizaba solo lo que medía y la persona llegaba al final. El informe de la entrega 3 lo
documenta. Lo reemplazó este flujo de **dos ciclos**:

```
        ┌──────────────────────────── nuevo prototipo (ciclo largo) ───────────────────────────┐
        ▼                                                                                       │
  PERSONA: intención o corrección ──► AGENTE: interpreta ──► AGENTE: cambia el código ──►     │
  (texto, captura de Rhino,           (solo lo acordado;      (Python determinista,             │
   foto, imagen de referencia)         si falta dato, pregunta) puente_pX.py)                   │
        ▲                                                                                       │
        │                                   AGENTE: verifica en el visor (choques, cama,        │
        │                                   pasadores al meter y trabados, falla estimada)      │
        │                                                     │                                 │
        └──── ronda (ciclo corto) ◄── PERSONA: revisa en Rhino/Grasshopper (sliders, Bake)      │
                                                              │ aprobado                        │
                                                              ▼                                 │
                                          PERSONA: imprime, arma y prueba ───────────────────────┘
                                                              │
                                                              ▼
                                          Documentar (STATUS, figuras, informe)
```

- **El agente formula, los validadores deciden** (patrón AutoSiMP). Hay tres validadores:
  1. Código determinista: el visor y las verificaciones.
  2. La persona en Rhino: forma, uso, estética, "ninguna pieza sin función".
  3. La prueba física: armado y carga.
- Las correcciones de la persona se convirtieron en criterios nuevos. Por ejemplo: "cada pieza calza y
  cumple una función", "una persona tiene que pasar cómoda" y "el pasador queda puesto".

---

## 3. Prompts clave (palabras de la persona que guiaron el diseño)

| Etapa | Prompt (resumen fiel) | Efecto |
|---|---|---|
| Cambio de método | "Muéstrame un código de Grasshopper… no crear todo el proceso tú solo, yo te voy diciendo" | Se pasa del flujo automático a rondas en Rhino |
| P2 | "La baranda… no tiene calzado con nada, está volando… todo tiene que calzar y cumplir una función estructural" | Marco en U triangulado |
| P2 | "La pasarela no da espacio para que alguien pase… realista con las necesidades de una persona" | Ancho libre 1,50 m; cartelas curvas pegadas |
| P2 | "Pongo Bake y no se cocinan las planchas" | Cada pieza es un sólido válido |
| P2 → P3 | "Las uniones quedan demasiado justas y se caen… tener un tope para que no se caigan" | Pasador con tope |
| P3 | "Mezcla la base de la primera iteración aprobada con la segunda… una H2S, tiene que caber todo en una… pasarelas tipo click" | Tamaño del P1 + juntas del P2 + click |
| P3 | "Como la imagen adjunta, eso en naranjo… recuerda que tienes que basarte en los ejemplos y no explorar fuera de lo que hemos acordado" | Soportes triangulares en las esquinas |
| P3 | "Para las uniones necesitamos un tope… que se inserte de cierta manera" | Pasador de bayoneta (1/4 de vuelta) |
| P4 | "Está impreso el puente pero no lo tengo… sacar el modelo final" | Correcciones conservadoras de la bayoneta, sin probar el P3 |

Reglas permanentes del agente (en `CLAUDE.md`):
- No decide la seguridad estructural.
- Todo cálculo se hace con código determinista.
- Si faltan datos, pregunta; no inventa valores.
- No genera STL final sin verificación y revisión humana.
- Se basa en los ejemplos acordados.

---

## 4. Herramientas

| Herramienta | Para qué |
|---|---|
| **Claude Code** (app de escritorio, modelo Claude) | Agente: interpreta, escribe y corrige el código, verifica y documenta |
| **Rhino 8 + Grasshopper** (componente GhPython) | Modelo paramétrico con sliders; revisión humana; Bake y export STL |
| `grasshopper/crear_pX_gh.py` | Arma la definición de Grasshopper con código (sliders, componente y panel de info) |
| `grasshopper/puente_pX.py` | Geometría de cada prototipo; el mismo archivo corre en Rhino y en el visor |
| `grasshopper/visor_idea.py` | Visor propio fuera de Rhino (trimesh, shapely y manifold). El agente no ve la pantalla de Rhino: con esto revisa el modelo antes de mostrarlo |
| `grasshopper/revisar_pasadores.py` | Revisa cada pasador trabado y girado 90° (inserción) contra todas las piezas |
| `puente_agente/` (motor) | LP de layout de cerchas (He, Gilbert y Song 2019), FE, pandeo 3D, uniones; línea base y P1 |
| `rhino_mcp/` | Servidor MCP propio para mostrar cerchas en Rhino (solo visualización) |
| Docs: `figuras_*.py`, `generar_informe_*.py` | Figuras (matplotlib) e informes PDF (reportlab) |
| Bambu Studio + Bambu Lab H2S / X1C | Laminado e impresión (PLA) |

---

## 5. Configuración

- Windows 11, Rhino 8, Python 3.14 en `.venv`.
  - Paquetes: numpy 2.5, scipy 1.18, trimesh 5.2, shapely 2.2, manifold3d 3.5, matplotlib 3.11, reportlab 5.1, mcp 2.3.
- Impresora del P4: Bambu Lab H2S, cama 340 × 320 mm, PLA. Relleno 100 %: el ensayo 1 falló a 35 kg con
  15 % de relleno.

**Ver el P4 en Rhino.** Abre Grasshopper y pega en la línea de comandos de Rhino:
```
_-RunPythonScript "C:\Users\cats_\Documents\UAI\MID\puente-agente\grasshopper\crear_p4_gh.py"
```

**Revisar el P4 sin Rhino.** En PowerShell, desde la carpeta del proyecto:
```powershell
cd grasshopper; ..\.venv\Scripts\python.exe revisar_pasadores.py puente_p4.py
```

**Regenerar las figuras del P4:**
```powershell
.venv\Scripts\python.exe Docs\figuras_p4.py
```

### Parámetros del P4 (sliders)

| Slider | Valor | Nota |
|---|---|---|
| `n_modulos` | 5 | |
| `largo_modulo_mm` | 60 | Luz 300 mm, escala 1:33 |
| `altura_mm` | 52 | |
| `ancho_real_m` | 1,5 | Ancho libre real para caminar |
| `espesor_mm` | 9 | Panel de 3 capas de 3 mm (junta Bailey) |
| `ancho_barra_mm` | 5,5 | |
| `d_pasador_mm` | 6 | Agujero de 6,4 mm |
| `alto_viga_mm` | 6 | |
| `vuelo_soporte_mm` | 0 | 0 = automático (≈ 38 mm) |
| `holgura_orejita_mm` | **0,7** | Nuevo en el P4. Si las orejitas no giran, subir; si el pasador baila a lo largo, bajar |
| `holgura_ranura_mm` | **0,5** | Nuevo en el P4 |
| `carga_kg` | 20 | Con FS 3 |
| `cama_mm_x` / `cama_mm_y` | 340 / 320 | H2S |

### Armado del P4

1. Une los paneles de cada cercha con los pasadores. Para cada pasador:
   - Mételo con la **aleta vertical**, así las orejitas pasan por las ranuras.
   - Empújalo hasta la cabeza.
   - Gíralo **1/4 de vuelta**. Con la aleta horizontal queda trabado.
2. Los marcos en U cuelgan de los mismos pasadores de cada junta.
3. Los soportes triangulares van en las 4 esquinas y usan los pasadores largos.
4. Las tablas se apoyan sobre las vigas y se aprietan hacia abajo hasta que hagan click.

---

## 6. Límites conocidos

- La resistencia del P2 al P4 es **estimada** (EN 1993-1-8 para pasadores; Engesser y EN 1993-2 para el
  pandeo lateral). No pasó por el pórtico 3D del motor.
- La holgura de la bayoneta del P4 se eligió sin probar el P3. La comprobación definitiva es armarlo.
- Lo único que impide que el pasador se destrabe es el roce.
- Los agujeros de los marcos y soportes se imprimen acostados (pieza parada). Puede que haya que repasar las ranuras con una lima.
