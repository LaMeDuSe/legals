# Conditions Particulières : Service de Messagerie (Mailbox)

**LaMeDuSe SAS**

*Annexe aux Conditions Générales de Vente : Services d'Hébergement LaMeDuSe Cloud*

*Dernière mise à jour : 7 décembre 2026*

---

## Préambule

Les présentes Conditions Particulières (ci-après les « **CP** ») complètent et précisent les Conditions Générales de Vente Services d'Hébergement de LaMeDuSe SAS (ci-après les « **CGV** ») pour ce qui concerne spécifiquement le service de **messagerie électronique hébergée** (ci-après le « **Service** »).

Conformément à l'article 37.3 des CGV, en cas de contradiction entre les documents contractuels, l'ordre de priorité suivant s'applique : (i) le Devis ou Bon de Commande, (ii) les présentes CP, (iii) les CGV, (iv) les autres annexes. Pour tout point non traité par les présentes CP, les dispositions des CGV s'appliquent pleinement.

Lorsque le Service est fourni au sein du service Workspace, les Conditions Particulières Service Workspace s'appliquent en complément des présentes CP.

---

## Article 1 : Objet

Les présentes CP ont pour objet de définir les conditions spécifiques applicables à la fourniture par LaMeDuSe d'un service de messagerie électronique hébergée, permettant au Client de disposer de boîtes aux lettres rattachées à un ou plusieurs noms de domaine, accessibles par webmail et par les protocoles standard de messagerie, dans les conditions décrites au Devis.

---

## Article 2 : Définitions spécifiques

- **Boîte aux lettres** : compte de messagerie nominatif ou fonctionnel, identifié par une adresse électronique, disposant d'un espace de stockage propre et d'identifiants d'accès.
- **Utilisateur** : personne physique autorisée par le Client à utiliser une Boîte aux lettres.
- **Domaine de messagerie** : nom de domaine dont le Client est titulaire ou dont il a la jouissance, rattaché au Service pour la réception et l'envoi des courriers électroniques.
- **Alias** : adresse électronique supplémentaire redirigeant les messages vers une Boîte aux lettres existante, sans espace de stockage propre.
- **Webmail** : interface web permettant aux Utilisateurs de consulter et d'envoyer leurs courriers électroniques depuis un navigateur.
- **Protocoles standard** : protocoles de messagerie usuels mis à disposition par LaMeDuSe (notamment IMAP et SMTP authentifié, en connexion chiffrée), permettant l'usage de clients de messagerie tiers.
- **Réplication inter-sites** : copie synchrone et continue des données de messagerie entre plusieurs sites d'hébergement distincts, telle que décrite à l'article 7.
- **Sauvegarde** : copie des données de messagerie réalisée à intervalle régulier et conservée de manière indépendante des données de production, telle que décrite à l'article 7.
- **RPO (Recovery Point Objective)** : perte de données maximale, exprimée en durée, admise en cas de sinistre affectant un site d'hébergement.

---

## Article 3 : Description du Service et localisation

3.1. Le Service comprend, selon l'offre souscrite au Devis, un nombre déterminé de Boîtes aux lettres, d'Alias et de Domaines de messagerie, l'accès par Webmail et par Protocoles standard, un filtrage antispam et antivirus des messages entrants et sortants, la Réplication inter-sites et la Sauvegarde décrites à l'article 7.

3.2. LaMeDuSe assure l'exploitation, la maintenance, la mise à jour et la sécurisation de la plateforme de messagerie. Le Client demeure responsable de l'usage des Boîtes aux lettres par ses Utilisateurs et du contenu des messages émis et reçus.

3.3. Par dérogation à l'article 4.1 des CGV, les Données du Service sont hébergées exclusivement en **France**, dans les Datacenters exploités par LaMeDuSe ou pour son compte à **Paris, Montpellier, Lyon et Nantes**. La répartition entre ces sites est déterminée par LaMeDuSe en fonction des impératifs d'exploitation et de réplication, sans que les Données ne quittent le territoire français.

---

## Article 4 : Commande, mise à disposition et configuration du domaine

4.1. Toute commande fait l'objet d'un Devis précisant le nombre de Boîtes aux lettres, les Domaines de messagerie concernés, la gamme de service applicable au sens de l'article 8, les éventuelles options et le tarif applicable, exprimé par Boîte aux lettres et par mois sauf stipulation contraire.

