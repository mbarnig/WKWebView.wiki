Welcome to the WKWebView wiki which is destinated to developers!

A [WKWebView object](https://developer.apple.com/reference/webkit/wkwebview) displays interactive web content. To do so, create such an object, set it as view and send it a request to load web content.

WKWebView has two delegates: [WKNavigationDelegate](https://developer.apple.com/reference/webkit/wknavigationdelegate) and [WKUIDelegate](https://developer.apple.com/reference/webkit/wkuidelegate).

The methods of the WKNavigationDelegate protocol help you implement custom behaviors that are triggered during a web view's process of accepting, loading, and completing a navigation request.

The WKUIDelegate class provides methods for presenting native user interface elements on behalf of a webpage.

WKWebView doesn't open links with target="_blank". Specific coding is required to handle this use case.

This demo app uses the following swift files:

* AppDelegate.swift
* ViewController.swift
* WebViewController.swift

The ViewController class handles at ScrollTextView to display information messages about the web loading process. An embedded container view refers to the WebViewController class that handles the WKWebView object 
by using the following methods:
* viewDidLoad
* output
* openSafari
* react




A "dummy" 

Links:
* [WKWebView](http://nshipster.com/wkwebkit/), by Matt Thompson on [NSHipster](http://nshipster.com)
* [A Look at the WebKit Framework in iOS 8](http://www.appcoda.com/webkit-framework-intro/, by Joyce Echessa at [appcoda](http://www.appcoda.com)