**Add Keyword**
---
* **URL:**
  /keyword/{personId}
* **Method:**
  POST
* **URL Params:**
  * **Requred:** personId=[integer]
* **Data Params:**
  * **Requred:** `{name: "Путина"}`
* **Success Response:**
  * **Code:**  200 <br/>
  * **Content:** `{
        "id": 2,
        "name": "Путина",
        "person": {
            "id": 3,
            "name": "Путин"
        }
    }`
* **Error Response:**
  * **Code:** 400 <br/>
  * **Content:** `{errorMessage: "Bad Request"}`
  * **Code:** 404 <br/>
  * **Content:** `{errorMessage: "Person not found"}`
  * **Code:** 409 <br/>
  * **Content:** `{errorMessage: "Keyword already exists"}`
* **Simple Call:**
```javascript
    var newKeyword = {personId: 1, name: "Путина"};
    $.ajax({
      url: "/keyword",
      type: "post",
      dataType: "json",
      data: newPerson,
      contentType: "application/json; charset=utf-8",
      success: function (person) {
        $("#id").html(keyword.id);
        $("#name").html(keyword.name);
      }
    });
```