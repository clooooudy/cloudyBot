# Cloudy Bot

Bot Discord de modération avec système de sanctions avancé.

## 🚀 Installation

```bash
npm install
```

## 🔧 Configuration

Copier `.env.example` vers `.env` et configurer les variables.

## 📦 Déploiement des commandes

```bash
npm run deploy-commands
```

## ▶️ Démarrage

```bash
# Production
npm start

# Développement
npm run dev
```

## 📝 Variables d'environnement

- `MONGODB_URI` : Connection string MongoDB
- `DISCORD_BOT_TOKEN` : Token du bot Discord
- `DISCORD_CLIENT_ID` : ID de l'application Discord
- `DISCORD_CLIENT_SECRET` : Secret de l'application Discord
- `API_URL` : URL de l'API backend
- `BOT_API_KEY` : Clé API pour communiquer avec l'API
- `MASTER_DISCORD_ID` : ID Discord du super-admin

## 🎮 Commandes disponibles

- `/warn` : Avertir un membre
- `/sanction` : Sanctionner un membre
- `/unban` : Débannir un membre
- `/unmute` : Démute un membre
- `/history` : Voir l'historique des sanctions

## 📄 License

MIT
