# Assignment 1 Task 2 is to create a Controller, Repository, Entity for adding store system

## Below is the step/explanation of how to creating them 

## 1. First we had to Create a new entity named it as `storeEntity` 

```java
package demo.com.example.demo.Entity;

public class storeEntity {
    private String name;
    private String address;

    public storeEntity(String name, String address) {
        this.name = name;
        this.address = address;
    }
    
    public String getName() {  //store name
        return name;
    }

    public void setName(String name) { 
        this.name = name;
    }

    public String getAddress() { //store address
        return address;
    }

    public void setAddress(String address) {
        this.address = address;
    }
}

```

**NOTE** in this code i just create a dummy version without using jpa

## 2. Create a repository for me i named it as `storeRepository` 

the logic that i made this is to use array list that we could save our data in memory without using database (its to fullfill the assignment requirement)

here is the code 
```java
package demo.com.example.demo.Repository;

import java.util.ArrayList;
import java.util.List;

import org.springframework.stereotype.Repository;

import demo.com.example.demo.Entity.storeEntity;

@Repository
public class storeRepository {

    private List<storeEntity> storeList = new ArrayList<>();

    public void addStore(storeEntity store) {
        storeList.add(store);
    }

    public storeEntity findStoreByName(String name) {
        for (storeEntity store : storeList) {
            if (store.getName().equals(name)) {
                return store;
            }
        }
        return null;
    }
}

```

## 3. next is to create a controller to call the function 

in here i create a new controller named it as `storeController`

```java
package demo.com.example.demo.Controller;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestParam;

import demo.com.example.demo.Entity.storeEntity;
import demo.com.example.demo.Repository.storeRepository;

@Controller
public class storeController {

    @Autowired
    private storeRepository storeRepository;

    @GetMapping("/createStore")
    public String addStore(Model model) {
        model.addAttribute("store", new storeEntity("",""));
        return "createStore";
    }

    @PostMapping("/createStore")
    public String createStore(@RequestParam("name") String name, @RequestParam("address") String address) {
        storeEntity store = new storeEntity(name, address);
        storeRepository.addStore(store);
        System.out.println("Store added: " + store.getName() + ", " + store.getAddress());
        return "index";
    }
}
```

so in here i had used model that to name the data as store 

and im using system.out.println to test out the result 

so yea that all for me here i will show you guys the demo

![add-store](https://user-images.githubusercontent.com/40072417/221096870-d7ed5680-7b62-4eea-a7e6-673b26d9089d.gif)
