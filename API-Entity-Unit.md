## Unit

```
{
	id: "b8ebe73e-a476-11e6-aedd-4485006d0fd8",
	unitType: "Text",
	title: "Overhead transmission",
	author: { /* user */ },
	keywords: [ "primary", "distribution", "voltage" ],
	attributes: { /* attributes */ }
}
```

| Attribute | Description |
| --- | --- |
| **`id`** | Mentor's internal identificator for this unit |
| **`type`** | Unit [type](API-Type-Unit) |
| **`title`** | Unit title |
| **`author`** | [User](API-Entity-User) that owns this unit |
| **`keywords`** | Array of keywords and phrases associated with this unit |
| **`attributes`** | Attributes specific to each type of unit |

## Text units

Units of type `Text` have these attributes:

```
{
	"textUnitType": "Mentor"
}
```

| Attribute | Description |
| --- | --- |
| **`textUnitType`** | Text unit [type](API-Type-Text-unit) |
