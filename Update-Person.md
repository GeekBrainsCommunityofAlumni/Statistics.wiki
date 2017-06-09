**Update Person**
---
* **URL:**
  /person
* **Method:**
  PUT
* **URL Params:**
  * **Required:** `id=[integer]`
* **Data Params:**
  * **Required:** `{id: 3, name: "Vasya"}`
* **Success Response:**
  * **Code:**  200 <br/>
  * **Content:** `{id: 3, name: "Vasya", rank: 0}`
* **Error Response:**
  * **Code:** 404 <br/>
    **Content:** `{errorMessage: "User not found"}`
  * **Code:** 400 <br/>
    **Content:** `{errorMessage: "Bad Request"}`
* **Simple Call:**
```javascript
    var updatePerson = {id: 3, name: "Vasya"};
    var url = "/person/"+updatePerson.id;
    $.ajax({
      url: url,
      type: "put",
      dataType: "json",
      data: updatePerson,
      contentType: "application/json; charset=utf-8",
      success: function (person) {
        $("#id").html(person.id);
        $("#name").html(person.name);
        $("#rank").html(person.rank);
      }
    });
```
