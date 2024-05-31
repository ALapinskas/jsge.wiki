**Date:** Oct 12 2023

**Title:** Add modules functionality and endpoint

**Status:** Done

**Context:** 
Current implementation have minimum requirement functionality.
Required to add optional extended functionality for render spine animations,
and add possibility to extend render functionality in future,
such as add custom render objects and their webgl programs.
***
Текущая реализация имеет минимальное количество функциональности для работы. 
Требуется добавить опциональную расширенную функциональность для рендера spine анимаций,
а также добавить возможность в будущем расширять функциональность рендера,
чтобы получить возможность добавлять свои объекты рендера и webgl программы для них.

**Decision:**
Created an endpoint class to install new extensions: IExtension
Class includes methods:
* registerDrawObject(createInstanceKey, createInstanceMethod) - method for extend DrawObjectFactory,
creates new object with key createInstanceKey and create instance method createInstanceMethod,
after created, create instance method can be called from drawObjectFactory: this.draw[createInstanceKey]
* registerAndCompileWebGlProgram(programName, vertexShader, fragmentShader, uVars, aVars) - method for register new webgl program
* registerRenderInit(method) - метод для регистрации метода инициализации
* registerObjectRender(objectClassName, objectRenderMethod, objectWebGlDrawProgram) -  method for register render for object with class name objectClassName
***
Добавлен новый класс для установки расширений: IExtension
Класс имеет методы:
* registerDrawObject(createInstanceKey, createInstanceMethod) - метод для расширения DrawObjectFactory,
добавляет новый объект с ключом createInstanceKey и методом создания экземпляра createInstanceMethod,
после добавления, объект может быть создан с помощью this.draw[createInstanceKey]
* registerAndCompileWebGlProgram(programName, vertexShader, fragmentShader, uVars, aVars) - метод для регистрации
новой webgl программы
* registerRenderInit(method) - метод для регистрации метода инициализации
* registerObjectRender(objectClassName, objectRenderMethod, objectWebGlDrawProgram) - метод для регистрации
рендера для объекта рендера с именем класса objectClassName
        
        Modules types:
        1. System modules. Which will have access to systemInterface and its child functionality.
        2. GameStage modules. Which will have same access as system modules and additionally
         screenPage child functionality, such as GameStage.start, stop, render, context and stageData.
        GameStage modules should be installed for every screenPage separately, or installed for one stage 
        and activated for the others.
        3. Render modules, is GameStage modules, focused on render objects:
            1. Modules could extend current render system by doing:
                * Extend drawObjectFactory to have new drawObjects
                * Provide information to the IRender on how this objects should be drawn, 
                    the webgl programs they should use,
                    this webgl programs itself,
                    init render phase if needed,
                    render method for this objects
            2. Render modules will need to access next part of application:
                * a iLoader, which could be accessed via ISystem.
                * SystemSettings, which could be accessed via ISystem.
                * draw context, which is a part of IRender and could be accessed via GameStage.
                * GameStageData, which is a part of IRender and could be accessed via GameStage.
                * GameStage.start, .stop methods
        

Todo: https://github.com/users/ALapinskas/projects/2
