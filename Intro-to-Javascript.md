# Concepts
- timeouts, scheduling, setTimeout, setInterval, clearTimeout, clearInterval
  - https://johnresig.com/blog/how-javascript-timers-work/
  - https://stackoverflow.com/questions/3627502/how-can-i-show-a-list-of-every-thread-running-spawned-by-settimeout-setinterval
  - other timer/scheduling libs
    - https://openbase.com/categories/js/best-javascript-timer-libraries
    - https://github.com/breejs/bree
    - https://github.com/hexagon/croner
- nextTick - https://vuejsdevelopers.com/2019/01/22/vue-what-is-next-tick/
- store/storage
  - localStorage - web concept, persists data between refresh, tabs, reopen of browser, a Map[String,String] so you need to `JSON.stringify`
  - sessionStorage
  - vuex store - reactive store, in memory so resets on any page refresh (but of course not on vue page load that is handeled in javascript with vue-routes), like any in memory javascript data
  - VuexPersist
  - references
    - https://medium.com/@leecorylee/understanding-vuex-utilize-vuex-with-vuexpersist-sessionstorage-and-localstorage-959b48b91ab6
    - ![image](https://user-images.githubusercontent.com/1624467/146535566-c033c1a3-ef69-4085-b149-62102330cfcf.png)

### Subscribe - Publish principle
- https://itnext.io/why-every-beginner-front-end-developer-should-know-publish-subscribe-pattern-72a12cd68d44

# Resources
- javascript spec - https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference
- Plain javascript(html5) vs jquery - https://gomakethings.com/ditching-jquery/
