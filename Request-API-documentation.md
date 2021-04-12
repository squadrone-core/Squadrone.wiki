**Send a Request**
----
  Creates a flight or a friend request from the current user to the intended user and returns the request's information in json.


* **URL**

  /api/requests

* **Method:**

  `POST` 
  
*  **URL Params**
   None

* **Data Params**

   **Required:**
 
   `to=[string]` 
   
   > Intended user's id

   `type=[string]`

   > Can have the values of either `flight` (meaning that the person is sending flight requests for friends to join) or `friend` (meaning that the person is sending friend requests to other users of Squadrone to add them as friends

   **Optional:**   

   `flightId=[string]`
   > If the request is for a flight, then the flight's id should be passed in the request's body

   `forId=[string]`
   > If the request is for a flight, then the location id should be passed in the request's body


* **Success Response:**
 
  * **Code:** 200 <br />
    **Content:** 
    ```
     {
      "_id":"",
      "from": "",
      "to": "",
      "type": ""
      "forLocation": "",
      "status": "pending",
      "forFlight": "",
     }
     ```
 
* **Error Response:**

  * **Code:** 500 INTERNAL SERVER ERROR <br />
    **Content:** `{ error : "make sure all required fields are passed" }`

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/api/requests",
      data: {
       flightId:"606f26b4b3012d502",
       to:"606f269f012d500",
       type:"flight",
       forId:"606f26b4derb3012d502"
      },
      dataType: "json",
      type : "POST",
      success : function(r) {
        console.log(r);
      }
    });
  ```

**Accept or Reject a Request**
----
  Changes the status of a request to accept or reject and returns the updated request information in json. 


* **URL**

  /api/requests/:id/status

* **Method:**

  `POST` 
  
*  **URL Params**
   
   **Required:**
 
   `id=[string]`
    
   > request's id

* **Data Params**

   **Required:**
 
   `status=[string]` 
   
   > Can have values of `accepted` (to accept a request) or `rejected` (to reject a request) 

* **Success Response:**
 
  * **Code:** 200 <br />
    **Content:** 
    ```
     {
      "_id":"",
      "from": "",
      "to": "",
      "type": ""
      "forLocation": "",
      "status": "accepted",
      "forFlight": "",
     }
     ```
 
* **Error Response:**

  * **Code:** 400 NOT FOUND <br />
    **Content:** `{ error : "not a valid id" }`

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/api/requests/606f875f0bb42240c0/status",
      data: {
       status:"accepted"
      },
      dataType: "json",
      type : "POST",
      success : function(r) {
        console.log(r);
      }
    });
  ```

**Get current user's requests**
----
  Fetches all the requests sent to the current user with 'pending' status and returns the requests in an array in json. 


* **URL**

  /api/currentUser/requests

* **Method:**

  `GET` 
  
*  **URL Params**
   
   None

* **Data Params**

   None  

* **Success Response:**
 
  * **Code:** 200 <br />
    **Content:** 
    ```
      [{
      "_id":"1",
      "from": "",
      "to": "",
      "type": ""
      "forLocation": "",
      "status": "pending",
      "forFlight": "",
     },
     {
      "_id":"2",
      "from": "",
      "to": "",
      "type": ""
      "forLocation": "",
      "status": "pending",
      "forFlight": "",
     }]
     ```
 
* **Error Response:**

  None

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/api/currentUser/requests",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```