# Preparación para la defensa del final (14/12/2026)

Preguntas de la guía "El final", con respuestas cortas y apoyadas en el código del proyecto. Practicalas en voz alta y **mostrá cada una en tu código**.

---

## Registro y validación

### 1. ¿Por qué se guarda un hash y no la password? ¿Qué hace bcrypt y para qué sirven las rondas de salt?
- Si se filtra la base, las passwords en texto plano quedan expuestas. Un **hash** es de una sola vía: no se puede volver a la password.
- **bcrypt** agrega un **salt** aleatorio distinto en cada hash. Por eso la misma password da hashes diferentes y dos usuarios con la misma clave no se delatan.
- Las **rondas (costo)** son cuántas veces se repite el cálculo. Con `10`, son 2^10 iteraciones. Cada +1 duplica el tiempo, lo que frena los ataques de fuerza bruta.
- Para verificar se usa `bcrypt.compare(passwordIngresada, hash)`: el salt viaja dentro del hash.

```ts
const passwordHash = await bcrypt.hash(data.password, 10);
const ok = await bcrypt.compare(data.password, user.passwordHash);
```

### 2. ¿Por qué la respuesta del registro no incluye la password ni el hash?
- Exponer el hash le regala material a quien quiera probar passwords por fuerza bruta, y la password nunca debe viajar de vuelta.
- Por eso la respuesta se arma **a mano**, con solo los campos seguros:

```ts
return { id: user.id, name: user.name, email: user.email };
```

### 3. ¿Cómo evitás que se registre dos veces el mismo email? ¿Por qué responde 409?
- El schema tiene `unique: true` (índice único en MongoDB), con `lowercase` y `trim` para normalizar.
- El service captura el error de duplicado de Mongo (`code === 11000`) y lanza `ConflictException`.
- No alcanza con un `find` previo: dos requests simultáneos pasarían ambos el chequeo. El índice único lo garantiza la base.
- **409 Conflict** significa "el pedido choca con el estado actual": ese email ya existe.

```ts
@Prop({ required: true, unique: true, lowercase: true, trim: true })
email: string;

catch (error) {
  if ((error as { code?: number }).code === 11000) {
    throw new ConflictException('Ya existe un usuario con ese email.');
  }
  throw error;
}
```

### 4. ¿Qué hace ValidationPipe? ¿Qué pasa con una propiedad del body sin decorador (whitelist)?
- `ValidationPipe` se registra **una vez** en `main.ts`. Antes de llegar al controller, lee los decoradores del DTO (`class-validator`, con ayuda de `class-transformer`) y valida el body.
- Si algo no cumple, responde **400** con la lista de errores. El controller ni se entera.
- Con `whitelist: true`, las propiedades **sin decorador se descartan**: si alguien manda `"admin": true`, ese dato nunca llega al service.

```ts
app.useGlobalPipes(new ValidationPipe({ whitelist: true }));
```

### 5. Diferencia entre 400, 401 y 409. Un ejemplo de tu API para cada uno
| Status | Significa | Ejemplo en mi API |
|---|---|---|
| **400** | El pedido está mal armado | `POST /auth/register` con body `{}` |
| **401** | No sé quién sos (credenciales o token inválidos) | Login con password incorrecta; `GET /items` sin token |
| **409** | Choca con el estado actual | Registrar un email que ya existe |

(Extra: **403** = sé quién sos pero no podés hacerlo; **404** = el recurso no existe.)

---

## Login, token y guard

### 6. ¿Qué contiene un JWT? ¿Se puede leer el payload sin el secret? ¿Y modificarlo?
- Tiene tres partes: `encabezado.payload.firma`.
- Nuestro payload lleva `sub` (id del usuario), `email`, y `iat`/`exp` (emisión y vencimiento).
- **Leerlo: sí.** Está codificado en base64, no cifrado (se puede ver en jwt.io). Por eso nunca va ahí una password.
- **Modificarlo: no** sin que se note. La firma se calcula con el secret: si cambiás una letra, `verifyAsync` falla y responde 401.

### 7. ¿Dónde guardás el secret y por qué no está en el código?
- En `.env` (`JWT_SECRET`), leído con `ConfigService.getOrThrow('JWT_SECRET')` en `JwtModule.registerAsync`.
- Quien conozca el secret puede **fabricar tokens válidos**. Si estuviera en el código y se sube a Git, queda público. `.env` está en `.gitignore`.

### 8. ¿Por qué el login responde el mismo 401 si el email no existe y si la password es incorrecta?
- Para no revelar qué emails están registrados (si los mensajes fueran distintos, un atacante podría descubrirlos).

```ts
if (!user || !passwordMatches) {
  throw new UnauthorizedException('Email o password incorrectos.');
}
```

### 9. Paso a paso: qué hace el guard desde que llega `Authorization` hasta que deja pasar
1. Lee el header `Authorization` y lo separa: `const [type, token] = header.split(' ')`.
2. Si el tipo no es `Bearer` o no hay token → `UnauthorizedException` (401).
3. `jwtService.verifyAsync(token)` comprueba la **firma** y que **no haya vencido**.
4. Si es válido, deja el payload en `request.user` y devuelve `true`: la request llega al controller.
5. Si `verifyAsync` falla → 401.

