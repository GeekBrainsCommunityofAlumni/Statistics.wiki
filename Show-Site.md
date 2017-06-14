**Show Site**
---
* **URL:**
  /site/{id}
* **Method:**
  GET
* **URL Params:**
  * **Required:** `id=[integer]`
* **Data Params:**
  None
* **Success Response:**
  * **Code:**  200 <br/>
  * **Content:** `{id: 1, name: "lenta.ru"}`
* **Error Response:**
  * **Code:** 404 <br/>
  * **Content:** `{errorMessage: "Site not found"}`
* **Simple Call:**
```javascript
    $.ajax({
      url: "/site/1",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```
