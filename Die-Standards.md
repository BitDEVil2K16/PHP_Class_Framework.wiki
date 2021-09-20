# Controller
Der Standard Controller hat folgenden Code:
```php
<?php if (!defined('BASEPATH')) exit('No direct script access allowed');

class /*Dein Class Name*/TestController extends MainCore{
    public function __construct()
    {
        parent::__construct(); 
    }

    /* Index oder auch Startseite für den Controller */
    public function index(){
        $dataHead['title'] = "TestController Index";
        $this->LoadView("_defaults/_header", $dataHead);
        $this->LoadView("testcontroller/index"); //
        $this->LoadView("_defaults/_footer");
    }
}
```
Das Beispiel würde die Seite so aussehen lassen ``https://deineseite.tdl/testcontroller`` was dann versuchen würde das View testcontroller/index.php auf zu rufen!

# View
Views bzw. die Seite die später im Browser sichtbar ist kommt immer auf dem Server in das Verzeichnis ``rootfolder/pages/(testcontroller/index.php)``
die Funktion index steht für den Seiten Namen sollte man eine Funktion zusätzlich erstellen zB.
```php
    public function blabla(){
        $dataHead['title'] = "TestController Index";
        $this->LoadView("_defaults/_header", $dataHead);
        $this->LoadView("testcontroller/dasistnurblabla"); //
        $this->LoadView("_defaults/_footer");
    }
```

würde beim Aufruf von ``https://deineseite.tdl/testcontroller/blabla`` versuchen das View ``rootfolder/pages/(testcontroller/dasistnurblabla.php)`` zu laden und aus zu geben.

In einem View hat man zugriff auf alle Helper / Classes etc. 

**Ein index muss es immer geben** 
- allerdings kann man da auch einfach die Redirect Funktion nutzen zu einem Anderen Controller oder aber das Index als Landing Page nutzen mit Links zu den Anderen Funktionen im Controller oder man nutzt eine Sidebar etc..