## 0.4.2 (_Released_)
* ~~Add unit tests~~ ([#31](https://github.com/zembrodt/showtunes/issues/31))
* ~~Investigate ChangeDeviceIsActive action being dispatched every playback polling call~~ ([#32](https://github.com/zembrodt/showtunes/issues/32))

## 0.4.3 (_Released_)
* ~~Improve HTTP request error handling~~ ([#28](https://github.com/zembrodt/showtunes/issues/28))
* ~~Prevent certain function calls within component templates~~ ([#34](https://github.com/zembrodt/showtunes/issues/34))
* ~~Allow color picker input box to accept 3-digit hex~~ ([#35](https://github.com/zembrodt/showtunes/issues/35))

## 0.4.4 (_Released_)
* ~~Fix Spotify service not properly reauthenticating expired tokens on a Spotify API 401 response code (token expired)~~ ([#42](https://github.com/zembrodt/showtunes/issues/42))

## 0.5.0 (_Released_)
* ~~Dynamic/customizable accent theming~~ ([#5](https://github.com/zembrodt/showtunes/issues/5))
* ~~On-screen lyrics~~ ([#11](https://github.com/zembrodt/showtunes/issues/11)) - Closed due to current impracticality of costs to do this legally due to copyrights

## 0.5.1 (_Released_)
* ~~Fix Spotify API returning 404 and not being handled~~ ([#44](https://github.com/zembrodt/showtunes/issues/44))
* ~~Fix directly connecting to Spotify API's authentication endpoint not working~~ ([#48](https://github.com/zembrodt/showtunes/issues/48))
* ~~Refactor to use both PKCE and non-PKCE authorization flows with Spotify~~
* ~~Fix app not failing gracefully when certain environment variables are missing~~ ([#45](https://github.com/zembrodt/showtunes/issues/45))
* ~~Fix Material theming duplicate styles warning issues~~ ([#51](https://github.com/zembrodt/showtunes/issues/51))

## 0.5.2 (_Released_)
* ~~Fix unit test failures caused by `async` / `await`~~
* ~~Fix CircleCI upload issues with Codecov~~

## 0.6.0 (_Released_)
* ~~Refactor dynamic album color into application~~ ([#55](https://github.com/zembrodt/showtunes/issues/55))
* ~~Fix CircleCI build issues from Google Chrome version 115.x~~

## 0.6.X
* Move Spotify OAuth to pop-up window ([#2](https://github.com/zembrodt/showtunes/issues/2))
* Make long track info items scrollable ([#21](https://github.com/zembrodt/showtunes/issues/21))
* Add translation files for on-screen text within the app ([#49](https://github.com/zembrodt/showtunes/issues/49))
* Add logfile support and different logging levels ([#50](https://github.com/zembrodt/showtunes/issues/50))
* Refactor auth flow to use token expiry to calculate when to refresh auth tokens ([#52](https://github.com/zembrodt/showtunes/issues/52))

## 0.7.0
* Rework the formatting of the app to work on all screen sizes ([#47](https://github.com/zembrodt/showtunes/issues/47))

## 1.0.0
* Implement Spotify SDK (at minimum), and possibly others ([#14](https://github.com/zembrodt/showtunes/issues/14))