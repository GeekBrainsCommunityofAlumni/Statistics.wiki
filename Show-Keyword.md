**Show keyword**
---
* **URL:**
  /keyword/{id}
* **Method:**
  GET
* **URL Params:**
  * **Required:** `id=[integer]`
* **Data Params:**
  None
* **Success Response:**
  * **Code:**  200 <br/>
  * **Content:** `{id: 1, person_id: 1, keyword: "Путину"}`
* **Error Response:**
  * **Code:** 404 <br/>
  * **Content:** `{errorMessage: "Keyword not found"}`
* **Simple Call:**
```javascript
    $.ajax({
      url: "/keyword/1",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```
