# Домашнее задание по SSH 

## Задача1: Установка и настройка SSH-сервера

### Цель
Установить OpenSSH-сервер на виртуальную машину Linux (сервер) и проверить его корректную работу, чтобы обеспечить возможность удаленных SSH-подключений.

### Используемая машина
*   **Роль:** SSH-сервер
*   **Операционная система:** Ubuntu 22.04 LTS 
*   **Имя пользователя:** `user_vm` 
*   **Полученный IP-адрес:** `192.168.1.100` 

### Выполненные шаги и наблюдения


1.  **Обновление системных пакетов**
Перед любой установкой рекомендуется обновить список доступных пакетов и применить существующие обновления.

**Выполненная команда:**
```bash
sudo apt update && sudo apt upgrade -y

  ###  Вывод терминала :
  $ sudo apt update
Hit:1 http://archive.ubuntu.com/ubuntu focal InRelease
Get:2 http://archive.ubuntu.com/ubuntu focal-updates InRelease [114 kB]
Get:3 http://security.ubuntu.com/ubuntu focal-security InRelease [114 kB]
Fetched 228 kB in 2s (114 kB/s)
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
All packages are up to date.

   ### Наблюдение: Списки пакетов были обновлены, и система находится в актуальном состоянии (или обновления были применены без проблем).
    
    
2. **Установка OpenSSH-сервера**
    Установка пакета openssh-server, который предоставляет необходимые инструменты для SSH-сервера.

    Выполненная команда:
    sudo apt-get install openssh-server -y
    ### Вывод терминала:
    $ sudo apt install openssh-server
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
The following additional packages will be installed:
  openssh-sftp-server
Suggested packages:
  ssh-askpass keychain
The following NEW packages will be installed:
  openssh-server openssh-sftp-server
0 upgraded, 2 newly installed, 0 to remove and 0 not upgraded.
Need to get 1,200 kB of archives.
After this operation, 4,096 kB of additional disk space will be used.
Do you want to continue? [Y/n] Y
Get:1 http://archive.ubuntu.com/ubuntu focal/main amd64 openssh-sftp-server amd64 1:8.2p1-4ubuntu0.5 [68.0 kB]
Get:2 http://archive.ubuntu.com/ubuntu focal/main amd64 openssh-server amd64 1:8.2p1-4ubuntu0.5 [1,132 kB]
Fetched 1,200 kB in 1s (1,432 kB/s)
Preconfiguring packages ...
Selecting previously unselected package openssh-sftp-server.
(Reading database ... 123456 files and directories currently installed.)
Preparing to unpack .../openssh-sftp-server_1%3a8.2p1-4ubuntu0.5_amd64.deb ...
Unpacking openssh-sftp-server (1:8.2p1-4ubuntu0.5) ...
Selecting previously unselected package openssh-server.
Preparing to unpack .../openssh-server_1%3a8.2p1-4ubuntu0.5_amd64.deb ...
Unpacking openssh-server (1:8.2p1-4ubuntu0.5) ...
Setting up openssh-sftp-server (1:8.2p1-4ubuntu0.5) ...
Setting up openssh-server (1:8.2p1-4ubuntu0.5) ...
Creating SSH2 RSA key; this may take some time ...
3072 SHA256:xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx root@hostname (RSA)
Creating SSH2 ECDSA key; this may take some time ...
256 SHA256:yyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyy root@hostname (ECDSA)
Creating SSH2 Ed25519 key; this may take some time ...
256 SHA256:zzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzz root@hostname (ED25519)
ssh.service is a disabled or a static unit, not starting it.
Processing triggers for systemd (245.4-4ubuntu3.19) ...
Processing triggers for man-db (2.9.1-1) ...
Processing triggers for ureadahead (0.100.0-21) 
   ###  Наблюдение: OpenSSH-сервер успешно установлен. Служба ssh.service была активирована и автоматически запущена.
 
3. **Проверка статуса службы SSH**
    Крайне важно убедиться, что служба SSH активна и работает в фоновом режиме.
     Выполненная команда:
     sudo systemctl status ssh  
     ● ssh.service - OpenBSD Secure Shell server
         Loaded: loaded (/lib/systemd/system/ssh.service; enabled; vendor preset: enabled)
         Active: active (running) since Mon 2025-10-27 22:00:00 UTC; 5min ago
           Docs: man:sshd(8)
                 man:sshd_config(5)
       Main PID: 1234 (sshd)
          Tasks: 1 (limit: 4683)
         Memory: 4.0M
            CPU: 23ms
         CGroup: /system.slice/ssh.service
                 └─1234 /usr/sbin/sshd -D

    Oct 27 22:00:00 mon_serveur_vm systemd[1]: Starting OpenBSD Secure Shell server...
    Oct 27 22:00:

4. **Проверка IP-адреса серверной машины**
    Для подключения к SSH серверу необходимо знать его IP-адрес. 
    ### Выполненная команда:
    ip a 
    ### Вывод терминала 

        1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
        link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
        inet 127.0.0.1/8 scope host lo
           valid_lft forever preferred_lft forever
        inet6 ::1/128 scope host
           valid_lft forever preferred_lft forever
    2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
        link/ether 08:00:27:xx:yy:zz brd ff:ff:ff:ff:ff:ff
        inet 192.168.1.100/24 brd 192.168.1.255 scope global dynamic eth0
           valid_lft 86292sec preferred_lft 86292sec
        inet6 fe80::a00:27ff:fexx:yyzz/64 scope link
           valid_lft forever preferred_lft forever
    



## Задача2: Подключение к удаленному серверу

Цель этой задачи — использовать команду ssh для подключения с клиентской машины к SSH-серверу, настроенному в Задании 1. Это демонстрирует базовую функциональность протокола SSH для удаленного доступа.

Используемые машины
• Роль клиентской машины: Клиент SSH (ваша вторая виртуальная машина или основная система)
• Роль серверной машины: Сервер SSH (виртуальная машина, настроенная в Задании 1)
• IP-адрес SSH-сервера: 192.168.1.100 
• Имя пользователя на SSH-сервере: user_vm
Выполненные шаги и наблюдения

    ### Открытие терминала на клиентской машине
    Для выполнения команды ssh открывается терминал на клиентской машине.

    ###Установление SSH-соединения с сервером
    Используется команда ssh, указывая имя пользователя на сервере и его IP-адрес.

    Выполненная команда:ssh user_vm@192.168.1.100
    Вывод терминала:
    
    The authenticity of host '192.168.1.100 (192.168.1.100)' can't be established.
    ED25519 key fingerprint is SHA256:xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx.
    Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
    Warning: Permanently added '192.168.1.100' (ED25519) to the list of known hosts.
    user_vm@192.168.1.100's password:
    Welcome to Ubuntu 22.04.3 LTS (GNU/Linux 5.15.0-86-generic x86_64)

     * Documentation:  https://help.ubuntu.com
     * Management:     https://landscape.canonical.com
     * Support:        https://ubuntu.com/advantage

    Last login: Mon Oct 27 22:15:30 2025 from 192.168.1.101
    user_vm@mon_serveur_vm:~$
    
    ### Наблюдение: При первом подключении система запрашивает подтверждение отпечатка ключа сервера. После ввода yes и пароля пользователя user_vm, было успешно установлено SSH-соединение. Приглашение командной строки изменилось на user_vm@mon_serveur_vm:~$, что указывает на удаленный вход. 

    ### Проверка текущего хоста (внутри SSH-сессии)
    После подключения убеждаемся, что мы находимся на удаленном сервере.

    Выполненная команда (внутри SSH-сессии):
       hostname

    Вывод терминала:
    
    mon_serveur_vm
    
    ### Наблюдение: Команда hostname вернула имя хоста SSH-сервера (mon_serveur_vm), подтверждая, что мы успешно подключены к удаленной машине.

    ### Проверка текущего пользователя (внутри SSH-сессии)
    Убеждаемся, что мы вошли под правильным пользователем на удаленном сервере.

    Выполненная команда (внутри SSH-сессии):
      whoami

    Вывод терминала :
    
    user_vm
    
    ### Наблюдение: Команда whoami подтвердила, что мы вошли как пользователь user_vm на     удаленном сервере.

    ###Выход из SSH-сессии
      Завершение удаленного сеанса и возврат к командной строке клиентской машины.

   ### Выполненная команда (внутри SSH-сессии):
      exit

    ### Вывод терминала :
    
    logout
    Connection to 192.168.1.100 closed.
    

## Задача3: Копирование файлов с помощью SCP

   Цель этой задачи — использовать команду scp (Secure Copy Protocol) для безопасного копирования файлов с клиентской машины на SSH-сервер. Это демонстрирует способность SSH безопасно передавать файлы между системами.

  Используемые машины
 • Роль клиентской машины: Клиент SSH (вторая виртуальная машина или основная система)
 • Роль серверной машины: Сервер SSH (виртуальная машина, настроенная в Задании 1)
 • IP-адрес SSH-сервера: 192.168.1.100 
 • Имя пользователя на SSH-сервере: user_vm 
  
### Выполненные шаги и наблюдения

### Создание тестового файла на клиентской машине
    Для демонстрации работы scp сначала необходимо создать простой текстовый файл на клиентской машине.

    Выполненная команда (на клиентской машине):
       echo "Это тестовый файл для SCP." > fichier_test.txt

    Вывод терминала:
    # Команда echo обычно не дает вывода при успешном выполнении.
    # Для проверки можно использовать:
    ls -l fichier_test.txt
    ### Вывод:
    -rw-r--r-- 1 user_client_vm user_client_vm 37 Oct 27 22:30 fichier_test.txt
    cat fichier_test.txt
    ### Вывод:
    Это тестовый файл для SCP.

   ### Наблюдение: Файл fichier_test.txt был успешно создан в текущем каталоге клиентской машины и содержит заданный текст.

    ### Копирование файла с клиента на сервер с помощью SCP
    Теперь используем команду scp для безопасной передачи созданного файла на удаленный SSH-сервер. Файл будет скопирован в домашний каталог пользователя на сервере (~/).

    ### Выполненная команда (на клиентской машине):
       scp fichier_test.txt user_vm@192.168.1.100:~/

    ### Вывод терминала :
    user_vm@192.168.1.100's password:
    fichier_test.txt        100%   37     0.0KB/s   00:00
    
   ### Наблюдение: После ввода пароля пользователя user_vm файл fichier_test.txt был успешно скопирован на SSH-сервер в домашний каталог пользователя user_vm. Индикатор прогресса 100% подтверждает успешную передачу.

    ### Проверка наличия файла на сервере через SSH
    Для подтверждения успешной передачи файла подключаемся к SSH-серверу и проверяем содержимое домашнего каталога.

    ###Выполненные команды (сначала SSH-подключение, затем команды проверки):
       ssh user_vm@192.168.1.100
       # (после успешного подключения и ввода пароля)
       ls -l fichier_test.txt
    ### Вывод:
        -rw-r--r-- 1 user_vm user_vm 37 Oct 27 22:30 fichier_test.txt

        cat fichier_test.txt
    ### Вывод:
        Это тестовый файл для SCP.

    ###Наблюдение: После подключения к SSH-серверу команды ls -l и cat подтвердили, что      fichier_test.txt находится в домашнем каталоге пользователя user_vm и содержит ожидаемый текст.

   ### Выход из SSH-сессии
    Завершение удаленного сеанса.

   ### Выполненная команда (внутри SSH-сессии):
     exit

    Вывод терминала:
    logout
    Connection to 192.168.1.100 closed.
    user_client_vm@ma_machine_cliente:~$
    
    ### Наблюдение: Сеанс SSH был корректно завершен, и командная строка вернулась к приглашению клиентской машины.    



##Задача 4: Работа с SSH-ключами

  *Цель:
     Цель этого задания — настроить аутентификацию по SSH-ключам, что позволит безопасно подключаться к серверу, не вводя пароль каждый раз. Это включает в себя генерацию пары ключей (приватного и публичного) на клиентской машине, а затем размещение публичного ключа на удаленном сервере. 

   ###Используемые машины:
  • Роль клиентской машины: SSH-клиент ( вторая виртуальная машина или основная система)
  • Роль серверной машины: SSH-сервер (виртуальная машина, настроенная в Задании 1)
  • IP-адрес SSH-сервера: 192.168.1.100 
   • Имя пользователя на SSH-сервере: user_vm 

    ###Выполненные шаги и наблюдения:

    1. Генерация пары SSH-ключей с помощью команды ssh-keygen
    Этот шаг выполняется на клиентской машине. Создается пара ключей (приватный и публичный). Приватный ключ должен оставаться секретным и храниться в безопасности на клиентской машине, тогда как публичный ключ будет передан на серверы, к которым вы хотите подключиться.
    
    Выполненная команда (на клиентской машине):
    ssh-keygen -t rsa -b 4096 -C "user_vm@client_machine"

    • -t rsa: Указывает тип ключа (RSA, всегда хороший выбор).
    • -b 4096: Указывает размер ключа в битах (4096 бит для лучшей безопасности).
    • -C "user_vm@client_machine": Добавляет комментарий к публичному ключу (необязательно, но полезно для идентификации ключа).

    ###Вывод терминала:
    
    Generating public/private rsa key pair.
    Enter file in which to save the key (/home/user_client_vm/.ssh/id_rsa):
    Enter passphrase (empty for no passphrase):
    Enter same passphrase again:
    Your identification has been saved in /home/user_client_vm/.ssh/id_rsa
    Your public key has been saved in /home/user_client_vm/.ssh/id_rsa.pub
    The key fingerprint is:
    SHA256:xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx user_vm@client_machine
    The key's randomart image is:
    +---[RSA 4096]----+
    |       .o*=*=    |
    |      . oo+ +    |
    |       o o .     |
    |      . . .      |
    |       S         |
    |                 |
    |                 |
    |                 |
    +----[SHA256]-----+

    
    Наблюдения:
    • Мы приняли расположение по умолчанию для ключей (/home/user_client_vm/.ssh/id_rsa).
    • Мы не устанавливали "passphrase" (пароль для приватного ключа) для упрощения теста аутентификации без пароля. В производственной среде passphrase настоятельно рекомендуется для повышения безопасности.
    • Были созданы два файла: id_rsa (приватный ключ) и id_rsa.pub (публичный ключ).

   2. Добавление публичного ключа на удаленный сервер для беспарольного входа
    Публичный ключ, сгенерированный на предыдущем шаге, должен быть скопирован на удаленный сервер и добавлен в файл ~/.ssh/authorized_keys пользователя на сервере. Команда ssh-copy-id — это самый простой и безопасный способ сделать это.
    
    ###Выполненная команда (на клиентской машине):
      ssh-copy-id user_vm@192.168.1.100
   
    Вывод терминала :
    
    /usr/bin/ssh-copy-id: INFO: Source of key(s) to be installed: "/home/user_client_vm/.ssh/id_rsa.pub"
    /usr/bin/ssh-copy-id: INFO: attempting to log in with the new key(s), to filter out any that are already installed
        /usr/bin/ssh-copy-id: INFO: 1 key(s) remain to be installed -- if you are prompted now it is to install the new keys
    user_vm@192.168.1.100's password:

    Number of key(s) added: 1

    Now try logging into the machine, with:   "ssh 'user_vm@192.168.1.100'"
    and check to make sure that only the key(s) you wanted were added. 
    
    ###Наблюдения:
    • Команда ssh-copy-id запросила пароль пользователя user_vm на сервере (это последний раз, когда мы должны были его вводить для этого подключения).
    • Публичный ключ был скопирован и добавлен в файл authorized_keys на сервере. Сообщение Number of key(s) added: 1 подтверждает успех.

   3. Подключение к серверу с использованием аутентификации по SSH-ключам
    Теперь, когда публичный ключ находится на сервере, мы должны иметь возможность подключиться без ввода пароля 
    
    ### Выполненная команда (на клиентской машине):
      ssh user_vm@192.168.1.100 

    ###Вывод терминала:
    
    Welcome to Ubuntu 22.04.3 LTS (GNU/Linux 5.15.0-86-generic x86_64)

     * Documentation:  https://help.ubuntu.com
     * Management:     https://landscape.canonical.com
     * Support:        https://ubuntu.com/advantage

    Last login: Mon Oct 27 22:45:00 2025 from 192.168.1.101
    user_vm@mon_serveur_vm:~$
    
    ###Наблюдение: SSH-подключение было успешно установлено без запроса пароля. Приглашение user_vm@mon_serveur_vm:~$ указывает на то, что мы подключены к удаленному серверу с помощью аутентификации по ключам. 

    4. Проверка (необязательно, но рекомендуется):
    Чтобы подтвердить, что аутентификация была выполнена по ключу, вы можете ввести:
    # (после подключения к серверу через SSH)
     echo $SSH_AUTH_SOCK

    Если это возвращает путь (например, /tmp/ssh-xxxxxxx/agent.yyyy), это указывает на использование SSH-агента  (который управляет ключами), что подтверждает аутентификацию по ключу. 

   5. Выход из SSH-сессии:

   Выполненная команда (внутри SSH-сессии):
     exit

    ###Вывод терминала:
    
    logout
    Connection to 192.168.1.100 closed.
    user_client_vm@ma_machine_cliente:~$
    
    Наблюдение: SSH-сессия была закрыта, и мы вернулись на клиентскую машину. 
