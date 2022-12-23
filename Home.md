**Порядок использования:**
1. Установить на сцену DIContanier;

![image](https://user-images.githubusercontent.com/31155244/208209524-1f8a9615-385a-4482-8544-fbfe61e8c087.png)

2. Наследовать производные Installer от [`AbstractInjectionInstaller`](https://github.com/koliadrot/DI/blob/develop/Assets/UnityDev/DI/Scripts/AbstractInjectionInstaller.cs);
3. Забиндить инсталлеры в контейнер зависмостей [`DIContanier`](https://github.com/koliadrot/DI/blob/develop/Assets/UnityDev/DI/Scripts/DIContanier.cs) через `Bind` в методе `InstallBindings`;

![image](https://user-images.githubusercontent.com/31155244/208209571-fb6cfd19-be6e-410f-a342-d319f3115b5c.png)

4. Прокинуть в список DIContanier реализованные производные Installer в сериализованный список;

![image](https://user-images.githubusercontent.com/31155244/208209609-e530f009-12bb-4c8e-bc40-efd170dccb57.png)

5. В методах, где потребуется внедрять зависимости, необходимо пометить атрибутом [`Inject`](https://github.com/koliadrot/DI/blob/develop/Assets/UnityDev/DI/Scripts/InjectAttribute.cs);

![image](https://user-images.githubusercontent.com/31155244/209406402-2ec92bd6-1212-4b0e-a370-ca1237369cde.png)

6. Если требуется внедрить зависимость в процессе работы приложения в созданном префабе, то необходимо создавать префаб через метод `InstantiateObject` у 
 контейнера зависимостей [`DIContanier`](https://github.com/koliadrot/DI/blob/develop/Assets/UnityDev/DI/Scripts/DIContanier.cs).

* **Инжекция зависимостей работает только в методы**
* В проекте имеется демо сцена с презентацией работоспособности плагина;