4.2. Le Service étant provisionné de manière automatisée, sa mise à disposition intervient en principe dans un délai court à compter de la validation du Devis et de la réception du premier paiement. LaMeDuSe communique au Client, par un canal sécurisé, les accès à l'interface d'administration et les paramètres de configuration.

4.3. Le Client est seul responsable de la configuration des enregistrements DNS de ses Domaines de messagerie (notamment MX, SPF, DKIM et DMARC) conformément aux paramètres communiqués par LaMeDuSe, sauf lorsque la gestion du nom de domaine est confiée à LaMeDuSe dans les conditions de l'article 21 des CGV. LaMeDuSe ne saurait être tenue responsable d'un défaut de réception ou de délivrabilité résultant d'une configuration DNS incomplète ou erronée.

4.4. La reprise de l'historique de messagerie depuis un fournisseur antérieur (migration) ne fait pas partie du Service de base. Elle peut faire l'objet d'une prestation distincte précisée au Devis.

---

## Article 5 : Quotas et limites d'envoi

5.1. Sauf stipulation contraire au Devis, chaque Boîte aux lettres bénéficie des limites suivantes :
   - espace de stockage de **1 To** par Boîte aux lettres ;
   - taille maximale de **25 Mo** par message sortant, pièces jointes comprises ;
   - envoi de **500 messages par heure** et par Boîte aux lettres au maximum.

5.2. Lorsque le quota de stockage d'une Boîte aux lettres est atteint, la réception de nouveaux messages pour cette Boîte aux lettres peut être refusée jusqu'à libération d'espace par l'Utilisateur. LaMeDuSe ne saurait être tenue responsable des messages ainsi refusés.

5.3. Les messages excédant la limite d'envoi horaire sont temporairement retenus ou refusés par la plateforme. Ces limites visent à préserver la réputation des adresses IP d'envoi et la délivrabilité de l'ensemble des Clients ; elles ne peuvent être levées que sur stipulation expresse au Devis.

5.4. Le Service est destiné à la messagerie interpersonnelle et professionnelle courante. L'envoi de campagnes d'emailing en nombre, de lettres d'information ou de messages transactionnels à fort volume n'est pas couvert par le Service et doit faire l'objet d'une offre dédiée. Tout usage de cette nature constitue un usage non conforme au sens de l'article 3 de l'AUP.

---

## Article 6 : Filtrage antispam et antivirus

6.1. LaMeDuSe met en œuvre des dispositifs automatisés de filtrage des messages entrants et sortants destinés à détecter les courriers non sollicités, les tentatives d'hameçonnage et les contenus malveillants. Ces dispositifs peuvent conduire au marquage, à la mise en quarantaine ou au rejet de certains messages.

6.2. Ce filtrage relève d'une obligation de moyens. LaMeDuSe ne garantit ni l'interception de la totalité des messages indésirables ou malveillants, ni l'absence de faux positifs. Le Client et ses Utilisateurs conservent la faculté de consulter leur quarantaine et d'ajuster, dans les limites proposées par l'interface, les règles de filtrage qui leur sont propres.

6.3. Le traitement automatisé des messages aux seules fins de filtrage, de sécurité et d'acheminement ne constitue pas une prise de connaissance de leur contenu par LaMeDuSe au sens de l'article 9.

---

## Article 7 : Réplication inter-sites et sauvegardes

7.1. **Réplication inter-sites** : les données de messagerie (messages, dossiers, paramètres des Boîtes aux lettres) sont répliquées de manière **synchrone** sur au moins deux sites d'hébergement distincts parmi ceux visés à l'article 3.3. Toute écriture n'est confirmée qu'après sa prise en compte sur chacun des sites concernés, ce qui correspond à un **RPO nul** en cas de sinistre affectant l'un des sites. La Réplication inter-sites est incluse dans le Service de base.

7.2. En cas d'indisponibilité d'un site, LaMeDuSe procède à la bascule du Service sur un site répliqué, dans les conditions de continuité d'activité prévues à l'article 17 des CGV. La durée de bascule est, le cas échéant, comptabilisée comme indisponibilité dans les conditions de l'article 8.

