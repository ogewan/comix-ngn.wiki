Comix-ngn uses HTML snippets or templates to allow modular customization for every Webcomic stage.

Currently, there are two HTML templates. *If a template isn't provided, comix-ngn will simply create its own.

**decor.html**
``` html
<div id="location"></div>
<div id="archive">Archive</div>
<div id="me">About Me</div>
```
* The Location DIV will contain the the carousel. **[Required]**
* The Archive DIV will contain a Table of Contents. **[Not Implemented]**
* The Me DIV can contain a customizable About Me Page.
* Any additional DIV can be created as long as it has an ID.

**ctrls.html**
``` html
<!--Not Implemented-->
```
* This will add a formatted control bar for the Webcomic stage.