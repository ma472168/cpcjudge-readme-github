# Tu tarjeta de CPC Judge en GitHub

Muestra tus puntos, envíos, lenguajes, categorías y problemas en tu perfil de GitHub.

> ## 🕒 Tu tarjeta se actualiza **UNA VEZ AL DÍA**
> Cada día a las **4:20 a.m. (hora de Pachuca)**, de forma automática. Lo que resuelvas o envíes hoy aparecerá **hasta la siguiente actualización**.

> ¿No quieres esperar? Ve a **Actions → Actualizar stats de CPC Judge → Run workflow**.

## Así se ve

![Ejemplo de tarjeta](./ejemplo/c7983c25-d965-4d7c-a8ba-e52ce031f3d2.png)

## Qué necesitas

- Una cuenta de [GitHub](https://github.com)
- Una cuenta en [CPC Judge](https://cpcjudge.com)

## Paso 1. Crea tu repositorio de perfil

Crea un repositorio que se llame **exactamente igual que tu usuario de GitHub**, márcalo como **Public** y activa **Add a README file**. Si ya lo tienes, usa ese.

> No hagas *fork* de este repo: copia los archivos a tu repositorio de perfil.

## Paso 2. Copia los archivos

Descarga este repo (**Code → Download ZIP**) y descomprímelo. Tu repositorio debe quedar así:

```
TU_USUARIO/
├── README.md
├── mis_problemas.txt
├── scripts/
│   └── cpc_stats.py
└── .github/
    └── workflows/
        └── cpc-stats.yml
```

- `mis_problemas.txt` y la carpeta `scripts`: **Add file → Upload files** y arrástralos. No copies y pegues el `.py`, porque tiene líneas muy largas.
- El workflow: **Add file → Create new file**, escribe como nombre `.github/workflows/cpc-stats.yml` y pega el contenido. (La carpeta `.github` suele estar oculta en tu computadora.)

## Paso 3. Saca tu API token

![Ejemplo de API](./ejemplo/api%20token.png)

1. Inicia sesión en CPC Judge.
2. Entra a **Edit profile**.
3. Busca **API Token** y genera uno.
4. Cópialo en ese momento.

> ⚠️ El token funciona casi como tu contraseña. No lo pongas en ningún archivo, captura ni chat. Si se te escapa, genera uno nuevo.

## Paso 4. Guarda tus secrets

![Ejemplo Secrets](/ejemplo/secrets.png)

En tu repositorio: **Settings → Secrets and variables → Actions → New repository secret**.

| Name | Secret |
|---|---|
| `CPC_API_URL` | `https://cpcjudge.com/api/v2/user/TU_USUARIO_CPC` |
| `CPC_API_KEY` | `APITOKENDPRUEBAJEJEJTEAMOMUCHOMELISA:)` |

`TU_USUARIO_CPC` es el final de la URL de tu perfil: cpcjudge.com/user/`xenredda`.

## Paso 5. Anota tus problemas (opcional)

Abre `mis_problemas.txt` y escribe un código por línea, sin `#`. El código es el final de la URL: cpcjudge.com/problem/`CODIGO`.

## Paso 6. Arma tu README

Si ya tienes README, solo agrega esta línea:

```markdown
![CPC Judge](./cpc-card.svg)
```

Si quieres empezar de cero, copia [`PLANTILLA_README.md`](./PLANTILLA_README.md) en tu `README.md` y cambia lo que está en `MAYÚSCULAS`.

## Paso 7. Genera tu tarjeta

**Actions → Actualizar stats de CPC Judge → Run workflow**. Cuando salga en verde ✓, recarga tu perfil.

## Si algo falla

Abre la ejecución en **Actions** y revisa el paso en rojo.

| Problema | Solución |
|---|---|
| `SyntaxError` / `IndentationError` | Vuelve a subir `cpc_stats.py` con **Upload files** |
| `can't open file` | El script debe estar en `scripts/cpc_stats.py` |
| `KeyError: 'CPC_API_URL'` / `unknown url type` | Falta un secret o está mal escrito |
| Error `401` | El token no es correcto |
| Error `403` | Falló el permiso: si es en *Guardar cambios*, activa **Settings → Actions → General → Read and write permissions** |
| Error `404` | Revisa tu usuario en `CPC_API_URL` |
| Se ve la imagen vieja | Recarga con **Ctrl + F5**, espera unos minutos o usa `./cpc-card.svg?v=2` |
| Imagen rota | Todavía no has corrido el workflow |
| Dejó de actualizarse | Revisa en **Actions** si GitHub desactivó el workflow y actívalo |
