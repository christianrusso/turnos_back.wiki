**Appointment GetWeek**
----
   Devuelve toda la informacion para llenar la vista del calendario de turnos

* **URL**

  Api/Appointment/GetWeek

*  **URL Params**

   **Required:**
 
   `Authorization= Bearer [token]`


* **Method:**

  `POST`


* **Data Params**

   **Required:**
 
   `Day=[date]` <br />
   `DoctorId=[Integer]` <br />

* **Sample Call:**

```json
{
	"StartDate": "2018-06-20",
	"EndDate": "2018-06-27"
}
```

* **Success Response:**
  
```json
[
    {
        "day": "2018-08-24T00:00:00",
        "hours": [
            {
                "hour": "2018-08-24T07:00:00",
                "totalAppointments": 0,
                "appointmentsPerSpecialty": []
            },
            {
                "hour": "2018-08-24T08:00:00",
                "totalAppointments": 0,
                "appointmentsPerSpecialty": []
            },
            {
                "hour": "2018-08-24T09:00:00",
                "totalAppointments": 0,
                "appointmentsPerSpecialty": []
            },
            {
                "hour": "2018-08-24T10:00:00",
                "totalAppointments": 0,
                "appointmentsPerSpecialty": []
            },
            {
                "hour": "2018-08-24T11:00:00",
                "totalAppointments": 0,
                "appointmentsPerSpecialty": []
            },
            {
                "hour": "2018-08-24T12:00:00",
                "totalAppointments": 0,
                "appointmentsPerSpecialty": []
            },
            {
                "hour": "2018-08-24T13:00:00",
                "totalAppointments": 0,
                "appointmentsPerSpecialty": []
            },
            {
                "hour": "2018-08-24T14:00:00",
                "totalAppointments": 0,
                "appointmentsPerSpecialty": []
            },
            {
                "hour": "2018-08-24T15:00:00",
                "totalAppointments": 0,
                "appointmentsPerSpecialty": []
            },
            {
                "hour": "2018-08-24T16:00:00",
                "totalAppointments": 0,
                "appointmentsPerSpecialty": []
            },
            {
                "hour": "2018-08-24T17:00:00",
                "totalAppointments": 0,
                "appointmentsPerSpecialty": []
            },
            {
                "hour": "2018-08-24T18:00:00",
                "totalAppointments": 0,
                "appointmentsPerSpecialty": []
            },
            {
                "hour": "2018-08-24T19:00:00",
                "totalAppointments": 0,
                "appointmentsPerSpecialty": []
            },
            {
                "hour": "2018-08-24T20:00:00",
                "totalAppointments": 0,
                "appointmentsPerSpecialty": []
            },
            {
                "hour": "2018-08-24T21:00:00",
                "totalAppointments": 0,
                "appointmentsPerSpecialty": []
            },
            {
                "hour": "2018-08-24T22:00:00",
                "totalAppointments": 0,
                "appointmentsPerSpecialty": []
            },
            {
                "hour": "2018-08-24T23:00:00",
                "totalAppointments": 0,
                "appointmentsPerSpecialty": []
            }
        ]
    },
    {
        "day": "2018-08-25T00:00:00",
        "hours": [
            {
                "hour": "2018-08-25T07:00:00",
                "totalAppointments": 0,
                "appointmentsPerSpecialty": []
            },
            {
                "hour": "2018-08-25T08:00:00",
                "totalAppointments": 3,
                "appointmentsPerSpecialty": [
                    {
                        "specialtyId": 1,
                        "specialtyDescription": "Kinesiologia",
                        "appointments": 2
                    },
                    {
                        "specialtyId": 2,
                        "specialtyDescription": "Oftalmologia",
                        "appointments": 1
                    }
                ]
            },
            {
                "hour": "2018-08-25T09:00:00",
                "totalAppointments": 2,
                "appointmentsPerSpecialty": [
                    {
                        "specialtyId": 1,
                        "specialtyDescription": "Kinesiologia",
                        "appointments": 1
                    },
                    {
                        "specialtyId": 2,
                        "specialtyDescription": "Oftalmologia",
                        "appointments": 1
                    }
                ]
            },
            {
                "hour": "2018-08-25T10:00:00",
                "totalAppointments": 1,
                "appointmentsPerSpecialty": [
                    {
                        "specialtyId": 2,
                        "specialtyDescription": "Oftalmologia",
                        "appointments": 1
                    }
                ]
            },
            {
                "hour": "2018-08-25T11:00:00",
                "totalAppointments": 0,
                "appointmentsPerSpecialty": []
            },
            {
                "hour": "2018-08-25T12:00:00",
                "totalAppointments": 1,
                "appointmentsPerSpecialty": [
                    {
                        "specialtyId": 2,
                        "specialtyDescription": "Oftalmologia",
                        "appointments": 1
                    }
                ]
            },
            {
                "hour": "2018-08-25T13:00:00",
                "totalAppointments": 0,
                "appointmentsPerSpecialty": []
            },
            {
                "hour": "2018-08-25T14:00:00",
                "totalAppointments": 1,
                "appointmentsPerSpecialty": [
                    {
                        "specialtyId": 1,
                        "specialtyDescription": "Kinesiologia",
                        "appointments": 1
                    }
                ]
            },
            {
                "hour": "2018-08-25T15:00:00",
                "totalAppointments": 2,
                "appointmentsPerSpecialty": [
                    {
                        "specialtyId": 1,
                        "specialtyDescription": "Kinesiologia",
                        "appointments": 1
                    },
                    {
                        "specialtyId": 2,
                        "specialtyDescription": "Oftalmologia",
                        "appointments": 1
                    }
                ]
            },
            {
                "hour": "2018-08-25T16:00:00",
                "totalAppointments": 0,
                "appointmentsPerSpecialty": []
            },
            {
                "hour": "2018-08-25T17:00:00",
                "totalAppointments": 0,
                "appointmentsPerSpecialty": []
            },
            {
                "hour": "2018-08-25T18:00:00",
                "totalAppointments": 0,
                "appointmentsPerSpecialty": []
            },
            {
                "hour": "2018-08-25T19:00:00",
                "totalAppointments": 0,
                "appointmentsPerSpecialty": []
            },
            {
                "hour": "2018-08-25T20:00:00",
                "totalAppointments": 0,
                "appointmentsPerSpecialty": []
            },
            {
                "hour": "2018-08-25T21:00:00",
                "totalAppointments": 0,
                "appointmentsPerSpecialty": []
            },
            {
                "hour": "2018-08-25T22:00:00",
                "totalAppointments": 0,
                "appointmentsPerSpecialty": []
            },
            {
                "hour": "2018-08-25T23:00:00",
                "totalAppointments": 0,
                "appointmentsPerSpecialty": []
            }
        ]
    },
    {
        "day": "2018-08-26T00:00:00",
        "hours": [
            {
                "hour": "2018-08-26T07:00:00",
                "totalAppointments": 0,
                "appointmentsPerSpecialty": []
            },
            {
                "hour": "2018-08-26T08:00:00",
                "totalAppointments": 0,
                "appointmentsPerSpecialty": []
            },
            {
                "hour": "2018-08-26T09:00:00",
                "totalAppointments": 0,
                "appointmentsPerSpecialty": []
            },
            {
                "hour": "2018-08-26T10:00:00",
                "totalAppointments": 0,
                "appointmentsPerSpecialty": []
            },
            {
                "hour": "2018-08-26T11:00:00",
                "totalAppointments": 0,
                "appointmentsPerSpecialty": []
            },
            {
                "hour": "2018-08-26T12:00:00",
                "totalAppointments": 0,
                "appointmentsPerSpecialty": []
            },
            {
                "hour": "2018-08-26T13:00:00",
                "totalAppointments": 0,
                "appointmentsPerSpecialty": []
            },
            {
                "hour": "2018-08-26T14:00:00",
                "totalAppointments": 0,
                "appointmentsPerSpecialty": []
            },
            {
                "hour": "2018-08-26T15:00:00",
                "totalAppointments": 0,
                "appointmentsPerSpecialty": []
            },
            {
                "hour": "2018-08-26T16:00:00",
                "totalAppointments": 0,
                "appointmentsPerSpecialty": []
            },
            {
                "hour": "2018-08-26T17:00:00",
                "totalAppointments": 0,
                "appointmentsPerSpecialty": []
            },
            {
                "hour": "2018-08-26T18:00:00",
                "totalAppointments": 0,
                "appointmentsPerSpecialty": []
            },
            {
                "hour": "2018-08-26T19:00:00",
                "totalAppointments": 0,
                "appointmentsPerSpecialty": []
            },
            {
                "hour": "2018-08-26T20:00:00",
                "totalAppointments": 0,
                "appointmentsPerSpecialty": []
            },
            {
                "hour": "2018-08-26T21:00:00",
                "totalAppointments": 0,
                "appointmentsPerSpecialty": []
            },
            {
                "hour": "2018-08-26T22:00:00",
                "totalAppointments": 0,
                "appointmentsPerSpecialty": []
            },
            {
                "hour": "2018-08-26T23:00:00",
                "totalAppointments": 0,
                "appointmentsPerSpecialty": []
            }
        ]
    }
]
```
 
