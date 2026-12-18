# Installazione di Podman su Linux

* [Lista Comandi](#comandi-principali-di-podman) - [Guida Ufficiale](https://podman.io/docs/installation "Link")

Podman è un motore per container **daemonless** e **rootless** di default: non c'è un demone che gira come root, ogni container è un processo figlio dell'utente che lo lancia. La CLI è compatibile con quella di Docker (`alias docker=podman` funziona nella quasi totalità dei casi), le differenze principali sono:

| | Docker | Podman |
| --- | --- | --- |
| Architettura | Demone `dockerd` (root) | Nessun demone, fork/exec |
| Rootless | Opzionale | Default |
| Gruppo `docker` | Necessario per usarlo senza sudo | Non esiste, non serve |
| Pod (stile Kubernetes) | No | Sì (`podman pod`) |
| Avvio al boot | `restart: always` + demone | systemd (Quadlet) |
| Compose | `docker compose` (plugin) | `podman-compose` o `podman compose` |
| File di build | `Dockerfile` | `Containerfile` o `Dockerfile` |

> **Nota**: le versioni nei repo di Debian/Ubuntu cambiano parecchio tra release. Alcune funzioni di questa guida richiedono versioni minime: `podman compose` ≥ 4.7, Quadlet ≥ 4.4, `pasta` come rete rootless di default ≥ 5.0. Verifica sempre con `podman --version`.

### Installare Podman

Podman è nei repository ufficiali di Debian e Ubuntu: non serve aggiungere repo esterni né chiavi GPG.

#### Debian
```bash
sudo apt-get update
sudo apt-get install -y podman podman-compose
```

#### Ubuntu
```bash
sudo apt-get update
sudo apt-get install -y podman podman-compose
```

#### Arch Linux
```bash
sudo pacman -S podman podman-compose
```

#### Fedora / RHEL / Rocky
```bash
sudo dnf install -y podman podman-compose
```

### Configurazione rootless

Non esiste un gruppo `podman` da creare: il funzionamento rootless si basa sugli **user namespace**. Ogni utente ha bisogno di un intervallo di UID/GID subordinati in `/etc/subuid` e `/etc/subgid`.

Verifichiamo che l'utente abbia già il suo intervallo (gli utenti creati con `useradd`/`adduser` recenti lo ricevono in automatico):
```bash
grep "^$USER:" /etc/subuid /etc/subgid
# Output atteso: /etc/subuid:alessio:100000:65536
```

Se l'output è vuoto, assegniamo l'intervallo e facciamo rileggere la configurazione a Podman:
```bash
sudo usermod --add-subuids 100000-165535 --add-subgids 100000-165535 $USER
podman system migrate
```

Per far sopravvivere i container al logout (necessario su server raggiunti via SSH):
```bash
sudo loginctl enable-linger $USER
```

Per pubblicare porte sotto la 1024 (es. 80/443) da rootless:
```bash
echo "net.ipv4.ip_unprivileged_port_start=80" | sudo tee /etc/sysctl.d/99-podman-ports.conf
sudo sysctl --system
```

### Registry di default

Podman non assume `docker.io` come registry di default. Con un nome "corto" (`nginx`) chiede da quale registry scaricare oppure va in errore se non trova configurazione. Due soluzioni:

- **Nomi completi** (consigliato, nessuna ambiguità): `docker.io/library/nginx:alpine`
- **Registry di ricerca** in `/etc/containers/registries.conf` (o `~/.config/containers/registries.conf` solo per l'utente):

```toml
unqualified-search-registries = ["docker.io"]
```

### Compatibilità Docker (opzionale)

Socket API compatibile Docker, utile per strumenti che parlano con `/var/run/docker.sock` (docker-compose, Testcontainers, Portainer, IDE):
```bash
systemctl --user enable --now podman.socket
export DOCKER_HOST=unix://$XDG_RUNTIME_DIR/podman/podman.sock
```

Il pacchetto `podman-docker` installa un wrapper `docker` che richiama `podman`:
```bash
sudo apt-get install -y podman-docker
```

Verifichiamo che funzioni tutto correttamente:
```bash
podman info
podman run --rm docker.io/library/hello-world
```

In `podman info` controllare `rootless: true` sotto `host.security`.

### Verificare l'installazione
```bash
podman --version
podman-compose --version
```

---

# Comandi Principali di Podman

Ecco alcuni dei comandi principali di Podman che potrebbero esserti utili. La sintassi è la stessa di Docker: basta sostituire `docker` con `podman`.

- `podman run`: Crea e avvia un container partendo da un'immagine.
- `podman build`: Costruisce un'immagine da un Containerfile/Dockerfile.
- `podman pull`: Scarica un'immagine da un registry (Docker Hub, Quay, GHCR, ecc.).
- `podman push`: Carica un'immagine su un registry.
- `podman login docker.io`: Login a un registry (credenziali in `$XDG_RUNTIME_DIR/containers/auth.json`).
- `podman images`: Visualizza l'elenco delle immagini presenti nel sistema.
- `podman ps`: Mostra l'elenco dei container in esecuzione, -a per visualizzarli tutti.
- `podman ps -a --pod`: Come sopra, con la colonna del pod di appartenenza.
- `podman exec`: Esegue un comando all'interno di un container in esecuzione.
- `podman logs -f $nomeContainer`: Segue i log del container in tempo reale.
- `podman stats`: Uso di CPU/RAM/rete dei container in tempo reale.
- `podman top $nomeContainer`: Processi in esecuzione nel container.
- `podman images --filter since=ID`: Mostra le immagini create dopo quella indicata.
- `podman image tree $nomeImmagine`: Mostra la gerarchia dei layer dell'immagine.
- `podman rmi -f ID`: Eliminazione forzata dell'immagine.
- `podman container ls -a`: Visualizza la lista dei container.
- `podman container rm ID`: Eliminazione del container.
- `podman container stop $nomeContainer`: Ferma l'esecuzione del container.
- `podman container inspect $nomeContainer`: Eseguirà l'ispezione del container in JSON.
- `podman cp $nomeContainer:/percorso/file ./`: Copia file tra container e host (in entrambe le direzioni).
- `podman tag $nomeImmagine docker.io/utente/$nomeImmagine:1.0`: Aggiunge un tag all'immagine, prima del push.
- `podman save -o immagine.tar $nomeImmagine`: Esporta l'immagine in un archivio tar.
- `podman load -i immagine.tar`: Importa un'immagine da archivio tar.

## Comandi completi di esempio
- `podman build -t $nomeImmagine .`: Costruzione dell'immagine, il . indica il percorso del Containerfile/Dockerfile.
- `podman build -t $nomeImmagine -f Containerfile.prod .`: Build con un file diverso da quello di default.
- `podman run --rm --name $nomeContainer -it $nomeImmagine`: Avviamo il container da un'immagine, --rm rimuove il container una volta finito e -it sta per interattivo.
- `podman run --rm --name $nomeContainer -it -e myKey=pippo $nomeImmagine`: Con il flag -e specifichiamo una variabile, molto utile per i database.
- `podman run --rm --name $nomeContainer --env-file app.env $nomeImmagine`: Carica le variabili da file.
- `podman run --rm --name $nomeContainer -it -p 3001:3000 $nomeImmagine`: Con il flag -p specifichiamo le porte host:container (dal browser porta 3001).
- `podman exec -it $nomeContainer /bin/sh`: Entriamo in modalità interattiva, cioè in shell, nel container.
- `podman run -d --name $nomeContainer $nomeImmagine`: Il container si avvierà in modalità background (detach).
- `podman attach $nomeContainer`: Facciamo l'attach del container già in esecuzione.
- `podman run -d --name $nomeContainer --restart=always $nomeImmagine`: Restart automatico. **Attenzione**: senza demone, al reboot non riparte nulla da solo; serve `systemctl --user enable podman-restart.service` oppure Quadlet (vedi sotto).

## Bind Mount e Volumi
- `podman run -v HOST_PATH:CONTAINER_PATH $nomeImmagine`: Monta una directory host in un container (i percorsi devono essere assoluti).
- `podman run -v HOST_PATH:CONTAINER_PATH:Z $nomeImmagine`: Con `:Z` riassegna l'etichetta SELinux (necessario su Fedora/RHEL, ignorato su Debian/Ubuntu).
- `podman run --userns=keep-id -v $PWD:/app $nomeImmagine`: L'UID dentro il container coincide con il tuo: i file creati nel bind mount restano tuoi sull'host.
- `podman unshare chown -R 1000:1000 ./dati`: Esegue `chown` dentro lo user namespace rootless; serve quando i file del bind mount risultano di proprietà di UID "strani" (es. 100999) sull'host.
- `podman volume create $nomeVolume`: Comando per creare un volume.
- `podman volume ls`: Comando per vedere la lista dei volumi creati.
- `podman volume inspect $nomeVolume`: Eseguirà l'ispezione del volume in JSON (rootless: i dati stanno in `~/.local/share/containers/storage/volumes/`).
- `podman run -d --name $nomeNodo -v NOME_VOLUME:CONTAINER_PATH $nomeImmagine`: Avviamo il container con montato il volume creato.
- `podman volume prune`: Elimina tutti i volumi non usati da nessun container.

## Reti
- `podman network ls`: Lista delle reti.
- `podman network create $nomeRete`: Crea una rete bridge personalizzata. Sulle reti create a mano i container si risolvono **per nome** (DNS di aardvark-dns); sulla rete di default `podman` no.
- `podman run -d --name db --network $nomeRete $nomeImmagine`: Avvia il container collegato alla rete.
- `podman network connect $nomeRete $nomeContainer`: Collega un container già avviato a una rete.
- `podman network inspect $nomeRete`: Ispezione della rete in JSON.
- `podman network rm $nomeRete`: Elimina la rete.

## Pod
Un pod è un gruppo di container che condividono rete (stesso `localhost`) e namespace, come in Kubernetes. Le porte si pubblicano sul **pod**, non sui singoli container.

- `podman pod create --name $nomePod -p 8080:80`: Crea un pod vuoto con la porta pubblicata.
- `podman run -d --pod $nomePod --name web docker.io/library/nginx:alpine`: Avvia un container dentro il pod.
- `podman run -d --pod $nomePod --name cache docker.io/library/redis:7-alpine`: Secondo container: `web` raggiunge Redis su `localhost:6379`.
- `podman pod ps`: Lista dei pod.
- `podman pod inspect $nomePod`: Ispezione del pod in JSON.
- `podman pod stop $nomePod` / `podman pod start $nomePod`: Ferma/avvia tutti i container del pod.
- `podman pod rm -f $nomePod`: Elimina il pod e tutti i suoi container.

## Kubernetes YAML
- `podman kube generate $nomePod -f pod.yaml`: Genera un manifest Kubernetes da un pod (o container) esistente.
- `podman kube play pod.yaml`: Crea pod e container a partire da un manifest Kubernetes (Pod, Deployment, ConfigMap, PVC).
- `podman kube play --replace pod.yaml`: Ricrea le risorse se esistono già.
- `podman kube down pod.yaml`: Ferma ed elimina quanto creato da `kube play`.

## Compose
- `podman-compose up -d`: Avvia lo stack definito in `docker-compose.yml`/`compose.yaml` in background.
- `podman-compose down`: Ferma ed elimina i container dello stack.
- `podman-compose logs -f`: Segue i log di tutti i servizi.
- `podman-compose ps`: Stato dei servizi.
- `podman compose up -d`: Wrapper integrato (Podman ≥ 4.7) che usa come provider `docker-compose` o `podman-compose`, quello che trova installato.

I file `docker-compose.yml` della [guida Docker](../docker/) funzionano senza modifiche nella maggior parte dei casi. Unica attenzione: le immagini con nome corto (`mysql:8`) richiedono `unqualified-search-registries` configurato, altrimenti usare `docker.io/library/mysql:8`.

## Avvio con systemd (Quadlet)
Senza demone, è systemd a gestire avvio al boot, restart e dipendenze. Con **Quadlet** (Podman ≥ 4.4) si scrive un file dichiarativo e systemd genera la unit.

File `~/.config/containers/systemd/web.container` (rootless) oppure `/etc/containers/systemd/web.container` (root):
```ini
[Unit]
Description=Nginx con Podman

[Container]
Image=docker.io/library/nginx:alpine
ContainerName=web
PublishPort=8080:80
Volume=%h/sito:/usr/share/nginx/html:ro,Z
AutoUpdate=registry

[Service]
Restart=always

[Install]
WantedBy=default.target
```

- `systemctl --user daemon-reload`: Rigenera le unit a partire dai file Quadlet.
- `systemctl --user start web.service`: Avvia il container (la unit prende il nome del file).
- `systemctl --user status web.service`: Stato del servizio.
- `journalctl --user -u web.service -f`: Log del container tramite journald.
- `podman quadlet list`: Lista dei Quadlet installati (Podman ≥ 5.6).
- `/usr/libexec/podman/quadlet -dryrun -user`: Verifica la sintassi e mostra le unit generate senza applicarle (su Arch il percorso è `/usr/lib/podman/quadlet`).

Per root togliere `--user` dai comandi `systemctl`/`journalctl` e usare `WantedBy=multi-user.target`. Con `loginctl enable-linger` attivo, le unit rootless partono al boot anche senza login.

Su versioni vecchie senza Quadlet: `podman generate systemd --new --files --name $nomeContainer` (deprecato).

## Aggiornamento automatico
- `podman auto-update --dry-run`: Mostra quali container hanno un'immagine più recente sul registry (solo container con `AutoUpdate=registry` o label `io.containers.autoupdate=registry`).
- `podman auto-update`: Scarica le nuove immagini e riavvia le unit systemd; rollback automatico se il riavvio fallisce.
- `systemctl --user enable --now podman-auto-update.timer`: Aggiornamento automatico giornaliero.

## Pulizia generica
- `podman system prune -a --volumes`: Rimuove tutti i container fermi, le reti, le immagini (sia sospese che inutilizzate), i pod inutilizzati e anche i volumi inutilizzati.
- `podman system prune -a`: Come sopra, ma i volumi restano.
- `podman image prune -a --build-cache`: Rimuove le immagini inutilizzate e la cache di build (`--mount=type=cache`).
- `podman system df`: Spazio occupato da immagini, container e volumi.
- `podman system reset`: **Distruttivo**: cancella tutto lo storage dell'utente (container, immagini, volumi, reti, pod) e riporta Podman allo stato iniziale.

---

# Key Podman Commands

Here are some of the key Podman commands that might be useful. The syntax is the same as Docker: just replace `docker` with `podman`.

- `podman run`: Creates and starts a container based on an image.
- `podman build`: Builds an image from a Containerfile/Dockerfile.
- `podman pull`: Downloads an image from a registry (Docker Hub, Quay, GHCR, etc.).
- `podman push`: Uploads an image to a registry.
- `podman login docker.io`: Logs in to a registry.
- `podman images`: Displays a list of images present in the system.
- `podman ps`: Shows the list of running containers, -a to display all.
- `podman ps -a --pod`: Same as above, with the pod column.
- `podman exec`: Executes a command within a running container.
- `podman logs -f $containerName`: Follows container logs in real time.
- `podman stats`: Real-time CPU/RAM/network usage of containers.
- `podman images --filter since=ID`: Displays the images created after the given one.
- `podman rmi -f ID`: Forced deletion of the image.
- `podman container ls -a`: Displays the list of containers.
- `podman container rm ID`: Deleting the container.
- `podman container stop $containerName`: Stops the execution of the container.
- `podman container inspect $containerName`: Will inspect the container in JSON format.

## Complete example commands
- `podman build -t $imageName .`: Builds the image, where the period indicates the path to the Containerfile/Dockerfile.
- `podman run --rm --name $containerName -it $imageName`: Launches the container from an image, where --rm removes the container once it finishes, and -it stands for interactive.
- `podman run --rm --name $containerName -it -e myKey=pippo $imageName`: Specifies a variable with the -e flag, which is very useful for databases.
- `podman run --rm --name $containerName -it -p 3001:3000 $imageName`: Specifies the host:container ports with the -p flag (port 3001 from the browser).
- `podman exec -it $containerName /bin/sh`: Enters interactive mode, i.e., shell, within the container.
- `podman run -d --name $containerName $imageName`: The container will start in background (detached) mode.
- `podman attach $containerName`: We attach to the already running container.

## Bind Mount and Volumes
- `podman run -v HOST_PATH:CONTAINER_PATH $imageName`: Mount a host directory in a container (paths must be absolute).
- `podman run --userns=keep-id -v $PWD:/app $imageName`: The UID inside the container matches yours, so files created in the bind mount stay yours on the host.
- `podman unshare chown -R 1000:1000 ./data`: Runs `chown` inside the rootless user namespace.
- `podman volume create $volumeName`: Command to create a volume.
- `podman volume ls`: Command to see the list of created volumes.
- `podman volume inspect $volumeName`: Will inspect the volume in JSON format.
- `podman run -d --name $containerName -v VOLUME_NAME:CONTAINER_PATH $imageName`: We start the container with the created volume mounted.
- `podman volume prune`: Delete all unused volumes.

## Pods
- `podman pod create --name $podName -p 8080:80`: Creates an empty pod with the published port.
- `podman run -d --pod $podName $imageName`: Starts a container inside the pod (containers share `localhost`).
- `podman pod ps`: Lists pods.
- `podman pod rm -f $podName`: Deletes the pod and all its containers.
- `podman kube generate $podName -f pod.yaml`: Generates a Kubernetes manifest from an existing pod.
- `podman kube play pod.yaml`: Creates pods and containers from a Kubernetes manifest.

## General cleaning
- `podman system prune -a --volumes`: Remove all unused containers, networks, images (both dangling and unused), pods and volumes.
- `podman system prune -a`: Same as above, but volumes are kept.
- `podman system reset`: **Destructive**: wipes all of the user's storage and resets Podman to its initial state.
