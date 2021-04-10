**Signup**
----
  Registers user and returns the json data about the user.


* **URL**

  /auth/signup

* **Method:**

  `POST` 
  
*  **URL Params**
   None

* **Data Params**

   **Required:**
 
   `email=[string]` 
   
   `password=[string]`
   
   **Optional:**
   
   `age=[integer]`
   
   `country=[string]`

* **Success Response:**
 
  * **Code:** 200 <br />
    **Content:** 
    ```
     {
            message : 'Signup successful',
            user : {
               "friends": [],  
               "_id": "",
               "email": "",
               "password": "",
               "country": "",
               "age": 25,
               "role": "user",
            }
       }
     ```
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ error : "Email and Password are required" }`

  OR

  * **Code:** 500 INTERNAL SERVER ERROR <br />
    **Content:** `{ error : "Email already exists" }`

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/auth/signup",
      data: {email: "test@gmail.com", age:25, country:"US", password:"sample"}
      dataType: "json",
      type : "POST",
      success : function(r) {
        console.log(r);
      }
    });
  ```