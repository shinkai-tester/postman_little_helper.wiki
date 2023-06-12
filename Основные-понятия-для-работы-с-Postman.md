## Основные понятия для работы с Postman
```mermaid
graph TD
    A[Collection] --> B[Folder]
    B --> C[Request]

    style A fill:#FF6600, stroke:#FF6600
    style B fill:#0066CC, stroke:#0066CC
    style C fill:#FF3333, stroke:#FF3333
```

<table>
  <tr>
    <td width="50%">
      <img width="600" alt="collection_folder_req" src="https://github.com/shinkai-tester/postman_little_helper/assets/57576102/f15b53f3-54e1-403c-9ba0-0c7c4d017853">
    </td>
    <td width="50%">
      <p>
        <strong>Collection:</strong> Отправная точка, файл проекта. Объединяет в себе все связанные запросы. Коллекция может иметь свои скрипты и переменные.
      </p>
      <p>
        <strong>Folder:</strong> Используется для объединения запросов в одну группу внутри коллекции. Папка может иметь свои скрипты.
      </p>
      <p>
        <strong>Request:</strong> Основная составляющая коллекции. Запрос создается в конструкторе, который является главным пространством, с которым вам придется работать. Postman умеет выполнять запросы с помощью всех стандартных HTTP методов. Вы с лёгкостью можете поменять или добавить необходимые вам headers, cookies, тело запроса.
      </p>
    </td>
  </tr>
</table>


### Устройство Request

![request](https://github.com/shinkai-tester/postman_little_helper/assets/57576102/8cb66254-f13b-478e-a6b8-bc2e85482121)

### Pre-request Script и Tests в Request

<ins>Postman Sandbox</ins> - это среда выполнения JavaScript, доступная при написании <ins>Pre-request Script</ins> и <ins>Tests</ins> скриптов. <ins>Pre-request Script</ins> используется для проведения необходимых операций перед запросом, например, можно сделать другой запрос для подготовки каких-то тестовых данных. <ins>Tests</ins> используется для написания тестов, проверки результатов и при необходимости их сохранения в переменные.

Помимо скриптов на уровне запроса, мы можем создавать скрипты на уровне папки и на уровне коллекции. Они называются так же - <ins>Pre-request Script</ins> и <ins>Tests</ins>.

![req-resp](https://github.com/shinkai-tester/postman_little_helper/assets/57576102/b08520f2-2d02-4c97-a9ff-c33db21a8d93)

![execOrder](https://github.com/shinkai-tester/postman_little_helper/assets/57576102/ab9e7bfa-366d-4be5-9108-2cc09f9dd159)

### Console
Можно использовать для отладки скриптов и просмотра дополнительной информации по запросам и ответам. Найти не составляет труда: в левом нижнем углу.

<img width="406" alt="console" src="https://github.com/shinkai-tester/postman_little_helper/assets/57576102/70188f8a-6500-4754-b469-12b9aa8553e8">




