#summary How does Araña compare to Selenium?

= Selenium =

[http://seleniumhq.org/ Selenium] is a full IDE integrated into the [http://www.mozilla-europe.org/firefox/ Firefox] browser, that lets you record tests interactively and then execute them automatically through the web browser afterwards.

Selenium lets you test the visual aspects of your web application as well as the functional, with or without JavaScript enabled. For end-user quality assurance testing, Selenium is probably the free best tool in the market at the moment.

= Araña =

Araña, on the other hand, does not have an IDE. It does not integrate with any web browsers and it does not display anything visually. It does not test JavaScript code (yet, at least) and results you can draw from Araña does not guarantee that your web application looks and behaves exactly as you want in a web browser.

== Unit test integration ==

What Araña does that Selenium doesn't, is integrate fully and seamlessly with any automatic unit testing framework you may use in your .NET or Mono testing and development environment. Being able to quickly run a unit test that ensures that links inside your web application still work, that forms post and return the values they should, etc., quickly after every change in GUI code you do, is Araña's greatest feature.

== No browser requirement ==

Since Araña doesn't require a web browser, it can be run quickly without any dependencies on server- or client-installed software besides the .NET 3.5 framework. The downside of this "no browser requirement" is that it currently can't test non-HTML functionality like JavaScript or how changes in CSS may affect your application.

However, if you have automatic unit testing integrated into your build environment through [http://www.jetbrains.com/teamcity/ TeamCity] or something similar, Araña will be able to launch and execute directly without any problems.