**Show Persons**
---
* **URL:**
  /person
* **Method:**
  GET
* **URL Params:**
  None
* **Data Params:**
  None
* **Success Response:**
  * **Code:**  200 <br/>
  * **Content:** `[{id: 1, name: "Putin"}, {id: 2, name: "Medevedev"}]`
* **Error Response:**
  * **Code:** 400 <br/>
  * **Content:** `{errorMessage: "Bad Request"}`
  * **Code:** 404 <br/>
  * **Content:** `{errorMessage: "Persons not found"}`
* **Simple Call:**
```javascript
    $.ajax({
      url: "/person",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```
