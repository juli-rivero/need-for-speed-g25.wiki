A continuación se detallan los metodos que se utilizan desde la aplicación de Qt para hacer peticiones al servidor:

### Obtener lista de sesiones activas

Se utiliza el metodo `void request_all_sessions();` para avisarle al servidor.

La respuesta le llega a la ventana SearchingWindow, al metodo `void updateSessionsList(vector<SessionInfo>);`.

La estructura SessionInfo se encuentra en common/structs.h
