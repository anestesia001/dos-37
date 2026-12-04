1) Докеризовать приложение https://github.com/anestesia001/infra-inventory
2) Написать пайплайн, который
    - прогоняет линтеры для frontend и backend
    - прогоняет тесты для frontend и backend
    - собирает docker images frontend и backend (Backend не должен ожидать завершения тестирования frontend для начала собственной сборки)
    - деплоит приложение на **удаленный** сервер
3) Разделить пайплайн отдельные файлы
