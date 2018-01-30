### Термины Stepik
course - курс, section - модуль, lesson - урок


### Client_id, client_secret

Get your keys at https://stepik.org/oauth2/applications/
(client type = confidential, authorization grant type = client credentials)

### Скачивание курса со Stepik
1 вариант. Скачивание без альтернативных степов:

https://github.com/StepicOrg/Stepik-API/blob/master/examples/download_stepik_course.py

2 вариант. Скачивание с альтернативными степами:

https://github.com/OSLL/stepic_uploader/blob/master/download_stepik_course_with_step_variations.py

В скрипте нужно прописать: client_id = 'FIXME', client_secret = 'FIXME'

Вызов: python download_stepik_course.py ID, где ID - это ID курса

### Загрузка курса на Stepik
1) Перезапись существующего курса:

Полностью весь курс:
 
https://github.com/OSLL/stepic_uploader/blob/step_loader/import_all_course_from_folder.py

В скрипте нужно прописать: client_id = 'FIXME', client_secret = 'FIXME'

Заданный урок:

https://github.com/OSLL/stepic_uploader/blob/step_loader/import_all_steps_from_folder.py

В скрипте нужно прописать: client_id = 'FIXME', client_secret = 'FIXME', lesson = "FIXME"

2) Создание новых объектов (степов, уроков, модулей, курсов) и др.

https://github.com/StepicOrg/Stepik-API/blob/master/examples/create_content.py

1. Create a new lesson
1. Add new theory step to this lesson
1. Update existing theory step
1. Add new multiple (single) choice step to this lesson
1. Create a new course
1. Add new module (section) to this course
1. Add your existing lesson to this section (it is called unit)
