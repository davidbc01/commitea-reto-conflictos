# Reto Commitea: Resolver un conflicto

## Objetivo

Este repo ya viene con un conflicto de verdad esperándote: la rama `feature/nuevo-puerto` cambia el mismo valor que se cambió también en la rama principal, pero de forma distinta. Tu trabajo es fusionar esa rama y resolver el conflicto a mano, dejando el valor correcto.

## Pasos

1. Clona este repo:
   ```
   git clone <la URL de tu copia del repo>
   cd commitea-reto-conflictos-tu-usuario
   ```

2. Asegúrate de tener todas las ramas descargadas:
   ```
   git fetch --all
   ```

3. Desde tu rama principal, haz el merge de la rama con el conflicto:
   ```
   git merge feature/nuevo-puerto
   ```

   Git te va a avisar de que hay un conflicto en `config.txt`. Esto es intencionado, no un error tuyo.

4. Abre `config.txt`. Vas a ver algo parecido a esto:
   ```
   <<<<<<< HEAD
   puerto=5000
   =======
   puerto=4000
   >>>>>>> feature/nuevo-puerto
   ```

   Elimina las líneas de marcado (`<<<<<<<`, `=======`, `>>>>>>>`) y deja una única línea con el valor correcto:
   ```
   puerto=8080
   ```

   Ojo: el valor final **no es ni 5000 ni 4000** — es 8080. Así nos aseguramos de que de verdad decidiste el valor, en vez de quedarte sin más con "la versión de una rama".

5. Marca el conflicto como resuelto y completa el merge:
   ```
   git add config.txt
   git commit
   ```

   (Git te va a proponer un mensaje de commit de merge por defecto — puedes dejarlo tal cual.)

6. Sube el resultado:
   ```
   git push origin main
   ```
   (o `master`, según cómo se llame tu rama principal)

## Lo que se comprueba

- Que exista un commit de merge real en tu rama principal (uno que una el historial de `feature/nuevo-puerto`).
- Que el contenido de `config.txt` en tu rama principal, tras el merge, contenga exactamente `puerto=8080`.

Cuando lo tengas, vuelve al dashboard de Commitea y pulsa "Verificar".
