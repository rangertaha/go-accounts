# go-accounts

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Golang user accounts and management boilerplate code for a RESTful API.

It lays out routes for an [echo](https://github.com/labstack/echo) server under `/account`, with a [cobra](https://github.com/spf13/cobra) command and [viper](https://github.com/spf13/viper) config. It was never finished and doesn't build: there's no `go.mod`, the handlers are empty `net/http` functions instead of echo handlers, and `LoginRequired` isn't echo middleware.

## Routes

* `POST /account/signup`
* `POST /account/login`
* `GET /account/logout`
* `GET /account/confirm/:Token`
* `GET /account/delete`
* `POST /account/password/change`
* `POST /account/password/reset`
* `GET /account/password/reset/:Token`
* `GET /account/settings`

## TODO

* Add a `go.mod`
* Implement the handlers as echo handlers
* Make `LoginRequired` echo middleware
* User storage
* Tests
