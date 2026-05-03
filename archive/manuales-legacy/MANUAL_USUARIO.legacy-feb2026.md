# [LEGACY · NO USAR] Manual de Usuario — COMPAPPTITION

> **Aviso (2026-05-02):** este manual está congelado en su versión de febrero
> 2026 (pre-F9, pre-mensajería D18, pre-imágenes Cloudinary D19). NO refleja
> el estado actual de la app y NO debe usarse como referencia.
>
> El manual vigente vive en el frontend como HTML estático con tema claro
> en `<repo-codigo>/front-web/public/manual-usuario.html` y se sirve a los
> usuarios desde `/manual-usuario.html` en producción (accesible desde el
> dropdown de ayuda del navbar).
>
> Este fichero se conserva como artefacto histórico para la trazabilidad
> documental del TFG.

---

## Indice

1. [Introduccion](#1-introduccion)
2. [Primeros Pasos](#2-primeros-pasos)
3. [Gestion de Competiciones](#3-gestion-de-competiciones)
4. [Gestion de Equipos](#4-gestion-de-equipos)
5. [Gestion de Jugadores](#5-gestion-de-jugadores)
6. [Gestion de Partidos](#6-gestion-de-partidos)
7. [Clasificaciones y Estadisticas](#7-clasificaciones-y-estadisticas)
8. [Aplicacion Movil](#8-aplicacion-movil)
9. [Preguntas Frecuentes](#9-preguntas-frecuentes)

---

## 1. Introduccion

### 1.1 Que es COMPAPPTITION?

COMPAPPTITION es una plataforma integral para la gestion de competiciones deportivas. Permite a organizadores, entrenadores y jugadores gestionar todos los aspectos de ligas y torneos deportivos de manera sencilla y eficiente.

### 1.2 Caracteristicas Principales

- **Creacion de competiciones** con multiples formatos (liga, playoff, grupos, etc.)
- **Gestion de equipos** con plantillas de jugadores
- **Programacion de partidos** con calendario integrado
- **Registro de resultados** con actualizacion automatica de clasificaciones
- **Estadisticas de jugadores** por partido y acumuladas
- **Aplicacion web y movil** sincronizadas

### 1.3 Roles de Usuario

| Rol | Permisos |
|-----|----------|
| **Usuario** | Ver competiciones publicas, crear equipos, inscribirse |
| **Organizador** | Crear y gestionar competiciones propias |
| **Administrador** | Gestion completa del sistema |

---

## 2. Primeros Pasos

### 2.1 Registro de Cuenta

1. Accede a la aplicacion web o movil
2. Pulsa en **"Registrarse"**
3. Completa el formulario:
   - Nombre de usuario (unico)
   - Correo electronico
   - Contrasena (minimo 6 caracteres)
   - Nombre y apellidos
4. Pulsa **"Crear cuenta"**
5. Recibiras un correo de confirmacion

### 2.2 Inicio de Sesion

1. Accede a la pantalla de login
2. Introduce tu correo electronico y contrasena
3. Pulsa **"Iniciar sesion"**

### 2.3 Recuperar Contrasena

1. En la pantalla de login, pulsa **"¿Olvidaste tu contrasena?"**
2. Introduce tu correo electronico
3. Recibiras un enlace para restablecer tu contrasena
4. Sigue las instrucciones del correo

### 2.4 Pantalla Principal

Al iniciar sesion veras:

- **Barra de navegacion**: Acceso a todas las secciones
- **Competiciones destacadas**: Competiciones publicas activas
- **Accesos rapidos**: Mis competiciones, Mis equipos

---

## 3. Gestion de Competiciones

### 3.1 Ver Competiciones

#### Competiciones Publicas
1. Navega a **"Competiciones"** en el menu
2. Veras la lista de competiciones publicas
3. Usa el buscador para filtrar por nombre
4. Pulsa en una competicion para ver sus detalles

#### Mis Competiciones
1. Navega a **"Mis Competiciones"**
2. Veras dos pestanas:
   - **Creadas**: Competiciones que has creado
   - **Participo**: Competiciones donde estas inscrito

### 3.2 Crear una Competicion

1. Pulsa el boton **"+"** o **"Nueva competicion"**
2. Completa el formulario:

| Campo | Descripcion |
|-------|-------------|
| Nombre | Nombre de la competicion |
| Descripcion | Descripcion opcional |
| Deporte | Selecciona el deporte |
| Fecha inicio | Fecha de inicio prevista |
| Fecha fin | Fecha de finalizacion |
| Formato | Tipo de competicion (ver abajo) |
| Publica | Si es visible para todos |
| Inscripcion abierta | Si cualquiera puede inscribirse |

3. Configura los puntos (si aplica):
   - Puntos por victoria (defecto: 3)
   - Puntos por empate (defecto: 1)
   - Puntos por derrota (defecto: 0)

4. Pulsa **"Crear"**

### 3.3 Formatos de Competicion

| Formato | Descripcion | Uso recomendado |
|---------|-------------|-----------------|
| **Evento unico** | Un solo partido | Finales, amistosos |
| **Liga** | Todos contra todos (1 vuelta) | Ligas cortas |
| **Liga ida y vuelta** | Todos contra todos (2 vueltas) | Ligas tradicionales |
| **Playoff** | Eliminatoria directa | Torneos |
| **Liga + Playoff** | Fase regular + eliminatoria | Ligas con playoffs |
| **Grupos + Playoff** | Fase de grupos + eliminatoria | Mundiales, Champions |

### 3.4 Estados de una Competicion

```
BORRADOR ──> ACTIVA ──> FINALIZADA
                │
                └──> CANCELADA
```

- **Borrador**: En preparacion. Puedes editar todo y anadir equipos.
- **Activa**: En curso. Los partidos se pueden jugar y registrar resultados.
- **Finalizada**: Terminada. Solo lectura.
- **Cancelada**: Cancelada antes de terminar.

### 3.5 Activar una Competicion

1. Abre tu competicion en estado "Borrador"
2. Asegurate de tener suficientes equipos inscritos:
   - Liga: minimo 3 equipos
   - Otros formatos: minimo 2 equipos
3. Pulsa el boton **"Activar"**
4. Se generara automaticamente el calendario de partidos

### 3.6 Inscribir Equipos

1. Abre tu competicion
2. Ve a la pestana **"Equipos"**
3. Pulsa **"Anadir equipo"**
4. Elige una opcion:
   - **Buscar equipo existente**: Busca entre los equipos disponibles
   - **Crear nuevo equipo**: Crea un equipo nuevo y lo inscribe

### 3.7 Desinscribir Equipos

Solo disponible en estado "Borrador":

1. Ve a la pestana "Equipos"
2. Pulsa el boton **"Quitar"** junto al equipo
3. Confirma la accion

---

## 4. Gestion de Equipos

### 4.1 Ver Equipos

1. Navega a **"Equipos"** en el menu
2. Veras la lista de todos los equipos
3. Usa el buscador para filtrar
4. Cada tarjeta muestra:
   - Nombre del equipo
   - Tipo (Gestionado/Estandar)
   - Numero de jugadores

### 4.2 Tipos de Equipo

| Tipo | Descripcion |
|------|-------------|
| **Gestionado** | Puedes gestionar la plantilla de jugadores |
| **Estandar** | Equipo simple sin gestion de plantilla |

### 4.3 Crear un Equipo

1. Pulsa el boton **"+"** o **"Nuevo equipo"**
2. Completa el formulario:
   - **Nombre**: Nombre del equipo (obligatorio)
   - **Descripcion**: Descripcion opcional
   - **URL del escudo**: Enlace a la imagen del escudo
   - **Tipo**: Gestionado o Estandar
3. Pulsa **"Crear"**

### 4.4 Editar un Equipo

1. Abre el detalle del equipo
2. Pulsa **"Editar"**
3. Modifica los campos deseados
4. Pulsa **"Guardar"**

**Nota**: El tipo de equipo no se puede cambiar despues de crearlo.

### 4.5 Eliminar un Equipo

1. Abre el detalle del equipo
2. Pulsa **"Eliminar"**
3. Confirma la accion

**Advertencia**: Esta accion no se puede deshacer.

### 4.6 Mis Equipos

Para ver solo los equipos que gestionas:

1. Navega a **"Equipos"** > **"Mis equipos"**
2. Veras la lista de tus equipos gestionados

---

## 5. Gestion de Jugadores

### 5.1 Anadir Jugadores a un Equipo

Solo disponible para equipos de tipo "Gestionado":

1. Abre el detalle del equipo
2. Ve a la pestana **"Jugadores"**
3. Pulsa **"Agregar jugador"**
4. Busca el jugador por nombre
5. Selecciona el jugador de la lista
6. Opcionalmente, asigna un dorsal
7. Pulsa **"Agregar"**

### 5.2 Quitar Jugadores de un Equipo

1. En la pestana "Jugadores"
2. Pulsa el boton de eliminar junto al jugador (o desliza en movil)
3. Confirma la accion

### 5.3 Informacion de Jugadores

Cada jugador muestra:

- Nombre completo
- Dorsal (si tiene asignado)
- Posicion
- Foto (si tiene)

---

## 6. Gestion de Partidos

### 6.1 Ver Partidos

1. Abre el detalle de una competicion
2. Ve a la pestana **"Partidos"** o **"Calendario"**
3. Veras los partidos organizados por jornada

### 6.2 Informacion de un Partido

Cada partido muestra:

- Jornada
- Fecha y hora
- Equipo local vs Equipo visitante
- Resultado (si esta disponible)
- Lugar
- Estado

### 6.3 Estados de un Partido

| Estado | Descripcion |
|--------|-------------|
| **Programado** | Pendiente de jugarse |
| **En curso** | Partido en juego |
| **Finalizado** | Partido terminado |
| **Suspendido** | Partido suspendido |
| **Aplazado** | Partido aplazado |

### 6.4 Registrar Resultado

Solo el organizador puede registrar resultados:

1. Abre el detalle del partido
2. Pulsa **"Registrar resultado"**
3. Introduce el marcador:
   - Goles/puntos equipo local
   - Goles/puntos equipo visitante
4. Pulsa **"Guardar"**

La clasificacion se actualiza automaticamente.

### 6.5 Calendario

La vista de calendario muestra los partidos en formato mensual:

- Navega entre meses con las flechas
- Pulsa en un partido para ver detalles
- Los colores indican el estado

---

## 7. Clasificaciones y Estadisticas

### 7.1 Ver Clasificacion

1. Abre el detalle de la competicion
2. Ve a la pestana **"Clasificacion"**
3. Veras la tabla con:

| Columna | Significado |
|---------|-------------|
| # | Posicion |
| Equipo | Nombre del equipo |
| PJ | Partidos jugados |
| PG | Partidos ganados |
| PE | Partidos empatados |
| PP | Partidos perdidos |
| GF | Goles/puntos a favor |
| GC | Goles/puntos en contra |
| DG | Diferencia de goles |
| Pts | Puntos |

### 7.2 Calculo de Puntos

La clasificacion se calcula automaticamente segun la configuracion:

- **Victoria**: Suma los puntos configurados (defecto: 3)
- **Empate**: Suma los puntos configurados (defecto: 1)
- **Derrota**: Suma los puntos configurados (defecto: 0)

### 7.3 Criterios de Desempate

En caso de empate a puntos, se ordena por:

1. Diferencia de goles
2. Goles a favor
3. Enfrentamiento directo (si aplica)

### 7.4 Estadisticas de Jugadores

Si la competicion tiene estadisticas activas:

1. Abre un partido finalizado
2. Ve a **"Estadisticas"**
3. Veras las estadisticas por jugador:
   - Goles
   - Asistencias
   - Tarjetas
   - etc. (segun el deporte)

---

## 8. Aplicacion Movil

### 8.1 Instalacion

La aplicacion movil esta disponible para Android:

1. Descarga el APK desde la web
2. Habilita la instalacion de fuentes desconocidas
3. Instala la aplicacion

### 8.2 Navegacion

La app movil utiliza navegacion por pestanas en la parte inferior:

| Pestana | Funcion |
|---------|---------|
| Inicio | Pantalla principal |
| Competiciones | Lista de competiciones publicas |
| Equipos | Gestion de equipos |
| Mis Compet. | Mis competiciones |
| Perfil | Mi perfil y configuracion |

### 8.3 Gestos Tactiles

- **Deslizar hacia abajo**: Actualizar contenido
- **Deslizar elemento**: Revelar acciones (eliminar, etc.)
- **Pulsar elemento**: Ver detalles

### 8.4 Busqueda

Cada listado tiene una barra de busqueda:

1. Pulsa en la barra de busqueda
2. Escribe el termino
3. Los resultados se filtran automaticamente

### 8.5 Crear Elementos

Usa el boton flotante **"+"** en la esquina inferior derecha para:

- Crear competicion
- Crear equipo
- Anadir jugador

---

## 9. Preguntas Frecuentes

### General

**P: ¿Es gratis usar COMPAPPTITION?**
R: Si, la plataforma es completamente gratuita.

**P: ¿Puedo usar la aplicacion sin conexion?**
R: No, se requiere conexion a internet para sincronizar datos.

**P: ¿Mis datos estan seguros?**
R: Si, usamos cifrado SSL y almacenamiento seguro de contrasenas.

### Competiciones

**P: ¿Cuantos equipos puedo tener en una competicion?**
R: No hay limite, pero se recomienda un numero razonable segun el formato.

**P: ¿Puedo cambiar el formato despues de activar?**
R: No, el formato se fija al crear la competicion.

**P: ¿Puedo editar partidos ya jugados?**
R: Si, el organizador puede modificar resultados.

### Equipos

**P: ¿Cual es la diferencia entre equipo Gestionado y Estandar?**
R: Los equipos Gestionados permiten administrar la plantilla de jugadores. Los Estandar son simplemente un nombre.

**P: ¿Puedo tener un equipo en varias competiciones?**
R: Si, un equipo puede inscribirse en multiples competiciones.

### Jugadores

**P: ¿Un jugador puede estar en varios equipos?**
R: Si, un jugador puede pertenecer a varios equipos.

**P: ¿Puedo vincular mi cuenta a un jugador?**
R: Si, contacta al administrador del equipo para vincular tu cuenta.

### Problemas Comunes

**P: No puedo iniciar sesion**
R: Verifica que el correo y contrasena son correctos. Usa "Recuperar contrasena" si es necesario.

**P: No veo mi competicion**
R: Si esta en estado Borrador y no es publica, solo tu puedes verla.

**P: La clasificacion no se actualiza**
R: Verifica que los resultados estan registrados. Si persiste, contacta soporte.

---

## Contacto y Soporte

Si tienes problemas o sugerencias:

- **Email**: soporte@compapptition.com
- **Web**: www.compapptition.com

---

*Manual de Usuario v1.0 - COMPAPPTITION*
