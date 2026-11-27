# VLAN и LACP
### Описание/Пошаговая инструкция выполнения домашнего задания:
в Office1 в тестовой подсети появляется сервера с доп интерфейсами и адресами<br>
в internal сети testLAN: <br>
- testClient1 - 10.10.10.254<br>
- testClient2 - 10.10.10.254<br>
- testServer1- 10.10.10.1 <br>
- testServer2- 10.10.10.1<br><br>

Развести вланами:<br>
testClient1 <-> testServer1<br>
testClient2 <-> testServer2<br><br>

Между centralRouter и inetRouter "пробросить" 2 линка (общая internal сеть) и объединить их в бонд, проверить работу c отключением интерфейсов
________________________________________________________________________________________

Схема сети:<br><br>
<img width="780" height="723" alt="image" src="https://github.com/user-attachments/assets/fb9886ca-344f-4cab-9e43-b07028b1c7fe" /><br><br>
Поднимаем стенд из [Vagrantfile](https://github.com/mrigorevich/vlan_lacp/blob/main/Vagrantfile) <br>
`vagrant up`<br>
На хостовой машине скопируем в shared ключи, созданные vagrant и перейдем в ВМ ansible.<br><br>
<img width="974" height="69" alt="image" src="https://github.com/user-attachments/assets/b7321267-47dd-43d7-8e7d-2c4d0efe776d" /><br><br>
`cp *key ~/.ssh/`<br>
`chmod 600 ~/.ssh/*key`<br><br>
Запустим [playbook.yml](https://github.com/mrigorevich/vlan_lacp/blob/main/playbook.yml) для установки пакетов, создания vlan-ов и бондов.<br>
`ansible-playbook -i hosts.ini playbook.yml`<br><br>
Выборочно проверим связность в созданных vlan-ах:<br><br>
<img width="974" height="128" alt="image" src="https://github.com/user-attachments/assets/f5ce2ad7-8d29-46ca-b927-31a2c2fd34de" /><br><br>
<img width="974" height="138" alt="image" src="https://github.com/user-attachments/assets/83591a71-aa26-4d07-8ce1-f40ce73a5cb0" /><br><br>
Проверим работу бонда между inetRouter и centralRouter.<br><br>
На ВМ centralRouter запустим:<br>
`ping 192.168.255.1`<br><br>
А на ВМ inetRouter отключим один из интерфейсов бонда (enp0s9):<br>
`ip link set enp0s9 down`<br><br>
Видим на centralRouter короткую задержку пинга, но он продолжил работать:<br><br>
<img width="974" height="164" alt="image" src="https://github.com/user-attachments/assets/f8235207-c50b-4fef-b2b6-3e5e836e7d4d" /><br><br>
Отключим второй интерфейс на ВМ inetRouter:<br>
` ip link set enp0s10 down`<br><br>
Пинг пропадает.<br><br>
Вернем поочередно оба интерфейса:<br><br>
<img width="974" height="202" alt="image" src="https://github.com/user-attachments/assets/8dc76baf-a017-45f9-bafc-158ea26b505c" /><br><br>
Связность восстановилась.<br><br>
Можно было еще настраивать маршруты, но это не входило в начальное ТЗ.
