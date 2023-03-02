# Assignment 2

## assignment 2 is need to create a store entity, repository, controller and service class to in order to do that here is the step i done it 

Avaliable function
* Post
* Create
* Edit
* Update and delete 


## 1. So first we have to set up our MySql in order to save data into it here is how i setting up the mysql

go to your `application.properties` add these in to it 

```javascript
spring.datasource.url=jdbc:mysql://localhost:3306/onestop
spring.datasource.username=root
spring.datasource.password=12345
spring.datasource.driver=com.mysql.cj.jdbc.Driver
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQL5InnoDBDialect


spring.jpa.hibernate.ddl-auto=update
spring.jpa.properties.hibernate.format_sql=true


spring.mvc.view.prefix: /WEB-INF/jsp/
spring.mvc.view.suffix: .jsp
```
so this is a configuration file for a Spring Boot application that connects to a MySQL database using JDBC.

### Next to get ensure that work you need this dependencies in your `pom.xml`

```html
<dependencies>
  <!-- Spring Boot dependencies -->
  <dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
  </dependency>
  <dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
  </dependency>
  
  <!-- MySQL JDBC driver -->
  <dependency>
    <groupId>mysql</groupId>
    <artifactId>mysql-connector-java</artifactId>
    <version>8.0.23</version> <!-- Use the latest version available -->
  </dependency>
</dependencies>
```

## 2. After doing that next is to create our `storeEntity` class

so here i had created a entity below is the code
```java
@Entity
@Table(name = "store")
public class storeEntity {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String name;

    @Column(nullable = false)
    private String phoneNumber;

    @Column(nullable = false)
    private String localities;

    public storeEntity() {
    }

    public storeEntity(String name, String phoneNumber, String localities) {
        this.name = name;
        this.phoneNumber = phoneNumber;
        this.localities = localities;
    }

    // getters and setters

    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        if (name == null || name.isEmpty()) {
            throw new IllegalArgumentException("Please insert store name");
        }
        this.name = name;
    }

    public String getPhoneNumber() {
        return phoneNumber;
    }

    public void setPhoneNumber(String phoneNumber) {
        if (phoneNumber == null || phoneNumber.isEmpty()) {
            throw new IllegalArgumentException("Please insert store phone number");
        }
        this.phoneNumber = phoneNumber;
    }

    public String getLocalities() {
        return localities;
    }

    public void setLocalities(String localities) {
        if (localities == null || localities.isEmpty()) {
            throw new IllegalArgumentException("Please insert store locality");
        }
        this.localities = localities;
    }
}

```

in here i had created 3 table `name, phoneNumber, localities` you will wonder why i added that nullable= false it mean when user input empty and submit 
it will not saved in the database but without doing error handelling so as you can see i had made a error handelling here its mean when user input empty value get the illegalArgumentException then result you will get that msg said "Please insert store locality"


## 3. Next is to create a service class named it as `storeService` and below is my code

```javascript
@Service
public class storeService {

    @Autowired
    private storeRepository storeRepository;

    public storeEntity createStore(storeEntity store) {
        return storeRepository.save(store);
    }

    public List<storeEntity> searchStores(String keyword) {
        return storeRepository.searchStores(keyword);
    }

    public void updateStore(storeEntity store) {
        storeRepository.save(store);
    }

    public void deleteStore(Long id) {
        storeRepository.deleteById(id);
    }

    public storeEntity getStoreById(Long id) {
        return storeRepository.findById(id).orElse(null);
    }
    
    public void updateStoreById(Long id, storeEntity store) {
        storeEntity existingStore = storeRepository.findById(id).orElse(null);
        if (existingStore != null) {
            existingStore.setName(store.getName());
            existingStore.setPhoneNumber(store.getPhoneNumber());
            existingStore.setLocalities(store.getLocalities());
            storeRepository.save(existingStore);
        }
    }

    public List<storeEntity> getAllStores() {
        return storeRepository.findAll();
    }
}

```
in here i had created behavior for the funtion for CRUD that i had the behavior of creating a new store page , update and delete.

## 4. To ensure the service class work perfectly in your database i had create a repository 

repository is to contains a set of CRUD (create, read, update, delete) methods for performing basic operations on the data store so here is my code

```java
@Repository
public interface storeRepository extends JpaRepository<storeEntity, Long> {

    @Query("SELECT se FROM storeEntity se WHERE LOWER(se.name) LIKE LOWER(CONCAT('%', :keyword, '%'))"
    + " OR LOWER(se.phoneNumber) LIKE LOWER(CONCAT('%', :keyword, '%'))"
    + " OR LOWER(se.localities) LIKE LOWER(CONCAT('%', :keyword, '%'))")
    List<storeEntity> searchStores(@Param("keyword") String keyword);
    

}

```

## 5. Lastly create a controller class i named it as `storeController`

in the controller we need create, update, delete function so here i made this code below 

```java
@Controller
public class storeController {

    @Autowired
    private storeService storeService;

    //create store
    @GetMapping("/createStore")
    public String showCreateStoreForm(Model model) {
        model.addAttribute("store", new storeEntity());
        return "createStore";
    }

    @PostMapping("/createStore")
    public String createStore(@ModelAttribute("store") storeEntity store) {
    storeService.createStore(store);
    return "redirect:/storeList";
    }

    @GetMapping("/storeList")
    public String showStoreList(@RequestParam(name = "q", required = false) String query, Model model) {
    if (query != null && !query.isEmpty()) {
        model.addAttribute("stores", storeService.searchStores(query));
    } else {
        model.addAttribute("stores", storeService.getAllStores());
    }
    return "storeList";
    }


    @GetMapping("/search")
    public String searchStores(@RequestParam(name = "q") String query, Model model) {
        model.addAttribute("stores", storeService.searchStores(query));
        return "storeList";
    }

     // Update Store
     @GetMapping("/updateStore/{id}")
     public String showUpdateForm(@PathVariable("id") Long id, Model model) {
         storeEntity store = storeService.getStoreById(id);
         model.addAttribute("store", store);
         return "updateStore";
     }
 
     @PostMapping("/updateStore/{id}")
     public String updateStore(@PathVariable("id") Long id, @ModelAttribute("store") storeEntity store) {
         storeService.updateStoreById(id, store);
         return "redirect:/storeList";
     }
 
     // Delete Store
     @GetMapping("/deleteStore/{id}")
     public String deleteStore(@PathVariable("id") Long id, Model model) {
         storeService.deleteStore(id);
         return "redirect:/storeList";
     }
     
}

```

ta daaa done now is the demo i will show you how the code work if you configured it correctly.

this is the create, save, update, delete demo
![store](https://user-images.githubusercontent.com/40072417/222310310-997668e6-f24e-45a5-9aa9-1acce95c1c18.gif)



This is the search bar demo.

![search](https://user-images.githubusercontent.com/40072417/222310363-76515dbe-3d62-41ec-85bd-12a1f4d9ef0d.gif)
