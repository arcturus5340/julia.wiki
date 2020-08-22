Следующие url запросы начинаются с префикса 'contest/'

check-solution/ - проверка решения  
Параметры:  
> file - файл с пользовательским кодом  
> language - выбранный язык  
- c  
- cpp11  
- cpp14  
- java  
- nasm  
- pabc  
- php  
- python2  
- python3  
> task - номер задачи

Возвращаемые значения:
После проверки решения:
```
{
    'status': 'ok',
    'response': <response>,
    'code': 0x00,
}
```
response - json файл с результатами проверки решения вида
```
{
    'status': {
        1: 'OK',
        2: 'OK',
        3: 'TL||ME||CE||RE||WA',
    },
    'input': {
        1: '0 0',
        2: '1 1',
    },
    'output': {
        1: '0',
        2: '2',
    },
    'program_output': {
        1: '0',
        2: '2',
        3: '42',
    },
}
```