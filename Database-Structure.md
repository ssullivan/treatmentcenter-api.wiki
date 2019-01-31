##### Table of Contents  
[Redis](#redis)  
[PostGres](#postgres)

<a name="redis" />

## Redis

The following is a description of the redis key structure.
### How ids are generated for locations/facilities
| Key | Type | Description |
|-----|------|-------------|
| `treatment:facilities:counter`  | [incr](https://redis.io/commands/incr) | This is incremented every time a location is added |

### How locations/facilities are stored

| Key | Type | Description |
| ----|------| ------------|
|`index:facility_by_service:{service}` | [set](https://redis.io/commands/set) |  Stores facility ids associated with {service} |
|`index:facility_by_category:{category}` | [set](https://redis.io/commands/set) | Stores facility ids associated with {category} |
|`index:facility_by_geo`| [geoset](https://redis.io/commands/geoset)| Stores the facilities by lat,lon |
|`treatment:facilities:{id}`| [hmap](https://redis.io/commands/hmap)| Stores the key/values for the facility. id is a long |

### How service codes are stored
| Key | Type | Description |
| ----|------| ------------|
|`treatment:services` | [hset](https://redis.io/commands/hset) | The field name is the `service code` and the value is `json` |

### How category codes are stored
| Key | Type | Description |
| ----|------| ------------|
|`treatment:categories` | [hset](https://redis.io/commands/hset) | The field name is the `category code` and the value is `json` |

### Searching Redis

Each search request to the API will get assigned a unique identifier for the duration of the request.

| Key | Type | Description |
| ----|------| ------------|
|`search:counter` | [incr](https://redis.io/commands/incr) |  Several of the searches rely on zinterstore methods. This is used to provide a uniq id to each request |
