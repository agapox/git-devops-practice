# PRACTICA GIT BÁSCIA

## Pasos:
1. Clonar repositorio `git clone git@github.com:agapox/git-devops-practice.git`
2. Cada uno crear su rama feature personal `git checkout -b feature-tunombre`
3. Crear un archivo con su nombre `tunombre.txt` que contenga lo siguiente:
  - Nombre
  - A que te dedicas
  - Pais donde resides
  - fecha y hora del cambio formato `27/01/2026 15:12`
4. Agregar los cambios realizados `git add .`
5. Comitear los cambios agregados al stage `git commit -m "(tunombre) mensaje"`
  Explicar rápidamente:
	- feat: nueva funcionalidad
	- fix: corrección
	- docs: documentación
  - hotfix: corrección en producción
  - chore: tarea configuración
6. Hacer pull de main `git pull origin main`
7. Hacer push a romoto de tu rama personal `git push origin feature-tunombre`
8. Crear un `pull request` en `github` para pasar los cambios en la rama `feature-tunombre` a `main`
9. Aceptar uno a uno los `pull request` en `github`
10. Hacer pull del repositorio remoto main `git pull origin main`
De esta manera chequedas si hay cambios en la rama main
11. Borrar rama local del feature `git branch -d feature-tunombre`