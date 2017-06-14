**Delete Site**
---
* **URL:**
  /site/{id}
* **Method:**
  DELETE
* **URL Params:**
  * **Requred:** `id=[integer]`
* **Data Params:**
  None
* **Success Response:**
  * **Code:**  200 <br/>
* **Error Response:**
  * **Code:** 404 <br/>
  * **Content:** `{errorMessage: "Site not found"}`
* **Simple Call:**
```javascript
    var personToDelete = {id:3};
    var url = "/site/"+siteToDelete.id;
    $.ajax({
      url: url,
      type: "delete",
      success: function () {
        alert("Deleted!");
      }
    });
```
