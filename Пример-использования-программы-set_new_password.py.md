1. Установить интерпретатор Python 3.x (Как правило уже установлен в каждом современном Linux дистрибутиве)

1. Установить пакет pyusb-1.1.0

        # pip3 install pyusb==1.1.0

1. Выполнить шаги 1, 2, 3 из предыдущего раздела
1. Запустить программу:

        # sudo /usr/bin/python3 ./set_new_passsword.py

    Программа должна вывести данные подключенного устройства:

        == Target device ==

          Manufacturer : xx@xx.xx
          Product      : STM32 USB Password Manager
          Serial       : XXXXXXXXXXXX

1. Ввести желаемый пароль и нажать _Enter_.
1. Нажать последовательно _ScrollLock-NumLock-ScrollLock-NumLock_.
Устройство выведет на экран только что набранный пароль
1. Выполнить шаги 8 и 9 из предыдущего раздела
1. Be happy!
