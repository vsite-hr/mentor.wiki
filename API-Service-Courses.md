## Courses

**URL:** `http://localhost:1800/api/course/list`

**HTTP method:** GET

**Parameters:**

| Parameter | Description |
| ------- | ----------- |
| **`title`** | Show only courses with given title (may be only part of title) |
| **`author`** | Show only courses from this author (given as ID) |
| **`count`** | How many courses to return (if omitted, all courses are returned) |
| **`offset`** | Ordinal at which to start counting (if omitted first `count` courses are returned) |

**Response:** List of [courses](API-Entity-Course).

**Examples:**

* `http://localhost:1800/api/courses/list`

* `http://localhost:1800/api/courses/list?title=current`

* `http://localhost:1800/api/courses/list?author=5da6bf98-a467-11e6-aedd-4485006d0fd8`
