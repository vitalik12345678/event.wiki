Додаємо залежність в 'pom.xml'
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
Далі нам треба створити інтерфейс-мапер між нашими дто та ентіті.
Над інтерфейсом ставимо анотацію @Mapper, додаємо методи які нам потрібно замапити: з дто в етіті і навпаки, або апдейт ентіті з дто(додаємо анотацію @MappingTarget до класу який оновлюємо).

Якщо наше дто містить менше полів ніж ентіті, то над методом дто-в-етіті для кожного поля ставимо анотацію @Mapping(target = "поле-етіті", ignore = true).
Додаю приклад конфігурації мапера:
```java 
@Mapper
public interface NoteMapper {

    NoteMapper INSTANCE = Mappers.getMapper(NoteMapper.class);

    @Mapping(target = "creationDate", ignore = true)
    @Mapping(target = "lastModifiedDate", ignore = true)
    Note toNote(NoteDTO noteDTO);

    NoteDTO toNoteData(Note note);

    List<NoteDTO> toNoteDataList(List<Note> notes);

    void updateNote(NoteDTO noteDTO, @MappingTarget Note note);

}

Щоб отримати 'інстанс' мапера, або в мапері його створюємо як константу і потім до нього звертаємось, або кожен раз через Mappers.getMapper(Class<T>, maperClass)

```
 Або якщо відрізняється назва полів: 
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
