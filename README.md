# Infraestructura Web d'Alta Disponibilitat

Aquest projecte desplega una infraestructura web completa utilitzant Docker Compose, amb un proxy invers que distribueix la càrrega entre dos servidors de backend.

## Arquitectura del Sistema

```text
[ Usuari (Navegador) ]
          |
          | Port 80 (HTTP)
          v
+-----------------------+
|     Proxy Invers      | <--- Xarxa Pública (Host)
|     (Nginx)           |
+-----------------------+
          |
          | Xarxa Interna (Aïllada)
          |
    +-----+-----+
    |           |
    v           v
+-----------+ +-----------+
| Backend 1 | | Backend 2 | <--- Servidors Web (Nginx)
| (Worker)  | | (Worker)  |
+-----------+ +-----------+
    |           |
    +-----+-----+
          |
          v
    +-----------+
    | Volum     | <--- Contingut compartit
    | Compartit |      (index.html, imatges...)
    +-----------+
```

## Disseny de la Solució

1.  **Proxy Invers (Nginx):** Actua com a únic punt d'entrada al port 80. Està configurat per fer balanceig de càrrega (load balancing) tipus *round-robin* per defecte entre els dos servidors de backend. S'ha afegit la capçelera `X-Backend-IP` per permetre identificar quin servidor intern ha processat la petició.
2.  **Backends (Nginx):** S'han utilitzat dues instàncies de la imatge oficial de Nginx. Aquests servidors no exposen ports directament al host, garantint que només el proxy pugui comunicar-se amb ells.
3.  **Xarxa Interna:** S'ha definit una xarxa personalitzada anomenada `private_network`. Això aïlla els contenidors de backend del tràfic extern no desitjat.
4.  **Volum Compartit:** El directori `./html` es munta com un volum en ambdós backends. Això garanteix que ambdós serveixin exactament el mateix contingut web, mantenint la consistència.

## Contingut Web
El fitxer `index.html` inclou:
*   Text explicatiu de la infraestructura.
*   Una imatge (mitjançant placeholder).
*   Un element multimèdia (vídeo en format MP4).

## Instruccions per aixecar l'entorn

### Prerequisits
*   Docker instal·lat.
*   Docker Compose instal·lat.

### Comandes
Per aixecar tota la infraestructura, executeu la següent comanda a l'arrel del projecte:

```bash
docker-compose up -d
```

Per verificar que els contenidors estan funcionant:

```bash
docker-compose ps
```

Per aturar el sistema:

```bash
docker-compose down
```

## Verificació del Balanceig
Podeu comprovar el balanceig i la identificació del backend utilitzant `curl`:

```bash
curl -I http://localhost
```
Busqueu la línia `X-Backend-IP` a la resposta.
