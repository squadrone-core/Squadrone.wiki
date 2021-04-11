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