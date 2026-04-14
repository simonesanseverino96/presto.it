# Presto.it 🛍️

> Il portale numero uno per vendere e comprare articoli di ogni tipo.

![Laravel](https://img.shields.io/badge/Laravel-13-FF2D20?style=flat&logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-8.4-777BB4?style=flat&logo=php&logoColor=white)
![Livewire](https://img.shields.io/badge/Livewire-3-4E56A6?style=flat&logo=livewire&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-7952B3?style=flat&logo=bootstrap&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8-4479A1?style=flat&logo=mysql&logoColor=white)

---

## 📌 Descrizione

**Presto.it** è una piattaforma e-commerce internazionale per il mercato second-hand, sviluppata come progetto finale del corso Hackademy Full Stack Web Developer di Aulab (2026).

Permette agli utenti di pubblicare e acquistare annunci di articoli usati, con un sistema di moderazione basato su revisori umani supportati dall'intelligenza artificiale di **Google Cloud Vision API**.

---

## ✨ Funzionalità principali

- 🔐 **Autenticazione** — Registrazione, login e gestione profilo utente
- 📦 **Pubblicazione annunci** — Caricamento foto, titolo, prezzo e categoria
- 🤖 **Moderazione AI** — Google Vision oscura volti, rileva contenuti espliciti e genera etichette automatiche
- 👥 **Sistema revisori** — Ruolo dedicato con pannello di approvazione/rifiuto degli annunci
- 🛒 **Carrello e checkout** — Integrazione con Stripe in modalità test
- 📧 **Email transazionali** — Conferme ordine e notifiche via Mailtrap
- 🌍 **Piattaforma internazionale** — Supporto per il mercato second-hand globale

---

## 🛠️ Stack tecnologico

| Area | Tecnologie |
|---|---|
| **Backend** | PHP 8.4, Laravel 13, MySQL |
| **Frontend** | Blade, Livewire 3, Bootstrap 5.3, Vite |
| **Pagamenti** | Stripe Checkout (test mode) |
| **AI & Vision** | Google Cloud Vision API (Face Detection, Label Detection, Safe Search) |
| **Email** | Mailtrap, Laravel Mailable |
| **Storage** | Laravel Storage, Spatie Image, GD Library |
| **Versionamento** | Git, GitHub, metodologia Agile |

---

## 🚀 Installazione locale

```bash
# 1. Clona il repository
git clone https://github.com/simonesanseverino96/presto.it.git
cd presto.it

# 2. Installa le dipendenze PHP
composer install

# 3. Installa le dipendenze JS
npm install

# 4. Copia il file di configurazione
cp .env.example .env

# 5. Genera la chiave applicativa
php artisan key:generate

# 6. Configura il database nel file .env
# DB_DATABASE=presto
# DB_USERNAME=root
# DB_PASSWORD=

# 7. Esegui le migrazioni e i seed
php artisan migrate --seed

# 8. Compila gli asset
npm run dev

# 9. Avvia il server
php artisan serve
```

> ⚠️ Per le funzionalità di pagamento e AI è necessario configurare le chiavi API di **Stripe** e **Google Cloud Vision** nel file `.env`.

---

## 🔑 Variabili d'ambiente principali

```env
STRIPE_KEY=your_stripe_public_key
STRIPE_SECRET=your_stripe_secret_key

GOOGLE_CLOUD_VISION_KEY=your_google_vision_key

MAIL_MAILER=smtp
MAIL_HOST=sandbox.smtp.mailtrap.io
```

---

## 👤 Autore

**Simone Sanseverino**
Full Stack Web Developer

[![LinkedIn](https://img.shields.io/badge/LinkedIn-simone--sanseverino-0077B5?style=flat&logo=linkedin)](https://www.linkedin.com/in/simone-sanseverino)
[![GitHub](https://img.shields.io/badge/GitHub-simonesanseverino96-181717?style=flat&logo=github)](https://github.com/simonesanseverino96)
[![Portfolio](https://img.shields.io/badge/Portfolio-simonesanseverino96.github.io-B5622E?style=flat)](https://simonesanseverino96.github.io)

---

## 📄 Licenza

Questo progetto è stato sviluppato a scopo didattico nell'ambito del corso Hackademy di [Aulab](https://aulab.it).


----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
---

# Presto.it 🛍️

> The number one portal to buy and sell items of all kinds.

![Laravel](https://img.shields.io/badge/Laravel-13-FF2D20?style=flat&logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-8.4-777BB4?style=flat&logo=php&logoColor=white)
![Livewire](https://img.shields.io/badge/Livewire-3-4E56A6?style=flat&logo=livewire&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-7952B3?style=flat&logo=bootstrap&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8-4479A1?style=flat&logo=mysql&logoColor=white)

---

## 📌 About

**Presto.it** is an international e-commerce platform for the second-hand market, developed as the final project of the Hackademy Full Stack Web Developer course at Aulab (2026).

It allows users to publish and purchase listings for used items, with a moderation system based on human reviewers supported by **Google Cloud Vision API** artificial intelligence.

---

## ✨ Key Features

- 🔐 **Authentication** — User registration, login and profile management
- 📦 **Listing publication** — Upload photos, title, price and category
- 🤖 **AI Moderation** — Google Vision blurs faces, detects explicit content and auto-generates labels
- 👥 **Reviewer system** — Dedicated role with approval/rejection panel for listings
- 🛒 **Cart and checkout** — Stripe integration in test mode
- 📧 **Transactional emails** — Order confirmations and notifications via Mailtrap
- 🌍 **International platform** — Support for the global second-hand market

---

## 🛠️ Tech Stack

| Area | Technologies |
|---|---|
| **Backend** | PHP 8.4, Laravel 13, MySQL |
| **Frontend** | Blade, Livewire 3, Bootstrap 5.3, Vite |
| **Payments** | Stripe Checkout (test mode) |
| **AI & Vision** | Google Cloud Vision API (Face Detection, Label Detection, Safe Search) |
| **Email** | Mailtrap, Laravel Mailable |
| **Storage** | Laravel Storage, Spatie Image, GD Library |
| **Version Control** | Git, GitHub, Agile methodology |

---

## 🚀 Local Setup

```bash
# 1. Clone the repository
git clone https://github.com/simonesanseverino96/presto.it.git
cd presto.it

# 2. Install PHP dependencies
composer install

# 3. Install JS dependencies
npm install

# 4. Copy the environment file
cp .env.example .env

# 5. Generate the application key
php artisan key:generate

# 6. Configure the database in .env
# DB_DATABASE=presto
# DB_USERNAME=root
# DB_PASSWORD=

# 7. Run migrations and seeders
php artisan migrate --seed

# 8. Compile assets
npm run dev

# 9. Start the development server
php artisan serve
```

> ⚠️ To use payment and AI features, you need to configure your **Stripe** and **Google Cloud Vision** API keys in the `.env` file.

---

## 🔑 Main Environment Variables

```env
STRIPE_KEY=your_stripe_public_key
STRIPE_SECRET=your_stripe_secret_key

GOOGLE_CLOUD_VISION_KEY=your_google_vision_key

MAIL_MAILER=smtp
MAIL_HOST=sandbox.smtp.mailtrap.io
```

---

## 👤 Author

**Simone Sanseverino**
Full Stack Web Developer

[![LinkedIn](https://img.shields.io/badge/LinkedIn-simone--sanseverino-0077B5?style=flat&logo=linkedin)](https://www.linkedin.com/in/simone-sanseverino)
[![GitHub](https://img.shields.io/badge/GitHub-simonesanseverino96-181717?style=flat&logo=github)](https://github.com/simonesanseverino96)
[![Portfolio](https://img.shields.io/badge/Portfolio-simonesanseverino96.github.io-B5622E?style=flat)](https://simonesanseverino96.github.io)

---

## 📄 License

This project was developed for educational purposes as part of the Hackademy course by [Aulab](https://aulab.it).
