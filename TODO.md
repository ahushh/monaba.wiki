Неясно как сделать / нужно ли / странный баг :
* (?) Кэшировать формы постинга в /feed/
* (?) multiple file upload одним инпутом
* (?) Бамп тредов на премодераци
* (?) не обновлять счетчик постов когда сам постишь
* (?) обновление в фиде - посты загружаются без кнопок модерации
* (?) класс image-loading при многократном клике на превьюшку добавляется каждый раз
* (?) Кеширование HTML (хранение HTML постов в базе)
* (?) maximumContentLength
* (?) post abbreviation
* (?) появляется куча одинаковых постов в треде

***

Фичи:
* избранные треды / закладки
* постраничный просмотр ленты
* Делать превью для тяжелых картинок
* Мод-логи: удаление постов, логин/выход, премодерация
* regex wordfilter/blacklist
* кнопка "пожаловаться"
* Статистика, количество постов за день
* Поиск
* Автоподгрузка постов через eventsource
* Просмотр удаленных постов и восстановление в админке
* Удаление файла по одному / поиск в гугле и tiny eye по наведению на картинк
* модерация без перезагрузки страницы
* список пользователей на премодерации
* премодерация по uid\ip
* последние/первые 100 постов в треде, подгрузка при скроллинге

Фиксы:
* Переименовать классы .op-post, .reply-post -> .post, .reply, .op
* блокировать кнопки во время http запросе
* редактирование постов: получать только текст, а не пост целиком. или получать пост со ссылкой на тред
* очищать инпут капчи после постинга
* filename sanitize пофиксить
* SQL оптимизация


***

Может что-то пригодится из мастер-ветки:

https://github.com/ahushh/Monaba/commit/902eb7a4552acd308aaa859662dd23a5b5948757

https://github.com/ahushh/Monaba/commit/f5e08147626c6f7f17cb841a85e471ab66fe3897

https://github.com/ahushh/Monaba/commit/08a180ac292eab0f029ec8090a08c30f6fe99b95

https://github.com/ahushh/Monaba/commit/49b5fe347193614322f0d2d450816528c496e70b

https://github.com/ahushh/Monaba/commit/16ea0266d6e5d8523a8edc61e79460753e909e73

https://github.com/ahushh/Monaba/commit/b662ec999d9bdaa3ac6bd2ad50f0a2d0dbbf0464

https://github.com/ahushh/Monaba/commit/ce5097f2dca2faf9a797cfbf61b4b31697b58bca

https://github.com/ahushh/Monaba/commit/f151f5be3b34888d734f503a58a1613543ea425e

https://github.com/ahushh/Monaba/commit/280f0398837db93966219a91ac547ce37abc46e8