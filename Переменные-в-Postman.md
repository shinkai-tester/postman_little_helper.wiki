## Переменные в Postman

Postman предоставляет возможность использования переменных для хранения и передачи данных в рамках коллекций, запросов и среды.

Переменные в Postman обозначаются с помощью двойных фигурных скобок, например {{variable}}. Они могут быть использованы в любом месте запроса, включая URL, заголовки, тело запроса и тесты.

<img src="https://github.com/shinkai-tester/postman_little_helper/assets/57576102/25c1df3d-e5a7-4785-b3f3-34928ac7b270" alt="variables" width="400">

❇️ [**Dynamic variables**](https://learning.postman.com/docs/writing-scripts/script-references/variables-list/)
Динамические переменные позволяют генерировать случайные или уникальные значения во время выполнения запроса. Postman предлагает различные функции, такие как {{$randomInt}}, {{$timestamp}}, {{$guid}} и другие для генерации динамических значений.
Для такого типа переменных используется библиотека [Faker](https://www.npmjs.com/package/@faker-js/faker).

`pm.variables.replaceIn('{{$randomFullName}}')` – такая запись используется в pre-request или test scripts.

❇️ **Local variables**
Локальные переменные доступны только в рамках одного запроса и используются для временного хранения данных, которые могут быть использованы в других частях того же запроса, таких как URL, заголовки или тело запроса.

❇️ [**Переменные из файла - data**](https://learning.postman.com/docs/collections/running-collections/working-with-data-files/)

Переменные данных (Data variables) могут быть получены из внешних файлов CSV или JSON. Они позволяют определить наборы данных, которые можно использовать при выполнении коллекций с помощью Newman или Collection Runner. Значения переменных данных имеют текущее значение, которое не сохраняется после выполнения запроса или коллекции.

<img width="529" alt="request_data_vars" src="https://github.com/shinkai-tester/postman_little_helper/assets/57576102/e12e62f6-a7e1-4db7-8dab-73506402f774"><img width="529" alt="console_log_data_vars" src="https://github.com/shinkai-tester/postman_little_helper/assets/57576102/b1deee80-041e-4358-b261-edb35f05c914">

<img width="810" alt="select_file" src="https://github.com/shinkai-tester/postman_little_helper/assets/57576102/a1e5736e-1dc6-40bb-8c26-a4e12946589c">

<img width="810" alt="console_data_vars" src="https://github.com/shinkai-tester/postman_little_helper/assets/57576102/d5059408-d2e1-49da-9969-b89528980de8">

❇️ **Environment variables**

Это глобальные переменные, которые можно определить в Postman и использовать в разных коллекциях и запросах. Они позволяют хранить конфиденциальную информацию, такую как токены доступа или секреты, и использовать их в различных запросах и скриптах.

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

<img src="https://github.com/shinkai-tester/postman_little_helper/assets/57576102/8d246ff6-a27f-40cb-bf25-3dfffedf4847" alt="Environment quick look" width="600"><img src="https://github.com/shinkai-tester/postman_little_helper/assets/57576102/823fda1c-d591-4c05-a29a-6291df8c0c31" alt="Edit in Environment quick look" width="600">

---

<img src="https://github.com/shinkai-tester/postman_little_helper/assets/57576102/e829c4b7-2985-43b2-8aab-ba00fd8ef62f" alt="Environments list" width="300">

<img src="https://github.com/shinkai-tester/postman_little_helper/assets/57576102/8ebfd7a8-10ce-43f0-a7c0-665ff64ef96e" alt="Users env variables" width="910">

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

<img src="https://github.com/shinkai-tester/postman_little_helper/assets/57576102/0aa00af9-2d3b-4607-aed7-d9a214ca61c2" alt="Collection vars" width="800">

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

<img src="https://github.com/shinkai-tester/postman_little_helper/assets/57576102/5bb8b7f7-361f-4298-ad98-8f20eb162539" alt="Global vars" width="800">
