Инструкция, как перенести репу на git.vimpelcom.ru
1. Заходим в VDI на git.vimpelcom.ru, добавляем ключ SSH.
2. Создаём в проектном/личном неймспейсе репу, допустим `git.vimpelcom.ru/products/dspl/dpl-main`. Если репа есть — пропускаем этот шаг.
3. В локальной репе добавляем remote:

`git remote add beeline ssh://git@git.vimpelcom.ru:1122/products/dspl/dpl-main.git`

Проверяем:
```cmd
#: git remote show beeline
* remote beeline
  Fetch URL: ssh://git@git.vimpelcom.ru:1122/products/dspl/dpl-main.git
  Push  URL: ssh://git@git.vimpelcom.ru:1122/products/dspl/dpl-main.git
  HEAD branch: master
  Remote branches:
    master new (next fetch will store in remotes/beeline)
```
Если вывод сильно другой — делаем выводы, возможно нет прав/ошиблись в пути/косячная репа

4. Коннектимся по VPN.
5. `git fetch && git checkout -b bee-master beeline/master && git merge master && git push beeline bee-master`

(стягиваем ремоут, переключаемся на содержимое удалённого master в локальной ветке bee-master, вливаем туда локальный master, отправляем на сервер как bee-master).

Если при слиянии появится ошибка `fatal: refusing to merge unrelated histories`: вероятно, удалённую репу уже инициализировали коммитом. Соответственно, с точки зрения git это две разных репы; нам же достаточно разубедить его ключом `--allow-unrelated-histories`.

6. В VDI выполняем слияние bee-master => master.

**ИЛИ**

П.5. делаем через менюшки IDEA, и сразу пушим в beeline/master.