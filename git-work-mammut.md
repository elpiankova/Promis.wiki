# Git на практике
## Создания пользователя

`$ git config --global user.name «mammut»` - Вводим имя нового пользователя

`$ git config --global user.email «email@example.com»` - Вводим email нового пользователя

Для того чтобы включить подсветку вывода в консоли для GIT, необходимо выполнить команды:

`$ git config --global color.diff true`

`$ git config --global color.status true`

`$ git config --global color.branch true`

`$ git config --global color.interactive true`

## Клонирования репозитория
Дальше нужно скачать удаленный репозиторий чтобы начать работу над имеющимся проектом
копировать можно через HTTPS или SSH 

`$ git clone https://github.com/elpiankova/Promis.git` - Клонирования через HTTPS

`$ git clone git@github.com:elpiankova/Promis.git` - Клонирования через SSH

Eсли у вас не настроен SSH то рекомендуем его настроить, поскольку будет постоянно спрашивать логин и пароль а это непродуктивно и неудобно [Ссылка на манулы для системы Debian](http://dunmaksim.blogspot.com/2014/07/ssh-debian.html)

После клонирования у вас будет вся история и все ветки и все все все на локальной машине

## Начало работы над проектом

Если вы хотите работать над проектом, для удобства стоит для каждой отдельной частицы работы создавать новую ветку и когда фича готова сливать с веткой ?????