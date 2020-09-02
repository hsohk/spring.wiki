# Entity
```java
@Entity
public class Item{
   @Id
   @GeneratedValue(strategy = GenerationType.Auto)
   private Long id;
   prvate String name;
}
```
# Repository
```java
public interface DogRepository extends CrudRepository<Dog, Long> {
}
```