7.3. **Sauvegardes** : en complément de la Réplication inter-sites, LaMeDuSe réalise une **Sauvegarde quotidienne** des données de messagerie, conservée pendant **trente (30) jours** glissants. La Sauvegarde est incluse dans le Service de base.

7.4. La Réplication inter-sites reproduit à l'identique sur l'ensemble des sites toute suppression ou altération réalisée par un Utilisateur ; elle ne protège donc pas contre les erreurs de manipulation ou les actions malveillantes. Seule la Sauvegarde permet la restauration de données supprimées ou altérées, dans la limite de sa période de rétention.

7.5. La restauration de tout ou partie d'une Boîte aux lettres à partir d'une Sauvegarde est réalisée sur demande du Client formulée par ticket. Les données ne peuvent être restaurées que dans l'état où elles se trouvaient lors d'une Sauvegarde quotidienne encore conservée. Les éventuelles conditions tarifaires de restauration sont précisées au Devis.

---

## Article 8 : Niveau de service (SLA)

8.1. LaMeDuSe garantit pour le Service un taux de disponibilité mensuel qui dépend de la **gamme de service** souscrite et précisée au Devis : **99,9 %** pour la gamme Essentiel, **99,95 %** pour la gamme Avancé, **99,99 %** pour la gamme Critique, mesuré sur une base mensuelle glissante, dans les conditions et exclusions prévues à l'article 12 des CGV et à l'annexe SLA. À défaut d'indication de gamme au Devis, la gamme **Essentiel (99,9 %)** s'applique.

8.2. Le Service est considéré comme indisponible lorsque, du fait de LaMeDuSe, les Utilisateurs ne peuvent ni recevoir de messages sur la plateforme, ni accéder à leurs Boîtes aux lettres par le Webmail et par les Protocoles standard, ni envoyer de messages depuis celle-ci.

8.3. Ce SLA ne couvre pas :
   - la délivrabilité des messages chez les destinataires tiers, qui dépend des politiques de filtrage de leurs propres fournisseurs ;
   - l'inscription des adresses d'envoi sur des listes de blocage résultant de l'usage fait du Service par le Client ou ses Utilisateurs ;
   - les dysfonctionnements résultant de la configuration DNS des Domaines de messagerie à la charge du Client, des clients de messagerie tiers ou du réseau d'accès du Client ;
   - la suspension d'une Boîte aux lettres prononcée conformément à l'article 11.

---

## Article 9 : Confidentialité des correspondances et sécurité

9.1. LaMeDuSe respecte le secret des correspondances émises et reçues par les Utilisateurs. Elle ne prend pas connaissance du contenu des messages, sauf demande expresse du Client pour les besoins du support, réquisition d'une autorité judiciaire ou administrative habilitée, ou nécessité technique ponctuelle strictement limitée à la résolution d'un incident.

9.2. Les échanges entre les Utilisateurs et la plateforme sont chiffrés en transit. LaMeDuSe peut imposer des exigences minimales de sécurité des accès (complexité des mots de passe, authentification à plusieurs facteurs, désactivation de protocoles obsolètes) et en informe le Client.

9.3. Le traitement des données à caractère personnel contenues dans les messages est réalisé par LaMeDuSe en qualité de sous-traitant, dans les conditions de l'article 24 des CGV et, le cas échéant, du DPA.

---

## Article 10 : Responsabilités du Client

10.1. Le Client est seul responsable :
   - de la création, de la gestion et de la suppression des Boîtes aux lettres et Alias, ainsi que des droits attribués à ses Utilisateurs ;
   - de la confidentialité des identifiants de ses Utilisateurs, conformément à l'article 6.3 des CGV, et de toute utilisation qui en est faite ;
   - du contenu des messages émis depuis le Service et de leur conformité à la réglementation applicable, notamment en matière de prospection électronique, ainsi qu'à l'AUP ;
   - de l'information de ses Utilisateurs sur les règles d'usage du Service et sur les éventuels dispositifs de contrôle qu'il met en œuvre en qualité d'employeur ;
   - de la conservation, au-delà de la période de rétention des Sauvegardes prévue à l'article 7.3, des messages qu'il est tenu d'archiver au titre de ses obligations légales ou réglementaires.

