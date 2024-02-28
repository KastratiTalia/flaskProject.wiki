# Flask E-shop Application

## Содржина
- [Вовед](вовед)
- [Инструкции за инсталација](инсталација)
- [Структура на `app.py`](структура)
- [Структура на `test_project.py`](тест_структура)


# Вовед 
Оваа веб-апликација е изработена со **Flask** и има за цел анализа на податоци од корисниците кои извршуваат нарачки и плаќања во една e-продавница.

Податоците за извршените плаќања се чуваат во **SQLite** база на податоци.
Преку оваа апликација ќе имаме пристап до вкупната потрошувачка на одреден корисник и просечната потрошувачка за одредена старосна група.
Податоците за корисници кои надминуваат одредена граница на потрошени средства се чуваат во **MongoDB** база на податоци.
Со оваа интеграција имаме можност за пристап до user ID на секој корисник на кој што му
следува ваучер за бонус на крајот на годината.

## Клучни Функционалности
- **API endpoints:** Во оваа апликација се дефинирани различни **API endpoints**,и секој endpoint овозможува извлекување на одредени информации за корисниците на e-продавницата.
   
   1. Вкупна потрошувачка за одреден купувач
   2. Просечна потрошувачка за одредена старосна група
   3. Бонус за потрошувачи
   4. Дополнителни API endpoints:
      1. Приказ на default странта
      2. Приказ на сите користници
      3. Приказ на користник со одреден id
      4. Приказ на користниците со бонус 

- **Unit testing:** За секој endpoint се креирани **unit** тестови, обезбедувајќи целосна проверка на нивната функционалност.

