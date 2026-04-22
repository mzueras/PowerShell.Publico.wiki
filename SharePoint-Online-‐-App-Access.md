Este procedimiento indica como acceder a SharePoint mediante aplicación.

Solo se permite acceso si es con un certificado, en caso de acceder con secret, va a fallar.

<img width="1040" height="99" alt="image" src="https://github.com/user-attachments/assets/c7a894a5-193d-4765-be42-3b22b003bd3d" />

Para configurarlo correctamente vamos a necesitar una app empresarial con el permiso Sites.Selected de SharePoint, no de Graph.


Comenzamos creando la aplicación:

<img width="1093" height="560" alt="image" src="https://github.com/user-attachments/assets/0b22ab37-f22a-41a8-aeaa-512c63c45c3e" />


Agregamos los permisos:

<img width="1627" height="645" alt="image" src="https://github.com/user-attachments/assets/326f3a1e-587b-408a-afdd-019dafdcda95" />

<img width="833" height="835" alt="image" src="https://github.com/user-attachments/assets/0569441b-63d5-4550-a55d-6488acb7c41b" />


Comprobamos que debemos agregar consentimiento del administrador. Por lo que hacemos click en "Condecer consentimiento de administrador para..."

<img width="1052" height="319" alt="image" src="https://github.com/user-attachments/assets/98b71954-caed-45ad-a9fc-c772e780d043" />

<img width="775" height="166" alt="image" src="https://github.com/user-attachments/assets/86c20f30-50dc-4c0b-86bc-31249391b17f" />

<img width="1013" height="77" alt="image" src="https://github.com/user-attachments/assets/4be8bdef-1f4e-4398-a255-9db8039e5719" />


Ejecutamos este script con permisos de administrado en nuestro equipo para generar un certificado autofirmado:
[Certificado_Autofirmado.ps1](https://github.com/mzueras/PowerShell.Publico/blob/main/ConexionSharePointCertificado/Certificado_Autofirmado.ps1)

Obtendremos una serie de archivos.


