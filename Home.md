**vk_api** – Python модуль для написания скриптов для социальной сети Вконтакте (vk.com) (API wrapper)

* Для авторизации в ВК используется симуляция действий пользователя
* После авторизации сохраняются cookies и access_token, так скрипт не будет авторизироваться каждый раз при запуске, соответственно меньше шанс получить капчу
* Может автоматически проходить проверку безопасности (ввод номера)
* Обработка капчи (Пример: [capthca_handle.py](https://github.com/python273/vk_api/blob/master/examples/capthca_handle.py))

## Использование
Если вам нужен просто API wrapper – смотрите пример: [simple_example.py](https://github.com/python273/vk_api/blob/master/examples/simple_example.py)

[Документация по методам API](https://vk.com/dev/methods)

## Фичи
### [vk_upload](https://github.com/python273/vk_api/blob/master/vk_api/vk_upload.py#L12)
Модуль для загрузки файлов. Пример использования: [upload_photo.py](https://github.com/python273/vk_api/blob/master/examples/upload_photo.py#L24)

Доступные методы:
* [photo](https://github.com/python273/vk_api/blob/master/vk_api/vk_upload.py#L22) – загрузка изображений в альбом пользователя или группы
* [photo_messages](https://github.com/python273/vk_api/blob/master/vk_api/vk_upload.py#L70) – загрузка изображений в сообщения
* [photo_wall](https://github.com/python273/vk_api/blob/master/vk_api/vk_upload.py#L87) – загрузка изображений на стену пользователя или группы
* [audio](https://github.com/python273/vk_api/blob/master/vk_api/vk_upload.py#L115) – загрузка аудио
* [document](https://github.com/python273/vk_api/blob/master/vk_api/vk_upload.py#136) – загрузка документа

Там не все [доступные методы загрузки файлов](https://vk.com/dev/upload_files), так что вы можете дописать нужные и отправить Pull Request

### [vk_tools](https://github.com/python273/vk_api/blob/master/vk_api/vk_tools.py)
#### [VkTools](https://github.com/python273/vk_api/blob/master/vk_api/vk_tools.py#L18)
Для некоторых задач бывает нужно загрузить все посты со стены или загрузить все диалоги, еtc. Это можно сделать быстрее с [VkTools.get_all](https://github.com/python273/vk_api/blob/master/vk_api/vk_tools.py#L31). Он использует метод [execute](https://vk.com/dev/execute) и делает 25 запросов API за 1 запрос к серверу. Таким образом скорость загрузки возрастает в разы.

Пример: [get_full_wall.py](https://github.com/python273/vk_api/blob/master/examples/get_full_wall.py)

#### [VkRequestsPool](https://github.com/python273/vk_api/blob/master/vk_api/vk_tools.py#L111)
Обертка над методом execute. Позволяет делать до 25 запросов к API за один запрос к серверу.

Пример: [requests_pool.py](https://github.com/python273/vk_api/blob/master/examples/requests_pool.py#L23)

## Contributing
* Используйте dev ветку
* PEP8
* ¯\\\_(ツ)_/¯

## Вопросы
### Ошибка "Unknown error. Please send bugreport."
Сначала попробуйте обновиться до последней версии или посмотрите [релизы](https://github.com/python273/vk_api/releases). Если после обновления вы все еще получаете ошибку создайте Issue/[напишите мне в вк](https://vk.com/im?sel=183433824) (это быстрее). Если вы можете исправить баг – создавайте Pull Request