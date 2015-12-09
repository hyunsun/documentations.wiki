## Service Dependency
|Method|Path|Description|
|---|---|---|
|POST|cordvtn/service-dependency/{serviceId}|creates service dependencies|
|DELETE|cordvtn/service-dependency/{serviceId}|removes service dependencies|
|PUT|cordvtn/service-dependency/{serviceId}|updates service dependencies|

_Service ID is identical to Neutron network ID associated with the service._

**POST Json Request**
```json
{
    "service_dependency": {
        "provider_services": [
            "8bab8453-1bc9-45af-8c70-f83aa9b50453",
            "4e8e5957-649f-477b-9e5b-f1f75b21c03c"
        ]
    }
}
``` 

**PUT Json Request**
```json
{
    "service_dependency": {
        "old_provider_services": [
            "8bab8453-1bc9-45af-8c70-f83aa9b50453",
            "4e8e5957-649f-477b-9e5b-f1f75b21c03c"
        ],
        "new_provider_services": [
            "8bab8453-1bc9-45af-8c70-f83aa9b50453"
        ]
    }
}
``` 
**Response**

* Normal response codes: 200
* Error response codes: badRequest (400)