10.2. Le Client informe LaMeDuSe sans délai de toute compromission avérée ou suspectée d'une Boîte aux lettres.

---

## Article 11 : Suspension

11.1. En cas de manquement du Client à ses obligations (impayé, usage abusif, envoi de courriers non sollicités, signalement d'abus non traité), LaMeDuSe applique les modalités de suspension prévues aux articles 14.4 et 18 des CGV et à l'AUP.

11.2. Par exception, lorsqu'une Boîte aux lettres présente les signes d'une compromission (envoi massif ou anormal de messages, connexions suspectes) ou d'un usage contraire à l'article 2.1 de l'AUP, LaMeDuSe peut suspendre sans préavis l'envoi de messages depuis cette Boîte aux lettres ou l'accès à celle-ci, afin de préserver la sécurité et la réputation de la plateforme. LaMeDuSe en informe le Client dans les meilleurs délais. La suspension est levée après sécurisation de la Boîte aux lettres par le Client (notamment renouvellement des identifiants).

---

## Article 12 : Durée et résiliation

12.1. Sauf stipulation contraire au Devis, le Service est souscrit avec facturation mensuelle et reconduit tacitement dans les conditions de l'article 8.2 des CGV.

12.2. La résiliation du Service par le Client s'effectue avec un préavis de **trente (30) jours calendaires** avant la fin de la période de facturation en cours, sauf disposition contraire au Devis.

12.3. Le Client peut réduire le nombre de Boîtes aux lettres souscrites. La réduction prend effet à compter de la période de facturation suivant la demande, sous réserve de toute période d'engagement minimal prévue au Devis.

---

## Article 13 : Sort des données en fin de contrat

13.1. Par dérogation à l'article 9.2 des CGV, LaMeDuSe conserve les données de messagerie du Client pendant une durée de **quinze (15) jours calendaires** à compter de la date d'effet de la résiliation ou de l'expiration du Service. Pendant cette période, les Boîtes aux lettres demeurent accessibles en lecture aux fins d'export.

13.2. Le Client peut réaliser gratuitement l'export de ses données par ses propres moyens, au moyen des Protocoles standard (notamment IMAP) ou des fonctions d'export proposées par l'interface. Toute assistance de LaMeDuSe à l'export constitue une prestation de restitution assistée facturée dans les conditions de l'article 9.4 des CGV.

13.3. À l'issue de ce délai de quinze (15) jours, les données de production et les copies répliquées sont supprimées de manière définitive. Les Sauvegardes sont supprimées au fil de leur rotation, au plus tard à l'expiration de la période de rétention prévue à l'article 7.3, sans pouvoir être utilisées pour une restauration au profit du Client. LaMeDuSe ne pourra être tenue responsable de la perte de données non exportées dans le délai imparti.

13.4. LaMeDuSe n'assure pas la redirection des messages adressés aux Domaines de messagerie du Client après la suppression des Boîtes aux lettres. Il appartient au Client de modifier en temps utile les enregistrements DNS de ses Domaines de messagerie vers son nouveau fournisseur.

---

## Article 14 : Obligation légale d'identification (LCEN)

Conformément au V de l'article 6 de la loi n° 2004-575 du 21 juin 2004 pour la confiance dans l'économie numérique (LCEN), dans sa rédaction issue de la loi n° 2024-449 du 21 mai 2024, et à l'article L. 34-1 du Code des postes et des communications électroniques, LaMeDuSe, en sa qualité de fournisseur de services d'hébergement, détient et conserve les données de nature à permettre l'identification des contributeurs aux contenus, dans les conditions de l'article 19 des CGV. Le Client s'engage à fournir des informations d'identification exactes et à jour, conformément à l'article 6 des CGV.

---

## Article 15 : Articulation avec les CGV

Pour tout point non expressément traité par les présentes CP (facturation, responsabilité, données personnelles, force majeure, résiliation pour manquement, droit applicable, juridiction compétente), les dispositions des CGV Hébergement LaMeDuSe s'appliquent pleinement et sans réserve.

---

*Document établi par LaMeDuSe SAS : SIREN 915 248 579 : 231 rue Saint-Honoré, 75001 Paris.*

*Dernière mise à jour : 7 décembre 2026*
