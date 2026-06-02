# Comandos básicos de Git

|     Comando     |             Definición breve                    |       Ejemplo de uso            |
|-----------------|-------------------------------------------------|---------------------------------
| `git --version` | Muestra la versión instalada de Git             | `git --version`                 |
| `git init`      | Inicializa un repositorio en la carpeta actual  | `git init`                      |
| `git add`       | Agrega cambios al área de preparación (staging) | `git add .`                     | 
| `git commit`    | Registra los cambios con un mensaje descriptivo | `git commit -m "Primer commit"` |
| `git status`    | Muestra el estado del repositorio               | `git status`                    |        

## Flujo típico de trabajo
```bash
git add .
git commit -m "mensaje"
git status
```

# Luego subilo a GitHub:
```bash
git add .
git commit -m "agrego README con comandos git"
git push
```