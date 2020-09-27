Welcome to the tatbash-bot wiki!

# Инструменты
* Разработка ведётся на платформе [Java 11](https://www.oracle.com/java/technologies/javase-jdk11-downloads.html).
* В качестве среды разработки рекомендуется использовать [IntelliJ IDEA](https://www.jetbrains.com/idea/). Бесплатной версии более чем достаточно (CE (Community Edition) - бесплатная версия).
* Система контроля версий - [git](https://git-scm.com/downloads).
* В качестве фреймворка для разработки препдолагается использовать [Spring Boot](https://spring.io/projects/spring-boot).

# Взаимодействие на проекте
* Все проблемы, идеи и улучшения нужно обсуждать в рамках notes или issues на [доске проекта](https://github.com/HuntMark/tatbash-bot/projects/1).

# Идея проекта
Предполагается создать телеграм-бот с простыми функциями:
* перевод татарского текста на русский
* перевод русского текста на татарский

В качестве "движка", который будет переводить, можно взять https://translate.yandex.ru/. Там есть [REST API](https://ru.wikipedia.org/wiki/REST), который можно использовать, но с определёнными оговорками в лицензии.