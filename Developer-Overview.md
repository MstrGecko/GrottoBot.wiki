GrottoBot can currently be divided into 3 major components.

1) The major process threads. As this update, the main Electron process is the only one in this category.

2) The external hooks to provide state info to the bot. Currently, the bot connects to Firebase for non-volitile and sensitive storage, and the dlive API endpoint.

3) The individual UI Components. as far as possible, each component is decoupled from any other so as to promoter modular additions. and compartmentalized errors introduced during development. 




   
