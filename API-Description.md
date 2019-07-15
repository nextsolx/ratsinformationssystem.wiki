## Routes
### Meetings 
  
| Method | URL | Description |
|---|---|---|
| GET | /api/meetings/ | Get all meetings

| Parameter | Rules |
|---|---|
| page | optional, integer
| from | optional, ISO6801/W3C Date String

<details><summary>Response</summary>
    
```    
data: 
  {
    {
      "id": "281",
      "title": "4. Sitzung des Finanzausschusses",
      "dateFrom": "2019-03-05T19:00:00+01:00",
      "dateTill": "2019-03-05T19:00:00+01:00",
      "agendaCount": 7,
      "peopleCount": 12,
      "fileCount": 0,
      "location": {
        "room": "Rathaus der Beispielstadt, Ratssaal",
        "StreetAddress": "Ratshausplatz 1",
        "postalCode": "12345",
        "city": "Beispielstadt",
        "district": "Beispieldistrikt",
        "description": "Rathaus der Beispielstadt, Ratshausplatz 1, 12345 Beispielstadt"
      }
    }
  },
links:
  {
    "first": "/?page=1",
    "last": "/?page=17",
    "prev": null,
    "next": "/?page=2"
  },
meta": 
  {
    "current_page": 1,
    "from": 1,
    "last_page": 17,
    "path": "/",
    "per_page": 100,
    "to": 100,
    "total": 1685
  }

```
</details>

***

### Single Meeting 
  
| Method | URL | Description |
|---|---|---|
| GET | /meeting/{id} | Returns a specific meeting by id.

| Parameter | Rules |
|---|---|
| id | required