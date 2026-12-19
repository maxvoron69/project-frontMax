# project-frontMax

Веб-приложение «RPG»: REST API и интерфейс для управления игроками — итоговая задача курса по веб-разработке (JavaRush).

## Возможности

- сущность игрока `Player` с расой (`Race`) и профессией (`Profession`)
- полный CRUD: создание, просмотр списка с пагинацией и фильтрами, редактирование, удаление
- слои Controller → Service → Repository (`PlayerController`, `PlayerService`, `PlayerRepository`)
- хранилище игроков в памяти, инициализация контекста Spring (`AppConfig`, `MyWebAppInit`, `WebConfig`)
- вью на JSP/Thymeleaf + CSS (`webapp`)

## Стек

- Java, Maven (war)
- Spring (core, webmvc), Servlet API, JSTL, Thymeleaf, Jackson

## Запуск

```bash
mvn package
```

Полученный war развернуть в Tomcat (или запустить из IntelliJ IDEA с настроенным Tomcat).
