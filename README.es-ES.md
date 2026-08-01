

# Elyxel

[Elyxel](https://www.elyxel.com) es un espacio para reunir y compartir historias.

# Información

Esta base de código sirve como ejemplo de una aplicación Elixir y Phoenix completamente funcional que se ejecuta en un servidor de producción pequeño. Para obtener más detalles, lea sobre el proceso de compilación [aquí](http://www.achariam.com/elyxel).

# Configuración local

- Instalar [Docker](https://docs.docker.com/engine/installation/#supported-platforms)
- `docker-compose build web`
- `docker-compose up`
- Visita [http://elyxel.localhost:8000](http://elyxel.localhost:8000)

# Migrar y sembrar la base de datos
- Acceder al contenedor Docker en ejecución `docker exec -it elyxel_web_1 /bin/bash`
- `mix ecto.setup`

# Ejecutar pruebas
- Acceder al contenedor Docker en ejecución `docker exec -it elyxel_web_1 /bin/bash`
- `mix test`
- O `docker-compose run --rm web mix test`

# Producción

- Esto depende de su configuración, pero para Elyxel el despliegue simple se gestiona mediante el script `automata`.
