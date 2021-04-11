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