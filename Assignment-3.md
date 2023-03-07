# Assignment 3 

## Spring Security 
1. Create user, Role and user_role tables in the databse 

2. Add entries into user_role table user, Role

2.1 Add two entries into role table. User that can only view the store info (user) and another role is to 

add/ modify store info i named it as (admin).

2.2 Add two entries into user table. Let one user have User role, another user with both rights User and Admin roles. 

## Authentication

1. Create entities for User and Role.

2. Create login page/ resgister page for the application. User should be forced to login before visiting other page of the application.

3. Create a simple throw exception for the user when register with same email address. Then allow him to re create the account

***************************************************************************************************************


# Steps & explaination of assignment 3

## Create A database table for the user entity and role entity 

the `users` table store credentials and the `roles` table stores authorities (rights). Then we have to create a entity relationship between `users` and `roles` is many to one. A user can have one or more roles, and the role can be assigned to one or more users. The `user_roles` tables is to perform to reconize which user with which roles. 

```sql
create table `users` (
    id int not null auto_increment,
    email varchar(255) not null,
    username varchar(255) not null,
    password varchar(64) not null,
    firstname varchar(64) null,
    lastname varchar(64)  null,
    primary key (id)
);

create table `roles` (
    id int not null auto_increment,
    name varchar(255) not null,
    primary key (id)
);

create table `user_roles` (
    user_id int not null,
    role_id int not null,
    key `user_fk_idx` (`user_id`),
    key `role_fk_idx` (`role_id`),
    constraint `role_fk` foreign key (`role_id`) references `roles` (`id`),
    constraint `user_fk` foreign key (`user_id`) references `users` (`id`)
);
```

