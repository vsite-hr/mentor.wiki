## New course

**URL:** `http://localhost:1800/api/courses`

**HTTP method:** POST

**Entity parameters:**

| Attribute | Description |
| ------- | ----------- |
| **`title`** | Title of new course |
| **`description`** | Description of new course |
| **`author`** | Author of new course (given as ID from existing Users) |

**Response:** New course. (Status 201)

**Example:**

* `http://localhost:1800/api/courses`
```
{
	title: "Alternating current",
	description: "Alternating current (AC), is an electric current in which the flow of electric charge periodically reverses direction"
	author: { id: "5da6bf98-a467-11e6-aedd-4485006d0fd8" }
}
```
