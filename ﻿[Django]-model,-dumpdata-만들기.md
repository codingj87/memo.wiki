## django Doc
﻿https://docs.djangoproject.com/en/2.2/ref/django-admin/#dumpdata

## 사전준비 ﻿- app_label 과 model name 알아내기

```python
from control.models import *

ReportPage._meta                     
<Options for ReportPage>

# app_label
ReportPage._meta.app_label           
'control'

# model_name
ReportPage._meta.model_name          
'reportpage'

# object_name
ReportPage._meta.object_name         
'ReportPage'
```

## ﻿dumpdata 파일로 만들기
```bash
python manage.py dumpdata --indent=4 --output=dumpReport.json control.report

# dumpdata : dumpdata 를 만들겠다는 옵션
# --indent=4 : 앞에 공백 4칸을 주겠다는 옵션
# --output=dumpReport.json : dumpReport.json 라는 파일로 출력하겠다는 옵션
# control.report : dump 뜰 모델
```
﻿= dumpReport.json 이란 이름을 파일에 데이터가 dump 떠진다

* option 중 pks 는 해당 pk의 값만 dump 뜬다
```bash
python manage.py dumpdata --indent=4 --pks=68 --output=dumpReport.json control.report
```
﻿= pk가 68인 데이터만 dump 를 떠라~

## ﻿dump 파일 shell 로 이용하기
```python
f = open('dumpReport.json')
temp = f.read()
f.close()
type(temp)    # str


# json을 이용해서 list로 만들기
import json
dump_report = json.loads(tmep)
type(dump_report)    # list

# list 로 변환 후 데이터를 상황에 맞게 이용할 수 있다

# dump_report 는 지금 이런 형태다 
[{}, {}, ...]
for d in dump_report:
    for k, v in d.items():
        print(k, v)
```

## ﻿(번외?) .py script 파일로 처리하기 (feat, call_command)
#### cmd 명령어를 script 로 처리해서 파일 하나만 실행하면 자동으로 dump 뜨고 작업 후 복구할 수 있다
```python
from django.core.management import call_command
call_command('dumpdata', '--indent=4', '--output=test.json', 'control.report')
```
