# DevStore

Boutique en ligne en microservices, écrite en C# avec ASP.NET 9. Copie d'étude du projet de référence de [desenvolvedor.io](https://desenvolvedor.io/).

## Architecture

| Service | Rôle |
| --- | --- |
| `DevStore.WebApp.MVC` | Site web |
| `DevStore.Bff.Checkout` | Passerelle entre le site et les services d'achat |
| `Identity`, `Catalog`, `Customers`, `ShoppingCart`, `Orders`, `Billing` | Un service par domaine |
| `DevStore.WebApp.Status` | État des services |

Les services communiquent en HTTP, en gRPC et par RabbitMQ. Les données sont dans SQL Server et les journaux dans Seq.

## Lancement

Il faut Docker. Pour construire et lancer le code de ce dépôt :

```bash
cd docker
docker compose -f docker-compose-local.yml up --build
```

`docker-compose.yml` télécharge les images publiées par l'auteur d'origine : il ne lance pas le code de ce dépôt.

Pour compiler sans Docker, avec le SDK .NET 9 : `dotnet build DevStore.slnx`.

## Configuration

Les mots de passe des fichiers `Development`, `Docker` et `Test` sont des valeurs de démonstration publiques, réservées à un usage local. Les fichiers `Production` n'en contiennent pas : il faut les fournir par variables d'environnement.

| Variable | Rôle |
| --- | --- |
| `CUSTOMCONNSTR_DefaultConnection` | Base de données du service |
| `MessageQueueConnection__MessageBus` | RabbitMQ |
| `BillingConfig__DefaultApiKey`, `BillingConfig__DefaultEncryptionKey` | Service de paiement |

## Modifications par rapport à l'original

- clé privée et certificat TLS inutilisés supprimés
- secrets retirés des fichiers `Production`
- certificats non vérifiés acceptés en développement seulement
- la CI compile et teste, sans publier d'images Docker

## Reste à faire

.NET 9 n'est plus maintenu depuis le 10 novembre 2026 : passer à .NET 10.

## Crédits

Projet d'origine : DevStore, © 2021 desenvolvedor.io, licence MIT (voir `LICENSE`). Présentation d'origine : `docs/README-original.md`.
