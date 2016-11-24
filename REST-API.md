Mentor exposes several REST services nested under

   `<base-mentor-url>/api/`

By default, _base-mentor-url_ is `http://localhost:1800`

All services return responses in JSON format.

For testing purposes, we recommend command line utility [curl](http://curl.haxx.se/) or Chrome extension [Postman](https://chrome.google.com/webstore/detail/fhbjgbiflinjbdggehcddcbncdddomop).

# Services

Mandatory parameters are printed with _emphasis_.

## Application status

**URL:** http://localhost:1800/api/status

**HTTP method:** GET

**Parameters:** None

**Response:** Application [status](#status).

**Examples:**

* http://localhost:1800/api/status

---

## Users

**URL:** http://localhost:1800/api/user/list

**HTTP method:** GET

**Parameters:**

| Parameter | Description |
| ------- | ----------- |
| **`name`** | Show only users with given name (may be only part of name) |
| **`email`** | Show only user (only one!) with given e-mail |
| **`count`** | How many users to return (if omitted, all users are returned) |
| **`offset`** | Ordinal at which to start counting (if omitted first `count` users are returned) |

**Response:** List of users.

**Examples:**

* http://localhost:1800/api/user/list

* http://localhost:1800/api/user/list?name=tesla

---

## User details

**URL:** http://localhost:1800/api/user/{id}

**HTTP method:** GET

**Parameters:** None

**Response:** User details.

**Examples:**

* http://localhost:1800/api/user/5da6bf98-a467-11e6-aedd-4485006d0fd8

---

## User photo

**URL:** http://localhost:1800/api/user/{id}/photo

**HTTP method:** GET

**Parameters:** None

**Response:** User's photo (JPEG).

**Examples:**

* http://localhost:1800/api/users/5da6bf98-a467-11e6-aedd-4485006d0fd8/photo

---

## Courses

**URL:** http://localhost:1800/api/course/list

**HTTP method:** GET

**Parameters:**

| Parameter | Description |
| ------- | ----------- |
| **`title`** | Show only courses with given title (may be only part of title) |
| **`author`** | Show only courses from this author (given as ID) |
| **`count`** | How many courses to return (if omitted, all courses are returned) |
| **`offset`** | Ordinal at which to start counting (if omitted first `count` courses are returned) |

**Response:** List of courses.

**Examples:**

* http://localhost:1800/api/courses/list

* http://localhost:1800/api/courses/list?title=current

* http://localhost:1800/api/courses/list?author=5da6bf98-a467-11e6-aedd-4485006d0fd8

---

## Course details

**URL:** http://localhost:1800/api/course/{id}

**HTTP method:** GET

**Parameters:** None

**Response:** Course details.

**Examples:**

* http://localhost:1800/api/courses/f0aabc82-a475-11e6-aedd-4485006d0fd8

---

## New course

**URL:** http://localhost:1800/api/courses

**HTTP method:** POST

**Entity parameters:**

| Attribute | Description |
| ------- | ----------- |
| **`title`** | Title of new course |
| **`description`** | Description of new course |
| **`author`** | Author of new course (given as ID from existing Users) |

**Response:** New course. (Status 201)

**Example:**

* http://localhost:1800/api/courses
```
{
	title: "Alternating current",
	description: "Alternating current (AC), is an electric current in which the flow of electric charge periodically reverses direction"
	author: { id: "5da6bf98-a467-11e6-aedd-4485006d0fd8" }
}
```

---
## Update course

**URL:** http://localhost:1800/api/courses/{id}

**HTTP method:** PUT

**Entity parameters:**

| Attribute | Description |
| ------- | ----------- |
| **`title`** | New title value |
| **`description`** | New description value |
| **`author`** | New author ID (given as ID from existing Users) |

**Response:** Updated course. (Status 200)

**Example:**

* http://localhost:1800/api/courses/f0aabc82-a475-11e6-aedd-4485006d0fd8
```
{
	title: "Alternating current",
	description: "Alternating current (AC), is an electric current in which the flow of electric charge periodically reverses direction"
	author: { id: "5da6bf98-a467-11e6-aedd-4485006d0fd8" }
}
```

---

## Delete course

**URL:** http://localhost:1800/api/courses/{id}

**HTTP method:** DELETE

**Parameters:** None.

**Response:** None. (Status 204)

**Example:**

* http://localhost:1800/api/courses/f0aabc82-a475-11e6-aedd-4485006d0fd8

---

## Lectures

**URL:** http://localhost:1800/api/lecture/list

**HTTP method:** GET

**Parameters:**

| Parameter | Description |
| ------- | ----------- |
| **`title`** | Show only lectures with given title (may be only part of title) |
| **`author`** | Show only lectures from this author (given as ID) |
| **`course`** | Show only lectures from this course (given as ID) |
| **`count`** | How many lectures to return (if omitted, all lectures are returned) |
| **`offset`** | Ordinal at which to start counting (if omitted first `count` lectures are returned) |

**Response:** List of lectures.

**Examples:**

* http://localhost:1800/api/lecture/list

* http://localhost:1800/api/lecture/list?title=transmission

* http://localhost:1800/api/lecture/list?course=f0aabc82-a475-11e6-aedd-4485006d0fd8

* http://localhost:1800/api/lecture/list?title=transmission&course=f0aabc82-a475-11e6-aedd-4485006d0fd8

---

## Lecture details

**URL:** http://localhost:1800/api/lecture/{id}

**HTTP method:** GET

**Parameters:** None

**Response:** Lecture details.

**Examples:**

* http://localhost:1800/api/lecture/200ceefa-a476-11e6-aedd-4485006d0fd8

---

## Units

**URL:** http://localhost:1800/api/unit/list

**HTTP method:** GET

**Parameters:**

| Parameter | Description |
| ------- | ----------- |
| **`type`** | Show only units of given [type](#unit-types) |
| **`title`** | Show only units with given title (may be only part of title) |
| **`author`** | Show only units from this author (given as ID) |
| **`lecture`** | Show only units from this lecture (given as ID) |
| **`count`** | How many units to return (if omitted, all units are returned) |
| **`offset`** | Ordinal at which to start counting (if omitted first `count` units are returned) |

**Response:** List of units.

**Examples:**

* http://localhost:1800/api/unit/list

* http://localhost:1800/api/unit/list?title=transmission

* http://localhost:1800/api/unit/list?author=5da6bf98-a467-11e6-aedd-4485006d0fd8

---

## Unit details

**URL:** http://localhost:1800/api/unit/{id}

**HTTP method:** GET

**Parameters:** None

**Response:** Unit details.

**Examples:**

* http://localhost:1800/api/unit/b8ebe73e-a476-11e6-aedd-4485006d0fd8

---

## Unit thumbnail

**URL:** http://localhost:1800/api/unit/{id}/thumbnail

**HTTP method:** GET

**Parameters:** None

**Response:** Unit thumbnail (JPEG).

**Examples:**

* http://localhost:1800/api/units/8faae33a-b27b-11e6-aedd-4485006d0fd8/thumbnail

---

## Unit content

**URL:** http://localhost:1800/api/unit/{id}/content

**HTTP method:** GET

**Parameters:** None

**Response:** Unit content (type depends on type of unit).

**Examples:**

* http://localhost:1800/api/units/8faae33a-b27b-11e6-aedd-4485006d0fd8/content

---

# Parameter formats

All parameters must be [URL-encoded](https://en.wikipedia.org/wiki/Percent-encoding).

## Unit types

| Type | Description |
| --- | --- |
| **`Text`** | Textual unit. May contain embedded multimedia. |
| **`Video`** | Unit with only one video. |
| **`Audio`** | Unit with only one audio recording. |
| **`Image`** | Unit with only one image. |
| **`Quiz`** | Unit consisting of several questions and their answers. Answers are not displayed initially, but are available after user click to disclosure link. |
| **`Series`** | Unit composed of several textual sub-units. Initially is displayed only first and others are revealed after clicking on some form of "next" link. |

---

## Markup types

| Type | Description |
| --- | --- |
| **`None`** | Plain text, without any markup. |
| **`Markdown`** | [Markdown](https://en.wikipedia.org/wiki/Markdown) |

# Entities

## User

```
{
	id: "5da6bf98-a467-11e6-aedd-4485006d0fd8",
	email: "nikola@vsite.hr",
	name: "Nikola Tesla"
}
```

| Attribute | Description |
| --- | --- |
| **`id`** | Mentor's internal identificator for this user |
| **`email`** | User's e-mail |
| **`name`** | User's full name |

---

## Course

```
{
	id: "f0aabc82-a475-11e6-aedd-4485006d0fd8",
	title: "Alternating current",
	description: "Alternating current (AC), is an electric current in which the flow of electric charge periodically reverses direction"
	author: { /* user */ }
}
```

| Attribute | Description |
| --- | --- |
| **`id`** | Mentor's internal identificator for this course |
| **`title`** | Course title |
| **`description`** | Course description |
| **`author`** | [User](#user) that owns this course |

---

## Lecture

```
{
	id: "200ceefa-a476-11e6-aedd-4485006d0fd8",
	title: "Transmission",
	description: "Electric power transmission is the bulk movement of electrical energy from a generating site, such as a power plant, to an electrical substation"
	author: { /* user */ }
}
```

| Attribute | Description |
| --- | --- |
| **`id`** | Mentor's internal identificator for this lecture |
| **`title`** | Lecture title |
| **`description`** | Lecture description |
| **`author`** | [User](#user) that owns this lecture |

---

## Unit

```
{
	id: "b8ebe73e-a476-11e6-aedd-4485006d0fd8",
	type: "Text",
	title: "Overhead transmission",
	author: { /* user */ },
	markupType: "Markdown",
	markup: "High-voltage overhead conductors are not covered by insulation. [...]",
	html: "High-voltage overhead conductors are not covered by insulation.  [...]"
}
```

| Attribute | Description |
| --- | --- |
| **`id`** | Mentor's internal identificator for this unit |
| **`type`** | Unit [type](#unit-types) |
| **`title`** | Unit title |
| **`author`** | [User](#user) that owns this unit |

Units of type `Text` have these additional attributes:

| Attribute | Description |
| --- | --- |
| **`markupType`** | Type of [markup](#markup-types) used to format text |
| **`markup`** | Text formatted using markup |
| **`html`** | Text formatted using html (generated from markup) |

## Status

```
{
	version: "0.1-pre",
}
```

| Attribute | Description |
| --- | --- |
| **`version`** | Application's version |
