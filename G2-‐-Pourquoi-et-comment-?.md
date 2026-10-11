
Vibe Coding : Étude de cas en temps limité d'un processus complet

=================================================================

Début de l'expérience : 11 juillet 2026
Créé le : Lundi 3 août 2026

Les dates sont importantes car, même au cours de ce court projet , nous avons observé des évolutions très rapides des techniques en jeu.

Ce document n'a pas été rédigé par un expert — c'est même tout l'inverse. Il s'agit d'un rapport d'expérience sur une session de vibe coding pure.

Contexte
========

De nombreuses affirmations contradictoires circulent concernant la sécurité, la qualité du code et les risques entourant ce mode de production. Entre le marketing, l'auto-promotion et les articles entièrement rédigés par IA, il est assez difficile d'évaluer le potentiel réel et la portée des technologies utilisées.

La seule façon d'y voir clair et de se forger une opinion est de mettre la théorie en pratique. Ce document est le compte-rendu de cette expérience. Pour qu'elle soit rigoureuse, je devais n'avoir aucune connaissance préalable du langage de programmation ni du domaine d'application. De cette manière, je me suis assuré de ne pas être tenté d'écrire ni corriger une seule ligne de code, respectant ainsi la définition pure du vibe coding. Je me contente de transmettre l'intention et de décrire les comportements à observer dans un produit final.

Il s'agit de se placer dans une situation d'extreme faiblesse face à la machine. Pourquoi ? Parce que c'est ce qui se passe dans une moindre mesure lorsque vous les utilisées. Se mettre dans une situation de difficulté maximale pour apprendre.

Définition du Vibe Coding
=========================
Le terme a été introduit par Andrej Karpathy en février 2025. Il désigne la programmation par l'intention, exclusivement à travers des prompts. La personne qui transmet ses intentions via ces consignes ne comprend pas et n'intervient pas systématiquement dans le code produit par l'intelligence artificielle, se concentrant uniquement sur la cohérence du résultat. (Source : Wikipédia)

D'où je viens
=============
Cela compte, car cela fait partie des conditions de production. J'ai une expérience du code en tant que data scientist. J'ai travaillé du côté des éditeurs/prestataires, mais sur du prototypage et du conseil. Je ne suis en aucun cas un ingénieur logiciel ou un architecte. J'ai des connaissances dans le domaine, mais elles sont déclaratives : il me manque à la fois la largeur des connaissances et les réflexes forgés par l'expérience dans ces deux métiers.

Objectifs
=========
Obtenir un framework réutilisable (cœur du programme, interface utilisateur [UI]). Une fois l'architecture établie, elle doit pouvoir être adaptée à d'autres projets pour réduire les coûts. L'objectif est d'amortir l'investissement initial.

Le premier domaine  choisi : le son. Nous allons donc créer un laboratoire sonore.

Le produit final doit être en client léger afin de pouvoir être facilement porté vers un modèle web si nécessaire.

Il doit fonctionner sur un poste de travail standard équipé d'au moins 8 Go de RAM.

Choix du premier domaine
========================

Pourquoi le son ?

- Un domaine inconnu ;

- Comporte des éléments artistiques, permettant des choix audacieux ;
- Comporte des éléments scientifiques, ce qui le rend suffisamment complexe ;
- Quand on code à l'aveugle, pouvoir entendre un bug peut être utile ;

Et aussi parce que je sais que la première crêpe est toujours ratée, mais absolument nécessaire.

Ces caractéristiques en font un excellent candidat pour tester la robustesse du produit final et les limites de l'architecture :

- Qu'est-ce qui fonctionne ?
- Qu'est-ce qui ne fonctionne pas ?
- Pourquoi ?

Le marché
=========

