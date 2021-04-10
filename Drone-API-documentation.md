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