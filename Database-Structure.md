##### Table of Contents  
* [Redis](#redis)  
  * [How locations/facilities are stored](#redis-loc)
  * [How service codes are stored](#redis-services)
  * [How category codes are stored](#redis-cats)
  * [Searching Redis](#redis-searching)
* [PostGres](#postgres)


<a name="redis" />

## Redis

The following is a description of the redis key structure. This in the process of being changed with the introduction
of a feed id. The feed id will be used to partition the data based on the day the SAMSHA data was loaded. 



### How ids are generated for locations/facilities
| Key | Type | Description |
|-----|------|-------------|
| `treatment:facilities:counter`  | [incr](https://redis.io/commands/incr) | This is incremented every time a location is added |

<a name="redis-loc" />

### How locations/facilities are stored

| Key | Type | Description |
| ----|------| ------------|
|`index:facility_by_service:{service}` | [set](https://redis.io/commands/set) |  Stores facility ids associated with {service} |
|`index:facility_by_category:{category}` | [set](https://redis.io/commands/set) | Stores facility ids associated with {category} |
|`index:facility_by_geo`| [geoset](https://redis.io/commands/geoset)| Stores the facilities by lat,lon |
|`treatment:facilities:{id}`| [hmap](https://redis.io/commands/hmap)| Stores the key/values for the facility. id is a long |

<a name="redis-services" />

### How service codes are stored
| Key | Type | Description |
| ----|------| ------------|
|`treatment:services` | [hset](https://redis.io/commands/hset) | The field name is the `service code` and the value is `json` |

<a name="redis-cats" />

### How category codes are stored
| Key | Type | Description |
| ----|------| ------------|
|`treatment:categories` | [hset](https://redis.io/commands/hset) | The field name is the `category code` and the value is `json` |

<a name="redis-searching" />

### Searching Redis

Each search request to the API will get assigned a unique identifier for the duration of the request.

| Key | Type | Description |
| ----|------| ------------|
|`search:counter` | [incr](https://redis.io/commands/incr) |  Several of the searches rely on zinterstore methods. This is used to provide a uniq id to each request |

The search API allows specifying multiple sets of service code groups via the query params `serviceCodes`, and `matchAny`.

| Param | Description |
| ------|-------------|
| `serviceCodes` | a location must have **ALL** of these service codes |
| `matchAny ` | a location must have **ANY** (at least 1) of these service codes |
