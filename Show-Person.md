**Show Person**
---
* **URL:**
  /person/{id}
* **Method:**
  GET
* **URL Params:**
  * **Required:** `id=[integer]`
* **Data Params:**
  None
* **Success Response:**
  * **Code:**  200 <br/>
  * **Content:** `{id: 1, name: "Putin", rank: 100500}`
* **Error Response:**
  * **Code:** 404 <br/>
  * **Content:** `{errorMessage: "User not found"}`
* **Simple Call:**
```javascript
    $.ajax({
      url: "/person/1",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```
