## Update course

**URL:** `http://localhost:1800/api/courses/{id}`

**HTTP method:** PUT

**Entity parameters:**

| Attribute | Description |
| ------- | ----------- |
| **`title`** | New title value |
| **`description`** | New description value |
| **`author`** | New author ID (given as ID from existing Users) |

**Response:** Updated course. (Status 200)

**Example:**

* `http://localhost:1800/api/courses/f0aabc82-a475-11e6-aedd-4485006d0fd8`
```
{
	title: "Alternating current",
	description: "Alternating current (AC), is an electric current in which the flow of electric charge periodically reverses direction"
	author: { id: "5da6bf98-a467-11e6-aedd-4485006d0fd8" }
}
```
