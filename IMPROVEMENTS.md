# XWeather: Предложения по улучшению

Анализ кодовой базы выявил ряд проблем и возможностей для улучшения, от критических багов до архитектурных рекомендаций.

---

## 1. Баги и критические проблемы

### 1.1 `WeatherKitRepository` игнорирует внедрённые зависимости

**Файл:** `Repositories/WeatherKitRepository.swift:28-29`

В `init` параметры `network` и `mapper` принимаются, но не используются — вместо них создаются новые экземпляры:

```swift
init(weatherKitservice: WeatherKitServiceProtocol,
     network: NetworkService = NetworkService(),
     mapper: WeatherSnapshotMapping = WeatherSnapshotMapper())
{
    self.weatherKitservice = weatherKitservice
    self.network = NetworkService()      // ← баг: должно быть network
    self.mapper = WeatherSnapshotMapper() // ← баг: должно быть mapper
}
```

Это делает невозможным подмену зависимостей для тестирования.

### 1.2 `NetworkService` — force unwrap URL

**Файл:** `Services/NetworkService.swift:16`

```swift
let url = URL(string: url)! // краш при невалидном URL
```

Нужна обработка ошибки вместо `!`.

### 1.3 `LocationService.requestLocation()` зависает при `.denied`/`.restricted`

**Файл:** `Services/LocationService.swift:36-53`

Когда статус `.denied` или `.restricted`, выполняется `print("")` и код падает в `withCheckedThrowingContinuation`. `requestLocation()` при denied-статусе не вызовет delegate callback — continuation никогда не будет resumed, и вызов зависнет навсегда.

```swift
case .denied, .restricted:
    print("") // ← нужно бросить ошибку LoadWeatherError.permissionDenied
```

### 1.4 `@unknown default: fatalError()` в LocationService

**Файл:** `Services/LocationService.swift:46`

Краш приложения на новых значениях `CLAuthorizationStatus` в будущих версиях iOS. Нужно заменить на безопасную обработку.

### 1.5 `WidgetStore.loadPlace()` — guard не сработает для lat/lon

**Файл:** `Widget/WidgetStore.swift:30-31`

```swift
let lat = suite.double(forKey: placeLatKey) as Double?, // ← всегда Some(0.0)
let lon = suite.double(forKey: placeLonKey) as Double?   // ← всегда Some(0.0)
```

`UserDefaults.double(forKey:)` возвращает `0.0` при отсутствии ключа. Каст `as Double?` всегда успешен. Guard никогда не отработает при отсутствии данных — вернётся `(name, 0.0, 0.0)`.

### 1.6 Widget `fetchWeather` возвращает пустые данные

**Файл:** `XWeatherWidget/XWeatherWidget.swift:69-76`

```swift
private func fetchWeather(...) async -> CurrentForecast? {
    let service = WeatherKitService()
    let location = CLLocation(latitude: lat, longitude: lon)
    guard let forecast = await service.fetchCurrentWeather(for: location) else { return nil }
    let currentForecast = CurrentForecast(temperature: "", condition: "", feelsLike: "", icon: "")
    return currentForecast // ← реальные данные forecast игнорируются
}
```

Данные `forecast` полностью игнорируются, виджет всегда показывает пустые строки.

### 1.7 `GeocoderService` использует `administrativeArea` вместо `locality`

**Файл:** `Services/GeocoderService.swift:23`

```swift
let city = place?.administrativeArea ?? "Unknown City"
```

`administrativeArea` — это область/штат (напр. "Московская область"), а не город. Для названия города нужно `locality`.

---

## 2. Опечатки в названиях (Typos)

| Где | Было | Должно быть |
|-----|------|-------------|
| `WeatherSnapshot.swift:18` | `weakly` | `weekly` |
| `WeeklyForecastView.swift:15` | `"Weakly forecast"` | `"Weekly forecast"` |
| `LocationRepostitory.swift` (файл и класс) | `Repostitory` | `Repository` |
| `WidgetStore.swift:15` | `placeNameLey` | `placeNameKey` |
| `WeaklyForecastDayCell.swift` (файл и struct) | `Weakly` | `Weekly` |
| `DailyForecast.sign` | `sign` (дубликат `icon`) | удалить или переименовать |

Слово "weakly" (слабо) используется вместо "weekly" (еженедельно) по всей кодовой базе.

---

## 3. Проблемы с конкурентностью (Concurrency)

### 3.1 Data race в `LocationService.continuation`

**Файл:** `Services/LocationService.swift:19`

`continuation` — мутабельное свойство без синхронизации. Если `requestLocation()` вызвать одновременно из нескольких мест, возможен data race. Решения:
- Использовать actor вместо class
- Или защитить доступ через `NSLock` / serial `DispatchQueue`

### 3.2 `GeocoderService: Sendable` содержит `CLGeocoder`

**Файл:** `Services/GeocoderService.swift:16-19`

`GeocoderService` — struct, помечен как `Sendable` (через протокол), но содержит `CLGeocoder`, который не является `Sendable`. Компилятор в strict concurrency mode выдаст предупреждение/ошибку.

