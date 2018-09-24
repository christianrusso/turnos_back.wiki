**Data GetSubspecialtiesForSelect**
----
Devuelve TODAS las subespcialidades disponbiles dada una especialidad.

* **URL**

/Api/Data/GetSubspecialtiesForSelect

* **Method:**

  `POST` 
  
*  **URL Params**

  Nada

* **Data Params**


   **Required:**
 
   `Id=[int]`<br />


* **Sample Call:**

```json
{
	"Id": 1
}
```


```json
[
    {
        "id": "1",
        "text": "Subespecialidad 1"
    },
    {
        "id": "2",
        "text": "Subespecialidad 2"
    }
]
```