# Changelog

## 1.2.0

- **Aviso cuando el agente hace una pregunta y queda esperando.** Mientras espera tu respuesta el turno sigue en `running`, así que la transición a `idle` nunca ocurre y el plugin no avisaba. Ahora escucha `user-questions/request` y manda `DSH espera tu respuesta` con el texto de la primera pregunta y el conteo de las demás.
- Nuevo `notifyOnQuestion` (default `true`) para apagar solo ese aviso.
- El throttle de avisos bloqueantes ahora es compartido entre aprobación y pregunta, para no duplicar el mismo aviso cuando las dos costuras describen la misma espera.
- `turn-notify.example.json` era **JSON inválido** (tenía comentarios `#`): copiarlo dejaba la config sin parsear y todos los canales apagados en silencio. Ahora es JSON puro y el test lo valida.
- El test cubre la costura de preguntas, el conteo de preguntas múltiples y la validez del ejemplo.

## 1.1.0

- Las notificaciones muestran el **nombre de la conversación** en vez del id corto de la sesión (`Sesión ea7c12`). El título se toma del evento `session/title` que anuncia DSH; si todavía no llegó, se usa el nombre de la carpeta del proyecto, y solo como último recurso el id.
- El log de diagnóstico ahora incluye el cuerpo del aviso, no solo el título.
- El test cubre las dos rutas del nombre (título anunciado y carpeta) y falla si el id corto aparece en un aviso.

## 1.0.0

- Primera versión: avisos por Telegram y toast de Windows para turno terminado, error y aprobación pendiente.
- Instalación por fila `insert` en el patch del perfil (el patch de bundle no se monta en 0.2.1-rc.5).
- Toast sin `detached` (en Windows el hijo detached no ejecuta el comando).
