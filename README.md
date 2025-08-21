

<p>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/docker/docker-original-wordmark.svg" alt="docker" width="200" height="200"  />  &nbsp; &nbsp; &nbsp;<img src="https://www.vectorlogo.zone/logos/kubernetes/kubernetes-icon.svg" alt="kubernetes" width="160" height="160"/>
</p>


<h1 align="Left">Docker cheat Sheet Guía rápida (README)</h1>

Pequeño “cheat‑sheet” para tareas comunes con Docker: inspección de contenedores, imágenes, redes, DNS internos, logs, limpieza y ejemplos con Spring.

---

## 👓 1) Verifica qué contenedor tienes corriendo

```bash
docker ps
// Ver todos (incluidos detenidos):
docker ps -a
```

**Ejemplo de salida:**

```
CONTAINER ID   IMAGE         COMMAND             STATUS     PORTS                   NAMES
f3b2c7d8ab12   myapp:latest  "java -jar app.jar" Up 2 hrs   0.0.0.0:8080->8080/tcp  myapp_container
```

---

## 🛑 2) Detener / iniciar contenedores

**Detener**
```bash
# Por nombre
docker stop myapp_container
# Por ID / nombre
docker stop <CONTAINER_ID_O_NOMBRE>
```

**Iniciar**
```bash
# Por nombre
docker start myapp_container
# Por ID / nombre
docker start <CONTAINER_ID_O_NOMBRE>
```

**Iniciar y ver consola (foreground)**
```bash
# Adjunta STDOUT/STDERR al terminal actual
docker start -a <CONTAINER_ID_O_NOMBRE>
# Si necesitas TTY/interacción:
docker start -ai <CONTAINER_ID_O_NOMBRE>
```

> Tip: crear un contenedor en primer plano también es tan simple como **no** usar `-d` en `docker run`.

---

## 🔨 3) Construir una imagen

```bash
docker build -t miapp:latest .
docker build -t eureka-erp-integration:latestEka .
docker build -t eureka-tracking-order:latestEka .
```

---

## 🚀 4) Ejecutar una imagen

```bash
# Crea contenedor y lo ejecuta (sin parámetros)
docker run miapp:latest

# Ejecución en segundo plano (detached)
docker run -d --name myapp_container miapp:latest
#   -d → se separa (no bloquea la terminal)
#   --name → nombre legible para el contenedor

# Mapear puertos (app escucha en 8080 dentro del contenedor)
docker run -d --name myapp_container -p 8080:8080 miapp:latest
#        ^host ^contenedor
# Ej.: -p 80:8080 expone el contenedor en http://localhost:80

# Montar volúmenes (opcional)
docker run -d --name myapp_container -p 8080:8080 -v "$(pwd)":/app miapp:latest
# Monta la carpeta actual dentro de /app del contenedor
```

---

## 🌐 5) Redes en Docker

**Crear una red para que los contenedores se vean por nombre**
```bash
docker network create spring-net
```

**Conectar contenedores a esa red**
```bash
docker network connect spring-net eureka-server
```

**Listar redes**
```bash
docker network ls
```

**Inspeccionar red y contenedor**
```bash
# Red
docker network inspect spring-net
# Contenedor
docker inspect eureka-server
```

**Conectar un contenedor a una red existente**
```bash
docker network connect eureka_network <CONTAINER_ID_O_NOMBRE>
```

**DNS interno entre contenedores** (en la misma red)
```
http://<nombre-del-contenedor>:<puerto-interno>/...
```

**Visualizar DNS (nombre ↔ IP) de los contenedores en la red**
```bash
docker network inspect eureka_network   -f '{{range $k, $v := .Containers}}{{$v.Name}}	{{$v.IPv4Address}}{{println}}{{end}}'
```

