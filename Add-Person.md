**Add Person**
---
* **URL:**
  /person
* **Method:**
  POST
* **URL Params:**
  None
* **Data Params:**
  * **Requred:** `{name: "Navalniy"}`
* **Success Response:**
  * **Code:**  200 <br/>
  * **Content:** `{id: 3, name: "Navalniy", rank: 0}`
* **Error Response:**
  * **Code:** 400 <br/>
  * **Content:** `{errorMessage: "Bad Request"}`
  * **Code:** 409 <br/>
  * **Content:** `{errorMessage: "Person already exists"}`
* **Simple Call:**
```javascript
    var newPerson = {name: "Navalniy"};
    $.ajax({
      url: "/person",
      type: "post",
      dataType: "json",
      data: newPerson,
      contentType: "application/json; charset=utf-8",
      success: function (person) {
        $("#id").html(person.id);
        $("#name").html(person.name);
        $("#rank").html(person.rank);
      }
    });
```
