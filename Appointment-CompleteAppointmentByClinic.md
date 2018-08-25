**Appointment CompleteAppointmentByClinic**
----

  Una clinica completa un turno. Se envian emails.

* **URL**

  api/Appointment/CompleteAppointmentByClinic

*  **URL Params**

   **Required:**
 
   `Authorization= Bearer [token]`


* **Method:**

  `POST`


* **Data Params**

   **Required:**
 
   `Id=[integer]` (id del apointment) <br />

* **Sample Call:**

```json
{
	"Id": 18
}
```
