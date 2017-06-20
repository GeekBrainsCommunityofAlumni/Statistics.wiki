**Update Keyword**
---
* **URL:**
  /keyword
* **Method:**
  PUT
* **URL Params:**
  None
* **Data Params:**
  * **Requred:** `{id: 1, name: "Путину"}`
* **Success Response:**
  * **Code:**  200 <br/>
  * **Content:** `{
        "id": 1,
        "name": "Путину",
        "person": {
            "id": 3,
            "name": "Путин"
        }
    }`
* **Error Response:**
  * **Code:** 404 <br/>
    **Content:** `{errorMessage: "Keyword not found"}`
  * **Code:** 400 <br/>
    **Content:** `{errorMessage: "Bad Request"}`
* **Simple Call:**
```javascript
    var updateKeyword = {id: 1, name: "Путину"};
    $.ajax({
      url: "/keyword",
      type: "put",
      dataType: "json",
      data: updatePerson,
      contentType: "application/json; charset=utf-8",
      success: function (keyword) {
        $("#id").html(keyword.id);
        $("#name").html(keyword.name);
      }
    });
```
