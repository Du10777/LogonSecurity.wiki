LogonSecurity. Контроль входа в учетную запись Windows

Программа позволяет:
- Узнать о предпринятой попытке входа (набран не верный пароль)
- Узнать об успешном входе в учетную запись
- Раз в заданный интервал менять пароль и получать актуальный пароль при попытке входа

Как оно работает:
Служба постоянно мониторит журнал Windows, в который пишутся попытки входа и успешные входы. Если было зафиксировано определенное событие - вы получаете уведомление на электронную почту.
![](https://raw.githubusercontent.com/Du10777/LogonSecurity/master/LogonSecurity/ScreenShots/EMail_Logon.jpg)

Так-же, при попытке входа вы получаете письмо с информацией о том, что в вашу учетную запись пытались войти, и актуальный одноразовый пароль.
![](https://raw.githubusercontent.com/Du10777/LogonSecurity/master/LogonSecurity/ScreenShots/EMail_LogonTry.jpg)

При входе в учетную запись, или выходе из неё - пароль меняется

## Первый запуск
1. Скачайте [свежий релиз](https://github.com/Du10777/LogonSecurity/releases) и разместите программу в удобном для вас месте (например, в Program Files)


## Скриншоты
![](https://raw.githubusercontent.com/Du10777/LogonSecurity/master/LogonSecurity/ScreenShots/General.png)
![](https://raw.githubusercontent.com/Du10777/LogonSecurity/master/LogonSecurity/ScreenShots/Users.png)
![](https://raw.githubusercontent.com/Du10777/LogonSecurity/master/LogonSecurity/ScreenShots/Log.png)