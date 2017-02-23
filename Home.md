# potatonet Wiki

[Project plan](https://github.com/sim642/potatonet/wiki/Project-plan)

## Implemented techniques

### Phase 1
 * 1.1 Andmete salvestamine andmebaasi (1)
    * HSQLDB is embedded by Spring Boot.
    * Model objects (in `src/main/java/ee/potatonet/data/`) are described using Hibernate.
    * Repositories (in `src/main/java/ee/potatonet/data/repos`) are resposible for generating the necessary queries.
 * 1.2 Andmebaasi andmete esitamine (sh. JOIN lause) (1)
    * See `ee.potatonet.data.repos.PostRepository` `@Query` annotated SQL query.
 * 1.3 Agregeeritud andmete esitamine (1)
    * Aggregation also provided by Spring repositories.
 * 1.4 Javascript-ga lehel muudatuste tegemine vastusena kasutaja tegevustele (1) 
 * 1.8 Meldimise (i.k. log in) järel näidatakse lehte, millele kasutaja soovis minna (1)
    * Functionality was achieved by extending Spring's default redirect strategy. 
    * See `DomainRedirectStrategy` class.
 * 1.9 CDN failide test: kui CDN serverile ligipääs puudub kasutatakse kohalikku faili (1)
    * CDN failover functionality is provided by [FallbackJS](https://github.com/dolox/fallback) library.
    * JS code for fallback can be observed by inspecting the `fallback` prefixed JS files in the `src/main/resources/static/js/` directory.
    * Every view template has the CDN fallback functionality attached via master template.
 * 1.10 Rakenduse koodirepositooriumi üles seadmine (tähtajaline, 1. etapp) (1)
    * See [this repository](https://github.com/sim642/potatonet/).
 * 2.1 Andmete surumine (st. data push) (3)
    * Websocket is used to update posts in the main feed.
    * Posts done by friends causes the feed to be updated automatically. 
 * 2.4 AJAX kasutamine (3)
    * AJAX is used to display the post in user's own feed after submitting the post.
 * 2.7 XML-põhiste keelte kooskasutus (3)
    * This requirement fulfilled by the usage of Thymeleaf templating engine. 
    * See `src/main/resources/templates`.
 * 2.9 Autoriseerimine (st. ainult meldinutele kättesaadav funktsionaalsus ja sisu) (3)
    * All of the application's content is accessible only by registered users.
 * 2.10 Prototüüp (tähtajaline, 1. etapp) (3)
    * See initial prototype in the `prototype/` directory located in the project's root directory.
 * 3.1 Autentimine (ID-kaart) (6)
    * See `ee.potatonet.X509AuthenticationServer` class for implementation details.
 * 3.5 Rakenduse ülesseadmine testkeskkonda (tähtajaline, 2. etapp) (6)
    * See [potatonet.ee](potatonet.ee).
 * 3.6 Projektiplaan (tähtajaline, 1. etapp) (6)
    * See [project plan](https://github.com/sim642/potatonet/wiki/Project-plan).
 