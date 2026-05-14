# GEO Master API Documentation

## Base URL
```
http://localhost:5000/api
```

## Health Check
```
GET /health
```

### Response
```json
{
  "status": "OK",
  "timestamp": "2026-05-14T10:30:00.000Z"
}
```

---

## Users Endpoints

### Get All Users
```
GET /users
```

**Response:**
```json
[
  {
    "id": "123e4567-e89b-12d3-a456-426614174000",
    "name": "John Doe",
    "email": "john@example.com",
    "phone": "+1-555-0001",
    "created_at": "2026-05-14T10:00:00.000Z",
    "updated_at": "2026-05-14T10:00:00.000Z"
  }
]
```

### Get User by ID
```
GET /users/:id
```

### Create User
```
POST /users
```

**Request Body:**
```json
{
  "name": "Jane Doe",
  "email": "jane@example.com",
  "phone": "+1-555-0002"
}
```

**Response:** (201 Created)
```json
{
  "id": "223e4567-e89b-12d3-a456-426614174001",
  "name": "Jane Doe",
  "email": "jane@example.com",
  "phone": "+1-555-0002",
  "created_at": "2026-05-14T10:30:00.000Z",
  "updated_at": "2026-05-14T10:30:00.000Z"
}
```

### Update User
```
PUT /users/:id
```

**Request Body:**
```json
{
  "name": "Jane Smith",
  "phone": "+1-555-0003"
}
```

### Delete User
```
DELETE /users/:id
```

**Response:**
```json
{
  "message": "User deleted successfully"
}
```

---

## Locations Endpoints

### Get All Locations
```
GET /locations
```

**Response:**
```json
[
  {
    "id": "323e4567-e89b-12d3-a456-426614174002",
    "user_id": "123e4567-e89b-12d3-a456-426614174000",
    "name": "Downtown Office",
    "description": "Main office in downtown",
    "latitude": 40.7128,
    "longitude": -74.0060,
    "address": "123 Broadway, New York, NY",
    "geometry": {
      "type": "Point",
      "coordinates": [-74.0060, 40.7128]
    },
    "created_at": "2026-05-14T10:00:00.000Z",
    "updated_at": "2026-05-14T10:00:00.000Z"
  }
]
```

### Get Location by ID
```
GET /locations/:id
```

### Get Nearby Locations
```
GET /locations/nearby/search?lat=40.7128&lng=-74.0060&distance=5000
```

**Query Parameters:**
- `lat` (required): Latitude
- `lng` (required): Longitude
- `distance` (optional): Distance in meters (default: 5000)

**Response:**
```json
[
  {
    "id": "323e4567-e89b-12d3-a456-426614174002",
    "user_id": "123e4567-e89b-12d3-a456-426614174000",
    "name": "Downtown Office",
    "description": "Main office in downtown",
    "latitude": 40.7128,
    "longitude": -74.0060,
    "address": "123 Broadway, New York, NY",
    "distance_meters": 124.56,
    "geometry": {
      "type": "Point",
      "coordinates": [-74.0060, 40.7128]
    },
    "created_at": "2026-05-14T10:00:00.000Z",
    "updated_at": "2026-05-14T10:00:00.000Z"
  }
]
```

### Create Location
```
POST /locations
```

**Request Body:**
```json
{
  "user_id": "123e4567-e89b-12d3-a456-426614174000",
  "name": "New Office",
  "description": "Branch office",
  "latitude": 40.7489,
  "longitude": -73.9680,
  "address": "456 Park Ave, New York, NY"
}
```

**Response:** (201 Created)

### Update Location
```
PUT /locations/:id
```

**Request Body:**
```json
{
  "name": "Updated Office Name",
  "description": "Updated description",
  "latitude": 40.7500,
  "longitude": -73.9800,
  "address": "New Address"
}
```

### Delete Location
```
DELETE /locations/:id
```

**Response:**
```json
{
  "message": "Location deleted successfully"
}
```

---

## Areas Endpoints

### Get All Areas
```
GET /areas
```

**Response:**
```json
[
  {
    "id": "423e4567-e89b-12d3-a456-426614174003",
    "name": "Manhattan District",
    "description": "Manhattan area boundary",
    "geometry": {
      "type": "Polygon",
      "coordinates": [[[-74.0140, 40.7061], [-74.0140, 40.8181], ...]]
    },
    "created_at": "2026-05-14T10:00:00.000Z",
    "updated_at": "2026-05-14T10:00:00.000Z"
  }
]
```

### Get Area by ID
```
GET /areas/:id
```

### Create Area
```
POST /areas
```

**Request Body:**
```json
{
  "name": "Brooklyn District",
  "description": "Brooklyn area boundary",
  "coordinates": [
    [-73.8648, 40.5732],
    [-73.8648, 40.7005],
    [-73.9776, 40.7005],
    [-73.9776, 40.5732],
    [-73.8648, 40.5732]
  ]
}
```

**Note:** Coordinates should be in GeoJSON format (longitude, latitude pairs), and the first and last coordinate should be the same to close the polygon.

**Response:** (201 Created)

### Update Area
```
PUT /areas/:id
```

**Request Body:**
```json
{
  "name": "Updated District Name",
  "description": "Updated description",
  "coordinates": [...]
}
```

### Delete Area
```
DELETE /areas/:id
```

**Response:**
```json
{
  "message": "Area deleted successfully"
}
```

---

## Error Responses

### 400 Bad Request
```json
{
  "error": "Name, latitude, and longitude are required"
}
```

### 404 Not Found
```json
{
  "error": "Location not found"
}
```

### 409 Conflict (Duplicate Email)
```json
{
  "error": "Email already exists"
}
```

### 500 Internal Server Error
```json
{
  "error": "Internal Server Error",
  "status": 500
}
```

---

## Example cURL Requests

### Create a User
```bash
curl -X POST http://localhost:5000/api/users \
  -H "Content-Type: application/json" \
  -d '{
    "name": "John Doe",
    "email": "john@example.com",
    "phone": "+1-555-0001"
  }'
```

### Create a Location
```bash
curl -X POST http://localhost:5000/api/locations \
  -H "Content-Type: application/json" \
  -d '{
    "user_id": "123e4567-e89b-12d3-a456-426614174000",
    "name": "Downtown Office",
    "latitude": 40.7128,
    "longitude": -74.0060,
    "address": "123 Broadway, New York, NY"
  }'
```

### Find Nearby Locations
```bash
curl "http://localhost:5000/api/locations/nearby/search?lat=40.7128&lng=-74.0060&distance=5000"
```

### Create an Area
```bash
curl -X POST http://localhost:5000/api/areas \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Manhattan District",
    "description": "Manhattan area",
    "coordinates": [
      [-74.0140, 40.7061],
      [-74.0140, 40.8181],
      [-73.9042, 40.8181],
      [-73.9042, 40.7061],
      [-74.0140, 40.7061]
    ]
  }'
```

---

## Authentication

Currently, the API has no authentication. In a production environment, you should implement:
- JWT tokens
- API keys
- OAuth2
- Rate limiting

---

## Rate Limiting

No rate limiting is currently implemented. Consider adding rate limiting in production using middleware like `express-rate-limit`.

---

## CORS

CORS is enabled for requests from `http://localhost:3000` (configurable via `CORS_ORIGIN` env variable).

---

## Pagination

Currently, endpoints return all records. Consider implementing pagination for large datasets in the future.

---

For more information, see [SETUP.md](./SETUP.md)
