# Reparatur

# одна команда, ~1 МБ sudo apt install iperf3
Windows 11 установка не нужна
1
Скачать zip
github.com/ar51an/iperf3-win-builds/releases
2
Распаковать, например в
C:\iperf3\
3
Открыть PowerShell в папке
# Shift + правая кнопка → "Открыть PowerShell здесь"
Запуск теста
Linux Сервер (ноутбук 1)
iperf3 -s
Оставить запущенным и перейти ко второму ноутбуку
Windows 11 Клиент (ноутбук 2)
# узнать IP сервера: ip addr (Linux) или ipconfig (Windows) .\iperf3.exe -c 192.168.50.59
Оба ноутбука Windows
# на сервере .\iperf3.exe -s
# на клиенте .\iperf3.exe -c <IP_сервера>
Дополнительные команды
# двунаправленный тест одновременно iperf3 -c 192.168.50.59 --bidir
# UDP, 30 секунд — проверка потерь пакетов iperf3 -c 192.168.50.59 -u -b 1G -t 30
