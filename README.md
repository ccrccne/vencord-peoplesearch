# PeopleSearch

Busca a cualquier persona de tus servidores escribiendo un pedacito de su nombre, sin tener que entrar servidor por servidor. Desde los resultados abres su perfil, le escribes por mensaje directo o copias su ID.

Plugin para **Vencord**.

![Escribes «luna» y salen todas las personas con ese nombre, apodo o nombre antiguo](images/peoplesearch.gif)

<sub>Demostración con nombres y fotos inventados.</sub>

## Índice
1. [Cómo se usa](#cómo-se-usa)
2. [Qué nombres encuentra](#qué-nombres-encuentra)
3. [Limitaciones](#limitaciones)
4. [Requisitos](#requisitos)
5. [Instalación paso a paso](#instalación-paso-a-paso)
6. [Activar el plugin](#activar-el-plugin)
7. [Actualizar](#actualizar)
8. [Desinstalar](#desinstalar)
9. [Problemas frecuentes](#problemas-frecuentes)
10. [Estructura del repositorio](#estructura-del-repositorio)
11. [Aviso](#aviso)

## Cómo se usa
![Resultados con apodos, nombres antiguos y los servidores donde está cada persona](images/peoplesearch.png)

- Haz clic en la **lupa** que aparece encima de tu lista de servidores, o pulsa **Ctrl+Shift+B**.
- Escribe un pedacito del nombre. Los resultados aparecen mientras escribes.
- Cada persona muestra su foto, su nombre, su @usuario, sus apodos y los servidores que compartís (pasa el ratón por un icono para ver el servidor y su apodo ahí).
- Haz clic en una persona para abrir su perfil, o usa los botones:

| Botón | Qué hace |
|---|---|
| **Perfil** | Abre su perfil. |
| **Mensaje** | Abre un mensaje directo con esa persona. |
| **ID** | Copia su ID. |

Con las flechas ↑ ↓ te mueves por la lista y con **Enter** abres el perfil de la persona marcada.

Los amigos llevan la etiqueta **amigo** y las personas bloqueadas la etiqueta **bloqueado**.

## Qué nombres encuentra
Busca en el nombre de usuario, el nombre visible, el apodo en cada servidor y el apodo que le pusiste a un amigo. También encuentra nombres escritos de forma un poco distinta:

| Escribes | Encuentra |
|---|---|
| `maria` | María José |
| `luna` | 𝓛𝓾𝓷𝓪, xX_luna_Xx |
| `lunna` | Lunaa |
| `crls` | Carlitos |

Incluye a la gente de todos tus servidores, a tus amigos y a las personas que tienes bloqueadas o ignoradas, aunque ya no compartas servidor con ellas.

Si también tienes [NameHistory](https://github.com/ccrccne/vencord-namehistory), encuentra a la gente por los nombres que tenía antes y muestra *antes: …* debajo de su nombre.

## Limitaciones
- **Servidores grandes:** Discord no carga a todos los miembros de los servidores grandes. El plugin le pide a Discord las personas cuyo nombre *empieza* por lo que escribiste, y aparecen unos segundos después. En esos servidores, a alguien que no esté cargado solo lo encuentras escribiendo el principio de su nombre.
- **Bots:** no aparecen en los resultados.
- **Solo la aplicación de escritorio.** Vencord no funciona en la app del móvil.

## Requisitos
- Windows, macOS o Linux con la aplicación de escritorio de Discord instalada.
- [Node.js LTS](https://nodejs.org) (versión 20 o superior).
- [Git](https://git-scm.com).
- pnpm (se instala con un comando, ver más abajo).
- Conexión a internet para descargar las dependencias (unos 200 MB).

## Instalación paso a paso
Los plugins propios no están en el instalador oficial de Vencord. Van compilados dentro de Vencord, así que hay que descargar su código fuente, añadir este plugin y volver a compilar. Los ajustes y los plugins que ya tengas no se pierden.

Si ya instalaste otro plugin propio (por ejemplo [LastSeen](https://github.com/ccrccne/vencord-lastseen), [VoiceLog](https://github.com/ccrccne/vencord-voicelog) [ImageToGif](https://github.com/ccrccne/vencord-imagetogif) o [NameHistory](https://github.com/ccrccne/vencord-namehistory)), ya tienes Vencord descargado: salta al paso 4.

Los comandos son para Windows (PowerShell). En macOS y Linux son los mismos, salvo la instalación de Node y Git.

### 1. Instalar Node.js y Git
En Windows, con winget:
```bash
winget install OpenJS.NodeJS.LTS Git.Git
```
Cierra la terminal y ábrela de nuevo para que reconozca los programas. Comprueba que funcionan:
```bash
node -v
git --version
```

### 2. Instalar pnpm
```bash
npm i -g pnpm
```

### 3. Descargar Vencord
```bash
git clone https://github.com/Vendicated/Vencord.git
cd Vencord
```

### 4. Descargar este plugin y copiarlo
Descarga este repositorio (botón verde **Code → Download ZIP**, o con `git clone https://github.com/ccrccne/vencord-peoplesearch.git`).

Copia la carpeta `peopleSearch` dentro de `Vencord/src/userplugins/`. Si la carpeta `userplugins` no existe, créala. Debe quedar así:
```
Vencord/
└── src/
    └── userplugins/
        └── peopleSearch/
            ├── index.tsx
            └── styles.css
```

### 5. Instalar dependencias y compilar
Dentro de la carpeta `Vencord`:
```bash
pnpm install
pnpm build
```
`pnpm install` tarda unos minutos la primera vez. Si aparecen avisos amarillos (`WARN`) sobre la versión de pnpm o la velocidad de descarga, no son errores.

### 6. Inyectar en Discord
Cierra Discord por completo, incluido el icono de la bandeja del sistema, y ejecuta:
```bash
pnpm inject
```
Es interactivo: te muestra tus instalaciones de Discord y eliges la que quieras con las flechas y Enter. Cuando termine, abre Discord.

## Activar el plugin
1. En Discord, abre **Ajustes de usuario**.
2. En la sección **Vencord Settings**, entra en **Plugins**.
3. Escribe `PeopleSearch` en el buscador.
4. Activa el interruptor.

La lupa aparece encima de tu lista de servidores.

## Actualizar
Dentro de la carpeta `Vencord`:
```bash
git pull
pnpm install
pnpm build
pnpm inject
```
Para actualizar solo este plugin, vuelve a copiar la carpeta `peopleSearch` a `src/userplugins/` antes de compilar. Como el plugin va compilado dentro de Vencord, hay que repetir la compilación cada vez que Vencord se actualice.

## Desinstalar
- **Solo el plugin:** desactívalo en Ajustes → Vencord → Plugins. Si quieres borrarlo del todo, elimina `src/userplugins/peopleSearch`, compila (`pnpm build`) e inyecta de nuevo.
- **Todo Vencord:** con Discord cerrado, ejecuta en la carpeta de Vencord:
  ```bash
  pnpm uninject
  ```

## Problemas frecuentes
- **`node`, `git` o `pnpm` no se reconoce:** cierra y abre la terminal tras instalarlos. Si sigue igual, reinicia el equipo.
- **No aparece la lupa:** comprueba que la carpeta está en `src/userplugins/peopleSearch/`, que ejecutaste `pnpm build` después de copiarla, que volviste a ejecutar `pnpm inject` y que el plugin está activado. También puedes abrir el buscador con Ctrl+Shift+B.
- **No encuentro a alguien de un servidor grande:** escribe el principio de su nombre de usuario o de su apodo en ese servidor y espera un par de segundos.
- **Error de compilación en `pnpm build`:** Vencord cambia con frecuencia. Si una actualización rompe el plugin, abre un *issue* con el mensaje de error.

## Estructura del repositorio
```
vencord-peoplesearch/
├── peopleSearch/
│   ├── index.tsx    # plugin para Vencord
│   └── styles.css   # estilos de la lupa y la ventana
├── images/          # capturas y GIF de demostración
└── README.md
```

## Aviso
Los mods de cliente como Vencord van contra los Términos de Servicio de Discord. En la práctica rara vez se sanciona su uso, pero el riesgo existe. Este plugin solo busca entre las personas que tu Discord ya conoce o que pide al escribir, igual que cuando mencionas a alguien con @. Úsalo bajo tu propia responsabilidad.

Autor: **cancercocaine** (Discord) · [ccrccne](https://github.com/ccrccne) (GitHub)
