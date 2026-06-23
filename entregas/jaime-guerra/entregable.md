# Entregable · Sesión 3 — Copilotos IA

- **Nombre / usuario: Jaime Guerra 
- **Fecha de entrega: 22-06-2026
- **Repo auditado en la Parte A** (solo tipo/contexto, NO el código): micro-servicio en spring boot 4.

---

## 1. Hallazgos de la auditoría (Parte A)

> 3-5 cosas que el agente **no pudo inferir** del código y que tendrías que decirle explícitamente.
> Redáctalas para que otra persona las entienda sin contexto adicional. **Sin código propietario ni secretos.**

1. no menciona versión de Gradle del proyecto.
2. no menciona comando para ejecutar test.
3. no menciona las librerías corporativas.
4. no menciona estandar de codificación para el código fuente.
5.

---

## 2. SKILL.md de la skill creada (Parte B)

> Pega aquí el contenido completo de tu `.claude/skills/commit/SKILL.md`
> (o enlaza al archivo en tu repositorio sandbox).

```markdown
---
name: conventional-commit
description: Generate a conventional commit from staged changes.
disable-model-invocation: false
allowed-tools: Bash(git commit *) Bash(git status *)
---
```

---

## 3. Diario de decisiones

*Skill creada:* conventional-commit, genera un commit con un mensaje de commit con el formato de commit convencional.

*Decisiones de diseño tomadas:*
- Decisión 1: nombre descriptivo de la skill.
- Decisión 2: descripción consisa de la skill.
- Decisión 3: se agregan comandos que se pueden ejecutar en la skill

*Qué me resultó fácil:*
-

*Qué me resultó ambiguo o difícil de decidir:*
- los comandos permitidos en la skill.

*Tiempo real invertido:*
- total: 1,1 horas, separando lectura previa: 1 hora / diseño: 5 minutos / escritura: 5 minutos.)

*Qué probarías si tuvieras más tiempo:*
- Agregar más opciones de frontmatter.

*¿Usaste IA para crear la skill?* (qué partes generaste con IA y qué partes decidiste tú)
- no. usé la referencia de claude code.

### Resultado de la prueba (Paso 8)

- ¿Se activó cuando lo esperabas? si
- ¿El resultado fue el que querías? realizó el commit convencional, pero hizo git add de un cambio a pesar de que se le indicó que debía hacer commit sobre cambios staged.
- Si no, ¿qué crees que falló? (no la "arregles" — documenta el primer intento)
Limitar las facultades de la skill y dar detalles de los casos borde.