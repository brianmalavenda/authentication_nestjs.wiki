# Authenticacion

## Patrón de Repositorio

### Creo un controlador Auth para que medie para los accesos a la base de datos

Se crea un recurso "auth" y en el services se hacen los llamados a la base de datos de usuarios a través de la inyeccion del repository de Users

**-atuh.module**

`@Module({`
  `imports: [UsersModule],`
  `providers: [AuthService, UsersService],`
  `controllers: [AuthController],`
`})`
`export class AuthModule {}`

**-atuh.services**

`import { User } from './user.entity';`

`export class AuthService {`
  `constructor(`
    `@InjectRepository(User)`
    `private usersRepository: Repository<User>,`
  `) {}`

a través de eso, utilizo los métodos del servicio de usuario

el módulo auth tiene la lógica de authenticar pero solo va a la base de datos a través del servicio de usuarios y luego de la entidad users

