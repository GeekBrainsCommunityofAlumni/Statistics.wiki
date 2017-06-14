**Show all site stat**
---
* **URL:**
  /stat/{site_id}
* **Method:**
  GET
* **URL Params:**
  * **Required:** `site_id=[integer]`
* **Data Params:**
  None
* **Success Response:**
  * **Code:**  200 <br/>
  * **Content:** `{site_id: 1, rank: 100500}`;`{site_id: 2, rank: 10}`
* **Error Response:**
  * **Code:** 404 <br/>
  * **Content:** `{errorMessage: "Statistics not found"}`
* **Simple Call:**
```javascript
    $.ajax({
      url: "/stat/1",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```