**Ver aliases DNS de cada contenedor**
```bash
for c in $(docker network inspect eureka_network              -f '{{range $k,$v := .Containers}}{{$v.Name}} {{end}}'); do
  echo -n "$c => "
  docker inspect -f '{{range $name,$net := .NetworkSettings.Networks}}{{if eq $name "eureka_network"}}{{$net.Aliases}}{{end}}{{end}}' "$c"
  echo
done
```

**Buscar si existen ciertas apps en la red**
```bash
docker network inspect eureka_network | grep -E 'deliveries|erp-integration'
```

**Re‑conectar con alias (para que un nombre adicional resuelva por DNS)**
```bash
# Si ya estaba conectado, lo desconectamos primero (ignora error si no aplica)
docker network disconnect eureka_network erp-integration2 2>/dev/null || true
# Lo conectamos con alias "erp-integration"
docker network connect --alias erp-integration eureka_network erp-integration2
```

**Probar resolución desde otro contenedor (p. ej., deliveries)**
```bash
docker exec -it deliveries sh -lc 'getent hosts erp-integration || ping -c1 erp-integration'
```

---

## 🖼️ 6) Listar imágenes

```bash
# Todas las imágenes
docker images
# Alias
docker image ls
# Incluir intermedias
docker image ls -a
```

**Ejemplo de salida:**
```
REPOSITORY    TAG       IMAGE ID       CREATED        SIZE
miapp         latest    a1b2c3d4e5f6   2 hours ago    350MB
mysql         8.0       d1f12e3a7bcd   3 days ago     545MB
nginx         latest    2d3a4b5c6d7e   1 week ago     133MB
```

**Filtros y utilidades**
```bash
# Filtrar por nombre
docker images miapp
# Solo IDs
docker images -q
# Detalles de una imagen
docker inspect miapp:latest
# Tamaño total y uso
docker system df
```

---

## 💻 7) Shell interactiva dentro de un contenedor

```bash
docker exec -it mi-app sh
# o
docker exec -it mi-app bash
```

---

## 🧾 8) Ver logs de un contenedor

```bash
docker logs -f --tail=200 <CONTAINER_ID_O_NOMBRE>
# -f sigue los logs (como tail -f)
# --tail=200 muestra las últimas 200 líneas y continúa
```

---

## ✅ 9) Resumen rápido

- `docker images` → lista imágenes.
- `docker image ls <nombre>` → filtra imágenes.
- `docker inspect` → detalles completos (imagen/contenedor/red).

---

## ⛔ 10) Eliminar imágenes

```bash
# Por nombre/tag
docker rmi miapp:latest
# Por ID
docker rmi <IMAGE_ID>
# Forzar (cuidado):
docker rmi -f <IMAGE_ID>
# Varias a la vez
docker rmi imagen1 imagen2 imagen3
# Todas las que liste el comando
docker rmi $(docker images -q)
# Limpiar "dangling" (<none>)
docker rmi $(docker images -f "dangling=true" -q)
# Limpiar TODO lo no usado (⚠️)
docker system prune -a
```

---

## ❌ 11) Eliminar contenedores

```bash
# Si ya está detenido
docker rm <CONTAINER_ID_O_NOMBRE>
# Forzar detener y eliminar
docker rm -f <CONTAINER_ID_O_NOMBRE>
# Borrar todos los contenedores detenidos
docker container prune
```

**Ejemplo práctico**
```bash
docker stop miapp
docker rm miapp
docker rmi miapp:latest
```

---

## ➡️ 12) Ejecutar contenedores de Spring (ejemplos)

```bash
# eureka-erp-integration
docker run -d --name erp-integration2 --network eureka_network -p 9001:9001   eureka-erp-integration:latestEka

# eureka-tracking-order
docker run -d --name tracking-order2 --network eureka_network -p 9009:9009   eureka-tracking-order:latestEka
```

> Recuerda: entre contenedores de la **misma red** llama por `http://<nombre-contenedor>:<puerto-interno>` en lugar de usar la IP del host o el puerto publicado.


