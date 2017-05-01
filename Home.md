Bienvenido a la documentación de MyBusinessPOS WebApp 

MBP WebApp es una interfaz web para MyBusinessPOS diseñada para funcionar completamente en un navegador web, teniendo conexión a internet, o sin tenerla. 

La aplicación tiene dos partes importantes 

### Servidor 

Es un backend programador en ASP.NET (Visual Basic .NET) hace operaciones directamente sobre la base de datos de MyBusinessPOS y no requiere que el servidor tenga instalado MyBusinessPOS. 

Para funcionar necesita IIS u otro servidor web capaz de ejecutar ASP.NET 

### Cliente 
Es una aplicación web de pagina única (SAP) diseñada enteramente en HTML5, JavaScript y CSS3. Se encarga de realizar request AJAX asíncronos que regresan una salida forrajeada en JSON. Todas las consultas se hacen al servidor por ajax en consultas estándar HTTP. 
