# gitleaks-playbook
# Playbook Gitleaks — Detección de secretos en Git

Guía práctica para entender, instalar y probar Gitleaks en una máquina virtual Debian 13 sobre Proxmox, y para usarlo con repositorios de GitHub.

## Índice

1. [Qué es Gitleaks](#qué-es-gitleaks)
2. [Ejemplo sencillo: la pizarra y las fotos](#ejemplo-sencillo-la-pizarra-y-las-fotos)
3. [Requisitos del laboratorio](#requisitos-del-laboratorio)
4. [Instalación](#instalación)
5. [Pruebas](#pruebas)
6. [Usarlo con GitHub](#usarlo-con-github)
7. [Comandos favoritos](#comandos-favoritos)
8. [Problemas frecuentes y soluciones](#problemas-frecuentes-y-soluciones)
9. [Qué hacer si aparece un secreto real](#qué-hacer-si-aparece-un-secreto-real)
10. [Limpieza](#limpieza)
11. [Fuentes](#fuentes)

---

## Qué es Gitleaks

Gitleaks es una herramienta de código abierto que busca secretos (contraseñas, claves API, tokens) en código, incluido todo el historial de un repositorio Git. Solo lee y avisa: no borra ni cambia nada.

| Modo | Qué analiza | Cuándo usarlo |
| --- | --- | --- |
| `git` | Todos los commits del historial | Auditar un repositorio |
| `dir` | Ficheros y carpetas en su estado actual | Revisar código que no está en Git |
| `stdin` | Texto que se le pasa por tubería (`\|`) | Revisar cambios antes de un commit |

Detecta los secretos con reglas que reconocen el formato de cada proveedor (GitHub, AWS, Slack, Stripe…) y midiendo la aleatoriedad del texto.

**Diferencia con Trivy:** Trivy busca secretos solo en los ficheros actuales. Gitleaks revisa también el pasado, commit a commit. Por eso encuentra claves que se borraron del código pero siguen en el historial.

## Ejemplo sencillo: la pizarra y las fotos

Imagina que escribes la contraseña del wifi en una pizarra y luego la borras. Si alguien hizo una foto antes de que la borraras, la contraseña sigue expuesta.

Git es esa cámara: cada commit es una foto que se guarda para siempre. Un token subido en un commit y borrado en el siguiente sigue en el historial, y cualquiera que clone el repositorio puede recuperarlo. Gitleaks revisa todas esas fotos.

## Requisitos del laboratorio

Basta una VM Debian 13 en Proxmox con salida a internet y un usuario con sudo. Gitleaks es un único ejecutable ligero: 1 vCPU y 1 GB de RAM son suficientes.

### Snapshot antes de empezar (en el host Proxmox)

```bash
qm snapshot <VMID> antes-gitleaks
```

- Crea un punto de restauración. Sustituye `<VMID>` por el ID de tu VM.
- Para volver a él: `qm rollback <VMID> antes-gitleaks`.

## Instalación

Se instala el binario oficial de GitHub (v8.30.1), verificado con su checksum.

> [!NOTE]
> El paquete `gitleaks` de Debian es una versión anterior a la 8.19 y no reconoce los comandos `git`, `dir` ni `stdin`. Consulta [Problemas frecuentes](#problemas-frecuentes-y-soluciones).

### 1. Descargar el programa y sus checksums

```bash
cd /tmp
wget https://github.com/gitleaks/gitleaks/releases/download/v8.30.1/gitleaks_8.30.1_linux_x64.tar.gz
wget https://github.com/gitleaks/gitleaks/releases/download/v8.30.1/gitleaks_8.30.1_checksums.txt
```

- Descarga el programa comprimido y el fichero oficial de sumas de comprobación.

### 2. Verificar la integridad

```bash
sha256sum --check --ignore-missing gitleaks_8.30.1_checksums.txt
```

- Compara la huella SHA-256 del fichero descargado con la oficial. Debe salir `OK`.
- Si no sale `OK`, el fichero está dañado o manipulado: no lo uses.
- `--ignore-missing` ignora las líneas de los ficheros que no se han descargado (Windows, Mac…).

### 3. Instalar

```bash
tar -xzf gitleaks_8.30.1_linux_x64.tar.gz gitleaks
sudo mv gitleaks /usr/local/bin/
hash -r
gitleaks version
```

- Extrae solo el ejecutable y lo mueve a `/usr/local/bin`, donde el sistema busca los programas.
- `hash -r` hace que la terminal olvide la ubicación de una versión anterior.
- Debe responder `8.30.1`.

### 4. Preparar Git

```bash
sudo apt-get install -y git jq
git config --global user.name "Laboratorio"
git config --global user.email "lab@example.com"
git config --global init.defaultBranch main
```

- Instala Git y `jq` (para leer informes JSON).
- Git necesita un nombre y un correo para firmar los commits. Aquí son ficticios.
- La última línea llama `main` a la rama principal.

## Pruebas

Se crea un repositorio con tres commits: código limpio, claves subidas por error y claves "borradas". El código final parece limpio, pero el historial no lo está.

### 1. Crear el repositorio

```bash
mkdir -p ~/lab-gitleaks/repo && cd ~/lab-gitleaks/repo
git init
```

- Crea la carpeta y la convierte en repositorio Git.

```bash
echo "print('Hola mundo')" > app.py
git add app.py
git commit -m "Primer commit: código limpio"
```

- Commit 1: un programa sin secretos.

```bash
cat > config.py <<'EOF'
GITHUB_TOKEN = "ghp_1234567890abcdefghijABCDEFGHIJ123456"
API_KEY = "k8Fz3QpL9vXr2TwYb7NcM4sHd6Gj1Ue5"
EOF
git add config.py
git commit -m "Añadir configuración"
```

- Commit 2: dos claves falsas, pero con formato real, escritas en el código.

```bash
cat > config.py <<'EOF'
import os
GITHUB_TOKEN = os.environ.get("GITHUB_TOKEN")
API_KEY = os.environ.get("API_KEY")
EOF
git add config.py
git commit -m "Quitar claves del código"
git log --oneline
```

- Commit 3: las claves pasan a leerse de variables de entorno. A simple vista, el problema está resuelto.
- `git log --oneline` muestra los 3 commits.

### 2. La prueba clave: carpeta frente a historial

```bash
gitleaks dir -v .
```

- Revisa solo los ficheros actuales. Resultado esperado: `no leaks found`.

```bash
gitleaks git -v .
```

- Revisa todos los commits. Resultado esperado: `leaks found: 2`.
- Cada hallazgo indica `RuleID` (tipo de secreto), `Secret`, `File`, `Line`, `Commit`, `Author` y `Date`.

### 3. Ocultar los secretos en la salida

```bash
gitleaks git -v --redact .
```

- `--redact` sustituye el secreto por `REDACTED`. Úsalo siempre que la salida vaya a un informe, un ticket o una pantalla compartida.

### 4. Generar un informe

```bash
gitleaks git --redact --report-format json --report-path ~/lab-gitleaks/informe.json .
jq '.[] | {RuleID, File, Commit, Author}' ~/lab-gitleaks/informe.json
```

- Guarda los hallazgos en JSON. También admite `csv`, `sarif` y `junit`.
- `jq` muestra un resumen de cada hallazgo.

### 5. Prevención: bloquear secretos antes del commit

```bash
cat > .git/hooks/pre-commit <<'EOF'
#!/bin/sh
git diff --cached | gitleaks stdin --redact -v
EOF
chmod +x .git/hooks/pre-commit
```

- Git ejecuta `.git/hooks/pre-commit` antes de cada commit. Si el script falla, el commit se cancela.
- `git diff --cached` saca los cambios preparados y `gitleaks stdin` los revisa.
- `chmod +x` da permiso de ejecución al script.

```bash
echo 'SLACK_TOKEN = "xoxb-123456789012-1234567890123-AbCdEfGhIjKlMnOpQrStUvWx"' > slack.py
git add slack.py
git commit -m "Añadir Slack"
```

- Resultado esperado: Gitleaks detecta el token y el commit no se hace. `git log --oneline` sigue mostrando 3 commits.

```bash
git reset slack.py && rm slack.py
```

- Saca el fichero del área de preparación y lo borra.

## Usarlo con GitHub

Gitleaks no se conecta a GitHub por sí mismo: analiza una copia local. Se clona el repositorio y se escanea el historial completo, o se ejecuta automáticamente en GitHub Actions en cada push.

### 1. Repositorio público

```bash
cd ~/lab-gitleaks
git clone https://github.com/<usuario>/<repo>.git
cd <repo>
gitleaks git -v --redact .
```

- `git clone` descarga el repositorio con todo su historial.
- `gitleaks git` revisa cada commit. Usa siempre `--redact` con repositorios reales.

### 2. Repositorios privados con la CLI de GitHub

```bash
sudo apt-get install -y gh
gh auth login
```

- `gh` es la herramienta oficial de GitHub para la terminal.
- `gh auth login` inicia sesión de forma segura: elige GitHub.com, HTTPS y "Login with a web browser", y copia el código que aparece.

> [!WARNING]
> No pongas nunca un token dentro de la URL de `git clone`: quedaría guardado en el historial de la terminal y en `.git/config`.

```bash
gh repo clone <usuario>/<repo-privado>
cd <repo-privado>
gitleaks git -v --redact .
```

- Clona el repositorio privado con la sesión de `gh` y lo escanea.

### 3. Auditar todos los repositorios de una cuenta

```bash
mkdir -p ~/auditoria && cd ~/auditoria
for repo in $(gh repo list <usuario> --limit 200 --json nameWithOwner -q '.[].nameWithOwner'); do
  nombre=$(basename "$repo")
  gh repo clone "$repo" "$nombre" -- --quiet
  gitleaks git --redact --no-banner --report-format json --report-path "informe-$nombre.json" "$nombre"
  echo "$repo: $(jq length "informe-$nombre.json") hallazgos"
done
```

- `gh repo list` obtiene la lista de repositorios de la cuenta (hasta 200).
- El bucle `for` clona cada uno y guarda un informe JSON por repositorio.
- `jq length` cuenta los hallazgos de cada informe. El resultado es un resumen de una línea por repositorio.
- Para una organización, se cambia `<usuario>` por el nombre de la organización.

### 4. Escaneo automático con GitHub Actions

Un fichero en el repositorio hace que GitHub ejecute Gitleaks en cada push y pull request. Se crea en `.github/workflows/gitleaks.yml`:

```yaml
name: gitleaks
on:
  pull_request:
  push:
jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
        with:
          fetch-depth: 0
      - uses: gitleaks/gitleaks-action@v3
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

- `fetch-depth: 0` descarga el historial completo, no solo el último commit.
- `GITHUB_TOKEN` lo crea GitHub automáticamente en cada ejecución. No hay que configurarlo.
- Si se encuentra un secreto, la ejecución falla y aparece en rojo en la pestaña Actions.

| Tipo de cuenta | Licencia de gitleaks-action |
| --- | --- |
| Personal | No necesita licencia |
| Organización | Necesita `GITLEAKS_LICENSE` como secreto del repositorio |

> [!TIP]
> En entornos reales, fija cada acción a un commit concreto (`@<SHA completo>`) en lugar de una etiqueta como `@v3`. Las etiquetas se pueden mover a código malicioso, como ocurrió en el ataque a la cadena de suministro de Trivy en marzo de 2026.

GitHub también ofrece su propio secret scanning y push protection en Settings → Code security. Es complementario: Gitleaks funciona igual en local, en otros proveedores y sin depender de GitHub.

## Comandos favoritos

| Para qué | Comando |
| --- | --- |
| Ver solo los ficheros actuales | `gitleaks dir -v .` |
| Revisar todo el historial de Git | `gitleaks git -v --redact .` |
| Guardar un informe JSON | `gitleaks git --redact --report-format json --report-path informe.json .` |
| Revisar lo que va a entrar en el commit | `git diff --cached \| gitleaks stdin --redact -v` |
| Clonar y revisar un repositorio de GitHub | `gh repo clone <usuario>/<repo> && gitleaks git -v --redact <repo>` |
| Ver la versión instalada | `gitleaks version` |

## Problemas frecuentes y soluciones

### `unknown command "dir"` o `unknown command "git"`

Causa: la versión instalada con `apt` en Debian es anterior a la 8.19, que todavía usaba `detect` y `protect`.

Solución recomendada: desinstalar el paquete de Debian (`sudo apt-get purge -y gitleaks`) e instalar el binario oficial (ver [Instalación](#instalación)).

Alternativa, con los comandos antiguos:

| Versión nueva (8.19+) | Versión antigua | Qué hace |
| --- | --- | --- |
| `gitleaks dir -v .` | `gitleaks detect -v --no-git` | Solo los ficheros actuales |
| `gitleaks git -v .` | `gitleaks detect -v` | Todo el historial |
| `git diff --cached \| gitleaks stdin` | `gitleaks protect --staged -v` | Cambios preparados para el commit |

Lección: los paquetes de una distribución estable son seguros, pero pueden ir varias versiones por detrás. Para herramientas de seguridad conviene la versión actual, verificada con checksum.

## Qué hacer si aparece un secreto real

Borrar el secreto del código no basta: ya está en el historial y en todas las copias clonadas. El orden correcto es:

1. **Revocar o rotar la clave** en el servicio que la emitió (GitHub, AWS, Slack…). Es el paso que realmente elimina el riesgo.
2. **Revisar si se ha usado**: logs de acceso del servicio desde la fecha del commit que indica Gitleaks.
3. **Mover la clave fuera del código**: variables de entorno o un gestor de secretos.
4. **Limpiar el historial (opcional)** con herramientas como `git filter-repo`. Reescribe el historial y obliga a todos a volver a clonar, así que solo es útil después del paso 1.
5. **Activar la prevención**: el hook pre-commit en local y Gitleaks en GitHub Actions.

## Limpieza

La forma más rápida es restaurar el snapshot desde el host Proxmox:

```bash
qm rollback <VMID> antes-gitleaks
```

Para desinstalar a mano:

```bash
sudo rm -f /usr/local/bin/gitleaks
rm -rf ~/lab-gitleaks ~/auditoria
gh auth logout
```

- Borra el ejecutable y las carpetas de pruebas.
- `gh auth logout` cierra la sesión de GitHub en la VM.

## Fuentes

- [Repositorio oficial de Gitleaks](https://github.com/gitleaks/gitleaks)
- [Gitleaks Action para GitHub](https://github.com/gitleaks/gitleaks-action)