![image](https://user-images.githubusercontent.com/40072417/223337699-37841a68-de9e-4b2e-838b-f5a51f354870.png)


## Create an entity for User and Role

```java
@Entity
	@Table(name = "users")
	public class userEntity {

	@Id
	@GeneratedValue(strategy = GenerationType.IDENTITY)
	@Column(name = "user_id")
	private Long id;

	@Column(name = "email", unique = true, nullable = false)
	private String email;

	@Column(name = "firstname", nullable = false)
	private String firstName;

	@Column(name = "lastname", nullable = false)
	private String lastName;

	@Column(name = "username", nullable = false)
	private String username;

	@Column(name = "password", nullable = false)
	private String password;

	@Column(name = "enabled")
	private Boolean enabled;

	@ManyToMany(cascade = CascadeType.ALL, fetch = FetchType.EAGER)
	@JoinTable(
			name = "users_roles",
			joinColumns = @JoinColumn(name = "user_id"),
			inverseJoinColumns = @JoinColumn(name = "role_id")
	)
	private Set<Role> roles = new HashSet<>();

	public userEntity() {}

	public userEntity(String email, String firstName, String lastName, String password, Boolean enabled) {
		this.email = email;
		this.firstName = firstName;
		this.lastName = lastName;
		this.password = password;
		this.enabled = enabled;
	}

	// getters and setters

	public Long getId() {
		return id;
	}

	public void setId(Long id) {
		this.id = id;
	}

	public String getEmail() {
		return email;
	}

	public void setEmail(String email) {
		this.email = email;
	}

	public String getFirstName() {
		return firstName;
	}

	public void setFirstName(String firstName) {
		this.firstName = firstName;
	}

	public String getLastName() {
		return lastName;
	}

	public void setLastName(String lastName) {
		this.lastName = lastName;
	}

	public String getUsername() {
        return username;
    }

    public void setUsername(String username) {
        this.username = username;
    }

	public String getPassword() {
		return password;
	}

	public void setPassword(String password) {
		this.password = password;
	}

	public Boolean getEnabled() {
		return enabled;
	}

	public void setEnabled(Boolean enabled) {
		this.enabled = enabled;
	}

	public Set<Role> getRoles() {
		return roles;
	}

	public void setRoles(Set<Role> roles) {
		this.roles = roles;
	}

	// helper method to add a role
	public void addRole(Role role) {
		roles.add(role);
		role.getUsers().add(this);
	}

	// helper method to remove a role
	public void removeRole(Role role) {
		roles.remove(role);
		role.getUsers().remove(this);
	}
}
```

```java
@Entity
@Table(name = "roles")

public class Role {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "role_id")
    private Long id;

    @Column(name = "name", nullable = false)
    private String name;

    @ManyToMany(mappedBy = "roles")
    private Set<userEntity> users = new HashSet<>();

    public Role() {}

    public Role(String name) {
        this.name = name;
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
        this.name = name;
    }

    public Set<userEntity> getUsers() {
        return users;
    }

    public void setUsers(Set<userEntity> users) {
        this.users = users;
    }

    // helper method to add a user
    public void addUser(userEntity user) {
        users.add(user);
        user.getRoles().add(this);
    }

    // helper method to remove a user
    public void removeUser(userEntity user) {
        users.remove(user);
        user.getRoles().remove(this);
    }
}
```

Create a Repository for User and Roles

This is user repository.
```java
@Repository
public interface userRepository extends JpaRepository<userEntity, Long> {

	@Query("SELECT u FROM userEntity u WHERE u.email = :email")
	public userEntity findUserByEmail(String email);
	
	@Query("SELECT u FROM userEntity u WHERE u.username = :username")
	public userEntity findUserByUsername(String username);
	
	@Query(value = "SELECT s FROM userEntity s WHERE s.username LIKE '%' || :keyword || '%'"
			+ " OR s.email LIKE '%' || :keyword || '%'"
			+ " OR s.firstName LIKE '%' || :keyword || '%'"
			+ " OR s.lastName LIKE '%' || :keyword || '%'"
			+ " OR s.username LIKE '%' || :keyword || '%'"
			)
	public List<userEntity> search(@Param("keyword") String keyword);

	@Query("SELECT u FROM userEntity u WHERE u.email = :email")
    public userEntity findByEmail(String email);
}
```

This is Role repository.
```java
@Repository
public interface roleRepository extends JpaRepository<Role, Long> {

    Role findByName(String name);

}
```

## Now is to implement Spring security 

First we had to create a login page and register page 
```html
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width , initial-scale=1.0">
    <title>OneStop Grocery</title>
    <link rel="stylesheet" href="assets/css/main.css"> <!--css path-->
</head>

<body class="index">
    <header>
        <div class="logo-container">
            <h2 class="logo-white">OS</h2>
            <h2 class="logo">Grocery</h2>
          </div>

          <!--nav-->
          <nav class="navigation">
            <a href="#">Home</a>
            <a href="#">About</a>
            <a href="#">About</a>
            <button class="btn-popup">Login</button>
        </nav>
    </header>

    <!--left nav-->
<div class="nav-contact">
    <ul class="nav-contact">
      <li><a href="#"><i class="fab fa-facebook-f"></i><span>Facebook</span></a></li>
      <li><a href="#"><i class="fab fa-twitter"></i><span>Twitter</span></a></li>
      <li><a href="#"><i class="fab fa-instagram"></i><span>Instagram</span></a></li>
      <li><a href="#"><i class="fab fa-linkedin-in"></i><span>Linkedin</span></a></li>
      <li><a href="#"><i class="fab fa-github"></i><span>Github</span></a></li>
      <li><a href="#"><i class="fab fa-youtube"></i><span>Youtube</span></a></li>
      </ul>
  </div>

    <div class="welcome-section">
        <h1>Welcome to OneStop Grocery</h1>
    </div>

    <div class="wrapper-login">
        <span class="icon-close">
            <ion-icon name="close"></ion-icon>
        </span>
        <div class="form-box login">
            <h2>Login</h2>
            <form action="/login" method="post">
                <input type="hidden" name="${_csrf.parameterName}"
						value="${_csrf.token}" />
                <!--Email-->
                <div class="input-box">
                    <span class="icon"><ion-icon name="mail"></ion-icon></span>
                    <input type="email" id="email" name="email" required>
                    <label for="email">Email</label>
                  </div>
                  <!--Password-->
                  <div class="input-box">
                    <span class="icon"><ion-icon name="lock-closed"></ion-icon></span>
                    <input type="password" id="password" name="password" required>
                    <label for="password">Password</label>
                  </div>
                  <!--Check Box-->
                <div class="remember-me">
                    <label><input type="checkbox">
                    Remember me</label>
                    <a href="#">Forget Password</a>
                </div>
                <!--submit button-->
                <button type="submit" class="btn-login">Login
                </button>
                <!--Register Link-->
                <div class="register">
                    <p>Don't have an account?
                        <a href="#" class="register-link">Register</a>
                    </p>
                </div>
            </form>
        </div>

        <div class="form-box register">
            <h2>Registration</h2>
            <form id="myForm" action="/process_signup" method="post" modelattribute="user" onsubmit="registerUser(); return false;">
                <input type="hidden" name="${_csrf.parameterName}" value="${_csrf.token}" />
                <!--Username-->
                <div class="input-box">
                    <span class="icon"><ion-icon name="person"></ion-icon></span>
                    <input type="text" id="user2" name="username" required>
                    <label for="user">Username</label>
                  </div>
                  <!--Email-->
                <div class="input-box">
                    <span class="icon"><ion-icon name="mail"></ion-icon></span>
                    <input type="email" id="email2" name="email" required>
                    <label for="email">Email</label>
                    <div th:if="${message}">
                        <p th:text="${message}" class="alert alert-danger"></p>
                    </div>
                    
                  </div>
                  <!--Password-->
                  <div class="input-box">
                    <span class="icon"><ion-icon name="lock-closed"></ion-icon></span>
                    <input type="password" id="password2" name="password" required>
                    <label for="password">Password</label>
                  </div>

                  <!--check box-->
                <div class="remember-me">
                    <label><input type="checkbox">
                    I agree to the terms & condition</label>
                </div>
                <!--Register button-->
                <button type="submit" class="btn-login">Register
                </button>
                <!--login link-->
                <div class="register">
                    <p>Already have an account?
                        <a href="#" class="login-link">Login Now</a>
                    </p>
                </div>
            </form>
        </div>
        <div th:if="${param.message}">
            <div class="alert alert-danger">
              <p th:text="${param.message}"></p>
            </div>
          </div>          

    </div>

<!-- Footer -->
<footer class="footer">
    <p>Copyright &copy; OSG Sdn. Bhd</p>
    <p>Created by Garry</p>
</footer>
      

    <!--scripts-->
    <script src="assets/js/main.js"></script>
    <script type="module" src="https://unpkg.com/ionicons@5.5.2/dist/ionicons/ionicons.esm.js"></script>
    <script nomodule src="https://unpkg.com/ionicons@5.5.2/dist/ionicons/ionicons.js"></script>
    <script src="https://kit.fontawesome.com/e19fcdf015.js" crossorigin="anonymous"></script>
    <script src="https://cdn.jsdelivr.net/npm/@popperjs/core@2.11.5/dist/umd/popper.min.js" integrity="sha384-Xe+8cL9oJa6tN/veChSP7q+mnSPaj5Bcu9mPX5F5xIGE0DVittaqT5lorf0EI7Vk" crossorigin="anonymous"></script>
</body>

</html>
```
in here i had combined my login and register page in a single .jsp with javascript when i click register at the login form it will hide the login form and show the register form more information for my css design i will put in my project.

## Now Create a custom UserDetails class to implement the userdetails 

cuz the spring security need an implementation of userdetails interface that to know about the authtication of the user information. So here i had created `CustomUserDetails` class for it.


In here i had used the getAuthorities with using ArrayList to find the list of role to get the information of user assigned roles then i had created a method to get user username and password for the login authentication
its mean when the username and password is = true ill get logined and it will assign the role automaticly in my loggined user.
```java
public class CustomUserDetails implements UserDetails {
	
	private userEntity user;
	
	public CustomUserDetails(userEntity user) {
		this.user = user;
	}

	@Override
	public Collection<? extends GrantedAuthority> getAuthorities() {
		Set<Role> roles = user.getRoles();
		
		List<SimpleGrantedAuthority> authorities = new ArrayList<>();
		
		for(Role role: roles) {
			authorities.add(new SimpleGrantedAuthority(role.getName()));
		}
		
		return authorities;
	}

	@Override
	public String getPassword() {
		return user.getPassword();
	}

	@Override
	public String getUsername() {
		return user.getUsername();
	}

	@Override
	public boolean isAccountNonExpired() {
		return true;
	}

	@Override
	public boolean isAccountNonLocked() {
		return true;
	}

	@Override
	public boolean isCredentialsNonExpired() {
		return true;
	}

	@Override
	public boolean isEnabled() {
		return true;
	}
}
```

## Next is to Create an implementation of UserDetailService/

That i had add a code as implementation of UserDetaiService. This is to use `UserRepository` to load user by their username which will be used by Spring Security when authenticating the users.

```java
public class userDetailServiceImp implements UserDetailsService {
	
	@Autowired
	private userRepository userRepository;

	@Override
	public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
		userEntity user = userRepository.findUserByEmail(username);
		
		if(user == null) {
			throw new UsernameNotFoundException("user not found.");
		}
		
		return new CustomUserDetails(user);
	}
}
```

## Last Configure a Spring Security Authentication configuration 

that to control the webpage by using authentication and authorization.

```
@Configuration
@EnableWebSecurity
public class securityConfig {

    @Bean
	public UserDetailsService userDetailsService() {
		return new userDetailServiceImp();
	}
	
	@Bean
	public BCryptPasswordEncoder passwordEncoder() {
		return new BCryptPasswordEncoder();
	}
	
	@Bean
	public DaoAuthenticationProvider authenticationProvider() {
		DaoAuthenticationProvider auth = new DaoAuthenticationProvider();
		
		auth.setUserDetailsService(userDetailsService());
		auth.setPasswordEncoder(passwordEncoder());
		
		return auth;
	}
	
	@Bean
public SecurityFilterChain configure(HttpSecurity http) throws Exception {
		
    http
        .authorizeHttpRequests()
            .antMatchers(HttpMethod.GET, "/").permitAll()
            .antMatchers(HttpMethod.GET, "/assets/**").permitAll()
            .antMatchers(HttpMethod.GET, "/createStore").hasRole("ADMIN")
            .antMatchers(HttpMethod.GET, "/createUser").hasRole("ADMIN")
            .antMatchers(HttpMethod.GET, "/dashboard").hasAnyRole("USER", "ADMIN")
            .antMatchers(HttpMethod.POST, "/process_signup").permitAll()
            .antMatchers(HttpMethod.POST, "/messagePage").permitAll()
            .antMatchers(HttpMethod.POST, "/updateStore").hasRole("ADMIN")
            .antMatchers(HttpMethod.POST, "/storeList").hasAnyRole("USER", "ADMIN")
            .antMatchers(HttpMethod.GET, "/messagePage").permitAll()
            .anyRequest().authenticated()
            .and()
        .formLogin()
            .loginPage("/")
            .loginProcessingUrl("/login")
            .usernameParameter("email")
            .defaultSuccessUrl("/dashboard")
            .permitAll()
            .and()
        .logout()
            .logoutSuccessUrl("/")
            .permitAll();
		
    return http.build();
	}
}
```

# Test out the web application

## Junit testing

for here i had created a Junit testing to test out every function in my entites

First i had done a Setup() to assign a dummy user for testing 
```java
@BeforeEach
	public void setUp() {
		user = new userEntity("test@example.com", "John", "Doe", "password", true);
		roles = new HashSet<>();
		Role role = new Role("ROLE_USER");
		roles.add(role);
		user.setRoles(roles);
	}
```

Then I create 6 unit test to test out the user `ID`, `username`, `email`, `password`, `Firstname and lastname`

is the user `Enable` or not that for the verification for my project :).

