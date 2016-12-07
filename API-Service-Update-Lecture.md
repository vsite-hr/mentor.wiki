## Update lecture

**URL:** `http://localhost:1800/api/lectures`

**HTTP method:** PUT

**Parameters:** 

| Parameter | Description |
| ------- | ----------- |
| **`lectureId`** | ID of lecture that will be updated |

**Body:** [Lecture](API-Entity-Lecture) to modify.

**Response:** Updated [Lecture](API-Entity-Lecture).

**Examples:**

* PUT `http://localhost:1800/api/lectures?lectureId=200ceefa-a476-11e6-aedd-4485006d0fd8`

   _Body: [lecture](API-Entity-lecture)_