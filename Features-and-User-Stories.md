This page describes the features / user stories for Fire Dragon to get an idea of how an end user would use the application.

## Goal

> Fire Dragon is a tool for sharing content with the world elegantly. It's not a blog, but a place to store content for the user to link to specific items when needed.

There are also two related goals for the developers of Fire Dragon:

 1. Improve skills for developing back-end applications in Go
 1. Improve skills for developing front-end applications in Ember.js.

## Roles

 * **User** is the person using Fire Dragon. Since FD is single user (for now) it's the only user. The User is privileged to add/modify/delete content.
 * **API User** the _User_ can opt to perform direct API calls to add content quickly or from third party applications (e.g. TweetBot or a custom Mac app).
 * **Visitor** is a person browsing the internet and hitting one of the short URLs for Fire Dragon to view content. Viewing content is the only action this role can perform.
 * **Administrator** is probably the same person as the User, but it might be another person that installs / updates the Fire Dragon install. This is **not** a web front-end role. 

## Other Entities

 * **Item** is an items of stored content. It may contain a single URL, multiple URLs or text. Item may be expanded in the future to also cater to other content formats like audio, video and binary formats.
 * **Short Code** is the unique, case sensitive identifier used to access content. It uses the [0-9a-zA-Z] alphabet by default. Short Codes are generated automatically by Fire Dragon, but a _User_ can opt to request a specific short code to identify content better. E.g. `https://aj.gs/gpg` might redirect to the User's GPG public key. Short codes are unique.

## Viewing Content (_Visitor_)

The idea behind Fire Dragon is that the _User_ can add content. For now we'll focus on URLs and text (with or without syntax highlighting and Markdown support). All content provided by the _User_ is accessible via a shortened URL, e.g. `https://aj.gs/i3k`.

Depending on the type of content, Fire Dragon will serve that content.

### Serving URLs

In the case of a single URL, Fire Dragon will perform a HTTP 301 Redirect to the target URL. This is the classic example of the _URL Shortener_.

When a _Visitor_ is redirected, we keep track of some (yet to be determined) statistics for the _User_ to view. 

### Serving Text

When an Item contains text a simple HTML page is shown with that text. Note that serving content is not done by the front-end provided to the _User_, but directly by the server to the _Visitor_. 

## Adding/Modifying/Removing Content (_User_)

The user is allowed to add, modify or delete content. For this we provide a web front-end (Ember.js). Through this front-end the _User_ can create new items by entering the content (URL or text) and, optionally, request a short code. The resulting short URL will be presented to the _User_ for further usage. It's plausible that Fire Dragon _recognizes_ content. So a single URL will be a URL Redirect, but a wall of text will render (automatically) as text. 

The user can also view statistics of Items. It's yet to be determined what these statistics are, but they might include number of hits, geolocation of users, hits over time, etc. 

If so required, the User can also delete content. 
