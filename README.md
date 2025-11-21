## labarotornaya работа №1
### Выполнила Сафина Диана ПИ-432Б
## Ход работы:
1. Скачала и установила Docker Desktop, открыла приложение.
   <img width="1034" height="549" alt="image" src="https://github.com/user-attachments/assets/78729ff1-aae0-4166-9229-5e24cb216220" />
2. Создала папку L1, в неё скачала файлы app.py и requirements.txt, в этой же папке создала Dockerfile. С помощью редактора VS Code создала код внутри файла, учла проброс порта 1234.
   <img width="588" height="219" alt="image" src="https://github.com/user-attachments/assets/425d5779-ad75-41e5-8df4-53bf12b48406" />
3. Собрала образ в терминале Docker Desktop с помощью команды `docker build -t alla .`
   <img width="780" height="499" alt="image" src="https://github.com/user-attachments/assets/749ffaa5-3eae-4516-b055-72a8511af580" />
4. Далее запустила контейнер с помощью команды `docker run -p alla` .
   <img width="1303" height="310" alt="image" src="https://github.com/user-attachments/assets/d0f92def-0178-478c-b5e8-ada10890a5fc" />
5. Далее перешла по ссылке `http://localhost:1234/` . Там появилась надпись:
   <img width="832" height="173" alt="image" src="https://github.com/user-attachments/assets/3361b5b7-4087-49b0-b6ed-48cd41ba3962" />
6. Следующим этапом было создание файла docker-compose.yml. В нём были прописаны следующие инструкции:
   <img width="505" height="723" alt="image" src="https://github.com/user-attachments/assets/513d8f46-3bbf-4ce7-9656-1a66e70f37be" />
7. Далее в терминале пересобрала образ с помощью команды  `docker build -t alla .` и запустила стек с помощью команды  `docker compose up`.
   <img width="1310" height="496" alt="image" src="https://github.com/user-attachments/assets/b30bb30f-2dc4-405b-9455-4f4903a4dd30" />
8. После обновления страницы надпись изменилась:
   <img width="852" height="127" alt="image" src="https://github.com/user-attachments/assets/61d99e89-35bc-4439-bf48-243b387c94ad" />

## Заключение
#### В ходе лабораторной работы были изучены основы контейнеризации с использованием Docker. Были освоены команды для управления контейнерами и образами, а также изучена надстройка Docker-compose, с помощью которой можно запускать стек контейнеров.

   


   






