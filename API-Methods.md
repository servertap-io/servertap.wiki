# Table of Contents

* [Overview](#overview)
* [API Methods](#api-methods)
  * [`/v1/broadcast`](#v1broadcast)
  * [`/v1/economy`](#v1economy)
  * [`/v1/economy/pay`](#v1economypay)
  * [`/v1/economy/debit`](#v1economydebit)
  * [`/v1/ping`](#v1ping)
  * [`/v1/players`](#v1players)
  * [`/v1/players/all`](#v1playersall)
  * [`/v1/players/:playerUuid`](#v1playersplayeruuid)
  * [`/v1/players/:playerUuid/:worldUuid/inventory`](#v1playersplayeruuidworlduuidinventory)
  * [`/v1/plugins`](#v1plugins)
  * [`/v1/scoreboard`](#v1scoreboard)
  * [`/v1/scoreboard/:name`](#v1scoreboardname)
  * [`/v1/server`](#v1server)
  * [`/v1/server/ops`](#v1serverops)
  * [`/v1/server/whitelist`](#v1serverwhitelist)
  * [`/v1/worlds`](#v1worlds)
  * [`/v1/worlds/save`](#v1worldssave)
  * [`/v1/worlds/:worldUuid`](#v1worldsworlduuid)
  * [`/v1/worlds/:worldUuid/save`](#v1worldsworlduuidsave)

# Overview

All API requests are documented relative to the server's base URL.

e.g. if your server is `my.minecraftserver.com` then calls to the ServerTap
API would be `my.minecraftserver.com:4567/v1/ping` for example (assuming you
left `port` at default in your [Config file](https://github.com/phybros/servertap/wiki/Configuration)).

# API Methods

## `/v1/broadcast`

Since: 0.0.1

POST

## `/v1/economy`

Since: 0.0.3
GET

## `/v1/economy/pay`

Since: 0.0.3
POST

## `/v1/economy/debit`

Since: 0.0.3
POST

## `/v1/ping`

Since: 0.0.1
GET

## `/v1/players`

Since: 0.0.1
GET

## `/v1/players/all`

Since: 0.0.2
GET

## `/v1/players/:playerUuid`

Since: 0.0.1
GET

## `/v1/players/:playerUuid/:worldUuid/inventory`

Since: 0.0.3
GET

## `/v1/plugins`

Since: 0.0.1
GET

## `/v1/scoreboard`

Since: 0.0.3
GET

## `/v1/scoreboard/:name`

Since: 0.0.3
GET

## `/v1/server`

Since: 0.0.1
GET

## `/v1/server/ops`

Since: 0.0.1
GET, POST, DELETE

## `/v1/server/whitelist`

Since: 0.0.1
GET, POST

## `/v1/worlds`

Since: 0.0.1
GET

## `/v1/worlds/save`

Since: 0.0.1
POST

## `/v1/worlds/:worldUuid`

Since: 0.0.1
GET

## `/v1/worlds/:worldUuid/save`

Since: 0.0.1
POST
