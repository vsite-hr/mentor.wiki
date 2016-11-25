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