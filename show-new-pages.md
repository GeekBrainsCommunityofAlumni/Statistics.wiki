**Show all site stat**
---
* **URL:**
  /stat/{site_id}/{person_id}/{date_from}/{date_to}
* **Method:**
  GET
* **URL Params:**
  * **Required:** `site_id=[integer], person_id=[integer], date_from=[date], date_to=[date]`
* **Data Params:**
  None
* **Success Response:**
  * **Code:**  200 <br/>
  * **Content:** `{site_id: 1, person_id: 1, date_from: 11.11.2011, date_from: 12.12.2012, rank: 100500}`
* **Error Response:**
  * **Code:** 404 <br/>
  * **Content:** `{errorMessage: "Statistics not found"}`
* **Simple Call:**
```javascript
    $.ajax({
      url: "/stat/1/1/20111111/20121212",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```
