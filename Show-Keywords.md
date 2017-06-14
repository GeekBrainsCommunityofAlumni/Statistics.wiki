**Show Keywords**
---
* **URL:**
  /keyword
* **Method:**
  GET
* **URL Params:**
  None
* **Data Params:**
  None
* **Success Response:**
  * **Code:**  200 <br/>
  * **Content:** `[{id: 1, personId: 1, name: "Путину"}, {id: 2, personId: 1, name: "Путиным"}]`
* **Error Response:**
  * **Code:** 400 <br/>
  * **Content:** `{errorMessage: "Bad Request"}`
  * **Code:** 404 <br/>
  * **Content:** `{errorMessage: "Keywords not found"}`
* **Simple Call:**
```javascript
    $.ajax({
      url: "/keyword",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```
