# PokéAPI: pruebas de Pokémon

Pruebas de API hechas con **Postman** sobre [PokéAPI](https://pokeapi.co), una API pública y gratuita que no necesita clave.

**Última ejecución local:** 8 peticiones y 28 comprobaciones, 0 fallos.

## Qué se prueba

| Carpeta | Casos |
|---|---|
| Lista y paginación | Primera y segunda página, con sus enlaces anterior y siguiente |
| Detalle | Pikachu por nombre y por número, estructura del JSON y error 404 |
| Especie y evolución | Pichu, Pikachu y Raichu en orden, y Mewtwo como legendario |

Todas las peticiones comprueban también que la respuesta llegue en menos de 5 segundos. Algunas usan datos de una respuesta anterior, así que conviene ejecutar la colección completa y en orden.

## Captura

<img src="docs/reporte.png" width="700" alt="Reporte de la ejecución sin fallos">

## Cómo ejecutarlo

**En Postman:** pulsa *Import*, elige `postman/coleccion.json` y ejecuta la colección con *Run*.

**En la terminal**, con Node.js instalado:

```powershell
npm install
npm test
```

Para crear un reporte HTML en `reporte/index.html`:

```powershell
npm run report
```