### 3.3 `LocationService` не `Sendable`, но используется через `Sendable` протокол

`LocationRepositoryProtocol: Sendable`, но `LocationRepostitory` содержит `LocationService`, который не `Sendable`.

---

## 4. Архитектурные улучшения

### 4.1 `WeatherKitRepository` зависит от конкретного `NetworkService`

```swift
private let network: NetworkService // ← конкретный тип
```

Должно быть `NetworkServiceProtocol` для возможности тестирования и подмены.

### 4.2 Побочный эффект в `GeocoderService`

**Файл:** `Services/GeocoderService.swift:24`

```swift
WidgetStore.savePlace(name: city, lat: ..., lon: ...)
```

Сервис геокодинга не должен знать о виджетах. Сохранение в WidgetStore следует перенести на уровень UseCase или ViewModel.

### 4.3 `LocationRepostitory` — пустая обёртка

Репозиторий просто проксирует вызовы в сервис без добавления логики. Либо добавить ответственность (кеширование, маппинг ошибок в `LoadWeatherError`), либо упростить архитектуру.

### 4.4 Мёртвый код

- `LoadWeatherUseCase.requestPermission()` — не вызывается нигде и не определён в протоколе
- `LocationServiceProtocol.searchLocation()` — пустая реализация
- `WeatherCondition.uiString` (WeatherHelper.swift) — нигде не используется, маппер использует `condition.description`
- `OpenMeteoArchiveResponse` и `fetchHistoryWeather` — определены, но не вызываются из основного потока данных
- `AppBuilder.makeAutocompleteService()` — каждый раз создаёт новый экземпляр, не переиспользует lazy-свойство `autocomplete`

### 4.5 Дублирование `import Foundation`

**Файл:** `Model/OpenMeteoResponse.swift:1,10` — `import Foundation` дублирован.

### 4.6 `DailyForecast` — дублирующие поля `sign` и `icon`

Оба поля заполняются одним и тем же значением `day.symbolName` в маппере. Одно из них лишнее.

---

## 5. Локализация

### 5.1 Захардкоженные строки на русском

- `HomeView.swift:67`: `"Нет доступа к геолокации"` — нужно вынести в Localizable
- `WeaklyForecastDayCell.swift:21`: проверка дня недели через `"Воскресенье"` / `"Суббота"` — не будет работать ни в одной локали кроме русской

### 5.2 Захардкоженные строки на английском

- `"Weakly forecast"` (к тому же с опечаткой)
- `"Day"`, `"Night"`, `"Feels like"`, `"Unknown City"`

### 5.3 Определение выходных по строке дня недели

```swift
.foregroundStyle(forecast.day == "Воскресенье" || forecast.day == "Суббота" ? Color.orange : Color.white)
```

Правильный подход — проверять через `Calendar.current.isDateInWeekend(_:)` или хранить в `DailyForecast` флаг `isWeekend: Bool`.

---

## 6. Температура и единицы измерения

**Файл:** `Helpers/WeatherSnapshotMapper.swift:87-89`

```swift
private func formatCelsius(_ measurement: Measurement<UnitTemperature>) -> String {
    let c = measurement.converted(to: .celsius)
    return tempFormatter.string(from: c)
}
```

Температура всегда конвертируется в Цельсий. Для пользователей из США/Великобритании стоит учитывать предпочтения из `Locale` или дать выбор в настройках.

---

## 7. Виджет

### 7.1 Placeholder текст

**Файл:** `XWeatherWidget/XWeatherWidget.swift:113-114`

```swift
.configurationDisplayName("My Widget")
.description("This is an example widget.")
```

Забыли обновить с шаблонных значений.

### 7.2 Хардкод "Moscow"

В snapshot и placeholder захардкожен город "Moscow":

```swift
WeatherEntry(date: .now, temp: "15", condition: "Sunny", icon: "sun.max", location: "Moscow")
```

---

## 8. Тестирование

В проекте полностью отсутствуют unit-тесты. Протоколы для DI определены, но моки не созданы. Рекомендации по приоритетам:

1. **`WeatherSnapshotMapper`** — чистая функция, легко тестируется
2. **`HomeViewModel`** — тестирование state machine через мок `LoadWeatherUseCaseProtocol`
3. **`LoadWeatherUseCase`** — тестирование оркестрации через моки репозиториев
4. **`NetworkService`** — тестирование через `URLProtocol`

---

## 9. Прочие улучшения

### 9.1 Кеширование

Нет кеширования погодных данных. Каждый pull-to-refresh делает 3 сетевых запроса (location + weather + geocoder). Стоит добавить кеш хотя бы на 5-10 минут.

### 9.2 Accessibility

Отсутствуют `accessibilityLabel` на ячейках прогноза. VoiceOver не сможет корректно озвучить контент.

### 9.3 Error handling в UI

```swift
case .failed(let message):
    VStack {
        Text(message)
        Text("!!!") // ← не информативно
    }
```

Стоит добавить кнопку "Повторить" и более понятное сообщение.

### 9.4 Нет `.gitignore`

В репозитории отсутствует `.gitignore`. Рекомендуется добавить стандартный для Xcode/Swift проектов.
