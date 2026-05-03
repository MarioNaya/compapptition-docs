Genera el boilerplate completo de CRUD para una entidad en el proyecto guía.

## Argumentos

`$ARGUMENTS` contiene el nombre de la entidad (ej: "Sponsor", "Patrocinador", "Arbitro").

## Flujo

1. **Leer entidades de referencia** en el proyecto guía:
   - Lee `entity/Deporte.java` o `entity/Equipo.java` como referencia de estructura de entidad
   - Lee `dto/DeporteDTO.java` como referencia de DTO
   - Lee `service/DeporteService.java` como referencia de service
   - Lee `controller/DeporteController.java` como referencia de controller

2. **Verificar si ya existe** la entidad `$ARGUMENTS` — buscar con Grep

3. **Generar los siguientes ficheros** para `$ARGUMENTS`:

### a) `entity/$ARGUMENTS.java`
- Anotaciones JPA: `@Entity`, `@Table(name = "...")`, `@Id`, `@GeneratedValue`
- Lombok: `@Data`, `@Builder`, `@NoArgsConstructor`, `@AllArgsConstructor`
- Campos básicos: id, nombre, y campos lógicos según el nombre de la entidad

### b) `dto/$ARGUMENTS DTO.java`
- Todos los campos de la entidad mapeables
- `@Data`, `@Builder`, `@NoArgsConstructor`, `@AllArgsConstructor`

### c) `request/Create$ARGUMENTSRequest.java` y `request/Update$ARGUMENTSRequest.java`
- Campos editables con validaciones `@NotBlank`, `@NotNull` donde corresponda

### d) `mapper/$ARGUMENTSMapper.java`
- Interface MapStruct con `@Mapper(componentModel = MappingConstants.ComponentModel.SPRING)`
- `toDTO()`, `toDTOList()`

### e) `service/$ARGUMENTSService.java`
- `obtenerTodos()` → `List<$ARGUMENTSDto>`
- `obtenerPorId(Long id)` → `$ARGUMENTSDto`
- `crear(Create$ARGUMENTSRequest)` → `$ARGUMENTSDto`
- `actualizar(Long id, Update$ARGUMENTSRequest)` → `$ARGUMENTSDto`
- `eliminar(Long id)` → void

### f) `controller/$ARGUMENTSController.java`
- CRUD completo con `ResponseEntity<T>`
- Ruta base: `/[nombre-plural-lowercase]`

4. **Crear los ficheros** en `C:\Users\mario\.local\bin\proyecto-tfg\backend\competiciones-api\src\main\java\com\tfg\competiciones\`

5. Al terminar, listar los ficheros creados y recordar:
   - Añadir el repositorio `$ARGUMENTSRepository.java` (extends JpaRepository)
   - Registrar la entidad si hay configuración explícita
   - Usar `/adapt-to-real $ARGUMENTS` para generar el equivalente del real
