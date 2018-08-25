**Appointment CompleteAppointment**
----

  Un usuario completa un turno 

* **URL**

  api/Appointment/CompleteAppointment

*  **URL Params**

   **Required:**
 
   `Authorization= Bearer [token]`


* **Method:**

  `POST`


* **Data Params**

   **Required:**
 
   `Id=[integer]` (id del apointment) <br />
   `Score=[Integer]` <br />
   `Comment=[string]` <br />

* **Sample Call:**

```json
{
	"Id": 18,
	"Score": 8,
	"Comment": "CAPO"
}
```
