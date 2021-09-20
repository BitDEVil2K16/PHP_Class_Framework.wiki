# Funktionen
Hier were ich eine kurze übersicht der Default Funktionen bereitstellen.

Warum kurz das ist recht Simple ich muss gestehen das ich die Diskusion und Wiki Funktion von Github
für dieses Project nicht so schön finde. Man bekommt keine gute Verknüpfung hin und im Allgemeinen wirk das Sehr schleppend.

Es wird dann halt eine Extendet Dokumentation erschaffen wo man alles sehen kann.

## Die Basics
* [BaseUrl](#baseurl)






#### BaseUrl
Base Url ist ein Helper und somit kann die einfach verwendet werden
```php
<?= BaseUrl() ?>
//Dies würde die Main Url ausgeben https://meineurld.tdl

<?= BaseUrl('meineclass') ?> oder auch <?= BaseUrl('meineclass/index') ?>
//Dies würde die Main Url ausgeben https://meineurld.tdl/meineclass oder https://meineurld.tdl/meineclass/index

/*
eine etwas schwachsinnige otion ist dort urls zu hinterlegen 
was aber im eifer des gefechts passieren kann.
So ne art fallback Option
*/
<?= BaseUrl('https://meineandereurl.tdl') ?>
//Dies würde die Main Url ausgeben https://meineandereurl.tdl
```