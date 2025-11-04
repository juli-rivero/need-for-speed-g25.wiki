A continuación se detallan los metodos que se utilizan desde la aplicación de Qt para hacer peticiones al servidor:

* `void request_all_sessions()`: Solicita ver todas las sesiones que se encuentran activas. Su respuesta le llega a `void updateSessionsList(vector<SessionInfo>)`.