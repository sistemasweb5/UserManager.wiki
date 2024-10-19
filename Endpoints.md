"UserManager" service is running on the port 5100.

## [GET] /client/
Returns a list of all registered clients.
```
[
  {
    "Id": "1e3b5ecf-1c7f-4a8e-9a25-abc123abc123",
    "Name": "John Doe",
    "EmailAddress": "johndoe@example.com",
    "CategoryId": "b1a1c1a1-1111-1111-1111-111111111111"
  },
  {
    "Id": "4f64f4e5-8d79-456b-a5d4-657b8b8f9007",
    "Name": "John Doe",
    "EmailAddress": "johndoe@example.com",
    "CategoryId": "b1a1c1a1-1111-1111-1111-111111111111"
  },
  {
    "Id": "f2408988-f370-45ad-a120-453eb9e258fd",
    "Name": "John Doe",
    "EmailAddress": "johndoe@example.com",
    "CategoryId": "b1a1c1a1-1111-1111-1111-111111111111"
  }
]
```

## [GET] /client/{id}
Returns a client that matches with the ID
```
  {
    "Id": "f2408988-f370-45ad-a120-453eb9e258fd",
    "Name": "John Doe",
    "EmailAddress": "johndoe@example.com",
    "CategoryId": "b1a1c1a1-1111-1111-1111-111111111111"
  }
``` 