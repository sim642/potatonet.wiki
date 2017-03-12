# potatonet Wiki

[Project plan](https://github.com/sim642/potatonet/wiki/Project-plan)

[Phase 1](https://github.com/sim642/potatonet/wiki#phase-1)

[Phase 2](https://github.com/sim642/potatonet/wiki#phase-2)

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
    * Feed will load [50](https://github.com/sim642/potatonet/blob/master/src/main/java/ee/potatonet/data/PostService.java#L20) posts at the time.
    * Scrolling to the bottom of the page will trigger loading additional 50 posts.
    * See [`infinite-scroll`](https://github.com/sim642/potatonet/tree/infinite-scroll) branch.
 * 1.6 Interaktiivne ehk rakendusesisene abiinfo
    * Password requirements will be presented to the user when changing the password in the Settings view.
    * Upon making the password input active, popover will be present with the requirements.
    * See [js/settings.js](https://github.com/sim642/potatonet/blob/master/src/main/resources/static/js/settings.js). 
 * 1.7 AJAX viited (bookmarks)
    * Post location modal can be bookmarked and navigated to/from using the back/forward buttons.
 * 2.3 Autentimine (Google)
    * Google account must be connected in the Settings view.
    * Afterwards, Google account can be used to log in.
    * See [ee.potatonet.oauth.google](https://github.com/sim642/potatonet/tree/master/src/main/java/ee/potatonet/oauth/google) package for implementation details.
 * 2.5 Veebilehel sisu esitamine kaardil
    * Statistics page will show all the post locations aggregated by Google's Marker Clustering.
    * Clicking on the post time in Feed or Profile view will open up a modal showing the location of the post(if location was available)
 * 2.6 Võrguühenduseta kasutatav vähemalt osa funktsionaalsust
    * Browser's local storage is used to store the posts which fail to send(i.e. lost internet connection).
    * Stored posts will be sent in correct order when the internet connection has been restored.
 * 2.8 Mitmekeelne kasutajaliides
    * Translations' resource bundle can be found in the [src/main/resources/i18n](https://github.com/sim642/potatonet/tree/master/src/main/resources/i18n) directory. 
    * Locale information is stored in a [cookie](https://github.com/sim642/potatonet/blob/master/src/main/java/ee/potatonet/PotatonetApplication.java#L106).
 * Jooksvad nõuded
    * See [validation tasks](https://github.com/sim642/potatonet/wiki/Validation-tasks).