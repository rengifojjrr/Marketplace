# Instrucciones para Claude

<!-- supabase-compartido:inicio -->
## Supabase compartido: cada app toca solo lo suyo

El proyecto de Supabase `vajbsfgojtunamhrzrpf` lo comparten varias apps de Juan (IAM-IGO, CEM, Pasarelas, Mi tienda, Cotizaciones interactivas, Registro forestal, FB 360, Orlando (KKG), Tabaco y otras).
**Lo de esta app (Tumbo (Marketplace)) es:** los esquemas `tumbo` y `tumbo_privado`, las funciones `public.tm_*`, los trabajos de pg_cron y las funciones de borde `tumbo-*` y los buckets `tumbo-*`. Todo lo demás, aunque esté en `public`, es de otra app.

1. Solo se crea, cambia o borra lo de esta app. Nada ajeno: ni tablas, funciones, políticas, disparadores, buckets,
   trabajos de pg_cron, funciones de borde ni secretos.
2. Nada en bloque por exclusión. Un bucle sobre funciones, tablas, políticas o permisos (revoke/grant, search_path,
   propietario, `alter default privileges`) se filtra por el prefijo o el esquema de esta app (lista blanca), nunca
   «todo `public` menos…». Antes de aplicarlo, un SELECT que liste exactamente lo que toca, sin nada ajeno.
3. Nunca `supabase db push` ni `supabase db reset` sobre este proyecto (solo contra el Supabase local de Docker), ni
   volver a correr un volcado completo. Las migraciones se aplican una a una, cuando Juan dice «aplica».
4. No se mueven, borran, recrean ni cambian las extensiones (pgcrypto, pg_net, pg_cron…), los disparadores de
   eventos, los permisos por omisión de `public` ni el vault.
5. pg_cron: solo los trabajos con el prefijo de esta app, por nombre. Nada de `cron.unschedule` en bloque ni
   `delete from cron.job`.
6. `auth.users` es de todas: cada app tiene su disparador al crear un usuario (`cem_`, `estudio_`, `forest_`). Nunca
   se toca uno ajeno, y el propio no puede lanzar un error: si falla, nadie se puede registrar en ninguna app.
7. Storage: solo los buckets y las políticas con el prefijo de esta app, y toda política filtrada por `bucket_id`.
   Una política sin ese filtro abre los archivos de todas las apps.
8. Los secretos de las funciones de borde son de todo el proyecto: nombres con el prefijo de esta app, y nunca
   `supabase secrets unset` ni sobrescribir uno ajeno.
9. `drop … cascade` solo después de un SELECT de dependencias que muestre que todo lo que arrastra es de esta app.
10. Antes de una limpieza en bloque o de «empezar de cero», listar exactamente qué se borra y comprobar que no hay
    nada de otra app. En la duda, preguntar a Juan antes de aplicar.

**Ojo en este repo.** `tools/retirar-tumbo.sql` termina en `drop schema tumbo cascade`: antes, el SELECT de
dependencias de la regla 9.

### IAM-IGO cobra con Stripe desde aquí: no tocarlo

1. No modificar, borrar ni recrear nada de: el esquema `iamigo`, las funciones `public.iamigo_*`, los trabajos de
   pg_cron cuyo nombre empieza por `iamigo-` ni las funciones de borde `iamigo-stripe-*`.
2. Toda migración que recorra «todas las funciones», tablas o permisos (revoke/grant en bloque, search_path,
   propietarios) debe excluir `nspname = 'iamigo'` y `proname like 'iamigo\_%'`. Comprobar con un SELECT antes de
   aplicarla que no aparece ninguna de IAM-IGO.
3. No mover, borrar ni recrear las extensiones pgcrypto, pg_net ni pg_cron.
4. Nada de `cron.unschedule` en bloque, `delete from cron.job`, `supabase db push` ni `supabase db reset` sobre este
   proyecto.
5. Antes de cualquier limpieza masiva o «empezar de cero», listar exactamente qué se borra y confirmar que no hay
   nada de IAM-IGO.
6. En la duda, preguntar al dueño antes de aplicar.
7. IAM-IGO tiene un vigilante que deshace en un minuto cualquier cambio de permisos sobre sus funciones: si «no se
   queda» un cambio, es por esto. No lo quites.
<!-- supabase-compartido:fin -->