En examinant les applications existantes et les demandes des utilisateurs sur les forums (cela aurait du faire l'objet d'une collecte automatisée, cela n'a pas été le cas) :

De nombreuses applications émergent dans ce domaine, principalement en ligne et payantes, s'appuyant sur des bibliothèques open-source (et donc fondamentalement gratuites) encapsulées dans des interfaces graphiques pouvant désormais être développées très rapidement.

Il existe bien sûr des applications historiques pour les effets standards (comme Audacity). On trouve également de nombreuses bibliothèques expérimentales (Magenta de Google), ou même des langages de programmation dédiés (SuperCollider).

L'alternative gratuite la plus proche est « Pure Data », bien qu'elle reste très technique et expérimentale.

En revanche, un outil open-source, gratuit et extensible permettant de combiner des flux de travail simples par copier/coller, de l'IA basique et des techniques expérimentales de génération sonore aléatoire, sans avoir à coder dans un langage spécifique au domaine, est beaucoup plus rare.

Pour être franc, après recherche, je n'ai rien trouvé qui répondait au besoin.

Choix de l'UI
=============

Le modèle de fonctionnement sera la programmation visuelle — plus précisément un système de diagramme basé sur des nœuds (boîtes et flèches).

Pourquoi ce choix ?
-------------------
Flexibilité adaptative : L'interface peut facilement être portée vers de nombreux autres domaines. Par exemple, les menus principaux sont : Entrées, Traitements, Sorties.

Séparation visuelle : Cela sépare nettement l'architecture sous-jacente des fonctionnalités individuelles. Comme les fonctionnalités apparaissent sous forme de blocs visibles, cela met en évidence ce qui devient critique dans cette méthodologie de codage : les spécifications fonctionnelles et les tests de recette. C'est également important pour le contrôle des coûts : pas besoin de LLM haut de gamme pour coder les briques individuelles — ils ne sont utilisés que pour l'architecture centrale.

Favorise la créativité : Tous les blocs sont visibles et peuvent communiquer entre eux. En d'autres termes, on peut créer des connexions inattendues (non seulement en tant qu'utilisateur humain, mais aussi en tant qu'IA).

Attrait visuel et pédagogique.

Note : les fonctionnalités sont encapsulées non seulement dans le code, mais aussi visuellement pour l'utilisateur. Les composants sont développés un par un, permettant une validation fonctionnelle progressive, composant par composant. Cela améliore la clarté, la dynamique et la compréhension globale. Les fonctions doivent décomposer le problème initial en briques élémentaires simples. L'état d'esprit de celui qui rédigera les prompts s'aligne naturellement sur une bonne pratique de gestion.

Architecture et langage de programmation
========================================
C'était la partie la plus délicate, nécessitant des recoupements entre différents LLM et des arbitrages soigneux.

Stack sélectionné : TypeScript et Node.js.

Spécification technique du Framework
Spécification technique dérivée du projet Attic (un éditeur audio basé sur des nœuds), conçue pour être réutilisable dans d'autres domaines (traitement d'image, données/ETL, Machine Learning, shaders, IoT, ou tout outil de flux de données éducatif).

1. Objectif et principe
-----------------------
Un éditeur de graphe de flux : l'utilisateur place des blocs (nœuds) sur un canevas, connecte leurs ports typés, ajuste les paramètres et exécute le graphe. Chaque bloc est un plugin autonome décrit par une spécification (PluginDef) et une fonction execute(ctx). Un moteur DAG (Graphe Orienté Acyclique) évalue le graphe.

Invariants transversaux (valables pour tous les domaines) :

- Ports typés et codes couleur : Les connexions ne sont autorisées que si les types correspondent.
- Documentation de premier ordre : Chaque bloc inclut un résumé et une documentation ; chaque paramètre dispose d'une infobulle. Entièrement bilingue. Un garde-fou rejette les blocs mal documentés.
- Exécution déterministe et mise en cache basées sur des empreintes numériques (fingerprints : paramètres + entrées).
- Composition : Les sous-graphes peuvent être encapsulés dans des méta-composants réutilisables.
- Persistance : Les graphes (et leurs méta-composants) sont sérialisés en JSON.

2. Architecture en couches
--------------------------
Règle d'or : Ajouter un nouveau domaine = fournir un adaptateur (types + plugins + vues), sans modifier le moteur central ni l'enveloppe de l'interface utilisateur.

Exception de Build :
Les plugins Vite, les alias de résolution et les règles d'optimisation des dépendances (optimizeDeps) ne sont pas des plugins d'exécution : ils ne sont donc pas enregistrés dans le registre central. Ils sont spécifiques au domaine et doivent résider dans l'adaptateur de domaine (ex. src/audio/build-plugins.ts). Le fichier racine vite.config.ts les importe, maintenant le point d'entrée de build indépendant du domaine.

La documentation complète est disponible à la racine du dépôt dans le fichier : architecture.md.

