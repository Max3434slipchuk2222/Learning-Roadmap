# Middleware та обробка помилок

## Що потрібно розібрати

- [ ] HTTP Request Pipeline в ASP.NET Core (вхід і вихід запиту)
- [ ] Чому порядок UseCors / UseAuthentication / UseAuthorization критичний
- [ ] Власний middleware (RequestDelegate / IMiddleware)
- [ ] Глобальна обробка помилок (IExceptionHandler / ProblemDetails)

## Ключові нотатки

<!-- Записуй головні тези своїми словами -->

## Практика / Приклади коду

```csharp
// Твій приклад, написаний руками (без AI-генерації)
```

## Питання для самоперевірки (співбесіда)

- Як працює middleware pipeline у ASP.NET Core?
- Чому UseAuthentication() має йти перед UseAuthorization()?
- Як повернути однаковий формат помилок (ProblemDetails) для всього API?

## Помилки та висновки

<!-- Що було незрозуміло, які помилки зловив у дебагері і як виправив -->