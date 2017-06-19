**Show new pages one date**
---
* **URL:**
  /stat/{site_id}/{person_id}/{date}
* **Method:**
  GET
* **URL Params:**
  * **Required:** `site_id=[integer], person_id=[integer], date=[data]`
* **Data Params:**
  None
* **Success Response:**
  * **Code:**  200 <br/>
  * **Content:** `[
    {
        "id": {
            "personid": 1,
            "pageid": 1
        },
        "rank": 10,
        "page": {
            "id": 1,
            "founddatetime": "2017-06-15",
            "lastscandate": null,
            "url": "http://lenta.ru/news/putin",
            "site": {
                "id": 1,
                "name": "lenta.ru"
            }
        },
        "person": {
            "id": 1,
            "name": "Putin"
        }
    }
]`
* **Error Response:**
  * **Code:** 404 <br/>
  * **Content:** `{errorMessage: "Statistics not found"}`
* **Simple Call:**
```javascript
    $.ajax({
      url: "/stat/1/1/2017-06-15/",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```
