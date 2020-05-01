## General

### Home
Home configuration is imported by making a GET request to the rekommend-api endpoint.
```
curl {endpoint}/config/general
```

#### Features
* Configure primary colour of theme
* Configure title of the application
* Configure homepage content

### Positive outcome
Positive outcome is imported by making a GET request to the rekommend-api endpoint.
```
curl {endpoint}/config/positive-outcome
```

#### Features
* Configure positive outcome content

## Journeys

Journeys are imported for configuration by making a GET request to the rekommend-api endpoint.
```
curl {endpoint}/journeys/
```

A journey is administrated by making a POST, PUT, DELETE requests to the rekommend-api endpoint.
```
curl {endpoint}/journeys/{journey-id}
```

### Features
* Create new journey
* Select/Load an existing journey
* Validate a journey
* Update a journey
* Delete a journey

## Resources

Resources are imported for configuration by making a GET request to the rekommend-api endpoint.
```
curl {endpoint}/resources/
```

A resource is administrated by making a POST, PUT, DELETE requests to the rekommend-api endpoint.
```
curl {endpoint}/resources/{resource-id}
```

### Features
* Create new resource
* Select/Load an existing resource
* Validate a resource
* Update a resource
* Delete a resource