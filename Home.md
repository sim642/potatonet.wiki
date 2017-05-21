# potatonet Wiki
* [Phase 1](https://github.com/sim642/potatonet/wiki#phase-1)
* [Phase 2](https://github.com/sim642/potatonet/wiki#phase-2)
* [Phase 3](https://github.com/sim642/potatonet/wiki#phase-3)
* [Phase 4](https://github.com/sim642/potatonet/wiki#phase-4)
* [Phase 5](https://github.com/sim642/potatonet/wiki#phase-5)
* [Phase 6](https://github.com/sim642/potatonet/wiki#phase-6)
* [Phase 7](https://github.com/sim642/potatonet/wiki#phase-7)

## Implemented techniques

### Phase 1
 * 1.2 Andmebaasi andmete esitamine (sh. JOIN lause) (1)
    * See [`ee.potatonet.data.repos.PostRepository` `@Query` annotated SQL query](https://github.com/sim642/potatonet/blob/phase-1/src/main/java/ee/potatonet/data/repos/PostRepository.java#L14-L18).
 * 1.3 Agregeeritud andmete esitamine (1)
    * See [`ee.potatonet.data.repos.UserRepository` `@Query` annotated SQL query](https://github.com/sim642/potatonet/blob/phase-1/src/main/java/ee/potatonet/data/repos/UserRepository.java#L14-L18).
 * 1.4 Javascript-ga lehel muudatuste tegemine vastusena kasutaja tegevustele (1)
    * Upon posting, the post will be prepended to the feed using JavaScript.
    * Beware of a bug: [Posting does not update feed when feed is initially empty](https://github.com/sim642/potatonet/issues/41).
 * 1.8 Meldimise (i.k. log in) järel näidatakse lehte, millele kasutaja soovis minna (1)
    * Functionality was achieved by relying on Spring's request cache.
    * ID-card required modifications to Spring's default redirect strategy: [`DomainRedirectStrategy`](https://github.com/sim642/potatonet/blob/master/src/main/java/ee/potatonet/DomainRedirectStrategy.java).
 * 1.9 CDN failide test: kui CDN serverile ligipääs puudub kasutatakse kohalikku faili (1)
    * CDN failover functionality is provided by [FallbackJS](https://github.com/dolox/fallback) library.
    * JS code for fallback exists in [`fallback-master.js`](https://github.com/sim642/potatonet/blob/phase-1/src/main/resources/static/js/fallback-master.js) and [`fallback-websocket.js`](https://github.com/sim642/potatonet/blob/phase-1/src/main/resources/static/js/fallback-websocket.js).
    * Every view template has the CDN fallback functionality attached via master template.
 * 1.10 Rakenduse koodirepositooriumi üles seadmine (tähtajaline, 1. etapp) (1)
    * See [this repository](https://github.com/sim642/potatonet/).
 * 2.1 Andmete surumine (st. data push) (3)
    * Websocket is used to update posts in the main feed.
    * For better browser compatibility [SockJS](https://github.com/sockjs/sockjs-client) and Spring integration [STOMP](http://jmesnil.net/stomp-websocket/doc/) are used.
    * Posting causes own and friends' feeds to automatically be updated. In addition, anyone looking at your profile also sees the post immediately. 
 * 2.4 AJAX kasutamine (3)
    * New post creation is performed using AJAX.
    * The request body is the usual HTTP POST request body. This is preferred to XML or JSON for multiple reasons:
       * jQuery provides a straightforward way to serialize a `<form>` element using [`.serialize()`](https://api.jquery.com/serialize/),
       * Server-side logic does not need to be changed to parse a different data format than the initial form data.
    * The response body is empty, because there's nothing to be delivered back.
 * 2.7 XML-põhiste keelte kooskasutus (3)
    * This requirement fulfilled by the usage of [Thymeleaf templating engine](http://www.thymeleaf.org/).
    * See [`templates` directory](https://github.com/sim642/potatonet/tree/phase-1/src/main/resources/templates).
 * 2.9 Autoriseerimine (st. ainult meldinutele kättesaadav funktsionaalsus ja sisu) (3)
    * All of the application's content (besides initial login page) is accessible only by logged in users.
 * 2.10 Prototüüp (tähtajaline, 1. etapp) (3)
    * See initial prototype in the [`prototype`](https://github.com/sim642/potatonet/tree/phase-1/prototype).
    * Static web pages were created to show rough visual layout using Bootstrap.
    * The prototype pages were later transformed into page templates to be used with actual data.
 * 3.1 Autentimine (ID-kaart) (6)
    * See [`ee.potatonet.X509AuthenticationServer` class](https://github.com/sim642/potatonet/blob/phase-1/src/main/java/ee/potatonet/X509AuthenticationServer.java#L86-L89) for Spring configuration.
    * See [`ee.potatonet.eid` package](https://github.com/sim642/potatonet/tree/phase-1/src/main/java/ee/potatonet/eid) for ID-card handling classes.
 * 3.5 Rakenduse ülesseadmine testkeskkonda (tähtajaline, 2. etapp) (6)
    * See [potatonet.ee](https://potatonet.ee/).
 * 3.6 Projektiplaan (tähtajaline, 1. etapp) (6)
    * See [project plan](https://github.com/sim642/potatonet/wiki/Project-plan).
    
### Phase 2
 * 1.5 Leheosade hilisem laadimine
    * Instead of loading the entire feed at once, it is loaded [50](https://github.com/sim642/potatonet/blob/phase-2/src/main/java/ee/potatonet/data/PostService.java#L20) posts at the time.
    * Scrolling to the bottom of the page will trigger loading of more posts via AJAX.
 * 1.6 Interaktiivne ehk rakendusesisene abiinfo
    * Focusing the password input in Settings view will show password requirements in a popover.
    * No other input fields on the site require clarifying information.
    * See [`settings.js`](https://github.com/sim642/potatonet/blob/phase-2/src/main/resources/static/js/settings.js).
 * 1.7 AJAX viited (bookmarks)
    * Clicking on a post's time in feed opens a modal window displaying its location (related to "2.5 Veebilehel sisu esitamine kaardil")
    * While the modal window is open, the browser URL is changed to the post's. This can be bookmarked.
    * The bookmarked page contains only that post and its location on a separate page as opposed to in a modal window on top of the feed. This is so for multiple reasons:
       * The bookmarked post might not be in the feed when the bookmark is visited so showing the exact same page as when it was bookmarked possibly requires loading more of the feed (related to "1.5 Leheosade hilisem laadimine"). This, however, is infeasible when the feed contains many posts since the bookmarked one.
       * Allows specific posts to be linked.
    * Browser's back and forward buttons behave intuitively closing and reopening the modal window respectively.
 * 2.3 Autentimine (Google)
    * Existing users can link their user with a Google account in Settings view.
    * This allows logging into the user using Google later.
    * See [`ee.potatonet.oauth.google` package](https://github.com/sim642/potatonet/tree/phase-2/src/main/java/ee/potatonet/oauth/google) for Google authentication details.
 * 2.5 Veebilehel sisu esitamine kaardil
    * Posting allows the user to share location using JS Geolocation API to be saved as the post's location.
    * Statistics view shows all posts' locations aggregated into clusters on a Google Map.
    * Clicking on a post's time in feed opens a modal window displaying its location (related to "1.7 AJAX viited (bookmarks)")
 * 2.6 Võrguühenduseta kasutatav vähemalt osa funktsionaalsust
    * If the feed page is open but creating new posts does not work (e.g. lost internet connection), the posts will be stored in browser's Local Storage.
    * A warning is displayed if there are such posts stored.
    * Locally stored posts are posted in the correct order when again possible. Posting locally stored posts is attempted when:
       * periodically when the page is open,
       * the page is opened some other time,
       * the user tries to make another post.
 * 2.8 Mitmekeelne kasutajaliides
    * Translations are stored in the [`messages` resource bundle](https://github.com/sim642/potatonet/tree/phase-2/src/main/resources/i18n).
    * Logged in users can choose their preferred language in Settings view and is saved in the database.
    * Language information is put into a [browser cookie](https://github.com/sim642/potatonet/blob/phase-2/src/main/java/ee/potatonet/PotatonetApplication.java#L107) after successful login.
 * Jooksvad nõuded
    * See [validation tasks](https://github.com/sim642/potatonet/wiki/Validation-tasks).
    
### Phase 3
 * 1.1 Andmete salvestamine andmebaasi
    * Requirement fulfilled by implementing liking posts.
    * See [`ee.potatonet.data.repository.PostRepository` `@Query` annotated SQL query](https://github.com/sim642/potatonet/blob/phase-3/src/main/java/ee/potatonet/data/repository/PostRepository.java#L27).
    * The previous method will call the [`TOGGLE_LIKE` procedure in `data.sql`](https://github.com/sim642/potatonet/blob/phase-3/src/main/resources/data.sql#L35-L45).
    * The actual `INSERT` statement is used in [`ADD_LIKE` helper procedure in `data.sql`](https://github.com/sim642/potatonet/blob/phase-3/src/main/resources/data.sql#L29).
 * 2.2 Pangalingi kasutamine
    * Donations can be sent via banklink.
    * [Pangalink.net](https://github.com/sim642/Pangalink.net) test service is also hosted on the server at [potatonet.ee:3480](https://potatonet.ee:3480/) for easy testing.
    * Banklinks can be configured in two ways:
       1. Manually by specifying all required details in a configuration file, like [`application-devbank.properties`](https://github.com/sim642/potatonet/blob/phase-3/src/main/resources/application-devbank.properties#L1-L16).
       2. Automatically by specifying Pangalink.net test service URL and API key in a configuration file, like [`application-prodbank.properties`](https://github.com/sim642/potatonet/blob/phase-3/src/main/resources/application-prodbank.properties#L1-L2).
    * See [`ee.potatonet.banklink` package](https://github.com/sim642/potatonet/tree/phase-3/src/main/java/ee/potatonet/banklink) for banklink details.
 * 3.4 Jõudlustestid
    * See [performance testing](https://github.com/sim642/potatonet/wiki/Performance-testing).
 * Jooksvad nõuded
    * See [validation tasks](https://github.com/sim642/potatonet/wiki/Validation-tasks).
    
### Phase 4
 * 3.2 Päringute arvu ja mahu piiramine (st. veebirakenduse optimeerimine, sh. cache päiste kasutamine, Google PageSpeed?)
    * See [optimization](https://github.com/sim642/potatonet/wiki/Optimization).
 * 3.3 Automaattestid
    * [Cucumber](https://cucumber.io/) testing framework was used to write behavioural tests for the web application.
    * [Selenium WebDriver](http://www.seleniumhq.org/projects/webdriver/) was used as the underlying client for navigating in the application and checking the results.
    * The main test logic is in [`features` test resources](https://github.com/sim642/potatonet/tree/phase-4/src/test/resources/features) - each file describes a feature in human-readable form and these steps are ran using the classes in [`ee.potatonet.cucumber` package](https://github.com/sim642/potatonet/tree/phase-4/src/test/java/ee/potatonet/cucumber).
    * The tests cover all the basic functionality: login, logout, redirect, changing settings, posting, liking, commenting, adding and removing friends, etc.
    * Donation and statistics functionality isn't tested.
    * Tests can be run by executing `mvn test` in the project's root directory.

### Phase 5
 * Funktsionaalsus
    * All planned functionality has been added.
 * Jooksvad nõuded
    * [Sitemap](https://potatonet.ee/sitemap) has been added for alternative navigation (WCAG 2.0 AA).
    * See [validation tasks](https://github.com/sim642/potatonet/wiki/Validation-tasks).

### Phase 6
 * Jooksvad nõuded
    * See [validation tasks](https://github.com/sim642/potatonet/wiki/Validation-tasks).

### Phase 7
 * Jooksvad nõuded
    * See [validation tasks](https://github.com/sim642/potatonet/wiki/Validation-tasks).
