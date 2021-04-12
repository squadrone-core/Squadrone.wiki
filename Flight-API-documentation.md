**Initiate a Flight**
----
  Creates and initiates a flight using the first available drone over the requested location, based on the current user options, and returns the flight information in json. This API also updates the drone's status after assigning it to the current flight.


* **URL**

  /api/flights

* **Method:**

  `POST` 
  
*  **URL Params**
   None

* **Data Params**

   **Required:**
 
   `drone=[string]` 
   
   > The first available drone's id fetched from the drones array in the requested location information

   `options=[object]`

   > An object containing the user's defined options when customizing the flight over a location
   
   > The object should include the following fields:
   
   > `voice=[boolean]`
    
   > > indicating whether the user wants to hear environment sounds or not

   > `pathType=[string]`

   > > can have values of "automate" (Indicating automated flight with no remote control), "manual" (indicating manual flight with remote user being in control-DEFAULT) and "setPoint" (indicating pre-defined pathway for the flight in which the user needs to set the path points before the flight begins)

   > `usageType=[string]`

   > > can have values of "friends" (Indicating that only friends of the user who is initiating the flight can join the flight), "alone" (indicating that user wants to have a private flight with no other person joining), and "all" (indicating that any user that sends a request for the same location can join the flight and it's public - DEFAULT)

   `location=[string]`
 
   > Requested location's id.   

   `droneStatus=[string]`
   
   > Calculated drone status based on the user's defined options that should be assigned to the drone.   

* **Success Response:**
 
  * **Code:** 200 <br />
    **Content:** 
    ```
     {
      "passengers: ["606f875f0bb42240c0"],
      "passEnabled":false,
      "_id":"",
      "drone":"",
      "status":"INITIATED",
      "location":"",
      "options":{"voice":true,"pathType":"manual","usageType":"all","_id":""},
      "hasControl":"606f875f0bb42240c0",
      "path":[]
     }
     ```
 
* **Error Response:**

  * **Code:** 500 INTERNAL SERVER ERROR <br />
    **Content:** `{ error : "make sure all required fields are passed" }`

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/api/flights",
      data: {
       drone:"606f26b4b3012d502",
       options: {voice:true,usageType:"all",pathType:"manual"},
       location:"606f269f012d500",
       path:null,
       droneStatus:"on_flight_available"
      },
      dataType: "json",
      type : "POST",
      success : function(r) {
        console.log(r);
      }
    });
  ```

**Enable control passing for the current flight**
----
  Sets the pass control flag in current flight information to true to enable other members to take over the control. When this flag is enabled, the current pilot will remain in control until another member takes control. The API returns the updated flight information in json. 


* **URL**

  /api/flights/:id/pass/control

* **Method:**

  `POST` 
  
*  **URL Params**
   
   **Required:**
 
   `id=[string]`
    
   > current flight's id

* **Data Params**

   **Required:**
 
   `passEnabled=[boolean]` 
   
   > Value of control passing flag which should be `true` when the current pilot want to pass control   

* **Success Response:**
 
  * **Code:** 200 <br />
    **Content:** 
    ```
     {
      "passengers: ["606f875f0bb42240c0","506f87as34b42240c0"],
      "passEnabled":true,
      "_id":"",
      "drone":"",
      "status":"STARTED",
      "location":"",
      "options":{"voice":true,"pathType":"manual","usageType":"all","_id":""},
      "hasControl":"606f875f0bb42240c0",
      "path":[]
     }
     ```
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "No flight with this id can be found." }`

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/api/flights/606f875f0bb42240c0/pass/control",
      data: {
       passEnabled:"true"
      },
      dataType: "json",
      type : "POST",
      success : function(r) {
        console.log(r);
      }
    });
  ```

**Change pilot for the current flight**
----
  Enables another member in the flight to take over the control after control passing is enabled. The API changes the current pilot of the drone and makes it the user who has issued the takeover command and also updates the `hasControl` field in the flight information which indicates the current pilot. The API returns the updated flight information in json. 


* **URL**

  /api/flights/:id/change/control

* **Method:**

  `POST` 
  
*  **URL Params**
   
   **Required:**
 
   `id=[string]`
    
   > current flight's id

* **Data Params**

   None  

* **Success Response:**
 
  * **Code:** 200 <br />
    **Content:** 
    ```
     {
      "passengers: ["606f875f0bb42240c0","506f87as34b42240c0"],
      "passEnabled":false,
      "_id":"",
      "drone":"",
      "status":"STARTED",
      "location":"",
      "options":{"voice":true,"pathType":"manual","usageType":"all","_id":""},
      "hasControl":"506f87as34b42240c0",
      "path":[]
     }
     ```
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "No flight with this id can be found." }`

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/api/flights/606f875f0bb42240c0/change/control",
      dataType: "json",
      type : "POST",
      success : function(r) {
        console.log(r);
      }
    });
  ```

**Attend an ongoing public flight**
----
  Enables the user to join an ongoing flight that is initiated as a public flight. The API adds the current user to the flight passengers and returns the updated flight information in json. 


* **URL**

  /api/flights/attend

* **Method:**

  `POST` 
  
*  **URL Params**
   
   None

* **Data Params**

   **Required:**
   `droneId=[string]`
    
   > flight's drone id  

* **Success Response:**
 
  * **Code:** 200 <br />
    **Content:** 
    ```
     {
      "passengers: ["606f875f0bb42240c0","506f87as34b42240c0"],
      "passEnabled":false,
      "_id":"",
      "drone":"",
      "status":"STARTED",
      "location":"",
      "options":{"voice":true,"pathType":"manual","usageType":"all","_id":""},
      "hasControl":"506f87as34b42240c0",
      "path":[]
     }
     ```
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "No flight assigned to this drone id can be found." }`

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/api/flights/attend",
      dataType: "json",
      type : "POST",
      data: {droneId: "56455f875f0bb42240c0"}
      success : function(r) {
        console.log(r);
      }
    });
  ```