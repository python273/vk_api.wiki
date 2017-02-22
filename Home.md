**vk_api** – Python модуль для написания скриптов для социальной сети Вконтакте (vk.com) (API wrapper)

* Для авторизации в ВК используется симуляция действий пользователя
* Чтобы не авторизовываться каждый раз при запуске скрипта сохраняются cookies и access_token. (Меньше шанс получить капчу)
* Может автоматически проходить проверку безопасности (ввод номера)
* Поддержка 2-факторной аутентификации
* Обработка капчи (Пример: [capthca_handle.py](https://github.com/python273/vk_api/blob/master/examples/capthca_handle.py))
* Загрузка файлов
* Фичи для скриптов (см. VkTools)
* Реализация longpool (см. VkLongPool)

## Использование
Если вам нужен просто API wrapper – смотрите пример: [simple_example.py](https://github.com/python273/vk_api/blob/master/examples/simple_example.py)

[Документация по методам API](https://vk.com/dev/methods)

## Фичи
### Это короткое описание, для подробной информации смотрите docstring'и у классов/функций

### [vk_upload](https://github.com/python273/vk_api/blob/master/vk_api/vk_upload.py#L12)
Модуль для загрузки файлов. Пример использования: [upload_photo.py](https://github.com/python273/vk_api/blob/master/examples/upload_photo.py)

Доступные методы:
* photo – загрузка изображений в альбом пользователя или группы
* photo_messages – загрузка изображений в сообщения
* photo_profile - загрузка изображения профиля/группы
* photo_chat - загрузка и смена обложки в беседе
* photo_wall – загрузка изображений на стену пользователя/группы
* audio – загрузка аудио
* document – загрузка документа

Реализованы не все [доступные методы загрузки файлов](https://vk.com/dev/upload_files), вы можете дописать нужные и отправить Pull Request

### [vk_tools](https://github.com/python273/vk_api/blob/master/vk_api/vk_tools.py#L20)
Для некоторых задач бывает нужно загрузить все посты со стены, загрузить все диалоги, еtc. Это можно сделать быстрее с [VkTools.get_all](https://github.com/python273/vk_api/blob/master/vk_api/vk_tools.py#L33), т.к. используется метод [execute](https://vk.com/dev/execute), который позволяет делать до 25 запросов к API за один запрос к серверу. Таким образом скорость загрузки увеличивается в разы.

Пример: [get_full_wall.py](https://github.com/python273/vk_api/blob/master/examples/get_full_wall.py)

### [VkRequestsPool](https://github.com/python273/vk_api/blob/master/vk_api/vk_requestspool.py#L43)
Обертка над методом execute. Позволяет делать до 25 запросов к API за один запрос к серверу.

Пример: [requests_pool.py](https://github.com/python273/vk_api/blob/master/examples/requests_pool.py)

### [VkLongPool](https://github.com/python273/vk_api/blob/master/vk_api/longpool.py)
Реализация longpool. Можно использовать для ботов

Пример: [longpool.py](https://github.com/python273/vk_api/blob/master/examples/longpool.py)

## Contributing
* GitHub Flow
* PEP8
* ¯\\\_(ツ)_/¯

## FAQ
### Ошибка "Unknown error. Please send bugreport."
Сначала попробуйте обновиться до последней версии или посмотрите [релизы](https://github.com/python273/vk_api/releases). Если после обновления вы все еще получаете ошибку создайте Issue/[напишите мне в вк](https://vk.com/im?sel=183433824). Если вы можете исправить баг – создайте Pull Request