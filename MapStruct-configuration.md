Adding a dependency to 'pom.xml'
```kotlin
        <dependency>
		<groupId>org.mapstruct</groupId>
		<artifactId>mapstruct</artifactId>
		<version>1.5.3.Final</version>
        </dependency>
	<dependency>
		<groupId>org.mapstruct</groupId>
		<artifactId>mapstruct-processor</artifactId>
		<version>1.5.3.Final</version>
		<scope>provided</scope>
	</dependency>
```
Next, we have to create a mapper interface between our DTOs and entities. Place the @Mapper(componentModel = "spring") annotation on the interface, and add the methods needed to map: from DTO to entity and vice versa, or update an entity from a DTO (add the @MappingTarget annotation to the class being updated).

If our DTO contains fewer fields than the entity, place the @Mapping(target = "entity-field", ignore = true) annotation on the DTO-to-entity method for each field.

 Here's an example of mapper configuration:
```java 
@Mapper(componentModel = "spring)
public interface NoteMapper {

    NoteMapper INSTANCE = Mappers.getMapper(NoteMapper.class);

    @Mapping(target = "creationDate", ignore = true)
    @Mapping(target = "lastModifiedDate", ignore = true)
    Note toNote(NoteDTO noteDTO);

    NoteDTO toNoteData(Note note);

    List<NoteDTO> toNoteDataList(List<Note> notes);

    void updateNote(NoteDTO noteDTO, @MappingTarget Note note);

}
```
@Mapper(componentModel = "spring") - where componentModel = "spring" tells MapStruct that this mapper will be a Spring component

Or if the field names differ:
```java
@Mapper
public interface EmployeeMapper {
    
    @Mapping(target="employeeId", source="entity.id")
    @Mapping(target="employeeName", source="entity.name")
    EmployeeDTO employeeToEmployeeDTO(Employee entity);

    @Mapping(target="id", source="dto.employeeId")
    @Mapping(target="name", source="dto.employeeName")
    Employee employeeDTOtoEmployee(EmployeeDTO dto);
}
```
