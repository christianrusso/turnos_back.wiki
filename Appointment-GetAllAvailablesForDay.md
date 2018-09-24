**Appointment GetAllAvailablesForDay**
----
  Devuelve todos los turnos disponbiles de un dia EN PARTICULAR y doctor dado, y una clinica dada

* **URL**

  Api/Appointment/GetAllAvailablesForDay

*  **URL Params**

   **Required:**
 
   `Authorization= Bearer [token]`


* **Method:**

  `POST`


* **Data Params**

   **Required:**
 
   `Day=[date]` <br />
   `DoctorId=[Integer]` <br />
   `ClinicId=[Integer]` <br />

* **Sample Call:**

```json
{
  "Day": "2018-09-12T03:00:00.000Z",
  "ClinicId": "1",
  "DoctorId": "1"
}
```

* **Success Response:**
  
```json
[
    "2018-09-12T08:00:00",
    "2018-09-12T08:30:00",
    "2018-09-12T09:00:00",
    "2018-09-12T09:30:00",
    "2018-09-12T10:00:00",
    "2018-09-12T10:30:00",
    "2018-09-12T11:00:00",
    "2018-09-12T11:30:00",
    "2018-09-12T12:00:00",
    "2018-09-12T12:30:00",
    "2018-09-12T13:00:00",
    "2018-09-12T13:30:00",
    "2018-09-12T14:00:00",
    "2018-09-12T14:30:00",
    "2018-09-12T15:00:00",
    "2018-09-12T15:30:00",
    "2018-09-12T16:00:00"
]
```
 
