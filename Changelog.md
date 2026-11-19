<a name="v1-5-2"></a>
## Changes in 1.5.2 (2026-11-20)

No breaking changes.

- **Login throttling for every login method:** If ProcessWire's `SessionLoginThrottle` module is installed, AppApi now loads it explicitly, so logins with a JSON body or a Basic `Authorization` header are throttled like form posts. As with form posts before, quick repeated login attempts for the same name (successful ones included) are blocked for a few seconds after the second attempt.
- **Failed logins no longer reveal whether an account exists:** Wrong passwords, unknown accounts and throttled attempts all answer with `401` and the errorcode `login_not_successful`. Previously, a throttled form login answered with `404` and the throttle message, but only for existing accounts. Unknown accounts now also go through the throttle and a password hash comparison, so they take about as long as a wrong password.
- Login name, email and password are accepted as strings or numbers (numbers are converted to strings, as before). Other values in a JSON body or form post (arrays, objects, booleans, `null`) now answer with the same `401` and count for the throttle. Previously, an array as password caused an error response for existing accounts only.
- CORS: `Vary: Origin` is now sent with every response that carries the automatic access control headers, also when "Allowed origins" is empty. The opaque origin `null` and malformed `Origin` values are no longer mirrored. An empty list still allows every origin.

<a name="v1-5-1"></a>
## Changes in 1.5.1 (2026-10-30)

- Only the endpoint itself (`/api`, `/api/`, `/api?...`) and paths below it are treated as API requests. Paths like `/apifoo/` are no longer answered by the API.
- The endpoint is removed only from the beginning of the route URL; a later `/api` segment in a page path is kept.
- Leading and trailing slashes in the endpoint setting are ignored.

<a name="v1-5-0"></a>
## Changes in 1.5.0 (2026-10-11)

No breaking changes.

- **New setting "Allowed origins (CORS)":** Restrict the automatic `Access-Control-*` headers to a list of origins. A `*` in the host matches one or more characters except a dot. An empty list keeps the previous behavior (every origin is mirrored).
- **New setting "Disable the "authorization" query parameter":** Optionally accept access tokens only in the `Authorization` header. By default, the query parameter still works as before.
- API keys and token IDs are now generated with a cryptographically secure random number generator (`random_int`).
- The login now looks up users by the sanitized username or email address (internationalized email addresses are still supported).
- Updated `paragonie/sodium_compat` to 2.5.2 (advisory PKSA-32g2-byr9-drtw).

<a name="v1-4.1"></a>
## Changes in 1.4.1 (2025-11-04)

- Bugfix for some server configurations where the apikey-header could not be read correctly

<a name="v1-4.0"></a>
## Changes in 1.4.0 (2025-11-01)

