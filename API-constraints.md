# Representing the GitHub API

The API has the following features that the Ghojo API needs to naturally represent:

## Preview and extra features

Some parts of the API include enhancements enabled by the declaration of MIME types in the `Accept` header. This should be the only MIME type in the header.

* [Starring](https://developer.github.com/v3/activity/starring/): application/vnd.github.v3.star+json 
* [Git Data](https://developer.github.com/v3/git/): application/vnd.github.cryptographer-preview
* [Integrations](https://developer.github.com/v3/integrations/): application/vnd.github.machine-man-preview ([blog post](https://developer.github.com/changes/2016-09-14-Integrations-Early-Access/)
* [Issues](https://developer.github.com/v3/issues/): application/vnd.github.squirrel-girl-preview ([Reactions blog post](https://developer.github.com/changes/2016-05-12-reactions-api-preview/)),  application/vnd.github.mockingbird-preview
* [Miscellaneous](https://developer.github.com/v3/misc/):  application/vnd.github.drax-preview+json
* [Repositories](https://developer.github.com/v3/repos/):  application/vnd.github.polaris-preview, application/vnd.github.loki-preview+json, application/vnd.github.swamp-thing-preview+json, application/vnd.github.mister-fantastic-preview+json, application/vnd.github.inertia-preview+json, application/vnd.github.spiderman-preview
* [Search](https://developer.github.com/v3/search/): application/vnd.github.v3.text-match+json

See also the reverse mapping in [Code name to purpose API Accepts header mapping](https://github.com/briandfoy/ghojo/wiki/Code-name-to-purpose-API-Accepts-header-mapping).

## Content types

The API can return different content types based on the `Accepts` header. This includes raw data, JSON, HTML, full, diff, patch, and others.

### JSON

These sorts of JSON structures are in the responses:

* Array of arrays
* Array of hashrefs (probably paged)
* Array of strings
* Hashref (getting a single thing)
* Empty response (especially 204 and 404 responses)

## Rate limiting

Hitting `/rate_limit` has [rate limit headers and JSON](https://developer.github.com/v3/rate_limit/). These are by IP address, not user.

## Pagination

This is mostly through the Link header. You have to preform several requests to get the full list, but you can also start and end wherever you like.

## Public and owner API

Some things work for the authenticated user and others work for everyone. This means that you don't have to log in to use some parts of the API. The Ghojo API should handle this without a lot of programmer hassle (repeated code, etc).

This includes the AAA:

* Authentication: you log in with credentials that establish your identity.
* Access: some things are rate limited or controlled by scopes 
* Authorization: you need permissions for some things (teams and orgs)

## Grants API

There are teams and organizations, and some members have different levels of permissions. When accessing these, Ghojo should check the grants for the user. This is especially important for good diagnostics.

## Lots of API sections

I don't want a forest of classes or mixins, but I also don't want to compile the entire API. I would like a way to load separate parts.

## Some 4xx HTTP statuses are not errors

They indicate the absence of a resource or a failed merge, which might be normal.

## Passing parameters in the request

* GET puts them in the query string
* POST, PUT, PATCH, DELETE puts JSON in the message body
* Some of the parameters are part of the REST path

The parameters have certain types:

* ISO 8601 (YYY-MM-DDTHH:MM:SSZ)
* Boolean
* Ordinal
* SHA
* Enum
* String
* some things are optional, some are required
* very few things require the presence of another field
* some field require an additional level (e.g.: foo:id for field foo)

Some of the values are virtually infinite sets (existing user). For an error, I'd like to check that the user, repo, whatever exists to distinguish between missing targets and problems with an existing target.

## The API has canned error responses

* Bad JSON (invalid?)
* Wrong JSON (missing params)
* Invalid fields
* Needs a particular accept header (status 415)