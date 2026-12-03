# Meta Ad Library — URLs de veille par concurrent

Source de la liste : `brain/competitors.md`. Annonces **actives**, pays **FR**.

La recherche par mot-clé remonte parfois des homonymes : toujours vérifier la page annonceur
(nom exact + logo) avant de collecter. Une fois la page officielle identifiée, préférer l'URL
filtrée par page (`view_all_page_id=<ID>`) et la noter ici pour les runs suivants.

| Concurrent | URL de recherche | Page ID (à remplir au 1er run) |
|---|---|---|
| [Concurrent A] ⭐ | https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=FR&q=<nom>&search_type=keyword_unordered&media_type=all | |
| [Concurrent B] | https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=FR&q=<nom>&search_type=keyword_unordered&media_type=all | |

## Données à collecter par annonce

- ID de l'annonce (Library ID) si visible
- Date de début de diffusion (« Diffusion depuis le … ») → **longévité = proxy performance**
- Nombre de variantes (« X annonces utilisent ce contenu ») → scaling = signal fort
- Format : image / vidéo / carrousel
- Texte primaire (complet), titre, description, CTA
- Screenshot du rendu

## Hors Meta (référence)

Certains concurrents sont aussi actifs sur LinkedIn Ads (Ad Library LinkedIn :
https://www.linkedin.com/ad-library/search?companyIds=) — hors scope v1, à brancher si besoin.
