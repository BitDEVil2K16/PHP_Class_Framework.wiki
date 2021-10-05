# Funktionen
Hier were ich eine kurze übersicht der Default Funktionen bereitstellen.

Warum kurz das ist recht Simpel ich muss gestehen das ich die Diskusion und Wiki Funktion von Github
für dieses Project nicht so schön finde. Man bekommt keine gute Verknüpfung hin und im Allgemeinen wirk das Sehr schleppend.

Es wird dann halt eine Extendet Dokumentation erschaffen, wo man alles sehen kann.

## Die Basics
* [BaseUrl](#baseurl)
* [AnjaScript](#anjascript)


#### BaseUrl
Base Url ist ein Helper und somit kann die einfach verwendet werden
```php
<?= BaseUrl() ?>
//Dies würde die Main Url ausgeben https://meineurld.tdl

<?= BaseUrl('meineclass') ?> oder auch <?= BaseUrl('meineclass/index') ?>
//Dies würde die Url ausgeben https://meineurld.tdl/meineclass oder https://meineurld.tdl/meineclass/index

/*
eine etwas schwachsinnige option ist dort urls zu hinterlegen 
was aber im eifer des gefechts passieren kann.
So ne art fallback Option
*/
<?= BaseUrl('https://meineandereurl.tdl') ?>
//Dies würde die Url ausgeben https://meineandereurl.tdl
```

#### AnjaScript
Base Url ist ein Helper und somit kann die einfach verwendet werden
```php
    // Beispiel js Librarys
    <?= $this->anjascript->jQuery() ?>
    <?= $this->anjascript->jQueryUi() ?>
    // Würde Jquery und jQueryUi in der Heute Aktuellsten Version verlinken 
    // und damit im gesamten System nutzbar machen
    <?= $this->anjascript->higlightjs('github-dark-dimmed') ?>
    // Der Paramater 'github-dark-dimmed' bezeichnet den zu verwendenen Skin alle Skins/Styles sind hier zu finden
    // Die zusatz angabe ist der Skin der genutzt werden soll für HiglightJs
    // Weitere angaben sind auch bei Jquery und Co verfügbar
    // Da ist es bei JqueryUi nur minimal anders es würde die version und skin benötigen
    // Beispiele:
    <?= $this->anjascript->jQuery('3.6.0') ?>
    <?= $this->anjascript->jQueryUi('1.12.1','sunny') ?>
```
[higlightjs Styles](https://github.com/BitDEVil2K16/PHP_Class_Framework/tree/main/plugins/highlightjs/styles)