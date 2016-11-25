Mentor exposes several REST services nested under

   `<base-mentor-url>/api/`

By default, _base-mentor-url_ is `http://localhost:1800`

All services return responses in JSON format.

For testing purposes, we recommend command line utility [curl](http://curl.haxx.se/) or Chrome extension [Postman](https://chrome.google.com/webstore/detail/fhbjgbiflinjbdggehcddcbncdddomop).

### Parameter formats

All parameters must be [URL-encoded](https://en.wikipedia.org/wiki/Percent-encoding).

### Services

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

### Entities

   * [Status](API-Entity-Status)

   * [User](API-Entity-User)

   * [Course](API-Entity-Course)

   * [Unit](API-Entity-Unit)



### Types

## Unit types

| Type | Description |
| --- | --- |
| **`Text`** | Textual unit. May contain embedded multimedia. |
| **`Video`** | Unit with only one video. |
| **`Audio`** | Unit with only one audio recording. |
| **`Image`** | Unit with only one image. |
| **`Quiz`** | Unit consisting of several questions and their answers. Answers are not displayed initially, but are available after user click to disclosure link. |
| **`Series`** | Unit composed of several textual sub-units. Initially is displayed only first and others are revealed after clicking on some form of "next" link. |

## Markup types

| Type | Description |
| --- | --- |
| **`None`** | Plain text, without any markup. |
| **`Markdown`** | [Markdown](https://en.wikipedia.org/wiki/Markdown) |
