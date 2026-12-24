# Liste des Sous-traitants

**LaMeDuSe SAS**

*Complément à l'Accord de Traitement des Données (DPA) et aux Conditions Générales de Vente*

*Dernière mise à jour : 24 décembre 2026*

---

## Préambule

Le présent document recense les sous-traitants et prestataires tiers auxquels LaMeDuSe SAS (ci-après « **LaMeDuSe** ») a recours dans le cadre de son activité. Il constitue la liste visée à l'article 5.2 de l'Accord de Traitement des Données (DPA) et à l'article 30.2 des Conditions Générales de Vente Services d'Hébergement (ci-après les « **CGV** »), et complète l'article 5.2 de la Politique de Confidentialité.

Cette liste est communiquée au Client sur demande et tenue à jour par LaMeDuSe. Conformément à l'article 30.2 des CGV et à l'article 5.2 du DPA, LaMeDuSe informe le Client de tout changement envisagé (ajout ou remplacement d'un sous-traitant) avec un préavis raisonnable, le Client disposant d'un délai de quinze (15) jours pour notifier son opposition motivée dans les conditions de l'article 30.3 des CGV.

Deux catégories de tiers sont distinguées, correspondant à deux régimes distincts :

- les **sous-traitants ultérieurs** intervenant dans la fourniture des Services d'hébergement, pour lesquels LaMeDuSe agit en qualité de sous-traitant du Client au sens de l'article 28 du RGPD (section 1) ;
- les **sous-traitants de LaMeDuSe agissant en qualité de responsable de traitement**, intervenant dans la gestion interne de LaMeDuSe (relation commerciale, prospection, communication), au sens de l'article 5.2 de la Politique de Confidentialité (section 2).

Les infrastructures d'hébergement (datacenters, matériel serveur, alimentation, refroidissement, sécurité physique) sont exploitées en propre par LaMeDuSe et ne font l'objet d'aucune sous-traitance.

---

## Section 1 : Sous-traitants ultérieurs (fourniture des Services d'hébergement)

Ces tiers interviennent dans la chaîne technique de fourniture des Services et sont susceptibles de traiter, ou de voir transiter, des données à caractère personnel hébergées par le Client. Ils relèvent de l'article 28.4 du RGPD et du DPA.

### 1.1. Protection contre les attaques (anti-DDoS et proxy réseau)

| Élément | Description |
|---|---|
| **Sous-traitant** | Cloudflare, Inc. |
| **Rôle** | Protection contre les attaques par déni de service (DDoS), filtrage et proxy du trafic réseau |
| **Périmètre** | Sites internet de LaMeDuSe, console client, passerelle du produit Neomeduse et applications publiées par LaMeDuSe sous le domaine lameduse.eu |
| **Catégories de données concernées** | Données de connexion et de trafic transitant par les services du périmètre ci-dessus (adresses IP, en-têtes de requêtes, métadonnées réseau) |
| **Localisation du traitement** | Réseau mondial ; société établie aux États-Unis |
| **Mécanisme de transfert hors UE/EEE** | Clauses contractuelles types (CCT) et adhésion au Data Privacy Framework UE-États-Unis, dans les conditions du Chapitre V du RGPD |

Le recours à Cloudflare n'est pas imposé au Client pour ses propres Services d'hébergement : les serveurs du Client ne sont pas placés derrière Cloudflare, sauf choix du Client.

### 1.2. Transit IP et connectivité réseau (FTTO)

Ces prestataires assurent l'acheminement du trafic réseau (transit IP, fibre optique dédiée) entre les infrastructures de LaMeDuSe et l'internet public. En transit pur, ils acheminent les paquets sans être destinataires ni gestionnaires du contenu ; ils sont listés à titre de transparence.

| Prestataire | Rôle | Localisation |
|---|---|---|
| **Ovea** | Transit IP et connectivité | France |
| **Free (Iliad)** | Transit IP et connectivité | France |
| **Bouygues Telecom** | Transit IP et connectivité | France |
| **Céleste** (celeste.ch) | Transit IP et connectivité (FTTO) | Suisse |
| **Eurofiber** | Transit IP et connectivité (fibre optique) | France / Union européenne |

Le recours à un prestataire de connectivité établi en Suisse s'inscrit dans le cadre de la localisation Suisse proposée à l'article 4 des CGV, couverte par la décision d'adéquation de la Commission européenne reconnaissant à ce pays un niveau de protection adéquat au sens du RGPD.

---

## Section 2 : Sous-traitants de LaMeDuSe (responsable de traitement)

Ces tiers ne traitent pas les données que le Client héberge sur les Services. Ils traitent les données à caractère personnel dont LaMeDuSe est **responsable de traitement** (prospects, contacts, clients), dans le cadre de sa gestion commerciale, de sa prospection et de sa communication. Ils relèvent de l'article 5.2 de la Politique de Confidentialité.

### 2.1. Prospection commerciale et communication

| Prestataire | Rôle | Catégories de données | Localisation / Transfert |
|---|---|---|---|
| **Lemlist** | Plateforme d'envoi et de suivi de campagnes d'emailing (prospection B2B) | Coordonnées professionnelles de prospects et contacts (nom, prénom, fonction, société, email) | France |
| **Withallo** (Allô, The Mobile-First Company) | Système téléphonique VoIP avec assistance IA (routage, enregistrement et transcription d'appels, synchronisation CRM) | Données d'identification et de contact, enregistrements et transcriptions d'appels | À confirmer selon le contrat souscrit ; CCT le cas échéant pour tout transfert hors UE/EEE |
| **LinkedIn** (via outils d'automatisation) | Réseau social professionnel utilisé pour l'identification et la prise de contact avec des prospects | Données professionnelles publiques (profil, fonction, société) | États-Unis / Irlande (LinkedIn Ireland) ; CCT dans les conditions du Chapitre V du RGPD |

### 2.2. Enrichissement de données

| Prestataire | Rôle | Catégories de données | Localisation / Transfert |
|---|---|---|---|
| **Full Enrich** (FullEnrich) | Enrichissement de données de contact professionnelles (recherche et vérification d'emails et de numéros de téléphone à partir d'identifiants professionnels) | Données d'identification et de contact professionnelles de prospects | Union européenne ; CCT pour tout transfert hors EEE, conformément au DPA de FullEnrich (art. 28 RGPD) |

Le recours à des outils d'enrichissement et de collecte de données concernant des personnes n'ayant pas transmis directement leurs coordonnées à LaMeDuSe est encadré par l'obligation d'information prévue à l'article 14 du RGPD (données non collectées directement auprès de la personne concernée), dans les conditions et délais précisés par la Politique de Confidentialité de LaMeDuSe. La base légale de ces traitements de prospection B2B est l'intérêt légitime de LaMeDuSe, sous réserve du consentement lorsque celui-ci est requis, conformément à l'article 4 de la Politique de Confidentialité.

---

## Modalités de mise à jour et d'opposition

Conformément à l'article 30.2 des CGV et à l'article 5.2 du DPA, toute modification de la présente liste (ajout ou remplacement d'un sous-traitant ultérieur de la section 1) est notifiée au Client avec un préavis raisonnable. Le Client peut, dans un délai de quinze (15) jours à compter de cette information, notifier par écrit son opposition motivée dans les conditions de l'article 30.3 des CGV. À défaut d'opposition dans ce délai, le changement est réputé accepté.

Toute demande relative à la présente liste ou à l'exercice des droits en matière de protection des données peut être adressée à **data@lamedusegroup.com**.

---

*Document établi par LaMeDuSe SAS : SIREN 915 248 579 : 231 rue Saint-Honoré, 75001 Paris.*

*Dernière mise à jour : 24 décembre 2026*