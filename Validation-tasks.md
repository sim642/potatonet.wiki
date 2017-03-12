### (X)HTML kehtivus
Verified (X)HTML validity for every single navigable page using the [browser plugin for Firefox](https://addons.mozilla.org/nn-no/firefox/addon/html-validator/).

### CSS kehtivus

Bootstrap developers have explicitly stated that they use some non-standardized [browser hacks](http://browserhacks.com/) to guarantee better support for a wider range of browsers.

We feel that it is not necessary to disable these compatibility hacks in order to compensate for CSS validation which in reality does not give us better browser support.
 
Additional information:
http://getbootstrap.com/getting-started/#support-validators

### Kujundus, sisu ja loogika on eraldatud
All CSS style elements are in separate files(see /src/main/resources/static/css/). No inline CSS is present in HTML templates.

Inlined JavaScript is used in user, post, settings, feed and statistics templates.
It's sole function is to make the data put to the view available for the static JS script.  

### WCAG 2.0 standard

### Brauseri tugi

- Desktop
    - [x] Chrome 56.0
    - [x] IE 11.0
    - [x] Chrome 55.0
    - [x] Firefox 51
    - [ ] Chrome 45.0
    - [x] Edge 14
    - [x] Firefox 52 
- Mobile
    - [ ] Chrome 52.0
    - [ ] Safari 10.0
    - [x] Chrome 56.0
    - [x] Android Browser 4.0
    - [ ] Safari 602
    - [ ] Chrome 44.0
    - [x] Firefox 51
       
Ticked elements are ones which are manually tested. Rest were tested using http://browsershots.org/

### Aknasuuruste tugi 
   - [x] 1366x768
   - [x] 1024x768
   - [x] 1280x800
   - [x] 768x1024
   - [x] 1280x1024
   - [x] 1920x1080
   - [x] 1440x900
   - [x] 320x480
   
### Heade praktikate järgimine
#### Veebilehitseja edasi-tagasi nuppude tugi (ka Javascriptiga uuendatud lehtede korral)
#### Paroole ei tohi olla koodihoidlas
Production environment password/certificate elements are not publicly available.

External properties file which contains the secret elements is only available in the production server which is attached to the application upon startup using [Spring](http://docs.spring.io/spring-boot/docs/current/reference/html/boot-features-external-config.html#boot-features-external-config-application-property-files).
#### SQL päringud on parametriseeritud
Query parametrization is also handled by [Spring Repositories](http://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/stereotype/Repository.html). 
#### XSS tõrje
Thymeleaf in conjunction with Spring escapes the user input in order to prevent XSS.

This can be verified by simply putting the following into a feed post and checking the source of the page after posting.
```
<script>alert("No XSS?");</script>
```
    
#### Rakendus ei teosta INSERT ega UPDATE päringuid (protseduuride kasutamine andmete muutmiseks)
No INSERT or UPDATE queries are done in the project. 
This functionality is achieved by the usage of [Spring Repositories](http://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/stereotype/Repository.html). 
#### Rakendus ei teosta SELECT päringuid mittekonstantsetel tabelitel (vaadete kasutamine andmete pärimiseks) 

#### POST, GET, PUT, HEAD jt. käskude korrektne kasutamine
HTTP method usage is restricted by Spring's annotations(GetMapping, PostMapping, PutMapping, DeleteMapping).
All other request methods will result in a 405 Method Not Allowed HTTP error.
#### URI-de korrektne kasutamine
Application does follow the RESTful principals. 
See `restful` branch for development and ee.potatonet.controller package for HTTP endpoint mappings.
#### Põhifunktsionaalsus töötab ka Javascriptita <sub><sup><sub><sup><sub><sup>wtf, No Javascript in 2017?</sup></sub></sup></sub></sup></sub>
Most of the functionality can be used without JavaScript.

#### Suhtühikute kasutamine absoluutsete asemel
#### Aknalaiusega arvestav CSS (veebilehe sisu ümber paigutamine veebilehitseja akna laiust arvestdes) 
#### Koodi dokumenteerimine 