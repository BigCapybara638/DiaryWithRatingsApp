# Электронный журнал оценок

Учебное Android-приложение на Kotlin и Jetpack Compose. В журнале можно вести список учеников, преподавателей и дисциплин, выставлять оценки и открывать результаты конкретного ученика.

## От записи оценки до экрана ученика

В [Entity.kt](app/src/main/java/com/example/composetraining/data/local/Entity.kt) описаны **4 таблицы Room**.

| Таблица | Роль |
| --- | --- |
| `students` | Данные ученика |
| `teachers` | Преподаватель и связанная дисциплина |
| `discipline` | Название предмета |
| `transactions` | Оценка `point` и пара идентификаторов `studentId`, `disciplineId` |

[MyDao.kt](app/src/main/java/com/example/composetraining/data/local/MyDao.kt) добавляет оценки и выбирает результаты по ученику. [AppModule.kt](app/src/main/java/com/example/composetraining/di/AppModule.kt) подключает реализацию репозитория на Room. В [MainActivity.kt](app/src/main/java/com/example/composetraining/presentation/MainActivity.kt) описаны маршруты экранов, включая переход по идентификатору ученика.

## Как проверить выборку

На тестовых данных создайте двух учеников и один предмет. Выставьте каждому свою оценку, откройте обе карточки по очереди и проверьте, что оценки не смешиваются. Для проверки используйте вымышленные данные.

Для отдельной установки настройте свой проект Firebase и соответствующий `app/google-services.json` для подключённого Gradle-плагина Google Services.

## Запуск на Android

Откройте корень проекта в Android Studio с JDK 17 и Android SDK 36. Выберите модуль `app` и устройство с Android 7.0 (API 24) или новее. [Конфигурация сборки](app/build.gradle.kts).

Сборка debug APK из корня проекта в Windows:

```powershell
.\gradlew.bat :app:assembleDebug
```

В macOS и Linux используйте `sh gradlew :app:assembleDebug`.
