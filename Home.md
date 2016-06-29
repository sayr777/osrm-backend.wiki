# Добро пожаловать в раздел ЧаВо проекта Open Source Routing Machine (OSRM)

Open Source Routing Machine строит кратчайшие маршруты по графам дорог. Этот продукт был разработан и адаптирован для работы  с картографическими данными из проекта OpenStreetMap.

* [[Основные инструкции|Running-OSRM]] to get the toolchain up and running.
* Документация [[server API|Server-API-v5,-current]].
* Проекты [[использующие OSRM|Websites-and-projects-using-OSRM]].
* Посмотрите эти ресурсы [all wiki pages](https://github.com/DennisOSRM/Project-OSRM/wiki/_pages).

Посмотрите развернутую систему [online demo](http://map.project-osrm.org/). Для вопросов используйте списки рассылки [mailing list](http://lists.openstreetmap.org/listinfo/osrm-talk).

1. Установка и конфигурация
 * [[Сборка|Building-OSRM]]
 * [[Работа|Running-OSRM]]
 * Установка [[в облаке Amazon EC2|Building-and-Running-OSRM-on-EC2]]
 * Развертывание [[using Chef|Deployment-using-Chef]]
 * Конфигурация и использование [[Shared Memory|Configuring-and-using-Shared-Memory]]
 * [[Integrating third party raster data|Integrating third party raster data]]
2. Публичный демо сервер
 * [[Demo server]] and its [[API usage policy|Api-usage-policy]]
 * [[Временные затраты на обработку данных|Data-processing-timings]]
4. Документация
  * [Profiles](https://github.com/Project-OSRM/osrm-backend/blob/master/docs/profiles.md)
  * [HTTP API](https://github.com/Project-OSRM/osrm-backend/blob/master/docs/http.md) of `osrm-routed` 
  * [C++ библиотеки API](https://github.com/Project-OSRM/osrm-backend/blob/master/docs/libosrm.md) of `libosrm`
  * [[Nodejs библиотеки API|node-osrm-api]] of `node-osrm`
  * Internals
    * [[Graph representation|Graph-representation]]
    * [[Quick start to Code|Quick-start-to-Code]]
5. Development
 * [[Основные принципы|Coding-Standards]]
 * [[Cucumber test suite|Cucumber-Test-Suite]]
 * [[Debugging routing errors|Debugging]]
 * [[Code Review|Code-Review]]
