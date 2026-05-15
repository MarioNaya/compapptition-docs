# Evolución del *golden-rule*

> Histórico de cómo cambió la regla operativa principal del sistema agéntico durante el desarrollo de Compapptition. Tres versiones, en orden cronológico.

## Por qué este documento existe

El proyecto operó durante meses con un *golden-rule* que vivía en `.claude/rules/golden-rule.md` y que la conversación con Claude leía al inicio de cada sesión. Su contenido cambió tres veces; cada cambio lo motivó una decisión `D##` documentada.

Conservar las tres versiones aquí preserva la **trazabilidad de cómo se trabajó**, no sólo cómo se trabaja ahora.

La versión vigente está en [`.claude-system/rules/golden-rule.md`](../.claude-system/rules/golden-rule.md). Esta página es archivo arqueológico.

## Versión 1 — original (Feb 2026 → 2026-04-19)

**Regla:** **"nunca escribir en el real"**.

**Contexto:** el proyecto tenía dos repos paralelos — guía (`proyecto-tfg/`) y real (`compapptition/api`, `compapptition/front-web`). El flujo era:

1. Claude implementa una feature en el guía.
2. Mario revisa el resultado.
3. El comando `/adapt-to-real` portaba los cambios al real.
4. Mario ejecutaba *smoke tests* en el real para validar.

**Razón:** la guía actuaba como *banco de pruebas* aislado. Cualquier error de Claude se contenía sin tocar la base productiva del real.

**Por qué dejó de funcionar:** generaba doble trabajo (escribir en guía + portar) y el `/adapt-to-real` empezó a fallar con frecuencia ante cambios estructurales que no transferían trivialmente. Mario empezó a iterar en el real puntualmente, lo que rompía la regla.

## Versión 2 — relajación (2026-04-19 → 2026-04-24)

**Regla:** **"se puede escribir en cualquier sitio"**.

**Contexto:** la regla original era demasiado estricta y generaba más fricción que valor. Se relajó: Claude podía escribir tanto en guía como en real, pero conservando ambos sincronizados.

**Razón:** dar a Mario flexibilidad para iterar rápido en el real cuando hacía falta, sin romper la disciplina de mantener el guía al día.

**Por qué dejó de funcionar:** la sincronización pasó de ser explícita (`/adapt-to-real`) a implícita (responsabilidad humana). En cinco días, el guía iba ~50 ficheros detrás. La deriva era inevitable y consumía esfuerzo desproporcionado.

## Versión 3 — actual (D20, 2026-04-24)

**Regla:** **"código sólo en el real, docs sólo en el guía"**.

**Tabla operativa:**

| | Ruta | Código | Docs | Agentes |
|---|---|:-:|:-:|:-:|
| **Real backend** | `compapptition/api` | ✓ | — | — |
| **Real frontend web** | `compapptition/front-web` | ✓ | — | — |
| **Guía** | `proyecto-tfg/` | — | ✓ (`docs/`) | ✓ (`.claude/`) |

**Contexto:** D20 (24 abril 2026) cierra el episodio formalizando lo que ya era práctica de facto. La guía pasa a ser **archivo histórico** + sede de docs/agentes/contexto. El real es la única fuente de verdad para código.

**Razón:** mantener dos copias del código durante meses ya no aportaba valor. La guía sigue siendo útil como repositorio de docs, decisiones y memoria entre sesiones, pero no ejecuta código.

**Consecuencias inmediatas:**

- Cinco agentes específicos del modelo dual → archivados a `archive/agents-deprecated/`: `spring-dev`, `angular-dev`, `angular-tester`, `guide-reader`, `real-checker`.
- Dos comandos retirados → `archive/commands-deprecated/`: `/adapt-to-real`, `/gen-crud`.
- `golden-rule.md` reescrito a la versión actual.
- Velocidad de desarrollo aumenta al desaparecer la doble escritura.

## Lecciones del episodio

Tres aprendizajes que se incorporaron al sistema agéntico:

1. **Una regla operativa es un constructo vivo.** Si la práctica diverge de la regla durante una semana, lo que toca es revisar la regla, no forzar la práctica. Por eso D20 formaliza un cambio en lugar de exigir vuelta atrás.
2. **El coste de mantener dos copias** crece supra-linealmente con la velocidad del proyecto. Es manejable a 10 ficheros/semana, inviable a 50.
3. **El proceso de *retirada* de agentes y comandos** debe ser tan formal como el de *adopción*: archivar (no borrar), explicar el porqué, dejar puntero. Esto preserva la trazabilidad y permite rescatar conceptos si el contexto cambia.

## Cómo leer este documento en el futuro

Si dentro de seis meses (o seis años) alguien lee el repo y ve que `golden-rule.md` (vigente) habla de algo distinto, este documento explica **cómo se llegó hasta ahí**. La forma final no es la única información valiosa; la **historia** lo es también.
