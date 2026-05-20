# Тестовый набор
Проект: app-for-jsonplaceholder.typicode.com

ID: **тест бэкенда учебного сервера в Интернет**
	
## Среда тестирования	

Браузер
Яндекс.Браузер
Версия 26.4.1.1026 (64-bit)

VS Code
Version: 1.120.0 (user setup)

Приложение
Postman x64
v12.11.3


## REQ-1

Требование:	REQ-1 
Приоритет теста:	Высокий
Название: Выводятся ли все записи о пользователях, API для тестирования 
https://jsonplaceholder.typicode.com/users

### Шаги теста 
1. Открыть    https://jsonplaceholder.typicode.com/users в браузере               
2. Запустить приложение Postman                                        
3. Создать запрос GET https://jsonplaceholder.typicode.com/users 	
4. Выводятся ли все записи о пользователях в приложении для тестирования и соответствуют ли они заявленным

### Ожидаемый результат
1. Приложение открыто выведены все пользователи (10 пользователей)
2. В приложении Postman на запрос Get https://jsonplaceholder.typicode.com/users, выводятся 10 пользователей аналогичные заявленным


## REQ-2

Требование:	REQ-2
Приоритет теста:	Средний
Название: Является ли допустимым интервал идентификаторов пользователей с1, 100. API для тестирования  
https://jsonplaceholder.typicode.com/users/ид, 
например https://jsonplaceholder.typicode.com/users/11

### Шаги теста
1.  В приложении Postman сделать запрос 
Get https://jsonplaceholder.typicode.com/users/11, 
https://jsonplaceholder.typicode.com/users/100

2. В браузере проверить количество и качество зарегистрированных пользователей

### Ожидаемый результат
1. Пользователи с Id от 11 до 100 в приложении Postman для тестирования, и в браузере не выводятся 


## REQ-3

Требование: REQ-3
Приоритет теста:	Высокий
Название: Выводятся ли все альбомы по заданному API 
https://jsonplaceholder.typicode.com/albums

### Шаги теста
1. В приложении Postman сделать запрос 
Get https://jsonplaceholder.typicode.com/albums

2. В браузере, в приложении https://jsonplaceholder.typicode.com/albums найти альбомы (100 альбомов) 

3. Сравнить данные

### Ожидаемый результат
1. Выводиться аналогичные 100 альбомов в приложении Postman для тестирования и в браузере


## REQ-4

Требование:	REQ-4
Приоритет теста:	Средний
Название: Доступен ли альбом с идентификатором 26 
https://jsonplaceholder.typicode.com/albums/26

### Шаги теста
1. В приложении Postman сделать запрос 
Get https://jsonplaceholder.typicode.com/albums/26

2. В браузере, в приложении https://jsonplaceholder.typicode.com/albums/26 найти альбом 26

3. Сравнить данные

### Ожидаемый результат
1.Альбом №26 аналогичен и в приложении для тестироания и в браузере  в приложении 


## REQ-5

Требование:	REQ-5
Приоритет теста:	Высокий
Название: Выводятся ли все посты по запросу API 
https://jsonplaceholder.typicode.com/posts

### Шаги теста

1.   В приложении Postman сделать запрос 
Get https://jsonplaceholder.typicode.com/posts

2. В браузере, в приложении https://jsonplaceholder.typicode.com/posts найти заявленное количество постов

### Ожидаемый результат

1. Заявленное количество постов совпадает с фактическими


## REQ-6

Требование: REQ-6
Приоритет теста:	Средний
Название: Доступен ли пост с идентификатором 123 
https://jsonplaceholder.typicode.com/posts/123

### Шаги теста

1. В браузере, в приложении https://jsonplaceholder.typicode.com/posts/123 найти количество постов.  
В API заявлено 100 постов

2. В приложении Postman сделать запрос 
Get https://jsonplaceholder.typicode.com/posts/123


### Ожидаемый результат

1. Тест не пройден. В строке ответов пришел ответ "404 Not Found"