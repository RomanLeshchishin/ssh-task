# Работа с серверами и протокол удалённого управления SSH
## Кейс 1: Установка и настройка SSH-сервера
Установил SSH-сервер на виртуальную машину с помощью команды sudo apt-get install openssh-server, далее запустил сервер с помощь команды sudo systemctl start ssh и потом проверил статус сервера через команду sudo systemctl status ssh.

<img width="1280" height="727" alt="image" src="https://github.com/user-attachments/assets/6d67a061-02f9-4ab9-a142-e87b75f409dc" />

## Кейс 2: Подключение к удаленному серверу
Сначала получил IP-адрес удалённого сервера через команду ip a, потом подключился к нему с домашней системы, используя имя пользователя и IP-адрес.

<img width="902" height="645" alt="image" src="https://github.com/user-attachments/assets/3597cf0b-36b8-4106-a334-be1c8eb46c42" />


<img width="1142" height="662" alt="image" src="https://github.com/user-attachments/assets/7d37a816-0a4a-4f98-8269-414788deaab6" />

## Кейс 3: Копирование файлов с помощью SCP
Создал в домашней системе на рабочем столе файл copy_file.txt и потом скопировал его на удалённый сервер с помощью команды SCP на рабочий стол. Затем обратно скопировал файл с удалённого сервера в домашнюю систему, также на рабочий стол и для наглядности в документы.

<img width="1175" height="722" alt="image" src="https://github.com/user-attachments/assets/b7485b94-704d-43a3-b7df-d3f3f2b84d51" />

## Кейс 4: Работа с ключами SSH
В домашней системе сгенерировал пару ключей SSH с помощью команды ssh-keygen, указав тип и размер ключей. Далее с помощью команды SCP перенёс файл с публичным ключом на удалённый сервер в папку authorized_keys и назначил права доступа для папок .ssh и authorized_keys. Затем снова подключился к удалённому серверу используя ключи SSH, при этом ввод пароля уже не потребовался.

<img width="732" height="442" alt="image" src="https://github.com/user-attachments/assets/130330ea-aa33-49ee-b23d-ac91542e20b1" />


<img width="1078" height="80" alt="image" src="https://github.com/user-attachments/assets/2a89bf27-ac8f-4a55-a206-95ce696463f2" />


<img width="1122" height="741" alt="image" src="https://github.com/user-attachments/assets/7b5dd97d-6c8b-4e52-924d-838a12ebc308" />

## Лещишин Роман Александрович РИМ-150922к







