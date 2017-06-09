**Delete Person**
---
* **URL:**
  /person/{id}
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
  * **Content:** `{errorMessage: "User not found"}`
* **Simple Call:**
```javascript
    var personToDelete = {id=3};
    var url = "/person/"+personToDelete.id;
    $.ajax({
      url: url,
      type: "delete",
      success: function () {
        alert("Deleted!");
      }
    });
```
