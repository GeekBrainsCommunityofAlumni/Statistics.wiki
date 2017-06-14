**Add Keyword**
---
* **URL:**
  /keyword
* **Method:**
  POST
* **URL Params:**
  None
* **Data Params:**
  * **Requred:** `{name: "Путину"}`
* **Success Response:**
  * **Code:**  200 <br/>
  * **Content:** `{id: 3, person_id: 1, name: "Путиного"}`
* **Error Response:**
  * **Code:** 400 <br/>
  * **Content:** `{errorMessage: "Bad Request"}`
  * **Code:** 409 <br/>
  * **Content:** `{errorMessage: "Keyword already exists"}`
* **Simple Call:**
```javascript
    var newPerson = {name: "Путиного"};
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