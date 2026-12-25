# Texturas-2 — Paquetes Bedrock del servidor

Paquetes de recursos para los jugadores de **Bedrock** (celular, consola, Windows) que entran por Geyser.
Si llegaste aquí por accidente: es para un servidor privado, puedes ignorarlo.

## Archivos

| Archivo | Qué contiene |
|---|---|
| `Texturas_del_servidor.zip` | Objetos, armas y bloques personalizados (Arsenal, etc.) |
| `Mobs_del_servidor.zip` | Modelos, animaciones y texturas de los mobs personalizados |

Los dos son un `.mcpack` renombrado a `.zip`. Ese nombre importa: GitHub raw sirve los `.zip` como `application/zip`, que es lo que pide el cliente Bedrock.

## Cómo se entregan

Geyser (dentro de ViaProxy) no los guarda en su carpeta `packs`: en
`ViaProxy\plugins\Geyser\config.yml` → `resource-pack-urls` tiene los enlaces raw:

```yaml
resource-pack-urls:
  - "https://raw.githubusercontent.com/DaiGeass/Texturas-2/main/Mobs_del_servidor.zip"
  - "https://raw.githubusercontent.com/DaiGeass/Texturas-2/main/Texturas_del_servidor.zip"
```

Geyser baja cada paquete **una sola vez, al arrancar**, para leer su manifest. Luego le pasa el enlace al jugador, que lo descarga directo de GitHub.

> No pongas el mismo paquete en la carpeta `packs` y también en un enlace: se mandaría dos veces.

## Cómo actualizar un paquete

1. Genera el `.mcpack` nuevo.
2. En su `manifest.json`, **sube la versión** (`header.version`, por ejemplo `[1, 0, 0]` → `[1, 0, 1]`).
   Bedrock guarda los paquetes por UUID + versión. Si la versión no cambia, quien ya lo tiene sigue usando el viejo.
   **No cambies el UUID.**
3. Renómbralo a `.zip`, con **el mismo nombre** que ya está aquí.
4. Súbelo y reemplaza el anterior (*Add file → Upload files*).
5. Reinicia ViaProxy (o el servidor completo con `start.bat`) para que Geyser lo vuelva a leer.

## Requisitos (si algo falla)

- El `manifest.json` tiene que quedar en la **raíz** del zip, no dentro de una subcarpeta.
- El enlace tiene que ser **raw** (`raw.githubusercontent.com/...`), no la página de GitHub.
- Cada archivo debe pesar menos de 100 MB (límite de GitHub).
- Si a un jugador se le queda cargando o lo saca al bajar paquetes, quita el enlace de ese paquete en `resource-pack-urls`, reinicia y prueba si entra. Así sabes cuál paquete es el problema.

## Diferencia con el repo de Java

| | Java (`DaiGeass/Textures`) | Bedrock (este repo) |
|---|---|---|
| Archivo | `Texturas.zip` | dos `.zip` (un `.mcpack` renombrado) |
| Al actualizar | cambiar la huella SHA-1 en el servidor | subir `version` en el manifest y reiniciar ViaProxy |

Son paquetes distintos: cambiar una textura en el de Java **no** cambia la de Bedrock.
