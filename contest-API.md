Следующие url запросы начинаются с префикса 'contest/'

check-solution/ - проверка решения  
Параметры:  
> code-file - файл с пользовательским кодом  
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

Возращаемые значения:
После проверки решения:
```
{
    'status': 'ok',
    'response': <response>
}
```
response - json файл с результатами проверки решения вида
```
{
    'status': {
        1: 'OK',
        2: 'OK',
        3: 'TL/ME/CE/RE/Wrong Answer',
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