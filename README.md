# BoutiqueDiayma2025 — TP .NET
**Université :** UCAD — École Supérieure Polytechnique (ESP)  
**Cours :** Enseignement .NET 2025/2026  
**Chargé de cours :** E. H. Ousmane Diallo  
**Étudiante :** Seynabou Thiandoum  

---

## 1. Lien du projet original
https://github.com/devehod/BoutiqueDiayma2025

---

## 2. Projets de la solution
La solution contient **1 seul projet** : **Diayma**  
- Namespace : `P2FixAnAppDotNetCode`  
- Structure : Components, Controllers, Models, Views, Resources  

---

## 3. Version SDK .NET
- Framework cible : `netcoreapp2.0` (.NET Core 2.0)  
- Package principal : `Microsoft.AspNetCore.All` Version 2.0.6  
- SDK installé : 2.1.202  

---

## 4. Installation du SDK
SDK téléchargé depuis :  
https://dotnet.microsoft.com/en-us/download/dotnet/2.0  
Version installée : `dotnet-sdk-2.1.202-win-x64.exe`

---

## 6. Bugs trouvés

### Bug 1 — Traduction espagnol manquante
- **Fichier :** `Startup.cs`  
- **Description :** L'espagnol n'est pas dans la liste 
  `supportedCultures`. Quand on sélectionne l'espagnol 
  dans le menu Langue, rien ne change.  
- **Correction :** Ajouter `new CultureInfo("es")` 
  dans la liste supportedCultures.

### Bug 2 — Total du panier incorrect
- **Fichier :** `Models/Cart.cs` — méthode `GetTotalValue()`  
- **Description :** Le calcul du total ignore la quantité 
  des produits.  
- **Code bugué :**  
  `return GetCartLineList().Sum(x => x.Product.Price);`  
- **Correction :**  
  `return GetCartLineList().Sum(x => x.Product.Price * x.Quantity);`

---

## 7. Points d'arrêt placés

| Fichier | Ligne | Méthode |
|---------|-------|---------|
| `Components/CartSummaryViewComponent.cs` | 12 | `CartSummaryViewComponent(ICart cart)` |
| `Controllers/ProductController.cs` | 15 | `ProductController(IProductService, ILanguageService)` |
| `Controllers/OrderController.cs` | 17 | `OrderController(IOrderService, ICart)` |
| `Controllers/CartController.cs` | 15 | `CartController(ICart, IProductService)` |
| `Startup.cs` | 20 | `Startup(IConfiguration)` |

---

## 8. Namespaces, Classes et Méthodes visités

Voici l'ordre de visite avant l'affichage des produits :

### Arrêt 1 — Startup
- **Namespace :** `P2FixAnAppDotNetCode`  
- **Classe :** `Startup`  
- **Méthode :** `Startup(IConfiguration configuration)`  
- **Ligne :** 20 — `Configuration = configuration;`  
- **Mode :** F10 Pas à pas principal  
- **Pourquoi :** On vérifie la configuration globale 
  de l'application sans entrer dans les détails de chaque service.

### Arrêt 2 — ProductController
- **Namespace :** `P2FixAnAppDotNetCode.Controllers`  
- **Classe :** `ProductController`  
- **Méthode :** `ProductController(IProductService productService, ILanguageService languageService)`  
- **Ligne :** 15 — `_productService = productService;`  
- **Mode :** F10 Pas à pas principal  
- **Pourquoi :** On vérifie l'injection des services 
  sans entrer dans leur implémentation.

### Arrêt 3 — CartSummaryViewComponent
- **Namespace :** `P2FixAnAppDotNetCode.Components`  
- **Classe :** `CartSummaryViewComponent`  
- **Méthode :** `CartSummaryViewComponent(ICart cart)`  
- **Ligne :** 12 — `_cart = cart as Cart;`  
- **Mode :** Shift+F11 Pas à pas sortant  
- **Pourquoi :** On vérifie juste l'initialisation 
  du composant panier et on en sort rapidement.

### Arrêt 4 — CartController
- **Namespace :** `P2FixAnAppDotNetCode.Controllers`  
- **Classe :** `CartController`  
- **Méthode :** `CartController(ICart pCart, IProductService productService)`  
- **Ligne :** 15 — `_cart = pCart;`  
- **Mode :** F10 Pas à pas principal  
- **Pourquoi :** On vérifie l'injection du panier 
  dans le contrôleur sans entrer dans les détails.

---

## 9. Déploiement
Application déployée sous forme d'exécutable Windows  
- **Mode :** Dépendant du framework  
- **Runtime :** win-x64  
- **Configuration :** Release  

---

## 10. Lien exécutable Windows
https://drive.google.com/file/d/1FHF8j706tbXIw5urJBqkij0pd3oOHfWA/view?usp=drive_link
