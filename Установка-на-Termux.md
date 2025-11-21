# Туториал по установке LumintoGold на Termux

## Начало:  
1. Команды вводить по очереди  
2. Термукс скачивать с FDroid: https://f-droid.org/packages/com.termux  

## Команды в термуксе для установки  
`pkg update -y`  
> Обновляет данные о пакетах  

`termux-change-repo` и 2 раза Enter
> Установит ваш регион для скачивания пакетов

`pkg upgrade -y`  
> Обновит все пакеты

`pkg install -y python gh libuv binutils rust`  
> Установит python и gh + необходимые библиотеки 

`gh auth login`  
> Авторизация в вашем Github. Нужно будет подтвердить и скопировать код для этого.

`gh repo clone trassert/LumintoGold`  
> Установит LumintoGold 

`cd LumintoGold`  
> Перейдёт в папку с LumintoGold

`pip install -r requirements.txt`  
> Установит нужные либы (может занять некоторое время, особенно на слабом телефоне)

### Если нет папок внутри проекта, создаём их

`mkdir clients`  
`mkdir db`  
`mkdir sessions`  

### Создаем экземпляр клиента:

`nano clients/<ваш-номер>.json`  
В файл вставьте  
```
{
    "typing.delay":0.05,
    "mask.read":[],
    "typings":"..",
    "api_id":"ваш-api-id",
    "api_hash":"ваш-api-hash",
    "iris.farm":false
}
```  
Нажмите Ctrl + S, потом Ctrl + X

## Запуск бота 
`python main.py`  
Но убедитесь, что вы в папке с проектом:  
`cd LumintoGold`

## Обновление бота (если вы ставили по тутору):
`gh repo sync`