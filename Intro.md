1. client_id, client_secret
# Get your keys at https://stepik.org/oauth2/applications/
# (client type = confidential, authorization grant type = client credentials)

2. Скачивание курса со Stepik
https://github.com/StepicOrg/Stepik-API/blob/master/examples/download_stepik_course.py
В скрипте надо прописать:
client_id = 'FIXME'
client_secret = 'FIXME'

вызов: python download_stepik_course.py ID, где ID - это ID курса
Примечание. Альтернативные степы не скачиваются.

3. Закачивание курса на Stepik
3.1. Перезапись существующего курса:
Полностью:
https://github.com/OSLL/stepic_uploader/blob/step_loader/import_course_from_folder.py
Заданный урок:
https://github.com/OSLL/stepic_uploader/blob/step_loader/import_all_steps_from_folder.py