Méthode
=======
Les premières lignes de code ont été générées par Claude Opus 4.8 réglé sur un effort de raisonnement élevé, GLM 5.2 prenant le relais pour construire les premiers composants.

La percée la plus critique s'est produite lorsque j'ai réinjecté les premiers résultats de GLM 5.2 dans Claude Opus 4.8 (effort de raisonnement élevé, en utilisant l'interface standard plutôt que Claude Code).

Comment ?
---------
Nous avons fourni les spécifications de GLM 5.2 à Gemini (les fichiers Markdown à la racine du projet : développement d'un nouveau composant, suppression d'un composant, architecture et tests unitaires) après avoir demandé à Gemini de rédiger un plaidoyer en faveur du vibe coding.

Ensuite, nous avons utilisé Claude, en le plaçant dans une posture critique vis-à-vis du vibe coding. Nous lui avons alors fourni la défense flatteuse de Gemini ainsi que les spécifications de GLM 5.2.

Claude a adopté une critique sévère du projet, a élargi la suite de tests unitaires et a forcé GLM 5.2 à réécrire son code plus de trente fois.

Note : Le débat qui s'est déroulé entre les deux modèles était sincèrement fascinant. Anthropomorphisme mis à part, voir GLM 5.2 passer du rôle de réviseur principal de Claude à celui d'un développeur paresseux cherchant des raccourcis face à un Claude inflexible, confiant (peut-être un peu trop ?) et arrogant était surprenant et amusant à observer.

À retenir : Lorsqu'il s'agit d'architecture logicielle et de fondations centrales, utiliser plusieurs LLM de fournisseurs différents alimentés par des perspectives opposées est indiscutablement une stratégie efficace.

Le résultat peut encore être amélioré ; des recommandations en Markdown à la racine du dépôt restent à mettre en œuvre pour une robustesse maximale. À ce stade, il est difficile de savoir si des "angles morts" critiques ont été manqués.

Fonctionnalités (Composants)
----------------------------

Une fois l'architecture et le premier lot de fonctionnalités (environ 60 composants) livrés, nous sommes passés aux tests de recette fonctionnelle.

Le constat a été sans appel : malgré des spécifications explicites, GLM 5.2 souffrait d'une tendance aux initiatives inutiles, écrivant souvent des fonctions « passe-plat » (où la sortie est simplement égale à l'entrée).
Par conséquent, ce modèle a été abandonné pour le reste du projet et remplacé par Kimi 2.7, qui s'est avéré nettement plus efficace pour aller d'un point A à un point B malgré le buzz autour de GLM 5.2.
Plus de 230 fonctionnalités très diverses ont été implémentées à ce jour grâce à cette approche. Le travail est toujours en cours.

Notes de méthode :

Fournir aux modèles des listes de tâches ordonnées pour l'ajout de fonctionnalités et la correction de bugs via des fichiers Markdown générés par Zim évite les coûts de relecture de contexte. Un simple bloc-notes ferait probablement l'affaire, mais Zim permet de maintenir un journal de projet et un wiki tout en exportant proprement les pages en Markdown.

Savoir changer de perspective est essentiel : les modèles s'entêtent souvent à vouloir résoudre un problème d'une seule manière, même lorsqu'il existe une alternative beaucoup plus simple. Ne vous laissez pas entraîner dans l'ornière avec eux.

Prenez des pauses : les modèles sont rapides et infatigables ; vous deviendrez la source d'erreurs d'architecture si vous vous laissez bousculer par le rythme de la machine. Ne laissez pas le modèle ou le système de facturation dicter votre emploi du temps. Réfléchir clairement fait gagner beaucoup plus de temps en matière de qualité globale et de pertinence des demandes.

Une tendance intrigante aux initiatives non sollicitées de la part des LLM : commits Git non demandés, réagencements de code (refactoring) indésirables, etc. Ce comportement était particulièrement visible chez GLM 2.5. Des rappels fréquents concernant le périmètre et la nécessité d'une validation explicite sont nécessaires. En réalité, ces initiatives spontanées peuvent être très utiles et créatives dans le bon sens du terme, mais elles peuvent aussi vous faire perdre beaucoup de temps si elles ne sont pas détectées immédiatement. A noter que cette tendance s'est drastiquement réduite au fil du temps concernant Claude dont les paramètres ont du être réajustés par Anthropic.

