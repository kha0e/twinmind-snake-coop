# TwinMind Snake

TwinMind Snake est un jeu coopératif dans lequel deux joueurs contrôlent ensemble un serpent de largeur **2 cases**.  Le serpent tourne seulement lorsque les deux joueurs valident la même direction dans une fenêtre de temps courte (120 ms).  En cas de désaccord, il continue tout droit.  Le jeu est conçu pour être jouable depuis un navigateur de bureau et se compose d’un client WebGL/Canvas et d’un serveur d’autorité en Node.js.

## Lancer en local

Ce dépôt est une mono‑structure avec deux packages : un client et un serveur.  Chaque package contient son propre `package.json` et peut être développé indépendamment.

### Pré‑requis

* Node.js ≥ 18
* `pnpm` (recommandé) ou `npm`

### Installation

````bash
git clone <votre-nouveau-repo> twinmind-snake
cd twinmind-snake
pnpm install # installe les dépendances du client et du serveur
````

### Lancer le serveur en développement

````bash
cd server
pnpm dev
````

Le serveur démarre par défaut sur le port `4000` et expose un WebSocket à l’URL `ws://localhost:4000`.

### Lancer le client en développement

Dans un autre terminal :

````bash
cd client
pnpm dev
````

Le client est servi via Vite sur `http://localhost:5173` et se connecte automatiquement au serveur WebSocket en se basant sur la variable d'environnement `VITE_WS_URL`.

### Construction pour la production

````bash
cd server && pnpm build
cd ../client && pnpm build
````

### Déploiement sur Render

Vous devrez créer deux services sur Render :

1. **Service statique** (client) : utilisez le build `pnpm --filter client --filter server install && pnpm --filter client build` et indiquez `client/dist` comme répertoire public.
2. **Service web** (serveur) : utilisez le build `pnpm --filter server install && pnpm --filter server build` et lancez l'application avec `node dist/server.js`.

Pensez à définir les variables d'environnement suivantes : `ROOM_TICK`, `CONSENSUS_WINDOW_MS`, `ROOM_CAPACITY` et `VITE_WS_URL`.

## Licence

Ce projet est distribué sous licence MIT.
