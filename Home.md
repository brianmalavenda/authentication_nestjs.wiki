Welcome to the authentication_nestjs wiki!

# ERROR CLASS-VALIDATOR

## Descripcion
[Nest] 44497  - 04/14/2025, 4:25:20 PM     LOG [NestApplication] Nest application successfully started +2ms
[Nest] 44497  - 04/14/2025, 4:25:20 PM   ERROR [PackageLoader] The "class-validator" package is missing. Please, make sure to install it to take advantage of ValidationPipe.

## Solución

npm install class-validator class-transformer

# ERROR CONECTAME A MYSQL CON DB_BEAVER

## Descripcion
Public Key Retrieval is not allowed
![image](https://github.com/user-attachments/assets/4ba93be0-8965-4f75-90d3-ee0d5b35a027)

Este error ocurre cuando estás usando autenticación por contraseña con el driver JDBC de MySQL (como estás haciendo en tu conexión JDBC: jdbc:mysql://localhost:3306/authentication) y el método de autenticación requiere recuperar la clave pública, lo cual por defecto está deshabilitado en el driver.

## Solución

Habilitar la recuperación de clave pública en la URL JDBC
Agrega el parámetro allowPublicKeyRetrieval=true en la URL de conexión JDBC. También es buena práctica añadir useSSL=false si no estás usando SSL.

jdbc:mysql://localhost:3306/authentication?allowPublicKeyRetrieval=true&useSSL=false

