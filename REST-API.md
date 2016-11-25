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

   * [Create course](API-Service-Create-course)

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

   * [Unit type](API-Type-Unit)

   * [Markup type](API-Type-Markup)