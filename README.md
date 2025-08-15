# 🚀 Mock Server

A lightweight, zero-configuration REST API mock server built with JSON Server. Perfect for frontend development, prototyping, and testing.

## 📋 Table of Contents

-   [Features](#-features)
-   [Quick Start](#-quick-start)
-   [API Routes](#-api-routes)
-   [Query Parameters](#-query-parameters)
-   [Usage Examples](#-usage-examples)
-   [Static Files](#-static-files)
-   [Development](#-development)

## ✨ Features

-   🔥 **Zero configuration** - Get a REST API running in seconds
-   📊 **Full CRUD operations** - Create, Read, Update, Delete
-   🔍 **Advanced filtering** - Sort, paginate, and filter data
-   🎯 **Query support** - Range queries, nested fields, and more
-   📁 **Static file serving** - Serve additional static assets
-   🔗 **Relationship embedding** - Link related resources

## 🚀 Quick Start

### Installation

```bash
# Clone the repository
git clone <repository-url>
cd mock-server

# Install dependencies
npm install
# or
bun install

# Start the server
npx json-server db.json
```

The server will start at `http://localhost:3000`

### Sample Data Structure

```json
{
	"posts": [
		{ "id": "1", "title": "a title", "views": 100 },
		{ "id": "2", "title": "another title", "views": 200 }
	],
	"comments": [
		{ "id": "1", "text": "a comment about post 1", "postId": "1" },
		{ "id": "2", "text": "another comment about post 1", "postId": "1" }
	],
	"profile": {
		"name": "typicode"
	}
}
```

## 🛠 API Routes

Based on the `db.json` structure, the following REST endpoints are automatically generated:

### Posts Resource

```http
GET    /posts           # Get all posts
GET    /posts/:id       # Get a specific post
POST   /posts           # Create a new post
PUT    /posts/:id       # Update a post (replace)
PATCH  /posts/:id       # Update a post (partial)
DELETE /posts/:id       # Delete a post
```

### Comments Resource

```http
GET    /comments        # Get all comments
GET    /comments/:id    # Get a specific comment
POST   /comments        # Create a new comment
PUT    /comments/:id    # Update a comment (replace)
PATCH  /comments/:id    # Update a comment (partial)
DELETE /comments/:id    # Delete a comment
```

### Profile Resource

```http
GET    /profile         # Get profile
PUT    /profile         # Update profile (replace)
PATCH  /profile         # Update profile (partial)
```

## 🔍 Query Parameters

### Filtering Conditions

| Operator        | Description           | Example                |
| --------------- | --------------------- | ---------------------- |
| `_eq` (default) | Equal to              | `/posts?title=hello`   |
| `_lt`           | Less than             | `/posts?views_lt=100`  |
| `_lte`          | Less than or equal    | `/posts?views_lte=100` |
| `_gt`           | Greater than          | `/posts?views_gt=100`  |
| `_gte`          | Greater than or equal | `/posts?views_gte=100` |
| `_ne`           | Not equal             | `/posts?id_ne=1`       |

### Range Queries

```bash
# Get posts 10-20
GET /posts?_start=10&_end=20

# Get 10 posts starting from position 10
GET /posts?_start=10&_limit=10
```

### Pagination

```bash
# Get page 1 with 25 items per page
GET /posts?_page=1&_per_page=25

# Default page size is 10
GET /posts?_page=2
```

### Sorting

```bash
# Sort by a single field
GET /posts?_sort=title

# Sort by multiple fields
GET /posts?_sort=title,views

# Sort in descending order (prefix with -)
GET /posts?_sort=-views

# Mixed sorting
GET /posts?_sort=title,-views
```

### Nested and Array Fields

```bash
# Access nested properties
GET /posts?author.name=john

# Access array elements
GET /posts?tags[0]=javascript

# Complex nested queries
GET /posts?metadata.created_gt=2023-01-01
```

### Embedding Related Resources

```bash
# Include comments in posts response
GET /posts?_embed=comments

# Include post in comments response
GET /comments?_embed=post
```

## 💡 Usage Examples

### Create a new post

```bash
curl -X POST http://localhost:3000/posts \
  -H "Content-Type: application/json" \
  -d '{
    "title": "New Post",
    "views": 0
  }'
```

### Update a post

```bash
curl -X PATCH http://localhost:3000/posts/1 \
  -H "Content-Type: application/json" \
  -d '{
    "views": 150
  }'
```

### Delete with dependencies

```bash
# Delete a post and its related comments
DELETE /posts/1?_dependent=comments
```

### Advanced filtering

```bash
# Get popular posts (views > 100) sorted by views
GET /posts?views_gt=100&_sort=-views

# Get posts with pagination
GET /posts?_page=1&_per_page=5&_sort=title
```

## 📁 Static Files

JSON Server can serve static files alongside the API:

### Default Public Directory

Create a `./public` directory and JSON Server will serve its contents:

```bash
mkdir public
echo "<h1>Hello World</h1>" > public/index.html
```

Access at: `http://localhost:3000/index.html`

### Custom Static Directories

Use the `-s` or `--static` option to specify custom directories:

```bash
# Single static directory
json-server db.json -s ./static

# Multiple static directories
json-server db.json -s ./static -s ./assets
```

## 🛠 Development

### Scripts

```bash
# Start the development server
bun start

# Start with custom port
json-server db.json --port 8080

# Start with watch mode
json-server db.json --watch

# Enable CORS for all origins
json-server db.json --middlewares ./cors.js
```

### Project Structure

```text
mock-server/
├── db.json          # Database file
├── package.json     # Dependencies
├── README.md        # Documentation
├── public/          # Static files (optional)
└── bun.lock         # Lock file
```
