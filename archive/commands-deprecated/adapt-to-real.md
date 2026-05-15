Adapta el código de una feature del proyecto guía al proyecto real, generando código listo para copiar.

## Argumentos

El argumento es el nombre de la feature a adaptar (ej: "LogService", "PasswordRecovery", "CompeticionService", "CompeticionController").

## Flujo

1. **Leer la implementación en la guía:**
   - Busca en `C:\Users\mario\.local\bin\proyecto-tfg\backend\competiciones-api\src\` los ficheros relevantes para `$ARGUMENTS`
   - Lee los ficheros encontrados completamente

2. **Leer el estado en el real:**
   - Busca en `C:\Users\mario\Desktop\compapptition\src\` los ficheros equivalentes (si existen)
   - Identifica qué existe, qué falta, y las diferencias arquitectónicas

3. **Generar código adaptado para CADA fichero necesario**, aplicando estas transformaciones:
   - Package: `com.tfg.competiciones` → `com.compapptition.api`
   - DTOs: si el guía usa un DTO, convertir a patrón Simple + Detalle del real
   - Imágenes: `String` url → `byte[]` imagen + `String` mimeType
   - LogMapper: si es el LogMapper, usar `@Component` manual (no MapStruct)
   - Mantener la misma lógica de negocio y estructura

4. **Presentar el output** en este formato para cada fichero:

```
## Fichero: src/main/java/com/compapptition/api/[ruta]/[NombreFichero].java

[Código completo listo para copiar]

---
```

## Importante

- Genera código **completo**, no fragmentos con "// resto del código"
- Si hay dudas sobre cómo mapear algo al real, explica las dos opciones y recomienda una
- Al final, lista los imports que podrían faltar en ficheros existentes
- Por defecto este comando **genera código para copiar**, no escribe en el real. Si Mario pide que lo escribas directamente en `Desktop/compapptition/`, adelante.
