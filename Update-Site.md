**Update Site**
---
* **URL:**
  /site
* **Method:**
  PUT
* **URL Params:**
  None
* **Data Params:**
  * **Required:** `{id: 3, name: "slon.ru"}`
* **Success Response:**
  * **Code:**  200 <br/>
  * **Content:** `{id: 3, name: "slon.ru"}`
* **Error Response:**
  * **Code:** 404 <br/>
    **Content:** `{errorMessage: "Site not found"}`
  * **Code:** 400 <br/>
    **Content:** `{errorMessage: "Bad Request"}`
* **Simple Call:**
```javascript
    var updatePerson = {id: 3, name: "slon.ru"};
    $.ajax({
      url: "/site",
      type: "put",
      dataType: "json",
      data: updatePerson,
      contentType: "application/json; charset=utf-8",
      success: function (person) {
        $("#id").html(site.id);
        $("#name").html(site.name);
      }
    });
```
