**Add Drone**
----
  Creates and adds a drone and returns it's information in json.


* **URL**

  /api/drones

* **Method:**

  `POST` 
  
*  **URL Params**
   None

* **Data Params**

   **Required:**
 
   `SID=[string]` 
   
   `model=[string]`
   
   `location=[Point Geojson]`

* **Success Response:**
 
  * **Code:** 200 <br />
    **Content:** 
    ```
     {
      "status": "available",
      "_id": "",
      "SID": "",
      "model": "",
      "location": {
            "type": "Point",
            "_id": "",
            "coordinates": [
                -122.145057,
                47.668516
            ]
         }
       }
     ```
 
* **Error Response:**

  * **Code:** 500 INTERNAL SERVER ERROR <br />
    **Content:** `{ error : "Location, model and SID of the drone are required" }`

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/api/drones",
      data: { SID: "1223234II324", model: "Phantom 4 pro", location: { coordinates: [-122.145057, 47.668516] } },
      dataType: "json",
      type : "POST",
      success : function(r) {
        console.log(r);
      }
    });
  ```

**Get Drone**
----
  Fetches the drone data by id and returns the drone's information in json.


* **URL**

  /api/drones/:id

* **Method:**

  `GET` 
  
*  **URL Params**
   
   **Required:**
 
   `id=[string]` 

* **Data Params**

   None

* **Success Response:**
 
  * **Code:** 200 <br />
    **Content:** 
    ```
     {
      "status": "available",
      "_id": "",
      "SID": "",
      "model": "",
      "location": {
            "type": "Point",
            "_id": "",
            "coordinates": [
                -122.145057,
                47.668516
            ]
         }
       }
     ```
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{
    "message": "Drone not found"
   }`

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/api/drones/6072321012f58396de41db49",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```

**Update Drone**
----
  Updates the drone with new information and returns the updated drone's information in json.


* **URL**

  /api/drones/:id

* **Method:**

  `PUT` 
  
*  **URL Params**
   
   **Required:**
 
   `id=[string]` 

* **Data Params**

   **Optional:**
 
   `VehicleID=[string]` 
    > FlytCloud Vehicle Id assigned to the drone 

   `embedUrl=[string]` 
   > Youtube LiveStream URL assigned to the drone for the aerial footage

   `status=[string]` 
   > Can have values of "available" (not assigned to a flight [DEFAULT value]), "on_flight_busy"(assigned to a private flight), "on_flight_available" (assigned to a public flight)
   
   `pilot=[User Object Id]` 
   > The user Id of current drone's pilot in flight
   
   `batteryStatus=[string]` 

* **Success Response:**
 
  * **Code:** 200 <br />
    **Content:** 
    ```
     {
      "status": "available",
      "_id": "",
      "embedUrl": "",
      "VehicleID": "",
      "SID": "",
      "model": "",
      "location": {
            "type": "Point",
            "_id": "",
            "coordinates": [
                -122.145057,
                47.668516
            ]
         }
       }
     ```
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{
    "message": "Drone not found"
   }`

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/api/drones/6072321012f58396de41db49",
      dataType: "json",
      data: {VehicleID: "123d312", embedUrl:"https://youtube.com/samplechannel/qwe"},
      type : "PUT",
      success : function(r) {
        console.log(r);
      }
    });
  ```

**Get Available Drones near a Location**
----
  Fetches all the available drones near a location point in form of latitude, longitude and returns an array with the drones' data in json.


* **URL**

  /api/dronesNear

* **Method:**

  `GET` 
  
*  **URL Query Params**
   
   **Required:**
 
   `lat=[string]` 

   `lng=[string]` 

* **Data Params**

   None

* **Success Response:**
 
  * **Code:** 200 <br />
    **Content:** 
    ```
     [{
      "status": "available",
      "_id": "",
      "embedUrl": "",
      "VehicleID": "",
      "SID": "",
      "model": "",
      "location": {
            "type": "Point",
            "_id": "",
            "coordinates": [
                -122.145057,
                47.668516
            ]
         }
       }, {
      "status": "available",
      "_id": "",
      "embedUrl": "",
      "VehicleID": "",
      "SID": "",
      "model": "",
      "location": {
            "type": "Point",
            "_id": "",
            "coordinates": [
                -122.145057,
                47.668516
            ]
         }
       }
     ]
     ```
 
* **Error Response:**

    None

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/api/dronesNear?lat=23.234234&lng=34.33234",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```