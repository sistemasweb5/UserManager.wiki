"UserManager" service is running on the port 5100.

## [GET] /client/
Returns a list of all registered clients.
```
      "Rol": "Worker"
    },
    "WorkSchedule": {
      "Id": "25d66a97-60cf-4767-ad9c-d183d96d6914",
      "StartTime": "9.00",
      "EndTime": "17.00"
    },
    "Specialties": []
  },
  {
    "Client": {
      "Id": "f76ddc01-1613-4082-845c-a5a7ba127519",
      "Name": "Slim shady",
      "EmailAddress": "fake_email@mail.com",
      "CategoryId": "85e01f87-843c-4bd1-bd20-32f96c0e42e7",
      "WorkScheduleId": "c9b1bfab-d6ed-421b-98cd-a46db238a987"
    },
    "Category": {
      "Id": "85e01f87-843c-4bd1-bd20-32f96c0e42e7",
      "Rol": "Worker"
    },
    "WorkSchedule": {
      "Id": "c9b1bfab-d6ed-421b-98cd-a46db238a987",
      "StartTime": "9.00",
      "EndTime": "17.00"
    },
    "Specialties": [
      {
        "Id": "85e01f87-843c-4bd1-bd20-32f96c0e42e7",
        "Name": "Plumber",
        "ClientId": "f76ddc01-1613-4082-845c-a5a7ba127519"
      }
    ]
  }
]
```

## [GET] /client/{id}
Returns a client that matches with the ID
```
{
    "Client": {
      "Id": "f76ddc01-1613-4082-845c-a5a7ba127519",
      "Name": "Slim shady",
      "EmailAddress": "fake_email@mail.com",
      "CategoryId": "85e01f87-843c-4bd1-bd20-32f96c0e42e7",
      "WorkScheduleId": "c9b1bfab-d6ed-421b-98cd-a46db238a987"
    },
    "Category": {
      "Id": "85e01f87-843c-4bd1-bd20-32f96c0e42e7",
      "Rol": "Worker"
    },
    "WorkSchedule": {
      "Id": "c9b1bfab-d6ed-421b-98cd-a46db238a987",
      "StartTime": "9.00",
      "EndTime": "17.00"
    },
    "Specialties": [
      {
        "Id": "85e01f87-843c-4bd1-bd20-32f96c0e42e7",
        "Name": "Plumber",
        "ClientId": "f76ddc01-1613-4082-845c-a5a7ba127519"
      }
    ]
  }
}
``` 