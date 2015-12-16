Configure testing in a figwheel/reagent project:

1. Add the test build in  project.cljs

https://github.com/DanBunea/cljs-learning-weather-app/blob/master/project.clj

See the :cljsbuild  test and :aliases

2. Adding a test.html in resources/public

https://github.com/DanBunea/cljs-learning-weather-app/blob/master/resources/public/test.html

3. Adding the test-runner and the core.cljs

https://github.com/DanBunea/cljs-learning-weather-app/tree/master/test/weather_app

4. starting both autobuild:

lein figwheel dev test 

2 tabs in a browser: localhost:3449/index.html & localhost:3449/test.html. The second runs the tests. 