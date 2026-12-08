# Feuille de route

Trajectoire du laboratoire jusqu'en octobre 2027. Chaque étape donne un dossier autonome et reproductible.

*Lab roadmap until October 2027. Each step produces a self-contained, reproducible folder.*

## 1. IA de confiance (mars à avril 2027)
- LLM open-weight de Mistral servi en local : écoute locale uniquement, authentification, hors ligne, modèle vérifié par empreinte.
- RAG local, puis attaque (injection, jailbreak, exfiltration), red team automatisée (Giskard, garak), modélisation MITRE ATLAS, défense et chaîne d'approvisionnement des modèles.
- Encadrement des agents (*harness engineering*) : permissions, isolation, journalisation, évaluation.

## 2. Cryptographie post-quantique (avril à juin 2027)
- ML-KEM implémenté d'après FIPS 203 et vérifié avec les vecteurs du NIST ; ML-DSA et SLH-DSA via liboqs.
- TLS 1.3 hybride, AC hybride ECDSA et ML-DSA, VPN IKEv2 avec ML-KEM, inventaire CBOM et agilité cryptographique.

## 3. Souveraineté et opérations (juillet à septembre 2027)
- LLM cloisonné sur infrastructure souveraine (Kubernetes durci, hors ligne).
- Supervision (Wazuh, CrowdSec), SBOM, signature et provenance SLSA.
- Analyse EBIOS RM et dossier d'homologation type.

## 4. Assistant spécialisé
Un modèle Mistral local spécialisé en cryptographie post-quantique et en sécurité des IA, accompagné d'agents (veille, supervision, recherche de failles). Son autonomie s'élargit par paliers mesurés, et toute modification passe par une revue humaine.

## Principes
- Open source et acteurs français ou européens d'abord.
- Moindre privilège, aucun secret dans les dépôts, commits signés.
- Outils offensifs uniquement en environnement isolé, contre des cibles autorisées.
