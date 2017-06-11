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
  * **Content:** `[{id: 1, name: "lenta.ru"}, {id=2, name="meduza.io"}]`
* **Error Response:**
  Coming soon!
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
