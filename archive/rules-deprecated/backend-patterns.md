---
paths:
  - "backend/**/*.java"
---

# Patrones Backend — Spring Boot / Java (Proyecto Guía)

## Anotaciones obligatorias por capa

### Service
```java
@Service
@RequiredArgsConstructor
@Transactional          // por defecto en métodos de escritura
@Slf4j                  // si necesita logging
public class XxxService {
    private final XxxRepository xxxRepository;
    private final XxxMapper xxxMapper;
    // ...
}
```

### Controller
```java
@RestController
@RequestMapping("/xxx")
@RequiredArgsConstructor
public class XxxController {
    private final XxxService xxxService;

    @GetMapping
    public ResponseEntity<List<XxxDTO>> getAll() { ... }

    @GetMapping("/{id}")
    public ResponseEntity<XxxDTO> getById(@PathVariable Long id) { ... }

    @PostMapping
    public ResponseEntity<XxxDTO> create(@Valid @RequestBody CreateXxxRequest request) { ... }

    @PutMapping("/{id}")
    public ResponseEntity<XxxDTO> update(@PathVariable Long id,
                                          @Valid @RequestBody UpdateXxxRequest request) { ... }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(@PathVariable Long id) {
        xxxService.eliminar(id);
        return ResponseEntity.noContent().build();
    }
}
```

### Mapper (MapStruct)
```java
@Mapper(componentModel = MappingConstants.ComponentModel.SPRING)
public interface XxxMapper {
    XxxDTO toDTO(Xxx xxx);
    List<XxxDTO> toDTOList(List<Xxx> list);

    @Mapping(target = "id", ignore = true)
    Xxx toEntity(CreateXxxRequest request);
}
```

**Excepción:** `LogMapper` usa `@Component` manual (no MapStruct) para evitar complejidad con relaciones lazy.

### Repository
```java
@Repository
public interface XxxRepository extends JpaRepository<Xxx, Long> {
    // Usar JOIN FETCH para evitar N+1 en relaciones que siempre se cargan:
    @Query("SELECT x FROM Xxx x JOIN FETCH x.relacion WHERE x.id = :id")
    Optional<Xxx> findByIdWithRelacion(@Param("id") Long id);
}
```

## Excepciones

```java
throw new ResourceNotFoundException("Xxx", id);
throw new BadRequestException("Mensaje descriptivo del error");
```

Ambas son capturadas por `GlobalExceptionHandler` y devuelven la respuesta HTTP adecuada.

## Lombok

Anotaciones preferidas en entidades y DTOs:
- `@Data` + `@Builder` + `@NoArgsConstructor` + `@AllArgsConstructor` en DTOs
- `@Entity` + `@Table` + `@Getter` + `@Setter` + `@Builder` + `@NoArgsConstructor` + `@AllArgsConstructor` en entidades

## Métodos en Services — nombres en español

Usar nombres descriptivos en español:
- `obtenerTodos()`, `obtenerPorId(Long id)`, `crear(Request r)`, `actualizar(Long id, Request r)`, `eliminar(Long id)`
- Métodos de negocio: `inscribirEquipo()`, `registrarResultado()`, `procesarAvancePlayoff()`

## @Async

`@EnableAsync` está en `AsyncConfig.java`. Para métodos async:
- El método público extrae datos del `SecurityContext` (síncrono, en el thread del request)
- El write a BD lo hace un método `@Async` (thread pool separado, ya sin SecurityContext)
