# ChePaga - continuacion personal

ChePaga es una app mobile para organizar gastos grupales, calcular deudas entre integrantes y facilitar pagos entre personas. La idea principal es bajar la friccion social de "cobrarle a alguien": la app muestra cuanto debe cada persona, propone transferencias minimas, permite registrar pagos y usa notificaciones para pedir o confirmar pagos.

Esta version corresponde a la continuacion personal del proyecto en el fork:

```text
https://github.com/juligali/ChePaga-Juliana
```

## Lenguaje y tecnologia usados

### TypeScript

El lenguaje principal es **TypeScript**.

Se usa en:

- `app/`: pantallas y navegacion de la app.
- `components/`: componentes reutilizables de interfaz.
- `store/`: stores globales con Zustand.
- `lib/`: funciones de dominio y servicios compartidos.
- `hooks/`: hooks reutilizables.
- `supabase/functions/`: funciones serverless de Supabase.

Por que se uso:

- Permite tipar objetos importantes como grupos, gastos, pagos, miembros y monedas.
- Reduce errores al pasar datos entre pantallas.
- Hace mas facil mantener funciones delicadas, como el calculo de balances y transferencias.
- Es compatible con React Native, Expo y Supabase.

### React Native con Expo

La app esta hecha con **React Native** usando **Expo**.

Se usa en:

- `app.json`: configuracion del proyecto Expo.
- `app/`: pantallas organizadas con Expo Router.
- `assets/`: imagenes, iconos y fondos.
- `package.json`: dependencias y scripts.

Por que se uso:

- Permite desarrollar una app mobile para iOS y Android desde una misma base de codigo.
- Expo Go facilita probar la app sin compilar una app nativa completa.
- Expo Router permite ordenar las pantallas por archivos.
- EAS Updates permite publicar cambios por ramas como `juliana-continuacion`.

### TSX

Las pantallas y componentes usan **TSX**, que mezcla TypeScript con JSX.

Se usa en:

- `app/detalle-grupo.tsx`
- `app/agregar-gasto.tsx`
- `app/pagar-ahora.tsx`
- `components/GroupCard.tsx`
- `components/ConfirmPopup.tsx`

Por que se uso:

- Permite escribir interfaz visual y logica en el mismo componente.
- Es el formato natural de React Native.
- Facilita separar pantallas, modales, botones, cards y componentes reutilizables.

### Deno TypeScript en Edge Functions

Las funciones de backend de Supabase usan TypeScript ejecutado en Deno.

Se usa en:

- `supabase/functions/mp-create-preference/index.ts`
- `supabase/functions/mp-verificar-pago/index.ts`
- `supabase/functions/mp-return/index.ts`
- `supabase/functions/mp-oauth/index.ts`
- `supabase/functions/mp-callback/index.ts`

Por que se uso:

- Permite ejecutar logica sensible del lado servidor.
- Sirve para conectar con Mercado Pago sin exponer tokens privados en la app.
- Separa la logica de pagos del frontend mobile.

### SQL

SQL se usa para cambios de estructura en la base de datos.

Se ve en:

- `supabase/migrations/20260617133000_add_ranking_activo_to_grupos.sql`

Por que se uso:

- La base de datos es relacional.
- Las migraciones permiten documentar cambios de estructura.
- Mantiene trazabilidad de decisiones como agregar `ranking_activo` a los grupos.

## Base de datos usada

La base de datos usada es **Supabase**, que internamente usa **PostgreSQL**.

Se conecta desde:

- `lib/supabase.ts`

Tablas principales usadas por la app:

- `profiles`: datos del usuario.
- `grupos`: informacion de cada grupo.
- `grupo_miembros`: relacion entre usuarios y grupos.
- `gastos`: gastos cargados dentro de un grupo.
- `pagos`: pagos confirmados entre integrantes.
- `notificaciones`: avisos, confirmaciones y recordatorios.
- `amistades`: solicitudes y vinculos entre usuarios.

Tambien se usa:

- **Supabase Auth** para login, registro y recuperacion de contrasena.
- **Supabase Storage** para comprobantes o imagenes vinculadas a gastos.
- **Supabase Realtime** para actualizar solicitudes/notificaciones.
- **Supabase Edge Functions** para Mercado Pago.

