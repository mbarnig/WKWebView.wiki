Welcome to the WKWebView wiki which is destinated to developers!

A [WKWebView object](https://developer.apple.com/reference/webkit/wkwebview) displays interactive web content. To do so, create such an object, set it as view and send it a request to load web content.

WKWebView has two delegates: [WKNavigationDelegate](https://developer.apple.com/reference/webkit/wknavigationdelegate) and [WKUIDelegate](https://developer.apple.com/reference/webkit/wkuidelegate).

The methods of the WKNavigationDelegate protocol help you implement custom behaviors that are triggered during a web view's process of accepting, loading, and completing a navigation request.

The WKUIDelegate class provides methods for presenting native user interface elements on behalf of a webpage.

WKWebView doesn't open links with target="_blank". Specific coding is required to handle this use case.




Links:
* [WKWebView](http://nshipster.com/wkwebkit/), by Matt Thompson on [NSHipster](http://nshipster.com)
* [A Look at the WebKit Framework in iOS 8](http://www.appcoda.com/webkit-framework-intro/, by Joyce Echessa at [appcoda](http://www.appcoda.com)