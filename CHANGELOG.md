# Changelog

Registro de cambios relevantes del proyecto. Formato basado en [Keep a Changelog](https://keepachangelog.com/).

---

## [2026-12-17]

### Fix: la instalación de MicroSIP 3.23.11 ya no falla por el nombre del ejecutable

- La 3.23.11 deja el ejecutable como `MicroSIP.exe`; la 3.22.3 lo dejaba como
  `microsip.exe`. El playbook buscaba solo el segundo: en una notebook nueva la
  tarea de instalación fallaba aunque MicroSIP quedaba instalado.
- La verificación, el `creates` y el chequeo final usan
  `funcional_microsip_exe_glob`, que acepta los dos nombres.
- El acceso directo no cambia: Wine abre el programa con cualquiera de los dos.

## [2026-12-15]

### Fix: MicroSIP queda con un acceso directo que abre y no se reinstala en cada corrida

- El instalador de MicroSIP ignora `/D` y se instala por usuario en
  `AppData\Local\MicroSIP`. El playbook buscaba el `.exe` en `Program Files`:
  el acceso directo que creaba no abría nada, y como no encontraba el `.exe`,
  volvía a bajar e instalar MicroSIP en cada corrida.
- La ruta real queda en `funcional_microsip_exe`, que usan la verificación, el
  `creates` y el acceso directo.
- La tarea de instalación falla si el instalador no dejó el `.exe`, en vez de
  seguir en silencio.
- MicroSIP pasa de 3.22.3 a 3.23.11 (`funcional_microsip_version`), con el
  sha256 del instalador fijado en `vars/main.yml`. Con el hash fijado, la descarga
  ya no desactiva la validación del certificado. Las notebooks que ya lo tienen
  no se actualizan: el playbook solo instala si falta el `.exe`.

## [2026-11-13]

### Feat: el perfil `sysadmin` instala `cosign`

- `cosign` (Sigstore) sirve para firmar y verificar imágenes y artefactos OCI.
- Se instala el `.deb` de la release pinneada (`sysadmin_cosign_version`, hoy 3.1.4),
  validado contra el sha256 fijado en `vars/main.yml`, igual que `sping`.
- Molecule verifica el paquete y que `cosign version` reporte la versión pinneada.

## [2026-10-29]

### Refactor: `kubectl` pasa del perfil `funcional` al perfil `developer`

- `kubectl` estaba en `funcional` porque el prompt de `adhoccli` lo usaba; hoy nada
  del perfil funcional lo necesita (el prompt lo detecta con `command -v` y sigue
  andando sin él). Instalado sin credenciales no sirve ni expone nada, pero cuantos
  menos paquetes en la base, mejor.
- `tasks/kubectl.yml` y sus vars (`*_kubectl_prerequisites`, entrada `kubectl` de
  `*_external_repos`) se mueven al rol `developer`. Los perfiles `developer`,
  `sysadmin` (por herencia), `freelance_developer` y `deploy` lo siguen instalando
  igual que antes.
- Las notebooks funcionales ya aprovisionadas conservan el paquete: el playbook no
  lo desinstala; se retira a mano cuando se interviene el equipo.
- De paso se corrige un defecto latente: `kubectl.yml` hace `gpg --dearmor` pero no
  declaraba `gnupg` como prerrequisito — lo heredaba de `gcloud.yml`, que corre antes
  en `funcional`. En el rol `deploy` (kubectl primero) fallaba en una máquina pelada.
  Ahora `gnupg` está en `developer_kubectl_prerequisites`.

## [2026-11-07]

### Fix: servidor SSH más estricto y journal entre reinicios

- En las notebooks con acceso de IT por SSH (`funcional_sysadmin_access`), el rol escribe
  `/etc/ssh/sshd_config.d/50-adhoc-hardening.conf`: sin login de root, sin X11
  forwarding, sin los MACs `umac-64`, `LoginGraceTime 30` y corte de conexiones
  muertas a los 15 minutos. Root ya no entraba por `AllowUsers`; ahora queda explícito.
- El journal se guarda en disco (`Storage=persistent`, hasta 500 MB). Antes los logs se
  perdían en cada reinicio.
- Molecule verifica la configuración efectiva con `sshd -T` y que exista la del journal.

### Fix: las actualizaciones automáticas de seguridad quedan activas

- El rol `funcional` instala `unattended-upgrades` y escribe
  `/etc/apt/apt.conf.d/20auto-upgrades`. Antes el paquete podía estar instalado y el
  servicio activo sin instalar nada: sin ese archivo, apt no corre las actualizaciones
  periódicas. Una auditoría de una notebook lo detectó con parches de seguridad
  pendientes.
- Molecule verifica que `APT::Periodic::Unattended-Upgrade` quede en `"1"`.

---

## [2026-10-26]

### Fix: volver a correr el playbook no pisa los ajustes de cada persona

- Los ajustes personales se aplican solo en el primer aprovisionamiento: escritorio
  (todo lo que ya respetaba `skip_gnome_tasks`), `~/.ssh/config` y la clave SSH que
  genera el rol, `settings.json` y `keybindings.json` de VS Code, las asociaciones de
  `xdg-mime` y los dotfiles. Antes, una corrida nueva reemplazaba el `~/.ssh/config`
  entero y la configuración de VS Code.
- La marca es `/etc/ansible/facts.d/provisioned.fact`, que se escribe al final de una
  corrida completa (sin `--tags`) y sin errores. Las notebooks aprovisionadas antes
  de la marca se reconocen por el fondo de pantalla del rol (`~/.wallpaper.png`).
- `-e reset_user_prefs=true` vuelve a aplicar los ajustes personales.
- El perfil `sysadmin` ya no crea el usuario `sysadmin` de IT ni abre el puerto 22
  (`funcional_sysadmin_access`). Quien usa ese perfil ya tiene acceso de administrador.
- `adhoc_battery_thresholds=false` saltea el límite de carga. No revierte un límite
  ya instalado.
- gcloud: se borra también el repo viejo `google-cloud-sdk.list`, que quedaba
  duplicado con `google-cloud-cli.sources`.
- npm: si `/usr/bin/npm` ya existe (por ejemplo, el `nodejs` de NodeSource lo trae),
  no se instala el `npm` de Debian, que chocaba con ese paquete.
- `--check` ya no falla en la espera de NTP, en el servicio de umbrales de carga, en
  la clave SSH del usuario `sysadmin` ni en la verificación del terreno de adhoc-way
  (la versión de Node salía vacía). Si falta instalar un agente IA, el `--check` lo
  muestra como cambio y avisa en la verificación, sin cortar la corrida.
- VS Code: el rol deja de instalar GitHub Copilot (fallaba en cada corrida), Copilot Chat, GitLens, Code Spell Checker (y su diccionario en
  español), Odoo y Odoo Snippets. Tampoco están en el devcontainer. No se desinstalan
  de las notebooks que ya las tienen. Se sacan también las claves `gitlens.*` del `settings.json`
  de base.
- agy: el rol borraba `~/.local/bin/agy` cuando era un enlace simbólico (así lo deja
  el instalador) y después no lo reinstalaba. Ahora sigue el enlace, y si borra una
  instalación rota la vuelve a instalar.
- Rol `sysadmin` en `--check`: las detecciones de versión (Pulumi, Helm, AWS CLI,
  extensiones de VS Code, KVM) corren de verdad, y los pasos que usan un archivo
  descargado (sping, Pulumi, Helm, AWS CLI) se saltean, porque `--check` no descarga.

## [2026-10-22]

### Fix: Helm, AWS CLI y Pulumi se instalan con versión fija y checksum

- Helm deja de instalarse con el script `get-helm-3` de la rama `main` de upstream, que
  corría como root. Ahora baja el tarball de la release `3.22.1` y valida su sha256
  (`sysadmin_helm_version` y `sysadmin_helm_sha256`).
- AWS CLI baja el zip de la versión `2.34.31` y valida su sha256. AWS publica solo la
  firma PGP: el hash se copió después de verificar esa firma. Desaparece
  `sysadmin_awscli_force_update`: si la versión instalada no es la fijada, se actualiza.
- Pulumi deja de resolver `latest` contra la API de GitHub. Queda en `3.271.0`, y el
  sha256 se valida contra el `checksums.txt` de la release.
- Las notebooks con otra versión instalada pasan a la fijada en la próxima corrida.
- `requirements-dev.txt` fija versiones exactas, las del último CI verde, para que el
  entorno de pruebas no cambie solo.
- El log de Ansible pasa de `./ansible.log` (adentro del clon) a `~/.ansible/ansible.log`.

### Fix: UFW abre el SSH solo a la red de la oficina

- `funcional_internal_network` pasa de `192.168.0.0/16` a `192.168.2.0/24`. El rango
  anterior incluía la red de casa de casi todos, así que el puerto 22 quedaba abierto
  también ahí.
- Solo afecta a las corridas nuevas: la regla vieja queda en las notebooks que ya
  corrieron el rol, y se borra aparte (`ufw delete allow from 192.168.0.0/16 to any port 22 proto tcp`,
  después de confirmar que está la de `192.168.2.0/24`).

## [2026-10-07]

### Feat: `sping` en el rol `sysadmin`

- [`sping`](https://github.com/LambdaBytes/sping) es un ping con diagnóstico: nota de
  calidad del enlace, picos, tiempo de corte, varios destinos a la vez y salida JSON. No
  necesita root (usa el socket ICMP sin privilegios, habilitado por defecto en Debian 13).
- No está en los repos de Debian: se instala el `.deb` de la release de GitHub, con versión
  fija y sha256 en `vars/main.yml`. El proyecto es nuevo y de un solo autor, por eso no se
  toma la última release: subir de versión es un PR que revisa el changelog upstream.

## [2026-09-15]

### Fix: `assign_laptop.yml` no actualizaba `/etc/hosts` si el hostname no era `adhoc-adhoc-nb`

- La tarea buscaba el texto fijo `adhoc-adhoc-nb`. Ahora toma el hostname actual de los
  facts, así que funciona con cualquier nombre de origen y no pisa otros hosts que lo contengan.
- README, sección "Reasignación de Laptop": el usuario SSH es `sysadmin` (decía
  `_sysadmin`), la clave se identifica por su huella contra `sysadmin.pub` (nombraba dos
  archivos distintos), y se suman dos prerrequisitos: la primera conexión SSH manual para
  aceptar la huella del host y el rango `192.168.0.0/16` que permite UFW. La lista de pasos
  queda completa (bookmarks, wallpaper, hostname).

## [2026-09-14]

### Fix: GDM arrancaba en Wayland aunque el playbook "forzara" Xorg

- El bloque Xorg escribía `/etc/gdm3/custom.conf`, que es la ruta de Ubuntu. El
  `gdm3` de Debian lee solo `/etc/gdm3/daemon.conf`, así que `WaylandEnable=false`
  nunca tuvo efecto. Lo tapaba la preferencia por usuario en AccountsService, que se
  perdía al reasignar la notebook (queda a nombre del usuario viejo).
- El bloque se movió a `roles/funcional/tasks/xorg.yml` y ahora lo importa también
  `freelance_developer`, que no incluía `fixes.yml`.
- `assign_laptop.yml` mueve `/var/lib/AccountsService/users/<old_user>` al nuevo usuario.
- `verify.yml` de `funcional` asserta `WaylandEnable=false` y `DefaultSession` en `daemon.conf`.

## [2026-09-04]

### Feature: los tres agentes IA en la notebook (Claude Code, Codex y Antigravity)

- Nuevo task `roles/developer/tasks/agentes_ia.yml`, importado desde `adhoc_way.yml`.
  La instalación de **Claude Code** se movió acá tal cual estaba; se suman **Codex**
  (`@openai/codex` por npm) y **Antigravity / `agy`** (instalador oficial). Los dos
  nuevos van al user-space del dev (`~/.local`), que es el directorio que el rol ya
  se ocupa de dejar en el PATH. Gates por agente: `developer_agente_claude` /
  `_codex` / `_agy`, los tres en `true`
- **Codex se instala con el prefix del dev y no global como root.** `state: latest`
  vuelve a resolver el paquete contra el registry en cada convergencia, y npm corre
  los lifecycle scripts de lo que baje: como root eso es ejecución privilegiada
  recurrente sobre código mutable de terceros. Con el prefix del dev el radio de
  daño es la cuenta del dev, igual que el de `agy`
- **`agy` va per-user y no en `/usr/local/bin`** justamente para que pueda
  autoactualizarse: el binario se actualiza solo en background, y en un directorio
  root-owned no tiene permiso de escritura y queda clavado en la versión del día que
  se provisionó. El rol igual corre `agy update` —el equivalente a `state: latest` de
  los otros dos— porque la autoactualización recién ocurre cuando el dev lo usa
- **Orden dentro de `adhoc_way.yml`:** los agentes se instalan después de Node/npm
  (Codex lo necesita) y **antes** del bloque de PATH. El instalador de `agy` agrega su
  propio `export` de `~/.local/bin` al `.bashrc` sin chequear si ya está —verificado
  contra el binario—, así que corriendo primero el gate del bloque ve esa línea y no
  agrega una segunda
- La URL del instalador de `agy` es `https://antigravity.google/cli/install.sh`.
  `https://antigravity.google/install.sh` da **404**, y el paquete npm
  `@google/antigravity` **no existe**: son los dos errores que circulan en guías
- **`agy` se repara si quedó a medias.** El instalador se niega a pisar un binario
  existente (avisa y sale 0), y `creates` solo mira que la ruta exista: un install
  interrumpido —archivo vacío, sin permiso de ejecución, un directorio— dejaba al
  rol convergiendo sobre algo roto para siempre. Ahora se descarta y se reinstala.
  Y `agy update` cae a la ruta absoluta cuando el shell del dev todavía no resuelve
  `agy`, en vez de actualizar nada en silencio
- Los tres se saltean si el dev ya los puede ejecutar (nvm, instalador nativo,
  `~/.local`), con el mismo criterio que ya tenía Claude Code desde el PR #47:
  instalar una segunda copia solo deja dos binarios peleando por el PATH
- **La verificación del terreno pasó de mirar un agente a mirar todos los
  habilitados** (`developer_agentes_esperados`) y nombra en el mensaje cuál no
  resuelve. El modo de falla que importa es que uno de los tres no quede en el PATH
  mientras los otros sí, y un chequeo único no lo veía

## [2026-08-12]

### Feature: gestión de energía y salud de batería

- Nuevo bloque `Power` en los `pre_tasks` de `local.yml` (tag `power`), transversal a
  todos los perfiles. No va en `funcional` porque `freelance_developer` corre un subset
  con `tasks_from` y no lo heredaría
- **Umbrales de carga 75/80%** vía `/usr/local/bin/adhoc-battery-thresholds` +
  servicio `adhoc-battery-thresholds.service`, que los re-aplica en cada boot porque el
  EC no los persiste. Configurables con `adhoc_battery_charge_start` /
  `adhoc_battery_charge_stop`
- **Fact local `ansible_local.battery`** (`/etc/ansible/facts.d/battery.fact`) con
  `full`, `design`, `cycle_count` y `health_pct`, para tener salud de batería en el
  inventario de la flota. El playbook avisa si la salud queda bajo
  `adhoc_battery_health_warn` (80%)
- **Solo si TLP ya está instalado:** fuerza `CPU_BOOST_ON_AC=1`. Sin eso, un `tlp bat`
  deja el turbo boost apagado también en AC y la CPU queda clavada en el base clock
- **Solo si el equipo no expone un `power_supply` tipo `Mains`** (carga por USB-C):
  instala `tlp-powersource.timer`, que aplica el perfil TLP por polling cada 30s. Esas
  máquinas no emiten uevents de `power_supply`, así que TLP nunca conmuta de perfil solo
- No instala TLP ni toca `power-profiles-daemon`. Todo el bloque se auto-skipea en
  equipos sin batería, así que no afecta desktops ni los contenedores de Molecule
- Medido en un ThinkPad E14 Gen 4 (Ryzen 7 5825U): 31 W → 11.34 W de consumo, o sea de
  55 min a 2 h 30 de autonomía

## [2026-06-27]

### Feature: preparación de terreno para adhoc-way (Claude Code + Node)

- Nuevo task `roles/developer/tasks/adhoc_way.yml`: instala **Node.js/npm** y la
  **CLI de Claude Code** (vía repo APT oficial firmado, deb822) y agrega `~/.local/bin`
  al PATH del usuario. **No** instala el paquete adhoc-way ni corre `adhoc-way init`:
  ambos necesitan la identidad/credenciales del dev (Tuqui), que no existen al aplicar
  Ansible → se completan en el primer `hola` / `ad install adhoc-way`
- Política por perfil: `developer` y `sysadmin` lo aplican por defecto;
  `freelance_developer` es **opt-in** (`-e "adhoc_way=true"`); `funcional` no lo incluye
- Cubre el hueco previo: hasta ahora `ansible_notebooks` no preinstalaba ninguna CLI de
  agente (tarea Odoo #67663)

### Docs: registrar decisiones de arquitectura en `specifications.md`

- §3.1: documentada la decisión de **mantener el patrón de repos deb822 inline por
  rol y NO extraer un helper compartido** (se evaluó y se descartó: chrome/code/nordvpn
  escriben el `.sources` condicional por `postinst`, kubectl es repo flat, gh_cli usa
  key binaria, docker computa campos en runtime). Evita re-intentar el refactor
- Nueva §3.6 "Estructura de Documentación": fija el criterio de **3 archivos**
  (`README.md`, `docs/TESTING.md`, `specifications.md`), sin docs por-rol ni por-perfil

### Tooling: config de markdownlint + limpieza de docs

- Agregado `.markdownlint.json` en la raíz: el repo no tenía archivo de config, así
  que el editor (extensión de VS Code) aplicaba **todas** las reglas por defecto y
  mostraba cientos de warnings (sobre todo `MD013/line-length`) que el hook de
  pre-commit **ya ignora**. La config alinea el editor con la política del proyecto:
  desactiva `MD013`, `MD033`, `MD041` (igual que el hook) y fija `MD004` a `dash`
  (viñetas con `-`, la convención del repo)
- Corregidos los warnings reales (autofixables) en los `.md`: blanks alrededor de
  headings/listas/fences (`MD022`/`MD032`/`MD031`), lenguaje en fences (`MD040`) y
  numeración de listas ordenadas (`MD029`). Solo formato, sin cambios de contenido
- `markdownlint` pasa limpio en todos los `.md` trackeados

### Docs: criterio único y consolidación

- Unificado el criterio de documentación a **3 archivos** (antes había docs por-rol
  y por-perfil de forma inconsistente): `README.md` (usuarios), `docs/TESTING.md`
  (testing) y `specifications.md` (arquitectura/contribución)
- Eliminados por redundantes: `docs/PROFILES.md` (su tabla/comandos ya estaban en el
  README; se absorbió el árbol de decisión), `docs/FREELANCE_DEVELOPER.md` (su
  contenido se volcó a la sección freelance del README, ahora autocontenida) y
  `roles/funcional/README.md` (era el único rol con README; el detalle vive en los
  comentarios de tareas y en `specifications.md`)
- Actualizados los enlaces del README; sin links rotos

### DevContainer: libatomic1

- Agregado `libatomic1` al `Dockerfile`. El `node` que usa el hook de pre-commit
  `markdownlint` falla sin esa lib (`libatomic.so.1: cannot open shared object
  file`), así que el hook estaba roto en devcontainers nuevos

## [2026-06-26]

### Docs: convención de idempotencia en `specifications.md`

- Reescrita la §3.2 ("Idempotencia Real vs Temporal"): la redacción anterior
  (`DEBE usar changed_when: false` para temporales) habilitaba justo el smell que
  veníamos corrigiendo. Ahora documenta el patrón real — `changed_when: false` solo
  para lecturas/limpiezas, patrón "stat-gate" + `changed_when: true` para comandos
  que crean artefactos, `changed_when` calculado cuando la salida indica el cambio,
  y prohibición explícita de enmascarar no-idempotencia

### Idempotencia: auditoría de roles (dearmor GPG + código muerto)

- `developer/docker.yml` y `developer/code.yml`: el `gpg --dearmor` (gateado por un
  `stat` previo de la clave) usaba `changed_when: false`, así que cuando creaba el
  keyring en la primera instalación reportaba `ok` en vez de `changed`. Cambiado a
  `changed_when: true`, alineándolos con el mismo patrón ya correcto en
  `funcional/browsers.yml`, `funcional/adhoccli.yml` y `funcional/gcloud.yml`
- `developer/prepare_remote_dev.yml`: eliminadas 4 tareas `stat`
  (`developer_ctx_dir`, `developer_16_dir`, `developer_18_dir`, `developer_19_dir`)
  cuyos registros no se usaban en ningún `when` — código muerto. El módulo `git`
  con `update: true` ya hace clone-or-update idempotente
- Auditados además awscli, pulumi, kvm, shortcuts, python, browsers, adhoccli,
  gnome, gcloud, local_dns y los `fixes` de developer/funcional: sin hallazgos
  (módulos idempotentes, `changed_when`/`creates`/`stat` correctos). Cross-check de
  `notify` → todos apuntan a handlers existentes
- Verificado: `ansible-lint` perfil `production` y `yamllint` limpios; `--syntax-check`
  OK. La idempotencia (`changed=0` en la segunda corrida) la valida `molecule` en CI

### Idempotencia: wine-microsip y extensiones de VS Code (sysadmin)

- `funcional/wine-microsip.yml`:
  - `dpkg --add-architecture i386` reportaba `changed` en cada corrida. Ahora se
    gatea contra `dpkg --print-foreign-architectures`. El `apt update_cache` que
    venía después se eliminó por redundante: el refresco del repo WineHQ
    (`cache_valid_time: 0`) ya corre con i386 habilitado y cubre las variantes
    `:i386` (esto quita además un `# noqa: no-handler`)
  - el `get_url` de MicroSIP usaba `force: true`, re-descargando el instalador en
    cada corrida aunque ya estuviera instalado. Ahora se gatea (junto con el
    install) contra un `stat` del `.exe` final
  - `update-desktop-database` (siempre `changed`) ahora corre solo cuando el
    `.desktop` cambió
- `sysadmin/fixes.yml`: la instalación de extensiones de VS Code no tenía el guard
  `rc == 0` que sí tiene `developer/code.yml` (#25). Si `code --list-extensions`
  fallaba, se reinstalaban **todas** las extensiones. Alineado con `code.yml`
- Verificado: `ansible-lint` perfil `production` y `yamllint` limpios; `--syntax-check`
  OK. La idempotencia (`changed=0` en la segunda corrida) la valida `molecule` en CI

### Idempotencia: tareas que reportan sus cambios con veracidad

- `sysadmin/helm.yml` y `sysadmin/nordvpn.yml`: el patrón "descargar a `/tmp` →
  procesar → borrar temporal" reportaba `changed` en cada corrida y lo ocultaba con
  `changed_when: false`. Ahora se gatea contra la existencia del artefacto final
  (binario / keyring) con un `stat` previo, igual que el patrón ya usado en
  `funcional/kubectl.yml`: en la segunda corrida no se ejecuta nada. Además
  `shell` → `command` (sin features de shell; `gpg --dearmor -o`)
- `funcional/user_sysadmin.yml`: quitado `changed_when: false` de la creación del
  directorio de PolicyKit; el módulo `file` ya es idempotente y ahora reporta el
  cambio real
- `funcional/language.yml`: `localectl set-locale`/`set-x11-keymap` reportaban
  siempre `ok` (`changed_when: false`) aunque cambiaran el sistema. Ahora el
  `changed_when` se calcula contra `localectl status`. Se mantiene `failed_when:
  false` (load-bearing: `localectl` puede no estar disponible sin systemd, y hay
  fallback sobre `/etc/default/locale`), ahora documentado
- `developer/code.yml`: `ignore_errors: true` → `failed_when: false` y guard del
  loop con `| default([])`. Si `code --list-extensions` fallaba, se reinstalaban
  **todas** las extensiones en vez de ninguna
- Verificado: `ansible-lint` perfil `production` y `yamllint` limpios en los 5
  archivos; `--syntax-check` OK. La idempotencia (`changed=0` en la segunda corrida)
  la valida `molecule` en CI

### Variables: migración a `vars/main.yml` con prefijo de rol

- Movidas las variables de cada rol de `roles/<rol>/vars.yml` (cargado vía `include_vars` manual) a `roles/<rol>/vars/main.yml` (autocarga estándar de Ansible). Eliminados los `include_vars` redundantes de funcional/developer/sysadmin
- Prefijadas con el nombre del rol todas las variables internas que no lo tenían (~28 en `funcional`: `funcional_packages_*`, `funcional_dconf_settings`, `funcional_branding_*`, `funcional_external_repos`, `funcional_gnome_*`, etc.; `sysadmin_vscode_extension_list`). Cumple `var-naming[no-role-prefix]` y evita colisiones en el namespace global del play
- `remote_regular_user`/`remote_regular_user_uid` se mantienen sin prefijo (alias play-wide compartido a propósito) con `# noqa` documentado
- `deploy` y `freelance_developer` actualizados para cargar las vars del rol de origen desde `vars/main.yml`
- Nueva sección `specifications.md` §3.5 documentando la convención de nombres de variables
- DevContainer: agregados los features `docker-outside-of-docker` (correr Molecule contra el daemon del host) y `github-cli` (gestionar PRs sin instalar `gh` manualmente)
- `ansible-lint local.yml` pasa limpio a profile `production`; syntax-check OK en los 4 perfiles. Validado con `molecule test`: los 4 roles (funcional, developer, sysadmin, freelance_developer) pasan converge + idempotence (changed=0) + verify (exit 0)

### CI/CD: filtrado por paths y branch protection

- El workflow `molecule.yml` ahora filtra qué roles testear según los paths cambiados (`dorny/paths-filter`), respetando el grafo de dependencias: tocar `funcional` re-testea los 3 roles, `developer` re-testea developer+sysadmin, `sysadmin` solo sysadmin; cambios solo-docs no disparan ningún molecule (`lint` sí corre siempre). Evita correr los 3 molecule en cada cambio
- El job `summary` trata `skipped` (rol sin cambios) como OK
- Branch protection en `main`: requiere PR con 1 approval; required checks = `Lint Ansible code` y `Test Summary` (jobs que corren siempre), no los jobs por-rol (que se saltean). Documentado en `docs/TESTING.md`

### Limpieza de estructura: documentación, scripts y consistencia

- **Documentación consolidada**: testing unificado en un único `docs/TESTING.md`
  (absorbe `TESTING.md`, `QUICKSTART_TESTING.md`, `docs/MOLECULE_GUIDE.md` y
  `docs/LESSONS_LEARNED.md`, ahora eliminados). `docs/` pasa de 6 a 3 archivos
- Eliminado `docs/CHANGELOG_MEJORAS_FUNCIONAL.md` (obsoleto: describía el patrón
  `apt_key` y referenciaba archivos inexistentes). El changelog vive solo en la raíz
- README adelgazado: delega perfiles/freelance en `docs/PROFILES.md` y
  `docs/FREELANCE_DEVELOPER.md`; eliminados todos los enlaces rotos y un fence colgante
- `specifications.md` §3.1 actualizado al patrón real deb822 (`.sources` con `copy`),
  reemplazando la descripción obsoleta de `apt_repository`/`.list`
- **Scripts**: eliminados `setup-dev.sh` y `setup-testing.sh` (huérfanos y
  duplicaban `make setup` / `make install-hooks`). `test-role.sh` se mantiene como
  runner de tests
- **`assign_laptop.yml`** alineado a la spec: FQCN, `true/false`, `failed_when`
  en lugar de `ignore_errors`. Pasa `ansible-lint` con perfil `production`
- **Rol `deploy`** autocontenido: carga explícita de `funcional/vars.yml` y comentario
  que documenta por qué los `import_tasks` usan ruta relativa (evitar la cascada de
  dependencias de `meta/main.yml`)

---

## [2026-06-25]

### Limpieza de warnings de ansible-lint (~180 → 13)

- Alineada la config `.yamllint` con los requisitos de ansible-lint (`comments-indentation`, `braces`, `octal-values`) para habilitar el modo `--fix`
- Resueltos vía autofix determinístico: `yaml` (formato, 63) y `fqcn` (nombres de módulo completos, 12)
- `no-handler` (8): las tareas `update_cache when ...changed` se fusionaron en la propia tarea de instalación con `update_cache: true` + `cache_valid_time` condicional (`0` cuando el `.sources` cambió para forzar refresh, `apt_cache_valid_time` si no) — preserva orden e idempotencia y evita refrescar APT en cada corrida sin cambios
- `no-changed-when` (10) y `name` (1): `changed_when` explícito en comandos imperativos y nombre al play de `assign_laptop.yml`
- `var-naming` (64): registers y set_facts de los roles renombrados con su prefijo de rol (`funcional_`, `developer_`, `sysadmin_`); en `molecule/` se renombró lo seguro y se anotó con `# noqa` los falsos positivos (override de `ansible_env`, vars cross-role en converge)
- Restan 13 warnings de menor prioridad (`ignore-errors`, `partial-become`, `risky-shell-pipe`, `command-instead-of-module`) que requieren revisión caso por caso
- `ansible-lint local.yml` (lo que corre el CI) pasa limpio a profile `production`

### Repositorios APT — migración de `apt_repository` al formato deb822 (`.sources`)

- Migrados los 8 repositorios externos del módulo deprecado `ansible.builtin.apt_repository` (será removido en ansible-core 2.25) al formato moderno deb822, en los roles `funcional` (gcloud, kubectl, chrome, adhoccli), `developer` (docker, vscode, github-cli) y `sysadmin` (nordvpn)
- Los archivos `.sources` se escriben con `ansible.builtin.copy` en vez del módulo `ansible.builtin.deb822_repository`: idempotencia real (comparación por contenido), sin la dependencia `python3-debian` y sin las rarezas de idempotencia del módulo con `architectures` en contenedores Debian 13
- Cada tarea elimina primero el archivo `.list` legacy para evitar repos configurados por duplicado en máquinas ya provisionadas
- Eliminados los `stat` guard manuales: `copy` ya es idempotente de forma nativa
- `github_cli` y `nordvpn` ahora usan campos estructurados (uris/suites/components) en vez de la línea `deb ...` completa
- Endurecida la descarga de la llave GPG de adhoc (`get_url` con reintentos + `command` para el dearmor) en lugar del frágil `wget -qO - | gpg` sin reintentos
- Actualizado el `verify.yml` de molecule del rol `funcional` para verificar archivos `.sources` en lugar de `.list`

---

## [2026-05-16]

### Devcontainer

- Corregido `ansible.python.interpreterPath` para apuntar al venv real (`/home/appuser/ansible-venv/bin/python3`) en lugar del Python del sistema
- `postCreateCommand` ahora instala `requirements-dev.txt` (molecule, pytest-testinfra, etc.) y corre `pre-commit install` además de `ansible-galaxy`
- Agregadas extensiones: `shellcheck`, `markdownlint`, `ms-python.python`
- Activada validación y autocompletado de módulos Ansible en el editor
- Agregadas variables de entorno `ANSIBLE_FORCE_COLOR` para output coloreado en terminal
- Agregado forwarding del SSH agent del host al container (necesario para conectar a hosts remotos)
- Alineado el editor con las reglas de pre-commit: `trimTrailingWhitespace`, `insertFinalNewline`

---

## [2025-11-01]

### Rol `funcional` — mejoras generales

- Idempotencia completa: segunda ejecución sin cambios
- Eliminado módulo deprecado `apt_key`; migrado a GPG keyrings modernos
- Variables de URLs externas centralizadas en `vars.yml`
- Cobertura de tests ampliada: 22 → 29 verificaciones
- Agregados handlers para UFW, fail2ban, sshd, systemd-resolved, GDM
- Migración `google-cloud-sdk` → `google-cloud-cli`
- Pre-commit hooks configurados (yamllint, ansible-lint, detect-secrets, markdownlint)
- Makefile con 20+ comandos de desarrollo y testing
- GitHub Actions con caché de pip y colecciones (~30% más rápido en CI)
