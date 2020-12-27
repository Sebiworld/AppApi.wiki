# AppApi Module

**Connect your apps to ProcessWire!**

This module helps you to create an api, to which an app or an external service can connect to.

**A special thanks goes to [Thomas Aull](https://github.com/thomasaull)** , whose module [RestApi](https://modules.processwire.com/modules/rest-api/) was the starting point to this project. This module is not meant to replace this module because it does a great job. But if you want to connect and manage multiple apps or need other authentication methods, this module might help you.

**Credits:** go to [Benjamin Milde](https://github.com/LostKobrakai) for his code example on how to use FastRoute with ProcessWire and [Camilo Castro](https://gist.github.com/clsource) for this [Gist](https://gist.github.com/clsource/dc7be74afcbfc5fe752c)

| ProcessWire-Module: | [https://modules.processwire.com/modules/app-api/](https://modules.processwire.com/modules/app-api/)                                                                    |
| ------------------: | -------------------------------------------------------------------------- |
|      Support-Forum: | [https://processwire.com/talk/topic/24014-new-module-appapi/](https://processwire.com/talk/topic/24014-new-module-appapi/)                                                                      |
|         Repository: | [https://github.com/Sebiworld/AppApi](https://github.com/Sebiworld/AppApi) |

<a name="features"></a>

## Features

- **Simple routing definition**
- **Authentication** - Three different authentication-mechanisms are ready to use.
- **Access-management via UI**
- **Multiple different applications** with unique access-rights and authentication-mechanisms can be defined

## Table Of Contents

- [Features](https://github.com/Sebiworld/AppApi#features)
- [Installation](https://github.com/Sebiworld/AppApi#installation)
- [Defining Applications](https://github.com/Sebiworld/AppApi#defining-applications)
  - [Api-Keys](https://github.com/Sebiworld/AppApi#api-keys)
  - [PHP-Session (Recommended for on-site usage)](https://github.com/Sebiworld/AppApi#php-session)
  - [Single JWT (Recommended for external server-calls)](https://github.com/Sebiworld/AppApi#single-jwt)
  - [Double JWT (Recommended for apps)](https://github.com/Sebiworld/AppApi#double-jwt)
- [Creating Endpoints](https://github.com/Sebiworld/AppApi#creating-endpoints)
  - [Output Formatting](https://github.com/Sebiworld/AppApi#output-formatting)
  - [Error Handling](https://github.com/Sebiworld/AppApi#error-handling)
  - [Example: Listing Users](https://github.com/Sebiworld/AppApi#example-listing-users)
  - [Example: Universal Twack Api](https://github.com/Sebiworld/AppApi#example2-universal-twack-api)
    - [Routes](https://github.com/Sebiworld/AppApi#example2-routes)
    - [Page Handlers](https://github.com/Sebiworld/AppApi#example2-page-handlers)
    - [File Handlers](https://github.com/Sebiworld/AppApi#example2-file-handlers)
- [Versioning](https://github.com/Sebiworld/AppApi#versioning)
- [License](https://github.com/Sebiworld/AppApi#license)

<a name="installation"></a>

## Installation

AppApi can be installed like every other module in ProcessWire. Check the following guide for detailed information: [How-To Install or Uninstall Modules](http://modules.processwire.com/install-uninstall/)

The prerequisites are **PHP>=7.2.0** and a **ProcessWire version >=3.93.0**. However, this is also checked during the installation of the module. No further dependencies.