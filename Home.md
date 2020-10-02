# Welcome to the webee-api-cloud wiki!

Requirements:

* Configure Google App Engine with Maven in Eclipse Environment
* Configure Jetty Web app for local testing
* Configure OAUTH permissions from IAM
* Configure Firestore from Firebase console


## 1. Retrieve Device information

**Request**
`GET http://localhost:8080/devices/info?mac=00-14-22-01-23-42`

**Response**
`{`
   `"code": "0",`
   `"data": {"Timestamp": "Thu Oct 01 12:23:19 ART 2020"},`
   `"description": "Success"`
`}`

## 2. The device is not registered

**Request**
`GET http://localhost:8080/devices/info?mac=00-14-22-01-23-44`

**Response**
`{`
   `"code": "3001",`
   `"description": "The device does not exist"`
`}`

## 3. Register a new device
**Request**
`POST http://localhost:8080/devices/register?mac=00-14-22-01-23-49`

**Response**
`{`
   `"code": "0",`
   `"description": "Success"`
`}`

## 4. Deregister device
**Request**
`POST http://localhost:8080/devices/deregister?mac=00-14-22-01-23-49`

**Response**
`{`
   `"code": "0",`
   `"description": "Success"`
`}`

## 5. List devices
**Request**
`GET http://localhost:8080/devices/list`

**Response**
`{`
   `"code": "0",`
   `"devices":    [`
            `{`
         `"MacAddress": "00-14-22-01-23-41",`
         `"Timestamp": "Thu Oct 01 12:23:15 ART 2020"`
      `},`
            `{`
         `"MacAddress": "00-14-22-01-23-41",`
         `"Timestamp": "Thu Oct 01 12:23:15 ART 2020"`
      `},`
            `{`
         `"MacAddress": "00-14-22-01-23-41",`
         `"Timestamp": "Thu Oct 01 12:23:15 ART 2020"`
      `},`
            `{`
         `"MacAddress": "00-14-22-01-23-41",`
         `"Timestamp": "Thu Oct 01 12:23:15 ART 2020"`
      `},`
            `{`
         `"MacAddress": "00-14-22-01-23-41",`
         `"Timestamp": "Thu Oct 01 12:23:15 ART 2020"`
      `}`
   `],`
   `"description": "Success"`
`}`

