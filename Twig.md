Twig ist eine Template Engine, die zu Symfony2 gehört. Der Vorteil gegenüber der antiven Zand Engine ist eine umfassende Auszeichnunsgsprache und die Wiederverwendbarkeit.

## Installation 
Über den Composer wird Twig gezogen

`"require": {
        ...
        "zf-commons/zfc-twig": "dev-master"
  }`

Das Modul wird in der application.config.php eingebunden

 `'modules' => array(`
        `...`
        `'ZfcTwig',`
        `),`

Solange die Views nicht ausschließlich über Twig gerendert werden, können einzelne Views in der module/config.php im view_manager eingebunden werden:


`'view_manager' => array(`
        `...`
        `'template_map' => array(`
            `'stats/index/tournament' => __DIR__ .`
                `'/../view/stats/index/tournament.twig',`
            `...`
        `),`
        `...`
    `),`