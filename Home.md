# Добро пожаловать в раздел ЧаВо проекта Open Source Routing Machine (OSRM)

Open Source Routing Machine строит кратчайшие маршруты по графам дорог. Этот продукт был разработан и адаптирован для работы  с картографическими данными из проекта OpenStreetMap.

* Описание [[API сервера|Server-API-v5,-current]].


Посмотрите развернутый [демо сервер](http://map.project-osrm.org/). Для вопросов используйте списки рассылки [mailing list](http://lists.openstreetmap.org/listinfo/osrm-talk).

1. Установка и конфигурация
 * [[Сборка|Сборка проекта OSRM]]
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
5. Разработка
 * [[Основные принципы|Coding-Standards]]
 * [[Пакеты тестов|Cucumber-Test-Suite]]
 * [[Сообщения об ошибках|Debugging]]
 * [[Комментарии в коде|Code-Review]]
