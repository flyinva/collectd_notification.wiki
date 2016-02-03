# Gestion des notifications de collectd

[collectd](http://collectd.org) peut charger des [modules Python](https://collectd.org/documentation/manpages/collectd-python.5.shtml) pour étendre ces fonctionnalités. Le module ``collectd_notification`` permet d'envoyer les [notifications de collectd](https://collectd.org/wiki/index.php/Notifications_and_thresholds) de diverses manières :

1. Un outil de supervision via le protocole [NSCA](https://exchange.nagios.org/directory/Addons/Passive-Checks/NSCA--2D-Nagios-Service-Check-Acceptor/details)
2. Un fichier JSON dans le but d'obtenir un état des éléments pour lesquels collectd gère les notifications

