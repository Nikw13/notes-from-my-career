## 1. Conceptos fundamentales

**Git:** sistema de control de versiones que permite registrar cambios, recuperar versiones anteriores y trabajar con ramas.

**GitHub:** plataforma en la nube para almacenar repositorios Git y colaborar en proyectos.

|Concepto|Descripción|
|---|---|
|Repositorio|Proyecto administrado por Git.|
|Commit|Registro de cambios realizados.|
|Branch|Rama independiente de desarrollo.|
|Merge|Unión de ramas.|
|Push|Subir cambios a GitHub.|
|Pull|Descargar cambios de GitHub.|
|Clone|Descargar un repositorio.|

## 2. Configuración inicial

Instalar Git: [https://git-scm.com/downloads](https://git-scm.com/downloads)

Configurar identidad:

```
git config --global user.name "Tu Nombre"
git config --global user.email "tu@correo.com"
```

Comprobar instalación:

```
git --version
```

## 3. Crear o descargar un repositorio

**Iniciar un repositorio local:**

```
git init
```

**Descargar un repositorio existente:**

```
git clone URL_DEL_REPOSITORIO
cd nombre-del-proyecto
```

**Conectar un repositorio local con GitHub:**

```
git remote add origin URL_DEL_REPOSITORIO
git branch -M main
git push -u origin main
```

## 4. Ciclo básico de trabajo

El flujo principal de Git es:

`add → commit → push`

```
# Revisar cambios
git status

# Preparar archivos
git add .
# También puedes añadir un archivo específico:
git add archivo.py

# Registrar cambios
git commit -m "feat: agregar página de inicio"

# Subir cambios a GitHub
git push
```

**Actualizar el repositorio local:**

```
git pull
```

**Consultar historial:**

```
git log --oneline
```

## 5. Ramas (Branches)

Permiten desarrollar funcionalidades sin modificar directamente la rama principal (`main`).

```
# Consultar ramas
git branch

# Crear una rama
git branch nombre-rama

# Crear y cambiar de rama
git switch -c nombre-rama

# Cambiar de rama
git switch main

# Eliminar una rama local
git branch -d nombre-rama
```

**Integrar cambios (Merge):**

```
git switch main
git merge nombre-rama
```

## 6. Recuperar versiones anteriores

```
# Consultar historial simplificado
git log --oneline

# Consultar temporalmente un commit
git checkout ID_DEL_COMMIT

# Regresar a la rama principal
git switch main
```

**Restablecer permanentemente el repositorio:**

```
git reset --hard ID_DEL_COMMIT
```

> ⚠️ `reset --hard` descarta los cambios posteriores al commit seleccionado y puede provocar pérdida de trabajo. Utilizar con precaución.

## 7. Buenas prácticas

**Convención para commits:**

|Prefijo|Uso|
|---|---|
|`feat`|Nueva funcionalidad.|
|`fix`|Corrección de errores.|
|`docs`|Documentación.|
|`style`|Cambios de formato o estilos.|
|`refactor`|Reorganización del código.|
|`chore`|Mantenimiento.|

Ejemplo:

```
git commit -m "feat: implementar autenticación"
git commit -m "fix: corregir validación del formulario"
```

**Recomendaciones:**

- Realizar commits pequeños y frecuentes.
    
- Utilizar nombres descriptivos para las ramas.
    
- Actualizar el repositorio antes de comenzar a trabajar.
    
- No subir contraseñas, tokens ni claves API.
    
- Utilizar `.gitignore` para excluir archivos innecesarios.
    

## 8. Archivos importantes del proyecto

```
espiral/
├── frontend/
├── backend/
├── docs/
├── .gitignore
├── README.md
└── LICENSE
```

Ejemplo básico de `.gitignore`:

```
.env
.env.*
!.env.example
node_modules/
dist/
build/
__pycache__/
*.pyc
.venv/
venv/
```

## 9. Guardar notas de Obsidian en GitHub

Git también permite respaldar y versionar una bóveda de Obsidian.

Desde la carpeta de la bóveda:

```
git init
git add .
git commit -m "docs: primer respaldo de notas"
```

Crear un repositorio en GitHub y conectarlo:

```
git remote add origin URL_DEL_REPO
git branch -M main
git push -u origin main
```

## 10. Comandos para recordar

|Comando|Función|
|---|---|
|`git init`|Inicializar repositorio.|
|`git clone`|Descargar repositorio.|
|`git status`|Consultar estado.|
|`git add .`|Preparar cambios.|
|`git commit -m ""`|Registrar cambios.|
|`git log --oneline`|Ver historial.|
|`git push`|Subir cambios.|
|`git pull`|Descargar cambios.|
|`git branch`|Consultar ramas.|
|`git switch`|Cambiar de rama.|
|`git merge`|Integrar ramas.|
|`git reset --hard`|Restablecer una versión.|

## 11. ¿Qué estudiar después?

- **Conflictos:** solucionar modificaciones incompatibles entre ramas.
    
- **Stash:** guardar temporalmente cambios sin realizar un commit.
    
- **Rebase:** reorganizar el historial de commits.
    
- **Pull Requests:** proponer e integrar cambios en GitHub.
    
- **GitFlow / Trunk-Based:** estrategias de organización del desarrollo.
    

---

**Recomendación para Espiral:** dominar inicialmente `clone`, `status`, `add`, `commit`, `push`, `pull` y `switch`. Son suficientes para comenzar a desarrollar y mantener organizado el historial del proyecto.