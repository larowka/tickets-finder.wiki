## Основные модули

- [ ] [Objects Repository](#objects-repository)
- [ ] [KudaGo API Wrapper](#kudago-api-wrapper)
- [ ] [Telegram API Wrapper](#telegram-api-wrapper)

### Objects Repository

**Система для хранения объектов, ресурсов, коллекций**  
> Под объектами мы будем понимать [модели Eloquent](https://laravel.com/docs/8.x/eloquent),
> которые имеют единичное представление в виде [ресурса](https://laravel.com/docs/8.x/eloquent-resources#introduction),
> а так-же набор ресурсов в виде [коллекции](https://laravel.com/docs/8.x/eloquent-resources#resource-collections).

**Объекты**:
* Клиент (User)
* Фильм (Movie)
* Показ фильма (Showing)
* Место (Place)

**Ресурсы**:
* MovieResource
* ShowingResource
* PlaceResource

**Коллекции**:
* MoviesCollection
* ShowingsCollection
* PlacesCollection


### KudaGo API Wrapper
todo

### Telegram API Wrapper
todo

## Этапы взаимодействия с клиентом

1. Аутентификация
    * Подключение телеграм бота
    * Бот делает запрос на создание аккаунта
    * Получение токена для клиента для запросов к [репозиторию](#objects-repository)
2. Запрос от клиента
    * Клиент отправляет запрос на поиск:
        * сеансов кино;
        * кинотеатров
    * Бот получает геолокацию клиента
    * Бот делает запрос на получение требуемых объектов
3. Формирование ответа на запрос
    * todo
    
    
    