### 10. ¿Qué pasa si el token está vencido o fue alterado?
- `verifyAsync` lanza un error, el `catch` del guard lo convierte en `UnauthorizedException`, y el cliente recibe **401** ("El token es invalido o vencio").
- La duración sale de `JWT_EXPIRES_IN_SECONDS`. El front, al recibir 401, cierra la sesión.

---

## Dominio y estructura

### 11. Recorrido de `GET /items`
1. **`ItemsController`**: `@UseGuards(AuthGuard)` sobre la clase protege la ruta. El método `@Get()` recibe la request.
2. **`ItemsService.findAll()`**: consulta la base con `itemModel.find().sort({ section: 1, name: 1 })`.
3. **De vuelta en el controller**: arma `{ title: CATALOG_TITLE, items: items.map(toResponse) }`. El `title` sale del `.env`; `toResponse` arma cada item a mano (`id`, `name`, `section`, ...).

### 12. ¿Por qué las secciones son un campo del item y no otra colección?
- Es lo más simple: el front **agrupa por el valor de `section`**. Si cargo items con `"Novela"` y `"Cuento"`, aparecen dos secciones, sin tocar nada más.
- Contra: un error de tipeo ("Novela" / "novela") crea una sección distinta. Una colección aparte sería mejor si las secciones tuvieran datos propios.

### 13. ¿Qué es un módulo en Nest? ¿Qué ganaste separando `users` y `auth`?
- Un módulo (`@Module`) agrupa `controllers`, `providers`, `imports` y `exports` de una capacidad.
- **`users`**: guarda y busca usuarios. **`auth`**: registra, loguea y protege. **`items`**: el dominio.
- `UsersModule` **exporta** `UsersService` y `AuthModule` **importa** `UsersModule`. Así cada pieza tiene una responsabilidad y se puede reutilizar.

```ts
// users.module.ts
exports: [UsersService],
// auth.module.ts
imports: [UsersModule, JwtModule.registerAsync({ ... })],
```

### 14. ¿Qué es CORS y por qué el front no se conectaba sin `enableCors()`?
- Es una regla del **navegador**: una página solo puede leer respuestas de un servidor si ese servidor lo permite.
- El front (archivo local) y la API (`localhost:3000`) son **orígenes distintos**. Sin `app.enableCors()`, la API responde bien pero el navegador **descarta** la respuesta.
- Thunder Client no lo sufre porque no es un navegador.

### 15. ¿Para qué sirve el `.env` y por qué no se sube a Git?
- Guarda configuración que cambia según el entorno y **secretos** (`MONGODB_URI`, `JWT_SECRET`). Así el código es el mismo en todos lados.
- Si se sube, expone la password de la base y el secret. Se sube `.env.example`, que documenta las variables **sin valores reales**.
- Se lee al arrancar: si lo cambio, hay que reiniciar la app.

---

## En vivo

### 16. Agregar un campo opcional a los items y mostrar que llega en `GET /items`
Ejemplo con `year`. Tres archivos:

```ts
// item.schema.ts
@Prop()
year?: number;

// create-item.dto.ts  (sin decorador, whitelist lo descarta)
@IsOptional()
@IsInt()
year?: number;

// items.controller.ts → toResponse
year: item.year,
```

Probar: `POST /items` con `{ "name": "...", "section": "...", "year": 1999 }` y luego `GET /items`. El front muestra el campo solo en la tarjeta.

### 17. ¿Qué cambiarías para que solo un usuario con cierto rol pueda hacer `POST /items`?
1. Agregar `role` al schema de usuario (`default: 'user'`).
2. Incluir `role` en el payload del JWT al hacer login.
3. Crear un decorador `@Roles('admin')` y un `RolesGuard` que, con `Reflector`, lea el rol requerido y lo compare con `request.user.role`.
4. Usarlo en la ruta: `@UseGuards(AuthGuard, RolesGuard) @Roles('admin')`.
5. Si el rol no alcanza → **403** (sé quién sos, pero no podés).

```ts
canActivate(ctx: ExecutionContext) {
  const required = this.reflector.get<string[]>('roles', ctx.getHandler());
  const { user } = ctx.switchToHttp().getRequest<AuthenticatedRequest>();
  return !required || required.includes(user.role);
}
```

### 18. Contame un error que tuviste y cómo lo resolviste
Elegí uno **real tuyo**. Ejemplos típicos para tener a mano:
- **`ERR_REQUIRE_ESM`**: Node viejo; se resolvió instalando Node 22.12 o superior.
- **Un campo no llegaba al service**: `whitelist: true` descarta los campos sin decorador; se resolvió agregando `@IsOptional()` en el DTO.
- **`MongooseServerSelectionError`**: Atlas no tenía mi IP; se agregó en Network Access.
- **El catálogo salía sin título**: faltaba reiniciar la app después de cambiar `CATALOG_TITLE` en `.env`.

---

## Sobre tu versión

El proyecto sigue el contrato de la guía:
- **Registro:** `{ name, email, password }`, con `@MinLength(8)` en la password.
- **Login:** responde **200** con `{ accessToken }`.

Los cambios sueltos de un ejercicio anterior (C1 a C5) se quitaron y quedaron guardados en `C1-C5.patch`.

---

## Antes de entrar

- [ ] `git status` no muestra `.env`.
- [ ] La API arranca con `npm run start:dev` sin errores.
- [ ] El Verificador del front no tiene ninguna línea en ✖.
- [ ] En **Mi app** se ven mi título, mis secciones y mis items.
- [ ] Puedo explicar **todo** el código que entrego.
