## Пишем первые тесты из Snippets

Snippets - набор готовых тестов/фрагментов кода, которые разработчики Postman посчитали наиболее используемыми. ✨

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
