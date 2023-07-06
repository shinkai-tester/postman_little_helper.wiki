## Пара слов о работе с БД в Postman

Если честно, я не думаю, что в Postman стоит работать с базой данных. И в принципе многие люди думают так же, потому что все же работа с БД в Postman не предполагается. Можно посмотреть в этот [тикет](https://github.com/postmanlabs/postman-app-support/issues/2185), чтобы убедиться в этом.

Но если очень хочется или надо, то можно попробовать осуществить проверки в БД.

Во-первых, вот список ссылок, которые показались мне +- интересными:

1. [Документация Postman](https://documenter.getpostman.com/view/5922408/RznJmGfn?version=latest)
2. [Статья: Как подключиться к базе данных из Postman](https://medium.com/apis-with-valentine/how-to-connect-to-a-database-from-postman-fd19804eaba0)
3. [Статья на LinkedIn: Интеграция базы данных с Postman и xmysql](https://www.linkedin.com/pulse/database-integration-postman-xmysql-umme-habiba/)
4. [Документация restdb.io: Подключение к вашей онлайн базе данных из Postman](https://restdb.io/docs/connect-to-your-online-database#connectXfromXpostman)
5. [Статья: Выполнение SQL-запросов из Postman](https://code.likeagirl.io/run-sql-queries-from-postman-4f5fab242e3d)

Кроме того, от [Ольги Назиной](http://testbase.ru/olga-nazina) есть тестовое [Shop API](http://shop.bugred.ru/), в котором можно получить информацию о товаре из БД. То есть подобное можно реализовать в своем проекте, например, на тестовом окружении, договорившись с разработчиками.

Пример от [Леры](https://t.me/luckylera): она смогла подключиться к Oracle БД из Postman, используя `pm.sendRequest()`. В примере показана отправка SQL-запроса к базе данных Oracle.

```javascript
const query = "select ID, PACKAGE_ID from APPLICATION where CONTRACT_NUMBER = :CONTRACT_NUMBER"; //запрос, который мы хотим выполнить в базе
const contractNumber = pm.environment.get("ContractNumber"); //получаем переменную окружения
const param = {CONTRACT_NUMBER: contractNumber}; //определяем значение параметра, которое будет подставляться в наш select 

/*
 Пример ConnectionString:
{"host":"hostname.it.ru","port":1521,"user":"username","password":"passw0rd","database":"01.it.ru"}
*/
const body = {
    "driver": "oracle",
    "connection": JSON.parse(pm.environment.get("ConnectionString")), //получаем ConnectionString для подключения к базе
    "sql": query, 
    "params": param
}; //составляем тело запроса, который будем отправлять

console.log(JSON.stringify(body))

const req = {
/*
sqlAgentURL -это адрес сервера, где лежит база, чаще всего айпишник + порт, например https://46.36.217.134:8888
*/
  url: pm.environment.get("SqlAgentUrl"), //здесь должен быть адрес сервера и порт с установленным SQL Server Agent. 
  method: 'POST',
  header: 'Content-Type:application/json',
  body: {
    mode: 'raw',
    raw: JSON.stringify(body)
  }
}; 

pm.sendRequest(req, function (err, res) {
    if (!err) {
        const jsonData = res.json();
    }
}); //отправляем выше сформированный реквест и если он не падает с ошибкой - записываем ответ в jsonData
```

И, наконец, пример от меня. Я не подключалась к БД в Postman, а использовала библиотеку cheerio для работы с HTML-документом. Дело в том, что у меня на проекте есть [Mongo Express](https://github.com/mongo-express/mongo-express). То есть с MongoDB можно работать через UI. Соответственно, мы легко можем отправить GET-запрос и получить в ответе HTML-документ.

Допустим, мы хотим получить информацию о некоем пользователе из MongoDB:

<img src="https://github.com/shinkai-tester/postman_little_helper/assets/57576102/88b0e329-94ed-45c8-8512-36cf29fbe32c" width="500">

Для этого нужен примерно следующий код:

```javascript
const $ = cheerio.load(pm.response.text());

DBjson = JSON.parse($('#document').val().replace(/ISODate\('(\d{4}-[01]\d-[0-3]\d)T[0-2]\d:[0-5]\d:[0-5]\d\.\d+([+-][0-2]\d:[0-5]\d|Z)'\)/g, '"$1"').replace(/'/g, '"').replace(/(\w+):/g, "\"$1\":"));

console.log(DBjson);
console.log(DBjson.firstName);
```

<img src="https://github.com/shinkai-tester/postman_little_helper/assets/57576102/7af20b3c-5177-40b0-8c27-5eafb26f650e" width="800">


<img src="https://github.com/shinkai-tester/postman_little_helper/assets/57576102/f268b177-e118-4165-ab18-1040f9bd1674" width="500">

Итак, мы получаем в ответе HTML ответ. Сначала мы используем Cheerio для парсинга HTML и получения значения из документа: `const $ = cheerio.load(pm.response.text());`

С помощью селектора jQuery `#id` мы используем атрибут id (`id="document"`) тега HTML textarea, чтобы найти нужный элемент, и метод `val()` jQuery, чтобы получить значение элемента. Однако, чтобы извлечь некоторые атрибуты и значения из этого текста и написать тесты в Postman, нам нужно распарсить его в JSON. Если мы попытаемся сразу же распарсить его в JSON, мы получим ошибку. Сначала необходимо удалить некоторые символы, несовместимые с форматом JSON (или добавить необходимые), для этого мы используем регулярные выражения и метод `.replace()`. И только после этого мы можем преобразовать текст в объект JSON.
