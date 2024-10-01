## Переменные в Postman

Postman предоставляет возможность использования переменных для хранения и передачи данных в рамках коллекций, запросов и среды.

Переменные в Postman обозначаются с помощью двойных фигурных скобок, например {{variable}}. Они могут быть использованы в любом месте запроса, включая URL, заголовки, тело запроса и тесты.

<img src="https://github.com/user-attachments/assets/e35f29f1-24bf-466d-89a4-7a7b8fd64efd" alt="variables" width="600">

❇️ [**Dynamic variables**](https://learning.postman.com/docs/writing-scripts/script-references/variables-list/)
Динамические переменные позволяют генерировать случайные или уникальные значения во время выполнения запроса. Postman предлагает различные функции, такие как {{$randomInt}}, {{$timestamp}}, {{$guid}} и другие для генерации динамических значений.
Для такого типа переменных используется библиотека [Faker](https://www.npmjs.com/package/@faker-js/faker).

`pm.variables.replaceIn('{{$randomFullName}}')` – такая запись используется в pre-request или test scripts.

❇️ **Local variables**
Локальные переменные доступны только в рамках одного запроса и используются для временного хранения данных, которые могут быть использованы в других частях того же запроса, таких как URL, заголовки или тело запроса.

❇️ [**Переменные из файла - data**](https://learning.postman.com/docs/collections/running-collections/working-with-data-files/)

Переменные данных (Data variables) могут быть получены из внешних файлов CSV или JSON. Они позволяют определить наборы данных, которые можно использовать при выполнении коллекций с помощью Newman или Collection Runner. Значения переменных данных имеют текущее значение, которое не сохраняется после выполнения запроса или коллекции.

❇️ **Environment variables**

Это глобальные переменные, которые можно определить в Postman и использовать в разных коллекциях и запросах.

Вы можете создать переменную среды с помощью метода set. Укажите ключ (имя) переменной и соответствующее значение, которое вы хотите присвоить переменной:
```javascript
pm.environment.set("key", "value");
```
Чтобы получить значение переменной среды, вы можете использовать методы get. Укажите ключ (имя) переменной, и метод вернет соответствующее значение:
```javascript
pm.environment.get(“key”);
pm.variables.get(“key”);
```
Чтобы удалить переменную среды, используйте метод unset. Укажите ключ (имя) переменной, которую вы хотите удалить:
```javascript
pm.environment.unset(“key”);
```
Переменные среды в Postman можно создавать не только с помощью скриптов, но и через GUI:

<img src="https://github.com/user-attachments/assets/48445727-437c-4cc5-a250-827e3644088b" alt="Environment quick look" width="400">

---

<img src="https://github.com/shinkai-tester/postman_little_helper/assets/57576102/e829c4b7-2985-43b2-8aab-ba00fd8ef62f" alt="Environments list" width="300"><img src="https://github.com/shinkai-tester/postman_little_helper/assets/57576102/8ebfd7a8-10ce-43f0-a7c0-665ff64ef96e" alt="Users env variables" width="800">

После создания переменной среды через GUI вы можете получить ее значение с помощью методов pm.environment.get("key") или pm.variables.get("key"), как указано ранее.

❇️ **Collection variables**

Это переменные, которые определены в рамках конкретной коллекции и могут быть использованы во всех запросах этой коллекции. Они предоставляют удобный способ для передачи общих данных между запросами в рамках одной коллекции.

Код для создания, получения значения и удаления переменной:

```javascript
// создание переменной
pm.collectionVariables.set("coll_var", "variable_value");

// получение значения переменной
pm.variables.get("coll_var");
pm.collectionVariables.get("coll_var");

// удаление переменной
pm.collectionVariables.unset("variable_key");
```

Также переменными коллекции можно управлять через GUI Postman:

<img src="https://github.com/user-attachments/assets/15705294-a520-43b0-b0d0-dbbb2ee559cf" alt="Collection vars" width="900">

❇️ **Global variables**

Глобальные переменные в Postman позволяют хранить и использовать данные, которые могут быть доступны в рамках всего рабочего пространства или проекта. Они могут использоваться в любой коллекции или запросе внутри вашего рабочего пространства.

Код для создания, получения значения и удаления переменной:

```javascript
// создание переменной
pm.globals.set(“key”, “value”);

// получение значения переменной
pm.globals.get(“key”);
pm.variables.get(“key”);

// удаление переменной
pm.globals.unset(“key”);
```

Также глобальными переменными можно управлять через GUI Postman:

<img src="https://github.com/user-attachments/assets/0d97727e-4af2-4817-95cb-2f87f9f4ebfe" alt="Global vars" width="500">

🔒 **Vault variables**

Это защищенные переменные, предназначенные для хранения чувствительных данных, таких как API-ключи, пароли и токены. Эти переменные хранятся только локально и не синхронизируются с облаком Postman.

Подробнее о vault переменных можно почитать в [официальной документации](https://learning.postman.com/docs/sending-requests/postman-vault/postman-vault-secrets/).

<img src="https://github.com/user-attachments/assets/c9a548bf-e7c6-41b8-8960-f75a28078b66" alt="Vault view" width="500">

<img src="https://github.com/user-attachments/assets/6426d779-c76f-48e1-9f13-b29e856a3e09" alt="Vault vars" width="800">

