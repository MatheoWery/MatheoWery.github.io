# Fiches de veille — format de veille.json

Chaque fiche est un objet dans le tableau de `veille.json` :

```json
{
  "titre": "Titre de l'article",
  "lien": "https://...",
  "source": "CERT-FR",
  "date_consultation": "AAAA-MM-JJ",
  "date_publication": "AAAA-MM-JJ",
  "resume": "Bref résumé de l'article.",
  "pertinence": "Pertinence / impact dans ma vie professionnelle.",
  "lien_projets": "Lien avec le sujet de veille (sécurité de l'Active Directory) et mes projets.",
  "tags": ["Active Directory", "Vulnérabilité"]
}
```

Les fiches s'affichent automatiquement dans la section Veille de `index.html`, la plus récente en premier.
