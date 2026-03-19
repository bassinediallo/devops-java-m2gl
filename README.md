# 🛒 E-commerce Microservice — Spring Boot + MySQL + JWT

**Microservice REST pour la gestion d'une plateforme e-commerce**  
Développé par Bassine Diallo — M2GL ISI

---

## 📋 Table des matières

1. [Présentation](#présentation)
2. [Technologies](#technologies)
3. [Prérequis](#prérequis)
4. [Installation](#installation)
5. [Configuration](#configuration)
6. [Utilisation](#utilisation)
7. [API Endpoints](#api-endpoints)
8. [Captures d'écran](#captures-décran)
9. [Architecture](#architecture)
10. [Auteur](#auteur)

---

## 🎯 Présentation

Ce projet est un **microservice REST** développé avec Spring Boot pour gérer une plateforme e-commerce complète. Il permet la gestion des utilisateurs, des produits, des achats et des ventes avec une sécurité robuste basée sur JWT.

### ✨ Fonctionnalités

- 🔐 **Authentification sécurisée** avec JWT (JSON Web Token)
- 👤 **Gestion des utilisateurs** avec rôles (USER, ADMIN)
- 📦 **CRUD complet** sur les produits
- 🛍️ **Gestion des achats** et suivi des transactions
- 💰 **Gestion des ventes** avec filtrage par période
- 📚 **Documentation interactive** avec Swagger UI
- 🔒 **Sécurité** avec Spring Security et hashage BCrypt
- 🗄️ **Persistance des données** avec MySQL et Hibernate

---

## 🛠️ Technologies

| Technologie | Version | Description |
|------------|---------|-------------|
| Spring Boot | 3.2.3 | Framework Java pour applications web |
| Java | 17 | Langage de programmation |
| MySQL | 8.0 | Base de données relationnelle |
| Hibernate | 6.4.4 | ORM pour la persistance |
| Spring Security | 6.2.2 | Framework de sécurité |
| JWT | - | Authentification par token |
| Swagger/OpenAPI | 3.0 | Documentation API interactive |
| Maven | 3.9.6 | Gestion des dépendances |

---

## 📦 Prérequis

Avant de commencer, assurez-vous d'avoir :

- ✅ **Java JDK 17** ou supérieur
- ✅ **Maven 3.9+**
- ✅ **MySQL 8.0** ou **MariaDB 10.4+**
- ✅ **Git** (pour cloner le projet)

---

## 🚀 Installation

### Étape 1 : Cloner le projet

```bash
git clone https://github.com/bassinediallo/ecommerce-microservice.git
cd ecommerce-microservice
```

### Étape 2 : Créer la base de données

Connectez-vous à MySQL et créez la base :

```sql
CREATE DATABASE IF NOT EXISTS ecommerce_db;
```

### Étape 3 : Configurer l'application

Modifiez `src/main/resources/application.yml` :

```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/ecommerce_db?createDatabaseIfNotExist=true
    username: root
    password: VOTRE_MOT_DE_PASSE
```

### Étape 4 : Lancer l'application

```bash
# Avec Maven Wrapper
./mvnw spring-boot:run

# OU avec Maven
mvn spring-boot:run
```

L'application démarre sur **http://localhost:8080**

---

## ⚙️ Configuration

### Fichier `application.yml`

```yaml
spring:
  application:
    name: ecommerce-ms

  datasource:
    url: jdbc:mysql://localhost:3306/ecommerce_db?createDatabaseIfNotExist=true&useSSL=false&serverTimezone=UTC
    username: root
    password: root
    driver-class-name: com.mysql.cj.jdbc.Driver

  jpa:
    database-platform: org.hibernate.dialect.MySQLDialect
    hibernate:
      ddl-auto: update
    show-sql: true
    properties:
      hibernate:
        format_sql: true

server:
  port: 8080

app:
  jwt:
    secret: ecommerce-secret-key-bassine-diallo-2026
    expiration: 86400000  # 24 heures
```

### Points clés de configuration

- **ddl-auto: update** - Hibernate crée/met à jour automatiquement le schéma de la base
- **show-sql: true** - Affiche les requêtes SQL dans les logs
- **JWT expiration** - Token valide pendant 24h

---

## 📡 Utilisation

### Accéder à l'interface Swagger

Ouvrez votre navigateur : **http://localhost:8080/swagger-ui/index.html**

### Workflow d'utilisation

1️⃣ **Créer un compte** via `/api/auth/register`  
2️⃣ **Se connecter** via `/api/auth/login` pour obtenir le token JWT  
3️⃣ **Autoriser** dans Swagger en cliquant sur le bouton 🔒 et coller le token  
4️⃣ **Utiliser les endpoints** pour gérer produits, achats et ventes

---

## 🔌 API Endpoints

### 🔐 Authentification

| Méthode | Endpoint | Description | Auth requise |
|---------|----------|-------------|--------------|
| POST | `/api/auth/register` | Créer un compte | ❌ |
| POST | `/api/auth/login` | Se connecter et obtenir le token JWT | ❌ |

**Exemple Register :**
```json
POST /api/auth/register
{
  "email": "utilisateur@example.com",
  "password": "motdepasse123",
  "role": "USER"
}
```

**Exemple Login :**
```json
POST /api/auth/login
{
  "email": "utilisateur@example.com",
  "password": "motdepasse123"
}

// Réponse :
{
  "token": "eyJhbGciOiJIUzUxMiJ9...",
  "type": "Bearer",
  "userId": 1,
  "email": "utilisateur@example.com",
  "role": "USER"
}
```

### 📦 Produits

| Méthode | Endpoint | Description | Auth requise |
|---------|----------|-------------|--------------|
| GET | `/api/produits` | Liste tous les produits | ✅ |
| POST | `/api/produits` | Créer un produit | ✅ |
| GET | `/api/produits/{id}` | Détails d'un produit | ✅ |
| PUT | `/api/produits/{id}` | Modifier un produit | ✅ |
| DELETE | `/api/produits/{id}` | Supprimer un produit | ✅ |
| GET | `/api/produits/search` | Rechercher par nom | ✅ |

**Exemple création produit :**
```json
POST /api/produits
Headers: Authorization: Bearer {token}

{
  "name": "Laptop Dell XPS",
  "ref": "DELL-XPS-2024",
  "stock": 50,
  "userId": 1
}
```

### 🛍️ Achats

| Méthode | Endpoint | Description | Auth requise |
|---------|----------|-------------|--------------|
| GET | `/api/achats` | Liste tous les achats | ✅ |
| POST | `/api/achats` | Créer un achat | ✅ |
| GET | `/api/achats/{id}` | Détails d'un achat | ✅ |
| GET | `/api/achats/user/{userId}` | Achats d'un utilisateur | ✅ |
| GET | `/api/achats/periode` | Achats par période | ✅ |

### 💰 Ventes

| Méthode | Endpoint | Description | Auth requise |
|---------|----------|-------------|--------------|
| GET | `/api/ventes` | Liste toutes les ventes | ✅ |
| POST | `/api/ventes` | Créer une vente | ✅ |
| GET | `/api/ventes/{id}` | Détails d'une vente | ✅ |
| GET | `/api/ventes/user/{userId}` | Ventes d'un utilisateur | ✅ |
| GET | `/api/ventes/periode` | Ventes par période | ✅ |

---

## 📸 Captures d'écran

### 1. Base de données MySQL - Création de la base
![MySQL Databases](captures/Capture.PNG)

### 2. Démarrage de l'application Spring Boot
![Démarrage Maven](captures/Capture1.PNG)

### 3. Interface Swagger UI - Page d'accueil
![Swagger UI](captures/Capture2.PNG)

### 4. Endpoint POST /api/auth/register
![Register Endpoint](captures/Capture3.PNG)

### 5. Réponse de la création de compte
![Register Response](captures/Capture4.PNG)

### 6. Endpoint POST /api/auth/login
![Login Endpoint](captures/Capture6.PNG)

### 7. Fenêtre d'autorisation Bearer Token
![Authorize Modal](captures/Capture7.PNG)

### 8. Endpoint POST /api/produits - Création de produit
![Create Product Endpoint](captures/Capture8.PNG)

### 9. Réponse de la création de produit
![Create Product Response](captures/Capture9.PNG)

### 10. Endpoint GET /api/produits - Liste des produits
![Get Products](captures/Capture10.PNG)

### 11. Base de données MySQL - Tables et données
![MySQL Tables](captures/Capture11.PNG)



---

## 🏗️ Architecture

### Structure du projet

```
ecommerce-microservice/
│
├── src/main/java/com/groupeisi/company/achatenlignems/
│   ├── config/              # Configuration (Security, Logging, etc.)
│   ├── controller/          # Contrôleurs REST
│   ├── dto/                 # Data Transfer Objects
│   ├── entities/            # Entités JPA (User, Product, Achat, Vente)
│   ├── exception/           # Gestion centralisée des exceptions
│   ├── mapper/              # Conversion entité ↔ DTO
│   ├── repository/          # Repositories Spring Data JPA
│   ├── security/            # Filtres JWT et configuration sécurité
│   └── service/             # Logique métier
│
├── src/main/resources/
│   ├── application.yml      # Configuration principale
│   └── log4j2.xml          # Configuration des logs
│
├── captures/                # Captures d'écran du projet
├── pom.xml                  # Dépendances Maven
└── README.md               # Documentation
```

### Modèle de données

```
User (UserAccount)
├── id (Long)
├── email (String)
├── password (String, hashé)
└── role (Enum: USER, ADMIN)

Product (Produits)
├── id (Long)
├── name (String)
├── ref (String, unique)
├── stock (Double)
└── userId (Long)

Achat
├── id (Long)
├── productId (Long)
├── userId (Long)
├── quantity (Double)
└── date (DateTime)

Vente
├── id (Long)
├── productId (Long)
├── userId (Long)
├── quantity (Double)
└── date (DateTime)
```

---

## 🔒 Sécurité

### JWT (JSON Web Token)

- **Génération** : Lors de la connexion réussie
- **Durée de vie** : 24 heures
- **Algorithme** : HS512 (HMAC avec SHA-512)
- **Validation** : À chaque requête via JwtAuthenticationFilter

### Protection des endpoints

- Tous les endpoints (sauf `/api/auth/**`) nécessitent un token JWT valide
- Les mots de passe sont hashés avec **BCrypt**
- Headers de sécurité configurés (CORS, XSS, etc.)

---

## 🔗 Liens utiles

| Ressource | URL |
|-----------|-----|
| Application | http://localhost:8080 |
| Swagger UI | http://localhost:8080/swagger-ui/index.html |
| API Docs (JSON) | http://localhost:8080/api-docs |

---

## 🧪 Tests

### Tester avec cURL

```bash
# Register
curl -X POST http://localhost:8080/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"test123","role":"USER"}'

# Login
curl -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"test123"}'

# Create Product (avec token)
curl -X POST http://localhost:8080/api/produits \
  -H "Authorization: Bearer YOUR_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{"name":"Product Test","ref":"PROD-001","stock":100,"userId":1}'
```

---

## 👤 Auteur

**Bassine Diallo**  
Étudiant M2GL — ISI  
📧 Email : bassinediallo20@gmail.com  
🔗 GitHub : [github.com/bassinediallo](https://github.com/bassinediallo)