## Искористени Технологии/ Екстензии
- SQL ORM: [Flask-SQLalchemy](https://flask-sqlalchemy.palletsprojects.com/en/3.1.x/)
- NoSQL ORM: [PyMongo](https://pymongo.readthedocs.io/en/stable/)
- Testing: [Unittest library](https://docs.python.org/3/library/unittest.html)
  
## Структура на апликацијата
```markdown
flaskProject/
│
├── templates/
│   └── index.html
│
├── tests/
│   └── test_project.py
│
├── users_vouchers.db
├── requirements.txt
└── app.py
```
## Инструкции за инсталација <a name="инсталација"></a>
### Предуслов
- **Python 3.x:** Проверете дали имате инсталирано Python 3.x

### Чекори зa инсталација:
1. Clone the repository
   ```
   $ git clone https://github.com/KastratiTalia/flaskProject.git
   ```
2. Create a virtual environment (make sure you have Python 3.x installed):
   - On Windows:
   ```
   $ python3 -m venv .venv
   ```
   - On macOS:
   ```
   $ python -m venv venv
   ```
3. Activate the virtual environment:
  - On Windows:
    ```
    $ .\venv\Scripts\activate
    ```
  - On macOS/Linux:
     ```
     $ source venv/bin/activate
     ```
4. Upgrade `pip` to the latest version:
    - On Windows:
    ```
    $ python -m pip install --upgrade pip
    ```
    - On macOS/Linux:
    ```
    $ python3 -m pip install --upgrade pip
    ```
  
5. Инсталација на зависности
   Датотеката requirements.txt содржи листа на зависности потребни за проектот.
   Содржината на оваа датотека е:
   ```
   pymongo~=4.6.1
   Flask~=3.0.1
   flask-sqlalchemy==3.1.1

   ```
   За да се инсталираат потребните зависности, извршете ја следнава команда во 
   терминал или командна линија:

   ```
   $ pip install -r requirements.txt
   ```
 

## Исвршување на апликацијата
   `app.py` е примарнната датотека која што ја иницијализира Flask апликацијата.

   За да се изврши апликацијата, користете ја следната команда:
   ```
   $ python app.py
   ```

## Извршување на тестовите
  Unit тестовите се дефинирани во датотеката `test_project.py`.
  Овие тестови се креирани со помош на **unittest** библиотеката.

  1. За да се извршат сите дефинирани тестови, извршете ја следнава команда во 
     терминал
     ```
     $ python -m unittest tests.test_project
     ```
  2. За да се извршат индивидуални тестови, повикајте го само тој тест на место на 
     `test_total_spent_successful`

     ```
     $ python -m unittest tests.test_project.TestProject.test_total_spent_successful
     ```
## Структура на `app.py`
- Во оваа датотека, веб-апликацијата е иницијализирана и конфигурирана, поврзувајќи ја со базата на податоци **SQLite** користејќи **SQLAlchemy** за структурирано складирање на податоци и **MongoDB** за неструктурирано складирање на податоци. Исто така, оваа датотеката ги вклучува API endpoints.  

- Во `app` се креира инстанца од Flask апликацијата
  ```
  app = Flask(__name__)
  ```
- Оваа команда го стартува серверот за развој на Flask. Параметарот `debug=True` го овозможува дебагирање, кој обезбедува корисни пораки за грешки и откривање на промени во кодот.
  ```
  app.run(debug=True)
  ```

- **SQLALCHEMY SETUP**
```
app.config['SQLALCHEMY_DATABASE_URI'] = f'sqlite:///{db_file_path}'
app.config['SQLALCHEMY_TRACK_MODIFICATIONS'] = False
db = SQLAlchemy(app)
```

-**MONGODB SETUP**
```
client = MongoClient('mongodb://localhost:27017/')
m_db = client.userDB
collection = m_db.userCollection
```

### Преглед на SQLAlchemy моделите
Датотеката содржи дефиниција за два SQLAlchemy модели:
**UserInfo** и **UserSpending**, кои ги претставуваат корисничките информации и деталите за трошење, соодветно.



### Преглед на API Endpoints
Секоја Flask апликација има API рути кои овозможуваат комуникација со апликацијата. Во продолжение се примери за API рути што се дефинирани во app.py.

   1. Вкупна потрошувачка за одреден купувач

      - **Endpoint**: `/total_spent`
      - **Method**: `GET`
      - **Параметри:** user_id (integer): Уникатен user ID за секој купувач
      - **Опис:** Овој endpoint ja враќа вкупната потрошувачка на корисникот со тој id
      - **Одговор:** JSON објект кој содржи кориснички податоци, вклучувајќи го името на 
       корисникот, возраста и вкупната сума што ја потрошиле. Ако дадениот user_id не е 
       пронајден, враќа одговор за грешка што укажува на отсуство на корисникот, 
       или неочекувана грешки на серверот.
    - **Пример на употреба:** 
    1. Success
      ```curl -w "HTTP %{http_code}\n" "http://127.0.0.1:5000/total_spent?user_id=35"```
![image](https://github.com/KastratiTalia/flaskProject/assets/93604292/060f6521-985b-4a6d-bdf2-cb1f53fc4d7c)

   2. Missing parameter
```curl -w "HTTP %{http_code}\n" "http://127.0.0.1:5000/total_spent"```
![image](https://github.com/KastratiTalia/flaskProject/assets/93604292/32664186-cc75-4485-9405-115ab4e9202d)

   3. User not found
```curl -w "HTTP %{http_code}\n" "http://127.0.0.1:5000/total_spent?user_id=3001" ```
![image](https://github.com/KastratiTalia/flaskProject/assets/93604292/a52cbeb4-a96f-44fe-8ac6-a0544519b338)

   2. Просечна потрошувачка за одредена старосна група
      - **Endpoint**: `/average_spending_by_age/<int:user_id>`
      - **Method**: `GET`

      - **Параметри:** user_id (integer): Уникатен user ID за купувач
      - **Опис:** Овој endpoint ја пресметува просечната потрошувачка за возраста на 
      корисникот. Ако дадениот user_id не е пронајден, се враќа одговор за грешка што 
      укажува на отсуство на корисникот. Во случаи кога корисникот нема достапни 
      податоци за трошењето, се враќа одговор за грешка за да го извести клиентот. Сите 
      неочекувани грешки на серверот се третираат и пријавени во одговорот.
      - **Одговор:** JSON објект кој содржи податоци за просечната потрошувачка за
      одредена старосна група (18-24, 25-30, 31-36, 37-47, >47)
      - **Пример на употреба:**
1. Success
  ```curl -w "HTTP %{http_code}\n" "http://127.0.0.1:5000/average_spending_by_age/35"```
![image](https://github.com/KastratiTalia/flaskProject/assets/93604292/4c001dfc-dc41-4acb-bb73-d4704b112b77)

2. User not found
```curl -w "HTTP %{http_code}\n" "http://127.0.0.1:5000/average_spending_by_age/3001"```

![image](https://github.com/KastratiTalia/flaskProject/assets/93604292/09eedb36-ed22-4e39-9370-c5fd3e5626d2)

   3. Бонус за потрошувачи
      - **Endpoint**: `/write_to_mongodb`
      - **Method**: `POST`
      - **Параметри:** user_id (integer): Уникатен user ID за купувач
                       total_spending (integer):Вкупна потрошувачка на купувач
      - **Опис:** овозможува на клиентите да доставуваат кориснички податоци што ги 
      надминуваат конкретен износ на трошење во JSON формат, кој потоа се вметнува во 
      MongoDB колекција. Износот е поставен на 2000.
      - **Одговор:** По успешен запис на податоци за одреден потрошувач во MongoDB 
       колекција, АПИ-то ќе враќа JSON објект со порака за успешен запис и со HTTP 
       status code 201 Created. Во случај на појава на грешки при запишувањето, се 
       прикажува порака со детали за грешката и соодрветен HTTP status code

      - **Пример на употреба:** 
      1. Success
``` curl -X POST -H "Content-Type: application/json" -d "{\"user_id\": 123, \"total_spending\": 2500}" "http://127.0.0.1:5000/write_to_mongodb" ```
![image](https://github.com/KastratiTalia/flaskProject/assets/93604292/e3b58d22-968d-4816-b993-8b1d20764dcb)

2. Missing parameter
```curl -X POST -H "Content-Type: application/json" -d "{\"total_spending\": 2500}" "http://127.0.0.1:5000/write_to_mongodb"```
![image](https://github.com/KastratiTalia/flaskProject/assets/93604292/fc1efd8b-31cf-4836-b0df-edc38bca13db)

3. Existing user
```curl -X POST -H "Content-Type: application/json" -d '{"user_id": 123, "total_spending": 2500}' http://127.0.0.1:5000/write_to_mongodb```
![image](https://github.com/KastratiTalia/flaskProject/assets/93604292/c02a65d9-1c54-4be2-8b02-23d127eb75d3)

4. Spending error
```curl -X POST -H "Content-Type: application/json" -d '{"user_id": 200, "total_spending": 1000}' http://127.0.0.1:5000/write_to_mongodb```

![image](https://github.com/KastratiTalia/flaskProject/assets/93604292/86d2eb1e-959c-41e6-950c-48362ce088cd)


   4. Дополнителни API endpoints:
      1. Приказ на default странта
      - **Endpoint**: `/`
      - **Method**: `GET`
      - **Опис:** Оваа рута служи како почетна страница на апликацијата и прикажува HTML 
      шаблон со име index.html.

      2. Приказ на сите користници
      - **Endpoint**: `/users`
      - **Method**: `GET`
      - **Опис:** враќа информации за сите корисници од базата на податоци.
      - **Одговор:**Враќа JSON одговор кој содржи листа на корисници и нивниот број 
      доколку е достапен, или порака за грешка доколку не се најдат корисници.
      - **Пример на употреба:** 
      ```curl -w "HTTP %{http_code}\n" "http://127.0.0.1:5000/users/35"```

      3. Приказ на користник со одреден id
      - **Endpoint**: `/users/user_id`
      - **Method**: `GET`
      - **Опис:** Оваа рута враќа информации за одреден корисник врз основа на дадениот 
      user_id.
      - **Одговор:** враќа JSON одговор кој содржи кориснички информации ако корисникот 
      е пронајден или порака за грешка ако корисникот не е пронајден.
1. Success
      - **Пример на употреба:** 
      ```curl -w "HTTP %{http_code}\n" "http://127.0.0.1:5000/users/35```
![image](https://github.com/KastratiTalia/flaskProject/assets/93604292/78aa6f40-67f1-4a80-8e3a-51a1bca056a7)

2. User not found
```curl -w "HTTP %{http_code}\n" "http://127.0.0.1:5000/users/3001```
![image](https://github.com/KastratiTalia/flaskProject/assets/93604292/6f9c4f0a-6112-43b8-82b7-0389c2b002fd)


      4. Приказ на користниците со бонус 
      - **Endpoint**: `/mongodb_users`
      - **Method**: `GET`
      - **Опис:** Ги враќа користниците на кои им следува бонус. Функцијата користи 
     list(collection.find()) за да ги преземе сите корисници од MongoDB.
      - **Одговор:** Враќа JSON објект со листата на користници, или со порака за грешка 
      - **Пример на употреба:** 

3. Success
```curl -w "HTTP %{http_code}\n" "http://127.0.0.1:5000/mongodb_users"```
![image](https://github.com/KastratiTalia/flaskProject/assets/93604292/7addff17-2c84-4013-af34-236967ab589f)


## Структура на `test_project.py`
Во датотеката `test_project.py` се користи за тестирање на горе-наведените API-endpoints.
Овие тестови се креирани со помош на **unittest** библиотеката.

`TestProject` класата наследува од `unittest.TestCase` класата на **unittest**
Методите `setUp` и `tearDown` на оваа класа помагаат да се постави средина за тестирање со конфигурирање на посебна MongoDB база на податоци и нејзино чистење по секој тест. 

Тест пакетот опфаќа сценарија како што се успешно пребарување на податоци, справување со грешки и интеграција на MongoDB.
За да ги извршите тестовите, извршете ја скриптата директно користејќи ја unittest.main().

Сите тестови припаѓаат во овие две категории:
1. Дали API го враќа очекуваниот status code?
```self.assertEqual(response.status_code, 200)```
2. Дали сите клучеви се присутни во response?
```self.assertIn('user_id', response_data)```

Во рамките на оваа класа се дефинирани 13 тестови:
- Тестирање на total_spent() API'
  1. test_total_spent_successful
  2. test_total_spent_missing_user_id
  3. test_total_spent_user_not_found

-Тестирање на calculate_average_spending(user_id) API
 1. test_average_spending_successful
 2. test_average_spending_user_not_found

- Teстирање на write_to_mongodb() API
   1. test_write_to_mongodb_successful
   2. test_write_to_mongodb_existing_user
   3. test_write_to_mongodb_missing_parameters
   4. test_write_to_mongodb_invalid_total_spending

- Tестирање на get_all_users() API
  1. test_get_all_users

-Tестирање на get_user_by_id(user_id) API
 1. test_get_user_by_id_successful
 2. test_get_user_by_id_not_found

-Tестирање на get_mongodb_users() АPI
 1. test_get_mongodb_users_success

## Следно?
- Тестирање со Pytest
- Интеграција со Тelegram
- Подобра структура со Flask Blueprints (example: Separate models directory for the SQLAlchemy models)
- CRUD Operations
- Login page (Authorization & Authentication) --> which users are allowed to view certain data, add users, delete users...
- Frontend
- Production Mode