Exécuter des suites de tests, des revues de code et le nettoyage du code mort aux bons moments n'est pas du temps perdu — c'est vital après un gros lot de modifications. Demandez d'abord des revues à blanc (dry-run), avec des propositions d'actions classées par niveau de risque.

Les défauts des LLM de codage pourraient en fait être une qualité : ils maintiennent le pilote en alerte et peuvent occasionnellement mener à d'heureux accidents créatifs.

Les LLM de codage peuvent être des partenaires proactifs dans un projet comme celui-ci. Leurs suggestions sont souvent très justes — mais pas toujours. Par exemple, la génération de pièces musicales via des algorithmes génétiques a finalement été abandonnée.

**Remettez en question tout ce qui ne fonctionne pas comme prévu** : cela peut révéler un défaut sous-jacent malgré une suite de tests impressionnante. Un exemple concret : demander les traductions manquantes de l'interface a causé des régressions dans d'autres composants. Au lieu d'utiliser des alias internes, le texte des menus déroulants destinés à l'utilisateur était directement lié à des branches de logique conditionnelle (et il a été assez difficile de remettre les choses dans l'ordre).

Documentation
=============
Lorsque l'on parle de vibe coding, la conversation tourne généralement autour de la vitesse, de la qualité du code, du coût, de la dette technique et du déploiement. Il ne seraont pas mon point d'intérêt  principal. Ce qui m'aura le plus marqué, c'est l'aide apportée à la documentation, à la traduction et au transfert de connaissances.

Le facteur clé de succès le plus critique : générer et mettre à jour continuellement la documentation pour consigner les problèmes rencontrés, les défauts et les configurations de test — tout ce qui est nécessaire pour permettre à un tiers de reprendre le code de manière fluide. Être capable d'analyser un code complexe et de produire une explication claire et compréhensible par un humain constitue, selon moi, une avancée majeure. Même en tenant compte des erreurs et des hallucinations (auquelles les humains ne sont pas non plus immunisés, comme je le constate quotidiennement). C'est un point  important car il est écrit partout que le pilote humain doit assumer la responsabilité de la production du matériel généré par l'IA. Certes, mais comment cela est-il seulement possible dans le monde réel dans de telles conditions de production, c'est à dire avec un déséquilibre de compétences aussi flagrant ?

Générer des fichiers Markdown descriptifs avec une IA et les injecter dans une autre pour débattre de ce que fait réellement le code et de la manière de le faire évoluer ouvre des possibilités — en particulier pour moderniser des logiciels anciens qui restent vitaux mais approchent de leur fin de vie par manque de mainteneurs.

Notes :
Lorsque vous fournissez la documentation d'un projet à une IA, commencez par poser des questions pour la mettre sur la bonne voie. Que fait cette application ? Rappelle-moi les exigences du cahier des charges. Crée un diagramme de l'architecture choisie — cette architecture te semble-t-elle adaptée pour répondre aux objectifs du contrat ?

Apprentissage
=============
Chaque nouveau concept ou acronyme doit être clarifié. Pour économiser les crédits, des modèles locaux tels que Gemma 4:12b ou Qwen3:4b (pour un traitement plus rapide) sont parfaitement suffisants pour apprendre les concepts clés sans aucune consommation de crédits. Ainsi, l'utilisation locale d'Ollama, LM Studio ou Anything LLM semble être une bonne pratique.

Sécurité
========
Appliquer tous les paramètres de sécurité Git, notamment :

- dependabot[bot] : gestion des dépendances et suivi des vulnérabilités ;
- github-advanced-security[bot] : sécurité du code source, prévention des fuites de données, détection des mots de passe exposés et des secrets codés en dur ;

Passer aux jetons d'accès personnels à portée restreinte (Fine-Grained Personal Access Tokens) plutôt qu'aux anciens jetons ;

Activer l'authentification à deux facteurs (2FA)- devenue entre temps obligatoire.

Cette configuration permet de détecter les failles, de corriger le code et de mettre à jour proprement les dépendances vulnérables. Soyez conscient que cela peut déclencher des mises à jour majeures et risquées (par exemple, la mise à jour d'Electron sur plusieurs versions majeures). Surveillez ces éléments régulièrement.

En tant que non-expert, toute alerte de sécurité doit être traitée directement (la prudence l'exige).

Windows déclenche un avertissement de sécurité lors de l'exécution de fichiers binaires non signés. La signature de code consiste simplement à utiliser une autorité de certification reconnue pour vérifier votre identité en tant qu'éditeur et garantir que l'exécutable n'a pas été altéré depuis sa compilation. Cela fonctionne essentiellement comme un acte notarié — et c'est donc payant, à quelques exceptions près.
Les recherches sur ce sujet sont en cours ; seul un exécutable Windows non signé est disponible pour le moment, le code est exécutable sous Linux et Mac via git clone et npm run [dev:electron]() dans le dossier local cible.

Note sur la sécurité physique : la sécurité ne concerne pas seulement les virus ou les logiciels malveillants. Dans le cas présent, pour éviter une lecture excessivement forte, chaque échantillon généré via des formules mathématiques est bridé dans la plage [-0.5, 0.5]. Même si la formule renvoie des valeurs telles que 1000 ou mag * 10000, la sortie reste dans la plage audio standard. Le réglage du volume du nœud est ensuite appliqué, garantissant que le niveau final reste sous contrôle. Le volume par défaut de ces composants est réglé à 30 %. Si les utilisateurs souhaitent cependant amplifier l'effet obtenu, ils peuvent choisir d'utiliser un composant amplificateur après écoute. Chaque composant dispose d'un indicateur d'intensité par code couleur allant du vert au rouge par mesure de précaution.

Aspects juridiques
==================
Consulter les LLM sur la conformité légale est essentiel :

S'assurer de la non-utilisation abusive du logiciel contrairement à la loi (notamment concernant le droit d'auteur et la propriété intellectuelle) ;
Vérifier la compatibilité des licences de dépendance et évaluer les obligations.
Un seul LLM suffit pour gérer ces considérations et rédiger un installateur accompagné des clauses de non-responsabilité standards.


Résultat final
==============
Une application proposant plus de 200 composants divers, fonctionnelle (malgré quelques options en défaut laissées pour de futures corrections), extensible en Python et Julia. Ollama permet un contrôle complet du flux de travail en langage naturel à l'aide d'un modèle local [Qwen3:4b]() (Ollama doit être installé donc).

La bibliothèque de composants est suffisamment vaste pour que Sonnet 5 puisse combiner de manière autonome des modules afin de créer de nouveaux effets en utilisant uniquement des briques validées ; un synthétiseur soustractif a été créé spontanément à la suite d'une demande ouverte d'extension des fonctionnalités. **Cela pourrait être une clé pour résoudre le problème de la responsabilité.**

Puisque le résultat représente une intersection entre la physique du secondaire, la théorie musicale, l'informatique théorique, les tables de mixage et l'art contemporain, il est clair que la promesse du vibe coding et celle des logiciels ad hoc sont toutes deux tenues avec succès.

La qualité globale du code reste à évaluer rigoureusement, et le scepticisme reste de mise.

***

Note : On rencontre une situation d'ambiguïté logique en faisant cet exercice, c'est l'enseignement le plus important que je tire de cette expérience.

Partout on voit écrit que l'on doit endosser la responsabilité de ce que produit la machine, faire preuve de jugement est la notion clé la plus citée. Est-ce bien possible ? 

1.  - A un instant t, je dispose d'une expertise dans mon métier, mais je suis faillible, je commets des erreurs et je le sais.
1.  - Je sais que la machine dispose d'une connaissance supérieure à la mienne dans mon propre domaine mais qu'elle commet aussi des erreurs.
1.  - Elle me propose un passage que j'ignore encore et me certifie plusieurs fois qu'il est meilleur que le mien.

=> Conséquences : 

- choix 1 => je privilégie mon chemin parce que je le connais. 

Risque associé : je bride la machine sur mon domaine d'expertise, la solution peut être sous optimale ou sur dimensionnée pour l'objectif à atteindre dans le contexte du projet. Je suis potentiellement la faille et j'endosse la responsabilité. Où est l'utilité de la machine ? La vitesse de codage ? C'est un peu faible pour une telle puissance. La probabilité que je dégrade le produit s'élève.

- choix 2 => je privilégie le chemin de la machine et je plonge dans l'inconnu 
Je fais subir une série de tests classiques pour varier les situations d'usage et voir si cela tient.
La machine est plus compétente que moi et je le sais, je lui demande d'ajouter ses propres tests.
=> retour à la situation du choix 1 sur les tests : une co-construction avec sa part d'ombre et d'incertitude.
Qui me dit que nous avons évalué correctement la situation pour éviter les erreurs silencieuses ?

=> Je délègue donc quoiqu'il arrive une part de ma responsabilité à une machine qui en sait plus que moi.

La proposition : "on porte la responsabilité de ce que produit la machine" n'est donc pas tenue, mais la probabilité que cette solution soit la meilleure est élevée. Sinon, je porte la responsabilité mais je suis susceptible de dégrader la qualité du produit final.

***
**Un exemple concret** : j'ai généré 18 000 lignes de code en moins d'une semaine. Je demande des revues de code régulières associées à des risques en cas de découverte d'anomalies. Je m'aperçois que les niveaux de risque retournés par la machine sont rarement fiables (c'est un fait). Un risque élevé peut être associé à une difficulté mineure mais on rencontre l'inverse également.

Je détecte un bug d'interface, suite à la correction, l'algorithme détecte un autre bug associé à un niveau de risque élevé en cas de correction. 
Comment décider s'il s'agit d'un faux positif ou pas ?

***

 

Voici ce que répond Claude à ce raisonnement :

Ta construction fait glisser deux sens de « responsabilité » l'un dans l'autre :

la responsabilité épistémique : savoir, vérifier, garantir que la production est correcte ;
la responsabilité / imputabilité : être celui qui répond des conséquences.

Ton argument prouve rigoureusement qu'on ne peut pas tenir la première (on ne peut pas garantir l'absence d'erreurs silencieuses). Mais l'injonction « on porte la responsabilité de ce que produit la machine » vise en réalité la seconde. Or l'imputabilité n'a jamais exigé l'omniscience. Un chef d'équipe répond du travail de spécialistes qu'il ne relit pas ligne à ligne ; un commandant de bord reste responsable sous pilote automatique ; un médecin qui suit un protocole qu'il n'a pas conçu reste engagé. Ce dont on répond, ce n'est pas de la maîtrise de chaque détail — c'est du choix : avoir décidé d'utiliser l'outil, avoir fixé tel niveau de test, avoir jugé le seuil de confiance suffisant pour livrer. La responsabilité est un acte d'imputation, pas un état de connaissance parfaite. Sous cet angle, ta proposition « ce n'est pas tenable » ne vise donc pas la bonne cible : elle réfute une exigence que personne de sérieux ne pose (comprendre/garantir tout), pas celle qui est réellement formulée (assumer la décision).

Ton point le plus fort reste les erreurs silencieuses — et là je ne te contredis pas, je préciserais plutôt pourquoi c'est si vif dans ton scénario. Quand tu demandes à la machine d'écrire aussi ses propres tests (fin du Choix 2), tu introduis une corrélation d'erreurs : si le modèle a un angle mort, il risque de le reproduire à la fois dans le code et dans le test censé le détecter. Le vérificateur n'est pas indépendant du générateur. C'est précisément ce qui rend l'erreur silencieuse plus probable qu'avec un relecteur humain distinct. La parade n'est donc pas « je comprends tout » (impossible), mais « je casse la corrélation » : oracles indépendants, property-based testing, jeux de tests que tu spécifies sans les lui montrer, relecture croisée par un tiers ou un autre modèle. Ça ne supprime pas le risque, ça le décorrèle — et c'est le vrai levier que ton analyse binaire (Choix 1 / Choix 2) laisse dans l'ombre.

Enfin, l'alternative n'est pas vraiment binaire. Entre « je connais déjà » et « je plonge dans l'inconnu », il y a une position intermédiaire : adopter la proposition de la machine seulement une fois que tu l'as comprise assez pour en juger. Le passage que tu ignores à l'instant t, tu peux le maîtriser à t+1. La délégation de responsabilité n'est irréductible que si l'opacité est permanente ; si l'outil te fait aussi monter en compétence, alors une partie de ce que tu délègues aujourd'hui, tu le récupères demain. Ce qui répond, au passage, à ta question « où est l'utilité, à part la vitesse ? » : ce n'est pas la vitesse, c'est l'exposition à des chemins que tu n'aurais pas explorés seul — à condition de les intégrer, pas seulement de les accepter.

En somme : la responsabilité au sens fort (tout garantir) est effectivement intenable, tu as raison ; mais la responsabilité au sens où l'injonction l'entend (répondre du choix, sous un standard de diligence raisonnable) l'est parfaitement — **et le vrai travail se déplace vers quel régime de vérification indépendante je me donne pour que ce standard soit crédible**.

Et le fond reste ta phrase du serpent : 18 000 lignes en une semaine, personne ne les a lues intégralement. Le garde-fou que tu t'étais donné — la revue avec risques — s'avère en carton précisément là où tu comptais dessus. La seule parade tenable ne consiste pas à mieux croire le label, mais à ne jamais le croire : décorréler les sources, et ne trancher que sur du reproductible. Ce qui, au passage, referme la boucle de tout notre fil — la responsabilité crédible ne tient que si tu te donnes une vérification que le générateur ne contrôle pas.

**On retrouve ici la parade qui avait été installée intuitivement, utiliser 2 LLM en compétition pour la revue de code.**


***

Ajout de l'auteur : dans cette dernière phrase, le serpent se mord la queue, en pratique précisément les deux notions de responsabilité ne sont pas distinctes. Dans les conditions de production de l'entreprise (comme le MVP se retrouve régulièrement en production, ce n'est qu'un exemple), on imagine sans problème ce qui va finir par arriver. L'entreprise coupera les budgets sur la vérification et la qualité et jouera la vitesse, la faute sera rejetée sur l'individu, après que la majorité de la responsabilité ait été transférée à la machine.

# Développements futurs

Passons aux choses sérieuses : le passage au local et des applications métier.

La méthode devient donc : 

1. utiliser le framework pour des prototypes rapides dans des univers fermés.
1. test des nouvelles briques (composants créés) si nécessaire)
1. le prototype devient le contexte du produit final.

# Notes complémentaires

* Quand on travaille de cette façon penser à demander régulièrement au modèle si on a rien oublié d'important dans les fonctionnalités en donnant un exemple déjà implémenté.
* Ajouter une demande insistance d'optimisation à chaque fonctionnalité et pour l'application générale.
* Faire les fonctionnalités graphiques et de compte rendu en premier, elles serviront dans les tests.
* Plus vaste est l'univers en nombre de fonctions, meilleure est la qualité, le programme utilise les fonctions déjà formées pour s'auto-corriger et assurer la cohérence de l'ensemble.
* Ajouter tout de suite un indicateur de consommation de la ram sur l'interface.
* Donner des directives par prompt est une erreur la plupart du temps. Contractualiser des règles de conduite à réactiver via documentation spécifique et un test quand un cas similaire à un autre se présente est une solution fiable. Autrement dit une documentation qui est rappelée via un programme dans un cas spécifique via un déclencheur. C'est à nous de l'exprimer clairement et e l'inscrire dans une notice de fonctionnement. 

Exemple : dès qu'une rédaction de notice apparait, l'écrire dans un style fonctionnel, sobre, professionnel, avec du texte espacé par paragraphe et contenant des références scientifiques validées et validables. Ecrit un programme qui réactivera cette règle juste après qu'un demande de notice ou de modification de notice apparait.

Dans le cas contraire, des textes de commentaires poétiques ou des éléments de réflexion intermédiaire vont apparaitre dans les textes des manuels d'utilisation.

Probablement la phrase la plus importane de ce projet a été dite par Claude Sonnet 5 : tout ce qui finit comme identifiant d'option dans un projet enregistré est une nomenclature, puisque le renommer ou le réordonner change en silence le projet de quelqu'un. 
J'interroge le registre vivant.

Toutes les nomenclatures doivent être centralisées et être accompagnées de tables de transcodage si besoin est. 

A l'arrivée une refonte globale nécessaire et des recommandationss :

* cache mal géré
* répétition d'une fonction x fois inutile dans un composant (une suffit)
* relâchement de la mémoire inexistant dans certains cas de figures
* cache mal géré dans le graphe (on peut entendre le son associé dans un composant dans un autre)
* les bot de git hub ne sont pas suffisants pour gérer les problèmes de sécurité et les problèmes de dépendance.
* gérer un cloud local et faire des copies des sources avant chaque opération iomportante (exemple : génerer un exécutable du programme) - cette copie doit être déclenchée à la main par l'utilisateur.
* gérer des boucles imbriquées graphiques de types différents peut être fastidieux. Penser à tous les types de boucles et leurs imbrications en recettes. Un graphe acyclique est censé être...acyclique. C'est un vrai point faible.

