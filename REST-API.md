Mentor exposes several REST services nested under

   `<base-mentor-url>/api/`

By default, _base-mentor-url_ is `http://localhost:1800`

All services return responses in JSON format.

For testing purposes, we recommend command line utility [curl](http://curl.haxx.se/) or Chrome extension [Postman](https://chrome.google.com/webstore/detail/fhbjgbiflinjbdggehcddcbncdddomop).

# Parameter formats

All parameters must be [URL-encoded](https://en.wikipedia.org/wiki/Percent-encoding).

# Services

   * [Application status](API-Service-Application-status)

   * [Users](API-Service-Users)

   * [User details](API-Service-User-details)

   * [User photo](API-Service-User-photo)

   * [Courses](API-Service-Courses)

   * [Course details](API-Service-Course-details)

   * [New course](API-Service-New-course)

   * [Update course](API-Service-Update-course)

   * [Delete course](API-Service-Delete-course)

   * [Lectures](API-Service-Lectures)

   * [Lecture details](API-Service-Lecture-details)

   * [Units](API-Service-Units)

   * [Unit details](API-Service-Unit-details)

   * [Unit thumbnail](API-Service-Unit-thumbnail)

   * [Unit content](API-Service-Unit-content)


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
