# go-accounts

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Golang user accounts and management boilerplate code for a RESTful API.

It sets up routes on an [echo](https://github.com/labstack/echo) server under `/account` with a [cobra](https://github.com/spf13/cobra) command and [viper](https://github.com/spf13/viper) config. The handlers are empty stubs; this was never finished.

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

* Implement the handlers
* User storage
* Tests