Por que se uso Supabase:

- Integra autenticacion, base de datos, storage, realtime y funciones serverless en una sola plataforma.
- PostgreSQL sirve para datos relacionales: usuarios, grupos, miembros, gastos y pagos estan naturalmente conectados.
- Permite consultar y actualizar datos desde la app con `@supabase/supabase-js`.
- Permite mover logica sensible al backend, como Mercado Pago.

## Mercado Pago

La integracion de Mercado Pago esta separada entre frontend y backend.

Frontend:

- `app/pagar-ahora.tsx`: abre el checkout, vuelve a la app y verifica el resultado.
- `app/vincular-mp.tsx`: muestra/vincula credenciales de prueba y flujo de vinculacion.

Backend:

- `supabase/functions/mp-create-preference/index.ts`: crea la preferencia de pago.
- `supabase/functions/mp-verificar-pago/index.ts`: verifica si el pago fue aprobado.
- `supabase/functions/mp-return/index.ts`: redirige el resultado de Mercado Pago de vuelta a la app.
- `supabase/functions/mp-oauth/index.ts` y `mp-callback`: flujo de vinculacion.

Por que se hizo asi:

- La app no debe guardar tokens privados de Mercado Pago.
- La verificacion real del pago se hace contra Mercado Pago desde backend.
- Si el usuario entra al checkout y no paga, la app no marca el pago como aprobado.

## Patrones usados

### Observer

Donde esta:

- `store/useGruposStore.ts`
- `store/useUserStore.ts`
- `store/useNotificacionesStore.ts`
- `store/useAmistadStore.ts`

Por que:

La app usa Zustand como estado global reactivo. Las pantallas se suscriben a los stores y se actualizan cuando cambian los grupos, usuario, notificaciones o amistades.

Ejemplo:

- Si cambia una notificacion, la pantalla de notificaciones se actualiza.
- Si se confirma un pago, los balances y grupos pueden reflejar ese cambio al recargar estado.

### Facade

Donde esta:

- `lib/supabase.ts`
- `lib/ticketImage.ts`
- `hooks/useImagePicker.ts`
- `lib/balances.ts`

Por que:

Esconde logica compleja atras de funciones simples. Las pantallas no necesitan saber todos los detalles de Supabase, storage, permisos de camara o calculos.

Ejemplos:

- `lib/supabase.ts` centraliza la conexion a Supabase.
- `lib/ticketImage.ts` maneja subida, borrado y links firmados de comprobantes.
- `hooks/useImagePicker.ts` unifica camara y galeria.
- `lib/balances.ts` concentra los calculos de saldos y transferencias.

### Strategy

Donde esta:

- `lib/balances.ts`

Funciones principales:

- `calcularBalanceGrupo`
- `calcularTransferenciasMinimas`
- `calcularResumenPersonal`

Por que:

La logica de calculo esta separada de la interfaz. Esto permite cambiar la forma de dividir gastos o agregar nuevas reglas sin reescribir toda la pantalla del grupo.

Ejemplo:

`calcularTransferenciasMinimas` ordena deudores y acreedores para reducir la deuda del grupo a la menor cantidad posible de pagos.

### Controller

Donde esta:

- `app/detalle-grupo.tsx`
- `app/agregar-gasto.tsx`
- `app/pagar-ahora.tsx`
- `store/useGruposStore.ts`
- `store/useNotificacionesStore.ts`

Por que:

Estas partes coordinan casos de uso completos:

- Crear grupo.
- Agregar gasto.
- Confirmar pago.
- Pausar grupo.
- Activar o desactivar ranking.
- Eliminar miembros.
- Exportar reportes.

### Information Expert

Donde esta:

- `lib/balances.ts`
- `store/useGruposStore.ts`

Por que:

Cada modulo que tiene la informacion necesaria se encarga de resolver su parte.

Ejemplo:

- `lib/balances.ts` calcula saldos porque recibe gastos, pagos, monedas y miembros.
- `useGruposStore.ts` arma el resumen de grupos porque concentra datos de grupos, gastos, pagos y miembros.

