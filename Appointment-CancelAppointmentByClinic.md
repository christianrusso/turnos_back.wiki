**Appointment CompleteAppointmentByClinic**
----

  Una clinica cancela un turno

* **URL**

  api/Appointment/CancelAppointmentByClinic

*  **URL Params**

   **Required:**
 
   `Authorization= Bearer [token]`


* **Method:**

  `POST`


* **Data Params**

   **Required:**
 
   `Id=[integer]` (id del apointment) <br />
   `Comment=[string]` (motivo) <br />

* **Sample Call:**

```json
{
	"Id": 18,
	"Comment": "no puedo ir",

}
```
