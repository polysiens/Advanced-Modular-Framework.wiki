## Initialization
Game Feature is set up in the Game instance(GI_Core).
![image](https://github.com/polysiens/ProjectStructure/assets/61312868/c124cf00-0e43-4cde-b71d-10a88c8eff8d)

***

Feature Manager is created and feature plugin load is initialized.
![image](https://github.com/polysiens/Advanced-Modular-Framework/assets/61312868/fdd2bf6b-9e0e-4a2f-ad8a-18693cd9ccf3)

***
In Feature Manager->Feature Plugin Setup we loop through InitPlugins array that is defined in GI_Core. This array is populated by the developers and defines which plugins should be loaded at start. 
![image](https://github.com/polysiens/Advanced-Modular-Framework/assets/61312868/f8cc3004-f2c8-4922-9815-6e64a70164a4)

***
Data Table DT_FeaturedPlugins is used to get the dependencies and disallowed plugins for our InitPlugin.
![image](https://github.com/polysiens/Advanced-Modular-Framework/assets/61312868/d7affd53-99a0-47be-8146-28026675f278)

Then the EnabledPlugins and DisallowedPlugins arrays are populated with unique elements.
![image](https://github.com/polysiens/Advanced-Modular-Framework/assets/61312868/327955f6-e067-476c-83e9-daf3a9368ff7)

***
After populating the arrays, we loop through EnabledPlugins and load them. If we find disallowed plugins between the enabled ones, we disable them and print a warning. Lastly we remove disallowed plugins from enabled plugins(if there were any), so the EnabledPlugins array holds only enabled plugins. 
![image](https://github.com/polysiens/Advanced-Modular-Framework/assets/61312868/35bf08ba-73fc-4d5b-985b-5fbe20d5be59)
