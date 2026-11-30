---
title: 'Appeler une API LLM (ex: Gemini)'
subgroup: Fondamentaux
type: syntax
---

## Instancier un client API
Syntaxe:
```
from google import genai
MODELE = "gemini-3.5-flash-lite"
client = genai.**Client**()
```
Résultat: Gemini Developer API, avec une clé (variable d'environnement GOOGLE_API_KEY). Sur Google Cloud : genai.Client(enterprise=True, project=…, location=…) avec les identifiants ADC — cf. [MemorIA GCP ▸ Appeler Gemini](https://tekio.org/memoria-gcp/appeler-gemini.html). Les noms de modèles changent vite : les garder dans une variable

## Générer du texte
Syntaxe:
```
response = client.models.**generate_content**(
    model=MODELE,
    contents=prompt,
)
response.text
```
Résultat: équivalent d'un .predict() — le modèle est choisi par son nom (string)

## Configurer la génération
Syntaxe:
```
config=genai.types.GenerateContentConfig(
    system_instruction=system_prompt,
    max_output_tokens=200,
    **temperature**=1.2,
)
```
Résultat: system_instruction = rôle/consignes globales ; temperature/max_output_tokens — cf. page Modélisation ▸ [Contrôler la génération](#dl-transformer-generation-params)
