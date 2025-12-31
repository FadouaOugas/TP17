# Comparaison des Formats de Sérialisation

Projet Node.js permettant de comparer les performances de sérialisation entre les formats JSON, XML et Protocol Buffers.

## Description

Ce projet analyse et compare les temps d'exécution ainsi que les tailles de fichiers générées par trois formats de sérialisation différents : JSON, XML et Protocol Buffers. Il permet d'évaluer les performances de chaque format pour la sérialisation et la désérialisation de données.

## Stack Technique

- Node.js
- protobufjs (Protocol Buffers)
- xml-js (XML)

## Installation

```bash
npm install
```

## Utilisation

```bash
npm start
```

ou

```bash
node index.js
```

Le script génère trois fichiers de sortie :
- `data.json` - Données sérialisées au format JSON
- `data.xml` - Données sérialisées au format XML
- `data.proto` - Données sérialisées au format Protocol Buffers

Les résultats affichent :
- Les temps d'encodage et de décodage pour chaque format
- Les tailles de fichiers générées pour chaque format
