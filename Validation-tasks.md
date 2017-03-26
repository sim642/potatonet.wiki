### (X)HTML kehtivus
Verified (X)HTML validity for every single navigable page using the [browser plugin for Firefox](https://addons.mozilla.org/nn-no/firefox/addon/html-validator/).

### CSS kehtivus
A fork of Bootstrap 3.3.7 was created where all CSS validation errors were fixed: https://github.com/sim642/bootstrap/tree/v3.3.7-valid. Changes were made in Less source files, compiled to CSS, minified and imported back into our project.

### Kujundus, sisu ja loogika on eraldatud
All CSS style elements are in separate files(see /src/main/resources/static/css/). No inline CSS is present in HTML templates.

Inlined JavaScript is used in user, post, settings, feed and statistics templates.
It's sole function is to make the data put to the view available for the static JS script.  

### WCAG 2.0 standard
[AChecker](http://achecker.ca/checker/index.php) false positives:
1. On user profile page, e.g. `/users/1` (template `user.html`):
    > Check 37: Header nesting - header following `h1` is incorrect.
    >
    > Line 128, Column 21: 
    > ```html
    > <h1>Veiko Kääp</h1>
    > ```
    
    The header following `h1` is `h4` inside the post location map's modal window:
    ```html
    <h4 class="modal-title">Post location</h4>
    ```
    The `h4` is in a completely different place in the document (`h1` in the beginning, `h4` at the end) and also not visible by default, only when a post's location is viewed (which hides the rest of the page). For these reasons the headings do not actually belong together and thus one shouldn't be the subheading of another as the validator requires.

2. On settings page, i.e. `/settings` (template `settings.html`):
    > Check 204: `input` element, `type` of "radio", has no text in `label`.
    > Check 188: Label text is empty.
    >
    > Line 170, Column 37:
    > ```html
    > <input id="EN" value="EN" type="radio" name="language" checked="checked">
    > ```
    > Line 173, Column 37:
    > ```html
    > <input id="EE" value="EE" type="radio" name="language">
    > ```
    
    The actual surrounding code is:
    ```html
    <label class="btn btn-default active">
       <input id="EN" value="EN" type="radio" name="language" checked="checked">
       <span>English</span>
    </label>
    <label class="btn btn-default">
       <input id="EE" value="EE" type="radio" name="language">
       <span>Eesti</span>
    </label>
    ```
    
    Check 204 help text allows as one option:
    > 7. The input element is contained by a label element.
    > 8. Check if the label contains text.
    
    Thus the actual code is valid but the validator fails to see the surrounding `label` and the text within it. 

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