## 1. Generate project with Spring Initializr > `start.spring.io`

Add these dependencies to your project :

* Spring Web

* Spring Boot DevTools

* MySQL Driver

* Spring Data JPA

## 2. Visual Studio Code x Spring boot

since last project i was using eclipse to start up my spring boot but now im gonna change it to visual studio

why? more effency, better performance it could start the server faster then using eclipse so yea :D 

# Task 1 

## We have to do a dummy version of payment process for googlepay and credit card payment method.

## 1. first we need to do it to create a controller to make sure our spring boot can start perfectly 

so im creating a controller called `CommonController` that its where i store thos basic pages like homepage.

in the controller we add this simple code as below:
```javascript
package demo.com.example.demo.Controller;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.GetMapping;

import demo.com.example.demo.Services.PaymentService;

@Controller
public class CommonController {

    @Autowired
	private PaymentService paymentService;
    
    @GetMapping("/")
	public String homepage() {
		return "index";
	}
}
```

this is to ensure we could start our spring boot and show the index page we created.

## 2. Next is to create our index page 

Create a `.jsp` page and name it as index 

```html
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<html>
<head>
    <title>Payment Processing</title>
</head>
<body>
    <h1>Payment Process</h1>
    <a href="/process-payment">Payment</a>

</body>
</html>
```

## 3. Now is to create the function of the processing 

to do that we had to create a service class for me i named it as `PaymentService.java`

### so we had to create payment process for google pay this is the code:
```java
public class GooglePayProcessor implements PaymentProcessor {
        public boolean process() {
            // process payment using Google Pay API 
            return false; //(we return to true because its just a test so we dont need to add google api in it) 
        }
    }
```

in this code i had created the class named it as `GooglePayProcessor` you might ask why it boolean 
because we just have to create a dummy payment process so we dont have to apply the google pay api into it to it to make it function so i create it as a boolean

### next is to create a processor for credit card same things here is the code:
```java
public class CreditCardProcessor implements PaymentProcessor {
        public boolean process() {
            // process payment using credit card payment gateway
            return true;
        }
    }
```

### lastly this is my full code 
```java
package demo.com.example.demo.Services;

import org.springframework.stereotype.Service;

@Service
public class PaymentService {

    public interface PaymentProcessor {
        boolean process();
    }
    
    public class GooglePayProcessor implements PaymentProcessor {
        public boolean process() {
            // process payment using Google Pay API 
            return false; //(we return to true because its just a test so we dont need to add google api in it) 
        }
    }
    
    public class CreditCardProcessor implements PaymentProcessor {
        public boolean process() {
            // process payment using credit card payment gateway
            return true;
        }
    }
    
    public class BillingService {
        private PaymentProcessor paymentProcessor;
    
        public BillingService(PaymentProcessor paymentProcessor) {
            this.paymentProcessor = paymentProcessor;
        }
    
        public boolean processPayment() {
            return paymentProcessor.process();
        }
    }
}
```

## 4. Now after the process function we need to create a controller just for the payment method 

### so here i do created a controller class name BillingController.java in the controller folder.

This is the code:
```java
@Controller
public class BillingController {

    private final PaymentService paymentService;

    @Autowired
    public BillingController(PaymentService paymentService) {
        this.paymentService = paymentService;
    }

    @GetMapping("/process-payment")
    public String processPayment(Model model) {
        PaymentService.PaymentProcessor paymentProcessor = new PaymentService().new GooglePayProcessor();

        PaymentService.BillingService billingService = paymentService.new BillingService(paymentProcessor);
        boolean paymentResult = billingService.processPayment();

        model.addAttribute("paymentResult", paymentResult);

        return "result";
    }
```

so in here what i had did is i create a string named `processPayment` and the model i had set it as 
`paymentResult` to ensure i can get the result later

## 5. Creating Post function to process the payment

### here i need to create a post function that i could run the services and show me the result

this is the post mapping code:
```java
@PostMapping("/process-payment")
    public String processPayment(@RequestParam("paymentMethod") String paymentMethod, Model model) {
        PaymentService.PaymentProcessor paymentProcessor;

        if (paymentMethod.equals("googlepay")) {
            paymentProcessor = new PaymentService().new GooglePayProcessor();
        } else if (paymentMethod.equals("creditcard")) {
            paymentProcessor = new PaymentService().new CreditCardProcessor();
        } else {
            // handle invalid payment method
            return "error";
        }

        PaymentService.BillingService billingService = paymentService.new BillingService(paymentProcessor);
        boolean paymentResult = billingService.processPayment();

        model.addAttribute("paymentResult", paymentResult);
        return "payment-result";
    }
```

## 6. Lastly Creating a .JSP page for `processpayment` and the `result`

this is process payment pages there show i had 2 payment method 
```html
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<html>
<head>
    <title>Payment Processing</title>
</head>
<body>
    <h1>Payment Processing</h1>
    <form method="post" action="/process-payment">
        <input type="radio" name="paymentMethod" value="googlepay"> Google Pay<br>
        <input type="radio" name="paymentMethod" value="creditcard"> Credit Card<br>
        <input type="submit" value="Submit">
    </form>
</body>
</html>
```

and this is to show the result after payment
```html
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>Payment Result</title>
</head>
<body>
    <h1>Payment Result</h1>
    <p>
    <% if ((Boolean) request.getAttribute("paymentResult")) { %>
        Payment was successful.
    <% } else { %>
        Payment failed.
    <% } %>
    </p>
</body>
</html>
```

So this is my Demo
![payment](https://user-images.githubusercontent.com/40072417/221095337-38116ce7-a66e-40f8-9ef1-4a05603798a4.gif)
