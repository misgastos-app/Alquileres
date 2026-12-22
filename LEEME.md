# Control de Alquileres: datos compartidos con Firebase

## 1. Reglas de seguridad (una sola vez)
Firebase → Firestore Database → pestaña **Reglas** → borra todo, pega el contenido de `firestore.rules` y toca **Publicar**.

- fernandoantonio.um@gmail.com → administrador (registra y edita)
- rafaelalexander.um@gmail.com → dueño (solo consulta)

## 2. Opcional: entrar con correo y contraseña
Si en algún teléfono no funciona "Continuar con Google":
Authentication → Método de acceso → **Correo electrónico/contraseña** → Habilitar → Guardar.

## 3. Subir a GitHub
Repositorio **Alquileres** → Add file → Upload files → sube todos los archivos (reemplazan los anteriores) → Commit changes.
Enlace: https://misgastos-app.github.io/Alquileres/

## 4. Primer uso
1. El **administrador** abre la app en el teléfono donde ya tiene los datos e inicia sesión con Google: los datos de ese teléfono se suben solos a la nube.
2. Después, el **dueño** abre el mismo enlace e inicia sesión con su cuenta: verá todo en modo consulta.

## Si después cambias la app
En `sw.js` sube el número de versión (`alquileres-v10` → `alquileres-v11`…) para que los teléfonos reciban la actualización.
