#Componentes de Struts

Struts se compone principalmente de los siguientes componentes

* Archivos de Configuración
* El API de Struts
* Librerias de acciones JSP

##Archivos de Configuracion

El archivo de configuracion de struts y a su vez el mas importante es **struts-config.xml** ejemplo de este archivo

```xml
<?xml version="1.0" encoding="ISO-8859-1" ?> 
<!DOCTYPE struts-config PUBLIC 
"-//Apache Software Foundation//DTD Struts Configuration 1.1//EN" 
"http://jakarta.apache.org/struts/dtds/struts-config_1_1.dtd"> 
<struts-config> Form bean Definitions 
<form-beans> 
   <form-bean name="CustomerForm" type="mybank.example.CustomerForm"/> 
   <form-bean name="LogonForm" type="mybank.example.LogonForm"/> 
</form-beans> Global Forward Definitions 
<global-forwards> 
   <forward name="logon" path="/logon.jsp"/> 
   <forward name="logoff" path="/logoff.do"/> 
</global-forwards> Action Mappings 

<action-mappings> 
   <action 
        path="/submitDetailForm" 
        type="mybank.example.CustomerAction" 
        name="CustomerForm" 
        scope="request" 
        validate="true" 
        input="/CustomerDetailForm.jsp"> 
   <forward name="success" 
        path="/ThankYou.jsp" 
        redirect=”true” /> 
   <forward name="failure" 
        path="/Failure.jsp" /> 
   </action> 
   <action path=”/logoff” 
           parameter=”/logoff.jsp” 
           type=”org.apache.struts.action.ForwardAction” /> 
   </action-mappings> Controller Configuration 
   <controller processorClass="org.apache.struts.action.RequestProcessor" /> 
   <message-resources parameter="mybank.ApplicationResources"/> 
</struts-config>
```

Otros archivos de configuracion no obligatorios pero interesantes son

**ApplicationResources.properties** se trata de un archivo de texto plano para el almacenamiento de cadenas de texto en forma de parejas *llave=valor* de tal forma que en la vista de nuestras aplicaciones referenciemos dichas cadenas y asi desacoplemos el etiquetado de objetos de la vista y su implementacion en tiempo de ejecucion.

asi mismo este arhcivo puede servir para la internalizacion de aplicaciones o el almacenamiento de mensajes de error personalizados, este archvo debe estar debtri de alguno de los paquetes de la aoplicacion ademas de declarar la entrada correspondiente en el archivo struts-config.xml

**validator-rules.xml** contiene las reglas de los validadores atulizados para la vadlidacion automatica de los datos suministrados por el usuario en nuestra aplicacion

**validation.xml** se utiliza para la asignacion de validadores a los campos de los formularios

**tiles-defs.xml** es la forma de generar platillas o templates de vistas a fin de reutilizar codigo de diseño de vistas(jsp's) y al mismo tiempo lograr un diseño homogeneo y armonico de nuestra aplicacion


##El API de Struts

las clases *'core'* se pueden localizar en el paquete org.apache.struts.actions, destacaremos las siguietes clases

###ActionServlet

Es un objeto concreto que extiende de HttpServlet y sera el unico servlet de la aplicaion que atendera TODAS las solicitudes(request) de nuestra aplicacion

El objeto ActionServlet lleva a cabo las siguientes funciones, cada vez que recibe una peticion (en adelante request) extrae la 'ultima parte' de la url y reviza en el archivo struts-config.xml para instanciar el correspondiente [Action]() que aplicara la logica (Controller en MVC) y redireccione de acuerdo a los parametros suministrados por el usuario.