### Low Coupling

Donde esta:

- `components/GroupCard.tsx`
- `components/ImageSourceModal.tsx`
- `components/ZoomableImage.tsx`
- `hooks/useImagePicker.ts`
- `lib/displayName.ts`
- `lib/balances.ts`

Por que:

Las pantallas no dependen directamente de detalles internos de otras pantallas. Usan componentes y funciones reutilizables.

Esto permite modificar un componente o una funcion compartida sin romper toda la app.

### High Cohesion

Donde esta:

- `components/`: componentes visuales reutilizables.
- `hooks/`: logica reutilizable de React.
- `store/`: estado global y sincronizacion con Supabase.
- `lib/`: reglas de negocio, calculos y servicios.
- `supabase/functions/`: logica backend/serverless.

Por que:

Cada carpeta tiene una responsabilidad clara. Esto hace que el proyecto sea mas facil de explicar, mantener y escalar.

### Single Responsibility Principle

Donde esta:

- `lib/balances.ts`
- `lib/ticketImage.ts`
- `hooks/useImagePicker.ts`
- `components/ConfirmPopup.tsx`

Por que:

Cada archivo intenta resolver una responsabilidad concreta.

Ejemplos:

- `lib/balances.ts`: calculos de dinero.
- `lib/ticketImage.ts`: operaciones de imagen/comprobante.
- `hooks/useImagePicker.ts`: seleccion de imagen.
- `components/ConfirmPopup.tsx`: modal de confirmacion.

### Open/Closed Principle

Donde esta:

- `lib/balances.ts`
- `components/`
- `store/useGruposStore.ts`

Por que:

La app queda abierta para agregar nuevas funcionalidades sin reescribir todo. Por ejemplo, se podria agregar otra estrategia de division de gastos o nuevos tipos de notificaciones usando la estructura actual.

### Dependency Inversion Principle

Donde esta:

- `app/detalle-grupo.tsx` usa `calcularBalanceGrupo` y `calcularTransferenciasMinimas`.
- `app/agregar-gasto.tsx` usa hooks/stores en vez de manejar todo directo.
- `app/(tabs)/_layout.tsx` consume stores de alto nivel.

Por que:

Las pantallas dependen de funciones y stores de alto nivel, no de detalles internos de base de datos o calculos. Eso reduce acoplamiento y mejora mantenimiento.

## Funcionalidades principales

- Crear grupos con integrantes.
- Invitar personas con link.
- Agregar gastos y seleccionar participantes.
- Adjuntar comprobantes.
- Calcular balances por grupo.
- Reducir deudas a transferencias minimas.
- Registrar pagos parciales o totales.
- Confirmar pagos desde notificaciones.
- Integracion con Mercado Pago sandbox.
- Recordatorios de deudas pendientes.
- Ranking configurable por grupo.
- Presupuesto por grupo.
- Exportacion de reportes.
- Gestion de amistades y solicitudes.

## Estructura del proyecto

```text
app/                    Pantallas y navegacion
components/             Componentes reutilizables
constants/              Constantes visuales o recursos embebidos
hooks/                  Hooks reutilizables
lib/                    Servicios y reglas de dominio
store/                  Estado global con Zustand
supabase/functions/     Edge Functions
supabase/migrations/    Cambios de base de datos
assets/                 Imagenes e iconos
docs/                   Documentacion tecnica
```

## Como ejecutar el proyecto

Instalar dependencias:

```bash
npm install
```

Levantar Expo:

```bash
npx expo start
```

Abrir en Expo Go o development build.

## Branch de Expo

La version personal publicada en Expo/EAS esta en:

```text
juliana-continuacion
```

## Notas sobre Supabase

El codigo incluye la conexion y las funciones/migraciones necesarias para documentar la estructura, pero un fork de GitHub no copia automaticamente:

- datos reales de Supabase;
- secrets privados;
- variables de entorno;
- tokens de Mercado Pago.

Para tener una version totalmente independiente, se debe crear un proyecto Supabase propio y aplicar las migraciones/configuraciones necesarias.