and To test the user assigned with roles 

```java
@Test
	@DisplayName("Test User Entity ID")
	public void testUserId() {
		assertNull(user.getId());
		user.setId(1L);
		assertEquals(1L, user.getId());
	}
	
	@Test
	@DisplayName("Test User Entity Email")
	public void testUserEmail() {
		assertEquals("test@example.com", user.getEmail());
	}
	
	@Test
	@DisplayName("Test User Entity First Name")
	public void testUserFirstName() {
		assertEquals("John", user.getFirstName());
	}
	
	@Test
	@DisplayName("Test User Entity Last Name")
	public void testUserLastName() {
		assertEquals("Doe", user.getLastName());
	}
	
	@Test
	@DisplayName("Test User Entity Password")
	public void testUserPassword() {
		assertEquals("password", user.getPassword());
	}
	
	@Test
	@DisplayName("Test User Entity Enabled")
	public void testUserEnabled() {
		assertTrue(user.getEnabled());
	}
	
	@Test
	@DisplayName("Test User Entity Roles")
	public void testUserRoles() {
		assertEquals(1, user.getRoles().size());
		assertTrue(user.getRoles().containsAll(roles));
	}
```

This is the result after test in my visual studio.

![image](https://user-images.githubusercontent.com/40072417/223345487-7e8c4abb-20b0-4e7a-b5d4-c95b9f8e4031.png)

:D