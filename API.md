## админские урлы (prefix = `/admin`)
* `/schema/{schemaId}/summary` = сводка по курсу, возвращает объект [summary](https://github.com/Alexjsja/SpringTaskManager/blob/remaster/src/main/java/com/bestSpringApplication/taskManager/models/classes/Summary.java)
* `/schema/{schemaId}/candidates` = возвращает список студентов, которым еще не назначена эта схема
* `/schema/{schemaId}/state` = состояние курса у каждого назначенного студента, возвращает список объектов [UserTaskState](https://github.com/Alexjsja/SpringTaskManager/blob/remaster/src/main/java/com/bestSpringApplication/taskManager/models/entities/UserTaskState.java)
* `/schema/{schemaId}/addTo/user/{userId}` = назначение студента на курс, возвращает ответ со статусом 200
* `/schema/{schemaId}/addTo/group/groupId}` = назначение группы на курс, возвращает ответ со статусом 200
* `/tasks/unconfirmed` = рапорты о готовности заданий студентов, возвращает список [StudyTask](https://github.com/Alexjsja/SpringTaskManager/blob/remaster/src/main/java/com/bestSpringApplication/taskManager/models/classes/StudyTask.java)
* `/user/{userId}/schema/{schemaId}/task/{taskId}` = принимает два _query_ `setStatus` и/или `setPercentComplete`, возвращает ответ со статусом 200
* `/user/{userId}/schemas` = возвращает список корневых [заданий](https://github.com/Alexjsja/SpringTaskManager/blob/remaster/src/main/java/com/bestSpringApplication/taskManager/models/classes/StudyTask.java), соостветствующих курсу
* `/user/{userId}/schema/{schemaId}/summary` = возвращает объект [summary](https://github.com/Alexjsja/SpringTaskManager/blob/remaster/src/main/java/com/bestSpringApplication/taskManager/models/classes/Summary.java), от всех заданий студента из конкретного курса
* `/user/{userId}/schema/{schemaId}/state` = возвращает список [состояний](https://github.com/Alexjsja/SpringTaskManager/blob/remaster/src/main/java/com/bestSpringApplication/taskManager/models/entities/UserTaskState.java) заданий конкретной схемы студента
* `/user/{userId}/schema/{schemaId}/opened` = возвращает список [заданий ](https://github.com/Alexjsja/SpringTaskManager/blob/remaster/src/main/java/com/bestSpringApplication/taskManager/models/classes/StudyTask.java), которые на данный момент выполняет студент
***

## урлы студента (prefix = `/study`)
(id студента берется из cookie)
* `/schemas/opened` = возвращает список корневых [заданий](https://github.com/Alexjsja/SpringTaskManager/blob/remaster/src/main/java/com/bestSpringApplication/taskManager/models/classes/StudyTask.java), соостветствующих курсам, которые открыты студенту
* `/tasks/opened` =  возвращает список [заданий ](https://github.com/Alexjsja/SpringTaskManager/blob/remaster/src/main/java/com/bestSpringApplication/taskManager/models/classes/StudyTask.java), которые на данный момент выполняет студент
* `/tasks/available` =  возвращает список [заданий ](https://github.com/Alexjsja/SpringTaskManager/blob/remaster/src/main/java/com/bestSpringApplication/taskManager/models/classes/StudyTask.java), которые студент может начать
* `/schema/{schemaId}/state` = возвращает список [состояний](https://github.com/Alexjsja/SpringTaskManager/blob/remaster/src/main/java/com/bestSpringApplication/taskManager/models/entities/UserTaskState.java) заданий конкретного курса студента
* `/schema/{schemaId}/tasks/opened` = возвращает список [заданий ](https://github.com/Alexjsja/SpringTaskManager/blob/remaster/src/main/java/com/bestSpringApplication/taskManager/models/classes/StudyTask.java), которые на данный момент выполняет студент в конкретном курсе
* `/schema/{schemaId}/tasks/available` = возвращает список [заданий ](https://github.com/Alexjsja/SpringTaskManager/blob/remaster/src/main/java/com/bestSpringApplication/taskManager/models/classes/StudyTask.java), которые студент может начать в конкретном курсе
* `/schema/{schemaId}/task/{taskId}/finish` = отправляет задание на проверку преподователю, возвращает статус 200
* `/schema/{schemaId}/task/{taskId}/start` = позволяет начать задание, если выполнены все предыдущие
***
## общие урлы
* `/schemas`
  * GET = возвращает список корневых [заданий](https://github.com/Alexjsja/SpringTaskManager/blob/remaster/src/main/java/com/bestSpringApplication/taskManager/models/classes/StudyTask.java), всех доступных курсов
  * POST = принимает XML файл курса, возвращает статус 200
* `/schemas/files` = возвращает имена XML файлов, для последующего скачиваня через [StaticResolver](https://github.com/Alexjsja/SpringTaskManager/blob/remaster/src/main/java/com/bestSpringApplication/taskManager/Controllers/StaticResolver.java)
* `/schema/{schemaId}` = возвращает объект [учебного курса](https://github.com/Alexjsja/SpringTaskManager/blob/remaster/src/main/java/com/bestSpringApplication/taskManager/models/classes/StudySchema.java)
* `/statuses/ru` = возвращает русские статусы заданий
# В случае неправильного запроса или ошибки сервера 
## возвращается объект [ошибки](https://github.com/Alexjsja/SpringTaskManager/blob/remaster/src/main/java/com/bestSpringApplication/taskManager/utils/exceptions/forClient/ErrorMessage.java) с соответствующими статусами