**Add Site**
---
* **URL:**
  /site
* **Method:**
  POST
* **URL Params:**
  None
* **Data Params:**
  * **Requred:** `{name: "slon.ru"}`
* **Success Response:**
  * **Code:**  200 <br/>
  * **Content:** `{id: 3, name: "slon.ru"}`
* **Error Response:**
  * **Code:** 400 <br/>
  * **Content:** `{errorMessage: "Bad Request"}`
  * **Code:** 409 <br/>
  * **Content:** `{errorMessage: "Site already exists"}`
* **Simple Call:**
```javascript
    var newPerson = {name: "slon.ru"};
    $.ajax({
      url: "/site",
      type: "post",
      dataType: "json",
      data: newSite,
      contentType: "application/json; charset=utf-8",
      success: function (site) {
        $("#id").html(site.id);
        $("#name").html(site.name);
      }
    });
```
