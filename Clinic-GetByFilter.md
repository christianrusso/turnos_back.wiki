**Clinic GetByFilter**
----
  Devuelve todas las clinicas teniendo en cuenta los filtros pasados.

* **URL**

Api/Clinic/GetByFilter

*  **URL Params**

   **Required:**
 
nada


* **Method:**

  `POST`


* **Data Params**

   **Required:**
 
   `Location=latitud, longitud y radio del centro en metros` <br />
   `Cities= array con id de las ciudades` <br />
   `Specialties= array con id de las especialidades` <br />
   `Subspecialties= array con id de las subespecialidades` <br />
   `MedicalInsurances= array con id de las obras sociales` <br />
   `medicalPlans= array con id de los planes de las obras sociales` <br />
   `Score= el puntaje ` <br />
   `ScoreQuantity= cantidad de comentarios/puntajes dados` <br />
   `AvailableAppointmentDate= el dia que tiene turno disponbile` <br />



* **Sample Call:**

```json
{
	"Location": {
		"Latitude": -34.5873598,
		"Longitude": -58.5852697,
		"RadiusInMeters": 100000,
	},
	"Cities": ["Villa Bosch", "Moron"],
	"Specialties": ["Proctologo"],
	"Subspecialties": [],
	"MedicalInsurances": ["Galeno"]
}

{
	"Location": {
	"Latitude": -34.5873598,
	"Longitude": -58.5852697,
	"RadiusInMeters": 100000,
	},
  "Cities": [
    "5",
    "3"
  ],
  "Specialties": [
    "2"
  ],
  "Subspecialties": [
    "5"
  ],
  "MedicalInsurances": [
    "1"
  ],
  "medicalPlans": [],
  "Score": "",
  "ScoreQuantity": "",
  "AvailableAppointmentDate": ""
}
```




* **Sample Result:**

```json
[
  {
    "clinicId": 1,
    "name": "Clinica 1",
    "description": "Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.",
    "city": "Villa Bosch",
    "address": "Jose Maria Bosch 951",
    "latitude": -34.5883457,
    "longitude": -58.5732785,
    "distanceToUser": 0,
    "specialties": [
      "Kinesiologia",
      "Oftalmologia",
      "Farmacología",
      "ONCOLOGIA"
    ],
    "subspecialties": [
      "Subespecialidad 1",
      "Subespecialidad 2",
      "Subespecialidad 3",
      "Subespecialidad 4",
      "Subespecialidad 5",
      "Subespecialidad 6"
    ],
    "medicalInsurances": [
      "OSDE",
      "Galeno",
      "Swiss Medical"
    ],
    "medicalPlans": [
      "OSDE 210",
      "OSDE 310",
      "OSDE 410",
      "Galeno XL",
      "SM 10",
      "SM 20",
      "MEDI A",
      "MEDI B",
      "MEDI C"
    ],
    "score": 3.5,
    "scoreQuantity": 2,
    "logo": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAFoAAAAoBAMAAACMbPD7AAAAG1BMVEXMzMyWlpbFxcWjo6OqqqqxsbGcnJy+vr63t7eN+fR5AAAACXBIWXMAAA7EAAAOxAGVKw4bAAAApElEQVQ4je2QsQrCQBBEJ5fLpt2AHxCJWCc2WkZFsTwx9kcQ0ypK6lR+t3eInWw6q3vVLrwdlgECgcAvVFXqy3dm7GvR1ubczMxnjjnZ7ESbclqmJZK6B54c3x6iHYGsslBdByyYMBft2BwZDLxcvuHIXUuoatu6bEwHFGDK5ewUhf8bJ4t7lhUjf9Nw8J2oduWW0U7Sq9ETX2Tvbaxr0Q4E/s8bo1sUV4qjWrAAAAAASUVORK5CYII=",
    "ratings": [
      {
        "user": "clinica1@asd.com",
        "score": 4,
        "comment": "asda",
        "dateTime": "0001-01-01T00:00:00"
      },
      {
        "user": "clinica1@asd.com",
        "score": 3,
        "comment": "CAPO TOTAL",
        "dateTime": "0001-01-01T00:00:00"
      }
    ],
    "openCloseHours": []
  }
]
```
 
