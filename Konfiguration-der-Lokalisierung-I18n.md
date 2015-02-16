Über die Lokalisierung können Texte, Datum, Währungen uvm sprachabhängig dargestellt werden. Dafür werden übersetzte Sprachdateien (.po), aber auch eine Locale, wie zB de_DE und die Text Domain benötigt.
Letztere ergibt sich aus dem Namespace des Moduls.
Die Sprachdateien werden mit gettext über das PoEdit direkt aus dem Quelltext herausgezogen. 

## Locale festlegen
Das wird an zentraler Stelle, die bei jedem Zugriff durchlaufen wird, gemacht: im Module::onBootstrap der App. Das Modul Application stellt ja das Gerüst da und ist daher die geeignete Stelle.
 
Ist der Benutzer eingeloggt, wird aus dem Userprofil die Locale gezogen, falls diese gesetzt ist. 
  
    private function getLocale(AuthenticationService $authService)
    {
        $locale = $this->getLocaleFromIdentity($authService);
        if (is_null($locale)) {
           $locale = $this->getLocaleByBrowser();
        }
        return $locale;
    }

Anderenfalls wird die Locale über die Browsereinstellung bestimmt. Ist das nicht erfolgreich, wird _en_US_ als Default genommen. Dies überschreibt die locale in der glogal.php.

## Setzen der Locale
Die Locale wird im Translator gesetzt. Damit werden die Helper für View und ggf Form gesetzt.  
 
     $viewRenderer = $events->getApplication()->getServiceManager()->get('ViewRenderer');
     $plugIn = $viewRenderer->plugin('translate');
     $plugIn->setTranslator($translator, __NAMESPACE__);

Die TextDomain wird über den Namespace initialisiert, muss aber in jedem Modul::onBoostrap passend neu gesetzt werden. 

     $plugIn->setTranslatorTextDomain(__NAMESPACE__);
