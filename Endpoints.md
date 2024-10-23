"UserManager" service is running on the port 5100.

## [GET] /client/
Returns a list of all registered clients.
```
  {
    "Client": {
      "Id": "380d1a3b-5c27-4d81-bc9d-4dafbba28493",
      "Name": "Slim shady",
      "EmailAddress": "fake_email@mail.com",
      "CategoryId": "72c3f66d-6f3a-4eb0-9288-110a4d4f9e7d",
      "WorkScheduleId": "eb2d2d52-372c-40ce-a6d6-4fb52ee97647"
    },
    "Category": {
      "Id": "72c3f66d-6f3a-4eb0-9288-110a4d4f9e7d",
      "Rol": "Worker"
    },
    "WorkSchedule": {
      "Id": "eb2d2d52-372c-40ce-a6d6-4fb52ee97647",
      "StartTime": "9.00",
      "EndTime": "17.00"
    },
    "Specialties": [
      {
        "Id": "72c3f66d-6f3a-4eb0-9288-110a4d4f9e7d",
        "Name": "Plumber",
        "ClientId": "380d1a3b-5c27-4d81-bc9d-4dafbba28493"
      }
    ]
  },
  {
    "Client": {
      "Id": "4efa2aa3-1129-411e-b484-e325ce00266b",
      "Name": "Slim shady",
      "EmailAddress": "fake_email@mail.com",
      "CategoryId": "d50d5a82-4802-46ad-a28b-1dd337d91732",
      "WorkScheduleId": "7bd8d7ef-e943-4751-b5e0-8e6dca04b281"
    },
    "Category": {
      "Id": "d50d5a82-4802-46ad-a28b-1dd337d91732",
      "Rol": "Worker"
    },
    "WorkSchedule": {
      "Id": "7bd8d7ef-e943-4751-b5e0-8e6dca04b281",
      "StartTime": "9.00",
      "EndTime": "17.00"
    },
    "Specialties": [
      {
        "Id": "d50d5a82-4802-46ad-a28b-1dd337d91732",
        "Name": "Plumber",
        "ClientId": "4efa2aa3-1129-411e-b484-e325ce00266b"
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
      "Id": "5ea07338-7d77-4268-bc9a-a49fbdf4c1b1",
      "Name": "Slim shady",
      "EmailAddress": "fake_email@mail.com",
      "CategoryId": "4a1af08b-a16a-48c4-a01c-c3a53299df26",
      "WorkScheduleId": "e190de01-3e51-4cf9-b622-ef6c7e5f8c7b"
    },
    "Category": {
      "Id": "4a1af08b-a16a-48c4-a01c-c3a53299df26",
      "Rol": "Worker"
    },
    "WorkSchedule": {
      "Id": "e190de01-3e51-4cf9-b622-ef6c7e5f8c7b",
      "StartTime": "9.00",
      "EndTime": "17.00"
    },
    "Specialties": [
      {
        "Id": "4a1af08b-a16a-48c4-a01c-c3a53299df26",
        "Name": "Plumber",
        "ClientId": "5ea07338-7d77-4268-bc9a-a49fbdf4c1b1"
      }
    ]
  },
``` 