## Валидация JSON схемы

В Postman вы можете провалидировать ответ сервера по JSON-схеме. Для написания тестов на валидацию используется библиотека [Ajv](https://www.npmjs.com/package/ajv).

Для составления JSON-схемы существуют несколько подходов:

1. **Изучение документации по API**: Если у вас есть доступ к документации по API, изучите ее внимательно. Она поможет вам понять, как должен выглядеть ответ от сервера, какие параметры обязательны, а какие нет, а также какие типы данных у параметров.

2. **Использование JSON Schema Tool**: Рекомендуется воспользоваться инструментом [JSON Schema Tool](https://jsonschema.net/). Вы можете ввести пример ответа от сервера и получить схему в формате JSON. Затем проанализируйте полученную схему и доработайте ее согласно руководству [Understanding JSON Schema](https://json-schema.org/understanding-json-schema/).

![JSON Schema Tool](https://github.com/shinkai-tester/postman_little_helper/assets/57576102/b953dec5-a1d6-44d9-a36d-57a2dad1722c)



Вот пример кода для написания теста на валидацию JSON схемы в Postman:

```javascript
// Валидация JSON схемы

const createNewItemSchema = {
    "$schema": "http://json-schema.org/draft-07/schema",
    "type": "object",
	"required": [
		"method",
		"status",
		"result"
	],
	"properties": {
		"method": {
			"type": "string"
		},
		"status": {
			"type": "string"
		},
		"result": {
			"type": "object",
			"required": [
				"id",
				"name",
				"section",
				"description",
				"params"
			],
			"properties": {
				"id": {
					"type": "string"
				},
				"name": {
					"type": "string"
				},
				"section": {
					"type": "string"
				},
				"description": {
					"type": "string"
				},
				"size": {
					"type": "string"
				},
				"color": {
					"type": "string"
				},
				"price": {
					"type": "number"
				},
				"params": {
					"type": "string"
				}
			},
			"additionalProperties": true
		}
	},
    "additionalProperties": false
}

pm.test("Validate schema - new item creation response", () => {
    pm.response.to.have.jsonSchema(createNewItemSchema);
});

// Отображение ошибок для дебага
const Ajv = require('ajv');
ajv = new Ajv({logger: console});

pm.test('Response in ' + request.name + ' matches the schema ItemInfoDto', function() {
  pm.expect(ajv.validate(createNewItemSchema, response)).to.be.true;
});
if (ajv.errors) {
    console.log(ajv.errors);
};
```

Данный код использует библиотеку Ajv для валидации ответа сервера по заданной JSON-схеме. Если ответ соответствует схеме, то тест будет пройден успешно.

Бонусная полезные ссылка :)
https://postman-quick-reference-guide.readthedocs.io/en/latest/schema-validation.html
