Open Aid Geocoder
=====================
This tools allow users to attach geographical information to existing aid projects. 
 The project supports 
* hot reloading React components;
* error handling inside component `render()` function;
* error handling for syntax errors 

## Demo
 http://devgateway.github.io/open-aid-geocoder

## Development
####Development Build
  ```
  npm install gulp -G
  npm install 
  gulp 
  ```
####Production build
```
npm install gulp -G
npm install 
gulp build-prod
```
####gh_pages deployment
```
gulp deploy

``` 
Running gulp without target will build the project using web pack development configuration and will start an express web server.
Run gulp build-prod to build a distributable application.
Run gulp deploy to push dist folder into gh_pages branch 

API
=====================
The API provides set of endpoint exposed over HTTP protocol using Javascript Object Notation (JSON).
Each endpoint should follow a standard implementation, please refer to https://github.com/WhiteHouse/api-standards. 

####Project search
Perform project search across the database. 

* URL: /projects 
* HTTP Method: GET,
* Content Type: 'application/json'
* Returns: The total records counts and and an array of projects.
* Query string parameters:
 * f: `String `_Text to search_
 * withloc: `Boolean`, _Specify locations filters, true to filter only projects having locations field false for the opposite logic, keep it empty to disable this filter_
 * sort: `String `_Specify the sort field_
 * order: `Numeric `_1 or -1 to specify an ascending or descending sort respectively._
 * skip: `Numeric `__Specify number of documents to skip._
 * limit: `Numeric `_Specify the maximum number of documents to return_

* e.g:

```
{
  "count":3,
  "projects":[
    {
      "project_id":2390082,
      "title":"BPD Institutional Support Study (Grant)",
      "long_description":"Will be used to finance the entire foreign exchange cost of the study.....",
      "country":{
        "id":110593497,
        "name":"Mozambique",
        "iso3":"MOZ"
      }
    },
    {
      "project_id":2165211,
      "title":"Beira Corridor Health Project",
      "long_description":"The ADF loan will be used to finance 90 per cent of the total cost of the project while the remaining 10 per cent will be provided by the Government of Mozambique.",
      "country":{
        "id":110593497,
        "name":"Mozambique",
        "iso3":"MOZ"
      }
    },
    {
      "project_id":635642,
      "title":"Cashew Rehabilitation Project",
      "long_description":"The objective of the project is to increase the production of raw cashew nuts ...",
      "country":{
        "id":110593497,
        "name":"Mozambique",
        "iso3":"MOZ"
      },
      "locations":[
        {
          "name":"Provincia de Manica",
          "id":112211328,
          "description":"The location is within a first order administrative division (ADM1), such as a province, state or governorate, but the location within the ADM1 is unknown.",
          "activityDescription":"To (a) increase the number and raise the quality of graduates at the undergraduate and graduate levels",
          "country":{
            "ISO2":"MZ",
            "ISO3":"MOZ",
            "name":"Mozambique"
          },
          "admin1":{
            "id":2115,
            "name":"Manica"
          },
          "geometry":{
            "type":"Point",
            "coordinates":[
              33.5,
              -19
            ]
          },
          "featureDesignation":{
            "code":"PPL",
            "name":"populated place"
          },
          "locationClass":{
            "code":"2",
            "name":"Populated Place"
          },
          "exactness":{
            "code":"1",
            "name":"Exact"
          }
        }
      ]
    }
  ]
}
```


####Project details
Return the full project document.

* URL: /project/{id} 
* HTTP Method: GET,
* Content Type: 'application/json'
* Returns: Project Document.
* URL Parameters:
 * id: `Numeric`_Project id_
* e.g:

```
{
  "project_id":635642,
  "title":"Cashew Rehabilitation Project",
  "long_description":"The objective of the project is to increase the production of raw cashew nuts ...",
  "country":{
    "id":110593497,
    "name":"Mozambique",
    "iso3":"MOZ"
  },
  "locations":[
    {
      "name":"Provincia de Manica",
      "id":112211328,
      "description":"The location is within a first order administrative division (ADM1), such as a province, state or governorate, but the location within the ADM1 is unknown.",
      "activityDescription":"To (a) increase the number and raise the quality of graduates at the undergraduate and graduate levels",
      "country":{
        "ISO2":"MZ",
        "ISO3":"MOZ",
        "name":"Mozambique"
      },
      "admin1":{
        "id":2115,
        "name":"Manica"
      },
      "geometry":{
        "type":"Point",
        "coordinates":[
          33.5,
          -19
        ]
      },
      "featureDesignation":{
        "code":"PPL",
        "name":"populated place"
      },
      "locationClass":{
        "code":"2",
        "name":"Populated Place"
      },
      "exactness":{
        "code":"1",
        "name":"Exact"
      }
    }
  ]
}
```