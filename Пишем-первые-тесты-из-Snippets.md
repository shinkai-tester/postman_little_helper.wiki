Snippets - набор готовых тестов/фрагментов кода, которые разработчики Postman посчитали наиболее используемыми.

Прежде чем использовать тесты из Snippets, стоит поговорить о структуре теста.

![function](https://github.com/shinkai-tester/postman_little_helper/assets/57576102/bcabc808-dbea-4b95-aecf-7d81035f6116)

![pm_test](https://github.com/shinkai-tester/postman_little_helper/assets/57576102/924c34e3-255d-49e3-ac39-ef811734c6e5)

`pm.test(a, b);` - вызов функции

- `pm` - объект Postman, созданный специально для автотестов
- `test` - функция
- `(a, b)` – параметры функции. `a` – название теста, `b` – сама проверка

Пример проверки в Postman:

```javascript
pm.test("Проверка статуса ответа", function() {
    pm.response.to.have.status(200);
});
```

В Postman сниппеты можно найти в боковой панели **Snippets**, которая появляется при открытии вкладок **Pre-request** и **Post-response** в интерфейсе Postman. Доступ к сниппетам можно получить как для *Pre-request* (скрипты, выполняющиеся перед запросом), так и для *Post-response* (проверки, выполняемые после получения ответа):

![image](https://github.com/user-attachments/assets/99b03d8c-eb9c-46ad-9043-a8ccc2ccfc82)


![image](https://github.com/user-attachments/assets/5c76a956-74b7-4ac9-909e-81228c88e4e3)

