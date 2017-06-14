**Show Sites**
---
* **URL:**
  /site
* **Method:**
  GET
* **URL Params:**
  None
* **Data Params:**
  None
* **Success Response:**
  * **Code:**  200 <br/>
  * **Content:** `[{id: 1, name: "lenta.ru"}, {id: 2, name: "meduza.io"}]`
* **Error Response:**
  * **Code:** 400 <br/>
  * **Content:** `{errorMessage: "Bad Request"}`
  * **Code:** 404 <br/>
  * **Content:** `{errorMessage: "Sites not found"}`
* **Simple Call:**
```javascript
    $.ajax({
      url: "/site",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```
