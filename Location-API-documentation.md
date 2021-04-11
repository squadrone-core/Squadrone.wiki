**Add Location**
----
  Creates and adds a point of interest as an available location for users to fly over and returns its information in json.


* **URL**

  /api/locations

* **Method:**

  `POST` 
  
*  **URL Params**
   None

* **Data Params**

   **Required:**
 
   `title=[string]` 
   
   > title for this location that the users will see. such as: "Grass Lawn Park"

   `description=[string]`

   > description for this location that the users will see.   
   
   `maxRadius=[integer]`
 
   > maximum flight radius in KM over this location that the drones are allowed to fly in.   

   `geometry=[Geojson Point]`
   
   > location of the center of this point in the form of Geojson Point object.   

   `type=[string]`

   > type of this location which can be "landscape" (location of a specific landscape) or "nature" (location of a natural public place - DEFAULT) or "work" (location of a workplace).   


   **Optional:**

   `imageUrl=[string]`

   > A link to a picture for this location that the users will see.

* **Success Response:**
 
  * **Code:** 200 <br />
    **Content:** 
    ```
     {
       "drones": [],
       "rate": 0,
       "_id": "",
       "title": "",
       "description": "",
       "imageUrl": "",
       "type": "nature",
       "maxRadius": 5,
       "geometry": {
        "type": "Point",
        "_id": "",
        "coordinates": [
            -122.145057,
            47.668516
         ]
       },
     }
     ```
 
* **Error Response:**

  * **Code:** 500 INTERNAL SERVER ERROR <br />
    **Content:** `{ error : "make sure all required fields are passed" }`

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/api/locations",
      data: { title: "Grass Lawn Park", description: "Tree-filled public park with tennis & basketball courts, sports fields & an extensive playground.", type: "nature", maxRadius: 5, imageUrl: "https://upload.wikimedia.org/wikipedia/commons/thumb/3/33/The_Lawn_UVa_2007.jpg/1200px-The_Lawn_UVa_2007.jpg", geometry: { coordinates: [-122.145057, 47.668516] } },
      dataType: "json",
      type : "POST",
      success : function(r) {
        console.log(r);
      }
    });
  ```

**Add a Drone to a Location**
----
  Assigns a drone that is already registered in the system to the location and returns the updated location information in json.


* **URL**

  /api/locations/:id/addDrone

* **Method:**

  `POST` 
  
*  **URL Params**
   
    `id=[string]`

* **Data Params**

   **Required:**
 
   `droneId=[string]` 
   
   > id of the drone that needs to be assigned to this location

* **Success Response:**
 
  * **Code:** 200 <br />
    **Content:** 
    ```
     {
       "drones": [ObjectId("606f26b4b321cf012d502")],
       "rate": 0,
       "_id": "",
       "title": "",
       "description": "",
       "imageUrl": "",
       "type": "nature",
       "maxRadius": 5,
       "geometry": {
        "type": "Point",
        "_id": "",
        "coordinates": [
            -122.145057,
            47.668516
         ]
       },
     }
     ```
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "no locations with the given id found" }`

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/api/locations/:id/addDrone",
      data: { "droneId": "606f26b4b321cf012d502" },
      dataType: "json",
      type : "POST",
      success : function(r) {
        console.log(r);
      }
    });
  ```

**Get Locations with available drones**
----
  Fetches the locations (points of interest) that are assigned drones and can be connected to then returns them in the form of an array in json.


* **URL**

  /api/locations/withDrones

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
     [
       {"drones":[
          {"status":"on_flight_available","_id":"","SID":"1223234II324","model":"Phantom 4","VehicleID":"2132sds123123","location": 
             {"type":"Point","_id":"","coordinates":[-122.145057,47.668516]},"pilot": 
                 {"email":"sample@gmail.com","password":"","country":"AG","age":26,"role":"user"}}
         ],
        "rate":0,
        "_id":"",
        "title":"Sample 1",
        "description":"",
        "imageUrl"",
        "type":"nature",
        "maxRadius":5,
        "geometry":{"type":"Point","_id":"","coordinates":[-122.145057,47.668516]}, "dronesCount":1
       },
       {"drones":[
          {"status":"on_flight_available","_id":"","SID":"1223234II324","model":"Phantom 4","VehicleID":"2132sds123123","location": 
             {"type":"Point","_id":"","coordinates":[-122.145057,47.668516]},"pilot": 
                 {"email":"sample@gmail.com","password":"","country":"AG","age":26,"role":"user"}}
         ],
        "rate":0,
        "_id":"",
        "title":"Sample 2",
        "description":"",
        "imageUrl"",
        "type":"nature",
        "maxRadius":5,
        "geometry":{"type":"Point","_id":"","coordinates":[-122.145057,47.668516]}, "dronesCount":1
       }
     ]
     ```
 
* **Error Response:**

   None

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/api/locations/withDrones",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```

**Get all the Locations within 5 Km of a desired point**
----
  Fetches all the locations (points of interest) within 5 Km of a point passed in the form of latitude longitude then returns them in the form of an array in json.


* **URL**

  /api/locations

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
     [
       {"drones":[],
        "rate":0,
        "_id":"",
        "title":"Sample 1",
        "description":"",
        "imageUrl"",
        "type":"nature",
        "maxRadius":5,
        "geometry":{"type":"Point","_id":"","coordinates":[-122.145057,47.668516]}, "dronesCount":1
       },
       {"drones":[
          {"status":"on_flight_available","_id":"","SID":"1223234II324","model":"Phantom 4","VehicleID":"2132sds123123","location": 
             {"type":"Point","_id":"","coordinates":[-122.145057,47.668516]},"pilot": 
                 {"email":"sample@gmail.com","password":"","country":"AG","age":26,"role":"user"}}
         ],
        "rate":0,
        "_id":"",
        "title":"Sample 2",
        "description":"",
        "imageUrl"",
        "type":"nature",
        "maxRadius":5,
        "geometry":{"type":"Point","_id":"","coordinates":[-122.145057,47.668516]}, "dronesCount":1
       }
     ]
     ```
 
* **Error Response:**

   None

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/api/locations?lat=43.2323&lng=23.12312",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```