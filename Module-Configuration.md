# Module Configuration
AppApi has several configuration parameters in the module settings that you can use to customize the module to your requirements.

- <a name="api-endpoint"></a>**API Endpoint:** Lets you choose under which url your api should be available (default „api“)
- <a name="path-to-routes-php"></a>**Path to Routes.php:** Location of the Routes.php file, where AppApi will find the $routes definition array. Base of path: ProcessWire-Root (Location of index.php) (default „site/api/Routes.php“)
- <a name="access-logging"></a>**Activate Access-Logging:** Activate when you want to have access logging for your api. Will write access-data in "appapi-access.txt" log. (default: false)
- <a name="deactivate-url-hook"></a>**Deactivate URL Hook:** Will deactivate route-handling by ProcessWire URL hook and fallback to ProcessPageView::pageNotFound hook.
- <a name="relative-urls"></a>**Use URLs relative to ProcessWire root:** If activated, all URLs returned by the api endpoints will be relative to the ProcessWire root URL. Can be useful if ProcessWire is installed in a sub-directory. [new in v1.4.0]
- <a name="access-control-origin-headers"></a>**Disable the automatic setting of Access-Control-Allow-Origin headers:** If activated, AppApi will not add any access-control-headers by itself. You need to take care of that on your own to prevent CORS issues.


***
[**:arrow_right: Continue with 2.0: Defining Applications**](https://github.com/Sebiworld/AppApi/wiki/2.0:-Defining-Applications)
[:arrow_left: Back to Changelog](https://github.com/Sebiworld/AppApi/wiki/Changelog)