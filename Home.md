**vk_api** – Python модуль для написания скриптов для социальной сети Вконтакте (vk.com) (API wrapper)

* Для авторизации в ВК используется симуляция действий пользователя
* Чтобы не авторизовываться каждый раз при запуске скрипта сохраняются cookies и access_token
* Может автоматически проходить проверку безопасности (ввод номера)
* Поддержка [2-факторной аутентификации](https://github.com/python273/vk_api/blob/master/examples/two_factor_auth.py)
* [Обработка капчи](https://github.com/python273/vk_api/blob/master/examples/capthca_handle.py)
* [Реализация longpoll для ботов](#vklongpoll)
* [Загрузка файлов](#vk_upload)
* [Фичи для скриптов](#vk_tools)

## Использование
Если вам нужен просто API wrapper – смотрите пример: [simple_example.py](https://github.com/python273/vk_api/blob/master/examples/simple_example.py)

[Документация по методам API](https://vk.com/dev/methods)

## Фичи
### Это короткое описание, для подробной информации смотрите docstring'и

### [vk_upload](https://github.com/python273/vk_api/blob/master/vk_api/vk_upload.py#L12)
Модуль для загрузки файлов.
- Пример: [upload_photo.py](https://github.com/python273/vk_api/blob/master/examples/upload_photo.py)
- Документация: [/doc/VkUpload.md](https://github.com/python273/vk_api/blob/master/doc/VkUpload.md#class-vkuploadobject)

### [vk_tools](https://github.com/python273/vk_api/blob/master/vk_api/vk_tools.py#L20)
Для некоторых задач бывает нужно загрузить все посты со стены, загрузить все диалоги, еtc. Это можно сделать быстрее с [VkTools.get_all](https://github.com/python273/vk_api/blob/master/vk_api/vk_tools.py#L33), т.к. используется метод [execute](https://vk.com/dev/execute), который позволяет делать до 25 запросов к API за один запрос к серверу. Таким образом скорость загрузки увеличивается в разы.

- Пример: [get_full_wall.py](https://github.com/python273/vk_api/blob/master/examples/get_full_wall.py)
- Документация: [/doc/VkTools.md](https://github.com/python273/vk_api/blob/master/doc/VkTools.md#class-vktoolsobject)

### [VkFunction](https://github.com/python273/vk_api/blob/master/vk_api/execute.py)
Обертка над методом [execute](https://vk.com/dev/execute). Позволяет вызывать execute функции как обычные функции Python

- Пример: [execute_functions.py](https://github.com/python273/vk_api/blob/master/examples/execute_functions.py)

### [VkRequestsPool](https://github.com/python273/vk_api/blob/master/vk_api/vk_requestspool.py#L43)
Обертка над методом [execute](https://vk.com/dev/execute). Позволяет делать до 25 запросов к API за один запрос к серверу.

- Пример: [requests_pool.py](https://github.com/python273/vk_api/blob/master/examples/requests_pool.py)

### [VkLongPoll](https://github.com/python273/vk_api/blob/master/vk_api/longpoll.py)
Реализация longpoll. Можно использовать для ботов

- Пример: [longpoll.py](https://github.com/python273/vk_api/blob/master/examples/longpoll.py)

## Contributing
* GitHub Flow
* PEP8
* ¯\\\_(ツ)_/¯

## FAQ

### Ошибка "Unknown error. Please send bugreport."
Сначала попробуйте обновиться до последней версии или посмотрите [релизы](https://github.com/python273/vk_api/releases). Если после обновления вы все еще получаете ошибку создайте Issue/[напишите мне в вк](https://vk.com/im?sel=183433824). Если вы можете исправить баг – создайте Pull Request

### Ошибка "Login is required to auth" когда я передаю токен
Вызвать функцию `VkApi.auth` при передаче токена не нужно