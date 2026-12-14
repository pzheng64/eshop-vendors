# eshop-vendors

Composer `vendor/` snapshot for the [pzheng64/eshop](https://github.com/pzheng64/eshop) Laravel application.

## Contents

GitHub **Releases** attach a zip of the full `vendor/` tree produced from `composer.lock` on the eshop `main` branch. Extract it into your eshop project root so paths line up with the application:

```text
eshop/
  vendor/          <-- contents of the release archive
  composer.json
  ...
```

Example (Linux / Fedora):

```bash
cd /path/to/eshop
unzip -q eshop-vendor.zip
# or, if the zip contains a top-level vendor/ folder:
unzip -q eshop-vendor.zip -d .
```

## Requirements

- PHP **^7.2.5|^8.0** per eshop `composer.json` (Composer accepts **8.2.x**; Laravel 6 may need extra care on PHP 8.2+).
- Extensions expected by Laravel 6: `json`, `mbstring`, `openssl`, `tokenizer`, `xml`, `ctype`, `fileinfo`, PDO (e.g. `pdo_mysql`).

## Regenerating

On a machine with PHP and Composer:

```bash
git clone https://github.com/pzheng64/eshop.git
cd eshop
composer install --no-interaction --optimize-autoloader
```

This repository is only for distributing a pre-built `vendor/` tree when you cannot run Composer against Packagist/GitHub.

## Provenance

| Field | Value |
| --- | --- |
| eshop commit | `d6fe267` (Initial commit of eshop Laravel storefront and admin.) |
| Laravel | 6.x (`laravel/framework` from lock file) |
| Archive layout | `vendor/` at archive root |