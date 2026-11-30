# Actividad: Git y GitHub

Repositorio creado para practicar los comandos básicos de Git y GitHub.

## Actividades realizadas

1. Revisé mi cuenta personal de GitHub.
2. Creé este repositorio nuevo en mi cuenta.
3. Ingresé al repositorio desde GitHub.
4. Cloné el repositorio en mi computadora.
5. Obtuve los cambios más recientes con `git pull`.
6. Guardé y subí cambios con `git add`, `git commit` y `git push`.
7. Creé una rama nueva llamada `nueva-rama`.
8. Cambié entre las ramas `main` y `nueva-rama`.

## Comandos utilizados

| Comando | ¿Para qué sirve? |
|---|---|
| `git clone <url>` | Descarga una copia del repositorio de GitHub a mi computadora. |
| `git status` | Muestra qué archivos cambiaron y en qué rama estoy. |
| `git pull` | Trae los cambios más recientes del repositorio en GitHub a mi computadora. |
| `git add <archivo>` | Prepara los archivos modificados para guardarlos en el siguiente commit. (`git add .` agrega todos). |
| `git commit -m "mensaje"` | Guarda los cambios preparados en el historial, con un mensaje que describe qué se hizo. |
| `git push` | Sube mis commits de la computadora a GitHub. |
| `git branch` | Muestra las ramas que existen. La rama actual aparece con `*`. |
| `git branch <nombre>` | Crea una rama nueva. |
| `git checkout <nombre>` | Cambia a otra rama. |
| `git checkout -b <nombre>` | Crea una rama nueva y cambia a ella en un solo paso. |
| `git push -u origin <nombre>` | Sube una rama nueva a GitHub por primera vez. |
| `git log --oneline` | Muestra el historial de commits de forma resumida. |

## Ejemplo del flujo completo

```bash
git clone https://github.com/Saxrk/actividad-git-github.git
cd actividad-git-github
git pull
git add README.md
git commit -m "Agregar README con los comandos de Git"
git push
git checkout -b nueva-rama
git add practica.txt
git commit -m "Agregar archivo de práctica en nueva-rama"
git push -u origin nueva-rama
git checkout main
git checkout nueva-rama
git branch
```

## Ramas del repositorio

- `main`: rama principal.
- `nueva-rama`: rama creada para practicar; contiene el archivo `practica.txt`.
