SDK Находится в разработке. Основная причиная создания данной репозитории - то что сам Тинькофф предоставляет некоторый SDK только для мобильных приложений, что не совсем удобно для использования в рамках Web приложений.

## Системные требования

Проект написан с использованием:

* Gradle 8.3
* Java 17

## Подключение

Для подключения используется maven репозитория

**maven:**

```
<dependency>
    <groupId>io.github.semperetante</groupId>
    <artifactId>tinkoffsdk</artifactId>
    <version>1.0</version>
</dependency>
```

**gradle:**

```
implementation 'io.github.semperetante:tinkoffsdk:1.0'
```

## Использование

В SDK реализованы методы для работы с [API терминалов](Работа-с-API-для-бизнеса) и методы для работы с [API для бизнеса](wiki/Business.md)