## Service Dependency
|Method|Path|Description|
|---|---|---|
|POST|cordvtn/service-dependency|creates service dependency|
|DELETE|cordvtn/service-dependency/{tenantServiceId}|removes service dependency|

**POST Json Request**
```json
{
    "service_dependency": {
        "tenant_service": {
            "id": 1,
            "network_id": "4e8e5957-649f-477b-9e5b-f1f75b21c03c"
        },
        "provider_service": {
            "id": 2,
            "network_id": "8bab8453-1bc9-45af-8c70-f83aa9b50453"
        }
    }
}
```