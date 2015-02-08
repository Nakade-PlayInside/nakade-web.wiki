Twig ist eine Template Engine, die zu Symfony2 gehört. Der Vorteil gegenüber der antiven Zand Engine ist eine umfassende Auszeichnunsgsprache und die Wiederverwendbarkeit.

## Installation 
Über den _Composer_ wird Twig gezogen

    "require": {
        ...
        "zf-commons/zfc-twig": "dev-master"
    }

Das Modul wird in der _application.config.php_ eingebunden

    'modules' => array(
        ...,
        'ZfcTwig',
        ),

Solange die Views nicht ausschließlich über Twig gerendert werden, können einzelne Views in der _module/config.php_ im view_manager eingebunden werden:


    'view_manager' => array(
        ...
        'template_map' => array(
            'stats/index/tournament' => __DIR__ . '/../view/stats/index/tournament.twig',
            ...
        )
    ),

Danach muss nur noch die entsprechende Twig-Datei im view-Verzeichnis erstellt werden.

## Block Elemente
Mit Twig werden HTML Dokumente als Blöcke erfasst und ausgegeben. Die Blöcke können überschrieben werden.

    {% block noData %}
        {{ translate("No matches found.") }}
    {% endblock %}

## Zend ViewHelper
Die eingebauten ViewHelper, wie _$this->translate()_, _$this->headTitle()_ oder _$this->url()_ werden verkürzt zugegriffen. Man bedient sich auch nicht der Zeigerschreibweise, sondern der alterativen Punktschreibweise:

* translate('YOUR TEXT')
* headTitle('Stats')
* url('stats')

**ACHTUNG!**  
Bei Routen mit Verweis auf eine Action oder gar Übergabe eines Parameters sieht das ganze so aus:

    {{ url('stats', {'action': 'table', 'id': tournament.getId()}) }}

## I18n
Bei der Übersetzung von Texten muss zum einen die config von _PoEdit_ angepasst werden, damit die Twig-views ausgelesen werden.
Außerdem kann die _TextDomain_ entweder hinter jedem übersetzten Text angegeben werden (nicht empfohlen)

    {{ translate('My Tournaments', 'stats') }}

oder die TextDomain wird für alle Views im _bootstrap_ des Moduls gesetzt (JA!):

    public function onBootstrap($events)
    {
        $viewRenderer = $events->getApplication()->getServiceManager()->get('ViewRenderer');
        $viewRenderer->plugin('translate')->setTranslatorTextDomain(__NAMESPACE__);
    }