- Add compatibility for ProcessWire instances installed in a subdirectory (Thank you @saerus for mentioning this issue)
- Add helper functions that can manipulate subdirectory links. -> Can be very handy for using ProcessWire as a headless CMS for your JavaScript applications (See [FAQ](https://github.com/Sebiworld/AppApi/wiki/FAQ#processwire-subdirectory) for more information)
- Add config param to disable automatic adding access control headers (Thank you @gerritvanaaken for the [ticket](https://github.com/Sebiworld/AppApi/issues/46))
- Fix an issue where adding trailing slashes automatically lead to problems with route parameters (Thank you @gingebaker for the [ticket](https://github.com/Sebiworld/AppApi/issues/21))

<a name="v1-3-6"></a>
## Changes in 1.3.6 (2025-04-01)

- Improved fallback logic where the authorization token can be sent as a GET-parameter

<a name="v1-3-5"></a>
## Changes in 1.3.5 (2025-03-30)

- Add image caption handling to getAjaxOf()

<a name="v1-3-4"></a>
## Changes in 1.3.4 (2024-10-04)

- Extended getAjaxOf() to handle PHP arrays and StdClass objects

<a name="v1-3-3"></a>
## Changes in 1.3.3 (2024-08-03)

- Bugfix to handle corrupt image data in getAjaxOf without throwing exceptions
- Logging & Error throwing adjustments. Non-fatal errors are now logged but not thrown. Logging can be disabled via wire('config')->app_api_log_errors) param
- Sanitizer bugfix (Thank you @jlahijani for the [ticket](https://github.com/Sebiworld/AppApi/issues/45) and solution 🤗)
- Upgraded composer dependencies, firebase/php-jwt is now used in the most recent version 6.
- Fixed typos & deprecated wrong spelled functions (Thank you @jlahijani for the [ticket](https://github.com/Sebiworld/AppApi/issues/44) 🤗)
- Fixed the datetime input for apikey accessible until

<a name="v1-3-2"></a>
## Changes in 1.3.2 (2023-08-20)

- Made Auth::currentUser hookable (thank you @nloyola for the pull request 🤗)
- Added handling for WireArray and WireData Objects to AppApi::getAjaxOf()

<a name="v1-3-1"></a>
## Changes in 1.3.1 (2023-07-04)

- Improved OpenApi JSON output (big thanks to @zoeck-dev for your input 🤗)

<a name="v1-3-0"></a>
## Changes in 1.3.0 (2023-06-18)

- Big documentation update
- New "See endpoints" page under Setup->AppApi
- Overview of all registered endpoints and the location of their handler functions
- Generation of OpenAPI 3.0.3 json
- Added optional index 5 to the routes definition array that can hold documentation data

<a name="v1-2-10"></a>
## Changes in 1.2.10 (2023-05-27)

- Update dependencies

<a name="v1-2-9"></a>
## Changes in 1.2.9 (2023-02-28)

- Bugfix username/email authentication in combination

<a name="v1-2-8"></a>
## Changes in 1.2.8 (2023-02-19)

- Changed JSON type of the db-field logintype to LONGTEXT. Some MariaDB versions seem to have problems with JSON as type.
- Some bugfixes for using email-password-authentication.

<a name="v1-2-7"></a>
## Changes in 1.2.7 (2022-11-05)

- Add optional login via email - activatable in the app-settings (big thanks to @laikmosh for the pull-request 🤗)

<a name="v1-2-6"></a>
## Changes in 1.2.6 (2022-10-24)

- Improve route merging + filter duplicates

<a name="v1-2-5"></a>
## Changes in 1.2.5 (2022-09-05)

- Allow deactivating url hook via module config

<a name="v1-2-4"></a>
## Changes in 1.2.4 (2022-09-04)

- Added [ProcessWire url hook](https://processwire.com/blog/posts/pw-3.0.173/) to handle api-requests instead of pageNotFound hook (thank you kongondo and @adrianbj 🤗)
- Improved logging, write requested urls

<a name="v1-2-3"></a>
## Changes in 1.2.3 (2022-03-08)

- AppApi::getAjaxOf(): Added handling for FieldtypeOptions

<a name="v1-2-2"></a>
## Changes in 1.2.2 (2021-12-12)

- Bugfix for PHP 8: Handling of NULL-dates (thank you @adrianbj for going down the rabbit hole with me 🤗)

<a name="v1-2-1"></a>
## Changes in 1.2.1 (2021-12-12)

- Improved header-handling. 
	- Now we take all values from `apache_request_headers()` and `$_SERVER` into account
	- remove `REMOTE_` prefix (will be added by apache in some cases)
- Manually decode Basic-Auth header if `PHP_AUTH_USER` or `PHP_AUTH_PW` not found

<a name="v1-2-0"></a>
## Changes in 1.2.0 (2021-10-23)

- Allow third-party modules to register custom routes (see [4.0: AppApi Modules](https://github.com/Sebiworld/AppApi/wiki/4.0:-AppApi-Modules) for more infos)
- A Change in the route-merging-order now allows you to overwrite the default routes (*, /auth and /auth/access) if you need that.
- Fixed a bug when restricting a route to an array of applications (thank you @wskyjames for reporting it 🤗)

<a name="v1-1-7"></a>
## Changes in 1.1.7 (2021-10-17)

- Auth-Api: Allow login credentials in different formats (e.g. POST Body in JSON, Form-URL-Encoded, Multipart) (thank you @csaggo.com for reporting it 🤗)

<a name="v1-1-6"></a>
## Changes in 1.1.6 (2021-06-15)

- Adds `Router->registerErrorHandlers()` Hook, that should allow you to overwrite the general error- and warning handlers of the module.
- Allows Apikey & Auth-token to be set as GET-params
- Fixes a bug that made it possible to authenticate with the PHP session (cookie) even though token-auth was enabled.
- Adds `Router->setCorsHeaders()` Hook
- Updated Composer & Firebase dependencies

<a name="v1-1-5"></a>
## Changes in 1.1.5 (2021-03-13)

- Fixes a critical error that occured with ProcessWire versions >= 1.0.173 (thank you @csaggo.com and @psy for reporting it 🤗)

<a name="v1-1-4"></a>
## Changes in 1.1.4 (2021-02-28)

- Fixes an issue with routes including query-parameters (by @twinklebob, thanks for PR 🤗)

<a name="v1-1-3"></a>
## Changes in 1.1.3 (2021-02-09)

- Fixes an issue with the constructor signature of the modules AppApiException class (by @twinklebob, thanks for PR 🤗)
- Fixes an issue with the error-handler, which made it mistakenly catch errors that should have been ignored via @ operator (Thanks to @eelke)
- Switched from `wire('input')->url` to `$_SERVER['REQUEST_URI']` for reading the base-url, because ProcessWire's internal function transferred everything to lowercase (Thanks to @pauldro)

<a name="v1-1-2"></a>
## Changes in 1.1.2 (2021-01-18)

- Fixes an error that occurred when something other than an array was to be output as response

<a name="v1-1-1"></a>
## Changes in 1.1.1 (2021-01-13)

- Fixes critical issue "incorrect integer value" that happened in some db-configurations

## Changes in 1.1.0 (2021-01-03)

- Improved AppApi-dashboard
- Allow multiple levels to routing config (by @twinklebob, thanks for PR 🤗)
- Allow requests without an api-key: You can now mark an application as "default application". If you did so, every request without an apikey will be linked with that application.
- You can now set a custom response-code in case of success. Simply include your response-code number on key "responseCode" in your result-array.
- Optional access-logging: You can enable access-logging in the module's configuration. After that, every successful request will be logged with it's application-id, apikey-id and token-id.
- Added hooks to all essential functions - that should enable you to customize the module's behavior even more. E.g. you could add custom logging on a hook, if you need that
- Database-scheme does not need foreign-key constraints any more. That should fix @thomasaull 's issue with db-backups. After the update, you must remove the constraint manually because I did not find a way to remove the foreign key safely in all database-environments.
- Multiple other bugfixes

<a name="v1-0-4"></a>
## Changes in 1.0.4 (2020-08-17)

- Usage of `ProcessPageView::pageNotFound`-hook to allow other modules and functions to initialize before the api renders.
- The path to `Routes.php` is now configurable via module's settings
(Thanks to @thomasaull and @spoetnik)

<a name="v1-0-3"></a>
## Changes in 1.0.3 (2020-08-08)

- Bugfix in Router.php (Thanks to @thomasaull)

<a name="v1-0-2"></a>
## Changes in 1.0.2 (2020-07-25)

- Documentation improvements

<a name="v1-0-1"></a>
## Changes in 1.0.1 (2020-07-11)

- Changed all auth-routes to the /auth (or /auth/access) endpoints.
- Updated readme and examples

<a name="v1-0-0"></a>
## Changes in 1.0.0 (2019-08-19)

- Rewritten most of the code
- Setup application management ui
- New authentication methods

***

[**:arrow_right: Continue with Module Configuration**](https://github.com/Sebiworld/AppApi/wiki/Module-Configuration)

[:arrow_left: Back to FAQ](https://github.com/Sebiworld/AppApi/wiki/FAQ)