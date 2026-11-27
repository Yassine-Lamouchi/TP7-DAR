# TP7 — Système distribué asynchrone : JMS avec Apache ActiveMQ (Java)

Ce projet implémente une solution de messagerie asynchrone basée sur **JMS** (_Java Message Service_) et **Apache ActiveMQ** dans le cadre du module **Développement d'applications réparties (LSI 3 — Faculté des Sciences de Sfax)**.

L'application repose sur un **broker ActiveMQ embarqué**, un **producteur** publiant des messages sur un `Topic` et un **consommateur** recevant ces messages de manière asynchrone via un `MessageListener`.

---

## 📁 Structure du projet

```text
TP7_JMS/
├── README.md
├── pom.xml          # Dépendance Maven (ActiveMQ 5.19.1, SLF4J 2.0.9)
└── src/
    └── main/
        └── java/
            └── jms/
               ├── EmbededActiveMQ.java     # Broker ActiveMQ embarqué
               ├── JMSConsumer.java         # Consommateur asynchrone
               └── JMSProducer.java     # Producteur transactionnel
```

---

## 🏗️ Architecture et composants

Le projet utilise le modèle **Publish / Subscribe** autour du topic nommé **`DTopic`** :

```mermaid
flowchart LR
    P["JMSProducer (Session transactionnelle)"] -->|"Publie TextMessage sur Topic DTopic"| B["EmbededActiveMQ (tcp://0.0.0.0:61616)"]
    B -->|"Délivre de façon asynchrone"| C["JMSConsumer (MessageListener)"]
```

### 1. Broker embarqué (`jms.EmbededActiveMQ`)

- Instancie `BrokerService` pour exécuter ActiveMQ directement dans la JVM sans installation externe.
- Désactive la persistance sur disque via `broker.setPersistent(false)`.
- Ajoute le connecteur OpenWire `tcp://0.0.0.0:61616` afin d'accepter les connexions sur toutes les interfaces réseau.
- Démarre le broker (`broker.start()`) puis le maintient actif avec `broker.waitUntilStopped()`.

### 2. Consommateur JMS (`jms.JMSConsumer`)

- Se connecte au broker via `ActiveMQConnectionFactory("tcp://localhost:61616")`.
- Ouvre une session non transactionnelle avec accusé de réception automatique (`Session.AUTO_ACKNOWLEDGE`).
- Crée la destination `Topic` nommée `"DTopic"` et associe un `MessageConsumer`.
- Démarre la connexion (`connection.start()`) et enregistre un `MessageListener` asynchrone (`onMessage`) qui affiche le texte de chaque `TextMessage` reçu (`Received: ...`).

### 3. Producteur JMS (`jms.JMSProducer`)

- Se connecte au broker via `ActiveMQConnectionFactory("tcp://localhost:61616")` et démarre la connexion.
- Ouvre une session **transactionnelle** (`connection.createSession(true, Session.AUTO_ACKNOWLEDGE)`).
- Cible le `Topic` `"DTopic"` avec un `MessageProducer` configuré en mode non persistant (`DeliveryMode.NON_PERSISTENT`).
- Crée et envoie le message `TextMessage` : `"Hello World! From: Yassine"` (via la constante `NOM_EXPEDITEUR`).
- Valide l'envoi par `session.commit()`, puis ferme la session et la connexion.

---

## 📦 Dépendances Maven (`pom.xml`)

| Dépendance                            | Version  | Rôle                                                               |
| ------------------------------------- | -------- | ------------------------------------------------------------------ |
| `org.apache.activemq:activemq-client` | `5.19.1` | Client JMS ActiveMQ (`ActiveMQConnectionFactory`, API `javax.jms`) |
| `org.apache.activemq:activemq-broker` | `5.19.1` | Broker embarqué (`BrokerService`)                                  |
| `org.slf4j:slf4j-simple`              | `2.0.9`  | Implémentation SLF4J pour la journalisation console                |

---

## ⚙️ Prérequis

- **JDK 25** : configuré dans `pom.xml` (`maven.compiler.source` / `target` à `25`) et dans le projet IntelliJ IDEA (`temurin-25`). _(Compatible avec tout JDK ≥ 1.8 en adaptant la version dans `pom.xml`.)_
- **Maven** (intégré à IntelliJ IDEA) pour télécharger et résoudre automatiquement les dépendances ActiveMQ et SLF4J.
- **IntelliJ IDEA** (recommandé : les configurations `JMSConsumer` et `JMSProducer` sont déjà présentes) ou tout IDE Java compatible Maven (Eclipse, VS Code).

---

## 🚀 Lancement du projet

> [!IMPORTANT]
> Respectez l'ordre de démarrage ci-dessous : avec un `Topic` JMS et un abonnement non durable, le consommateur doit être actif **avant** l'envoi du message par le producteur pour recevoir la publication.

### 1. Démarrer le Broker ActiveMQ (`EmbededActiveMQ`)

Exécutez la classe `jms.EmbededActiveMQ` depuis votre IDE et laissez-la tourner :

```text
Broker ActiveMQ démarré sur tcp://0.0.0.0:61616
```

### 2. Démarrer le Consommateur (`JMSConsumer`)

Lancez la configuration `JMSConsumer` (`jms.JMSConsumer`) dans une seconde console et laissez-la en attente :

```text
Consumer en attente de messages sur le Topic DTopic...
```

### 3. Exécuter le Producteur (`JMSProducer`)

Lancez la configuration `JMSProducer` (`jms.JMSProducer`).

- **Sortie console côté producteur :**
  ```text
  Sent message: <hashCode> : main
  ```
- **Sortie console côté consommateur :**
  ```text
  Received: Hello World! From: Yassine
  ```

---

## 📝 Synthèse

Ce TP met en pratique la communication asynchrone orientée messages (**MOM**) avec l'API **JMS** et **Apache ActiveMQ** :

- **Broker embarqué** : `EmbededActiveMQ` montre qu'il est possible d'intégrer un serveur JMS complet (`BrokerService`) directement dans une application Java sur le port TCP `61616`, sans déploiement externe d'ActiveMQ.
- **Modèle Publish / Subscribe (`Topic`)** : contrairement à une file point-à-point (`Queue`), la publication sur le topic `DTopic` diffuse le message aux consommateurs abonnés au moment de l'envoi ; l'ordre de lancement **Broker → Consumer → Producer** est donc indispensable pour une souscription non durable.
- **Réception asynchrone** : l'utilisation d'un `MessageListener` (`onMessage`) côté `JMSConsumer` permet un traitement réactif et non bloquant des messages dès leur arrivée.
- **Transaction et mode de livraison** : côté `JMSProducer`, la session transactionnelle impose l'appel à `session.commit()` pour rendre la publication effective, tandis que `DeliveryMode.NON_PERSISTENT` et `broker.setPersistent(false)` privilégient la légèreté d'exécution pour des messages éphémères.
