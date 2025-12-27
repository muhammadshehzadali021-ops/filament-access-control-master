
# Filament Access Control

A Laravel Filament access control package that adds robust **roles and permissions management** to your Filament admin panel, helping control resource access and authorizations with ease.

## 🚀 Features

- Role-based access control (RBAC) for Filament
- Manage users, roles, and permissions
- Secure access to resources, pages, and widgets
- Built on Spatie Laravel Permission
- Easy integration with Filament admin UI

## 🛠️ Tech Stack

- PHP (Laravel)
- Filament Admin Panel
- Spatie Laravel Permission
- Livewire & Blade

## 📦 Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/muhammadshehzadali021-ops/filament-access-control-master.git
````

2. Navigate to the project:

   ```bash
   cd filament-access-control-master
   ```
3. Install PHP dependencies:

   ```bash
   composer install
   ```
4. Copy environment file:

   ```bash
   cp .env.example .env
   ```
5. Generate app key:

   ```bash
   php artisan key:generate
   ```
6. Add database credentials to `.env`
7. Run migrations:

   ```bash
   php artisan migrate
   ```

## ⚙️ Configuration

Make sure Spatie Permissions is installed:

```bash
composer require spatie/laravel-permission

```

## 🛡️ Usage

* Visit your Filament admin panel:

  ```
  http://localhost:8000/admin
  ```
* Use the Access Control section to define roles and permissions.
* Assign roles to users and control access for Filament resources.

## 📂 Project Structure

```
app/
├── Filament/
│   ├── Resources/
│   ├── Pages/
│   └── AccessControl/
├── Models/
```

## 🤝 Contributing

Contributions are welcome!
Feel free to open issues or submit pull requests to improve this package.

## 📄 License

This project is licensed under the **MIT License**.

```

::contentReference[oaicite:0]{index=0}
```
