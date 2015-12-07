## Service Dependency
|Method|Path|Description|
|---|---|---|
|POST|cordvtn/service-dependency/{tenantServiceId}|creates service dependencies|
|DELETE|cordvtn/service-dependency/{tenantServiceId}|removes all service dependencies|
|PUT|cordvtn/service-dependency/{tenantServiceId}|updates service dependencies|

_Service ID is identical to Neutron network ID associated with the service._

**POST/PUT Json Request**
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

**Response**

* Normal response codes: 200
* Error response codes: badRequest (400)