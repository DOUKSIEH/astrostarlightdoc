---
title: "OpenStack — Architecture, déploiement et exploitation d'un cloud privé"
description: "Guide technique et pédagogique OpenStack 2026.2 Hibiscus : Kolla-Ansible, Nova, Neutron OVN, Ceph, IAM, IaC, DevSecOps, SRE, haute disponibilité, migration et Platform Engineering."
created: "2026-12-08"
# updated: "2026-04-27"
locales: "fr"
author:
  name: "Douksieh IH"
  role: "DevOps Engineer"
  avatar: "https://github.com/DOUKSIEH.png"
---

Ce guide accompagne le lecteur de la question « qu'est-ce qu'un cloud ? » jusqu'à l'exploitation d'un cloud privé OpenStack en production, puis à sa transformation en plateforme interne. Il ne se limite pas à l'installation : il explique **pourquoi** chaque composant existe, **comment** il fonctionne, **à quelles conditions** il fonctionne bien, et **comment réagir** quand il échoue.

:::note[Statut de cette version]
**Version 3.0 — 8 décembre 2026.** Cette version applique l'audit technique V2 (47 écarts, réorganisation en 16 parties). Les commandes sont des exemples construits d'après la documentation officielle de la série 2026.2 ; **elles n'ont pas été exécutées pendant la rédaction**. Les sorties affichées sont des « exemples de sortie attendue ». Chaque atelier garde le statut *proposé* tant qu'un rapport d'exécution daté ne lui est pas associé.
:::

## À qui s'adresse ce guide

Le guide est écrit pour être lu par des profils très différents. Les sections portent un niveau indicatif :

| Badge | Niveau | Ce que vous y trouvez |
|---|---|---|
| 🎓 **Junior** | Découverte | Définitions, analogies, vocabulaire, premiers gestes encadrés |
| ⚙️ **Intermédiaire** | Praticien | Architecture des services, commandes commentées, ateliers |
| 🔬 **Expert** | Avancé | Conception de production, haute disponibilité, sécurité, SRE, migration |

**Parcours conseillés selon votre métier :**

| Profil | Parties prioritaires | Parties d'approfondissement |
|---|---|---|
| Étudiant, reconversion, chef de projet | 1, 2, 3 | 4, 5 |
| Administrateur systèmes et réseaux | 4, 5, 6, 9, 10, 13 | 7, 8, 14 |
| Ingénieur Cloud / DevOps | 5, 6, 8, 11 | 9, 10, 15 |
| DevSecOps / sécurité | 2, 11, 12 | 13, 14 |
| SRE / exploitation | 7, 13, 14 | 9, 10 |
| Architecte | 2, 3, 7, 12, 14 | 15, 16 |
| Platform Engineer | 11, 15 | 8, 12 |

## Le cycle de vie couvert

Le guide suit le cycle de vie complet d'une infrastructure cloud privée :

```text
COMPRENDRE ─────► Fondamentaux et fonctionnement interne ............ Parties 1 à 5
    │
CONCEVOIR ──────► Architecture, dimensionnement, résilience ......... Partie 7
    │
CONSTRUIRE ─────► Déploiement, configuration, qualification ......... Parties 6, 8, 9, 10
    │
INDUSTRIALISER ─► IaC, automatisation, CI/CD, GitOps ................ Partie 11
    │
SÉCURISER ──────► IAM, PKI, Zero Trust, DevSecOps .................... Partie 12
    │
EXPLOITER ──────► Administration, observabilité, SRE, PRA ........... Parties 13, 14
    │
TRANSFORMER ────► Migration, Kubernetes, Platform Engineering ....... Parties 15, 16
```

## Conventions de lecture

### Encadrés

| Encadré | Usage |
|---|---|
| 💡 **Analogie** | Ancrer une notion abstraite dans le concret. Chaque analogie est suivie de sa **limite** : une image aide à comprendre, elle ne remplace pas la définition exacte. |
| `:::note` | Précision, contexte ou statut |
| `:::tip` | Bonne pratique |
| `:::caution` | Piège fréquent, idée reçue, limite |
| `:::danger` | Action destructive, irréversible ou à risque de sécurité |
| 🏢 **Cas fictif** | Scénario sectoriel (banque, transport, énergie, santé, éducation) **inventé à des fins pédagogiques**. Il ne décrit aucune organisation réelle. |

### Marqueurs de sécurité des commandes

Chaque bloc de commandes commence par l'un de ces marqueurs :

| Marqueur | Signification |
|---|---|
| `# LECTURE SEULE` | Ne modifie rien. Peut s'exécuter sans approbation sur un environnement autorisé. |
| `# MODIFICATION LAB` | Modifie un environnement de laboratoire isolé et jetable. |
| `# CHANGEMENT PRODUCTION AUTORISÉ` | N'est exécuté qu'après approbation, sauvegarde vérifiée et critères go/no-go. |
| `# DESTRUCTIF / IRRÉVERSIBLE` | Efface des données ou des ressources. Cible nommée explicitement, confirmation requise. |

### Valeurs fictives

- Les adresses « publiques » utilisent les plages de documentation `192.0.2.0/24`, `198.51.100.0/24` et `203.0.113.0/24` (RFC 5737). Elles ne sont pas routables : en lab, remplacez-les par la plage de votre réseau externe.
- Les réseaux internes utilisent des plages privées (RFC 1918), par exemple `10.10.0.0/16`.
- Les domaines sont en `example.org`. Les valeurs entre chevrons (`<interface-management>`) sont des **marqueurs à remplacer**, jamais des valeurs exécutables.
- Aucun mot de passe, jeton ou clé n'apparaît en clair. Les secrets sont lus depuis des fichiers protégés ou des variables d'environnement.

## Référentiel de versions

Une version d'OpenStack n'est pas un binaire unique : c'est une **série coordonnée** de projets (Nova, Neutron, Keystone…), publiée tous les six mois. Les distributions, les clients, les images de conteneurs et les backends (Ceph, RabbitMQ) suivent leurs propres cycles.

| Composant | Référence retenue au 08-12-2026 | Statut |
|---|---|---|
| OpenStack | **2026.2 Hibiscus** (publiée le 30-09-2026, *maintained*) | Référence du guide |
| OpenStack | 2026.1 Gazpacho (SLURP, *maintained*) | Branche de comparaison et cible de saut de version |
| Outil de déploiement | **Kolla-Ansible 23.x** (branche `stable/2026.2`) | Tag ou commit exact à figer |
| OS hôte | **Ubuntu 24.04 LTS** (Debian 13 et Rocky Linux 10 également supportés par Kolla) | Ubuntu retenu pour les ateliers |
| Hyperviseur | KVM / QEMU / libvirt | Par défaut |
| Réseau | **Neutron ML2/OVN**, overlay **Geneve** | ML2/OVS documenté comme historique |
| Stockage | **Ceph externe** administré par cephadm : Tentacle 20.2.x ou Umbrella 21.2.x | Choix après qualification des clients et drivers |
| Messagerie | RabbitMQ série **4.x** (fournie par les images Kolla) | Files *quorum* obligatoires |
| Base de données | MariaDB Galera fournie par les images Kolla | Ne pas mettre à niveau isolément |
| Kubernetes sur OpenStack | Cluster API Provider OpenStack (CAPO) ou Magnum avec driver Cluster API | Le driver Heat de Magnum est retiré en 2026.2 |
| IaC | OpenTofu ou Terraform, provider `terraform-provider-openstack` 3.x | Versions à verrouiller |

:::caution[La dernière version n'est pas forcément la bonne]
Une release récente n'est pas automatiquement adaptée à une exploitation critique. Les dates de fin de maintenance sont estimées et peuvent évoluer. Le mécanisme **SLURP** autorise certains sauts de version (d'une version `.1` à la suivante), pas n'importe quel saut, et ne garantit pas une mise à jour sans interruption.
:::

### Le fichier de nomenclature (BOM)

Toute plateforme sérieuse tient un fichier versionné qui décrit **exactement** ce qui est déployé. Sans lui, impossible de reproduire un environnement ou de savoir s'il est concerné par une alerte de sécurité.

```yaml
# versions.lock.yml — structure d'exemple ; valeurs à figer au moment de la qualification
verified_at: "2026-12-08"
openstack:
  series: "2026.2"
  codename: "hibiscus"
  slurp: false
deployment:
  tool: "kolla-ansible"
  version: "<23.x.y>"            # tag exact
  commit: "<sha-du-tag>"
host_os:
  distribution: "ubuntu"
  release: "24.04"
  image_checksum: "sha256:<...>"
python:
  version: "3.12"
  constraints: "https://releases.openstack.org/constraints/upper/2026.2"
container_images:
  registry: "registry.lab.example.org/kolla"
  tag: "<tag-immuable>"
  digests_file: "kolla-images.digests"
ceph:
  release: "<tentacle|umbrella>"
  version: "<20.2.x|21.2.x>"
  client_packages: "<version>"
iac:
  opentofu: "<version>"
  provider_openstack: "~> 3.0"
kubernetes:
  capo: "<version>"
  cloud_provider_openstack: "<version>"
status:
  support: "maintained"
  tests: "non exécutés"         # passe à "qualifié" avec un rapport daté
```

:::tip[Règle d'or]
Ne présentez jamais `latest`, une branche mouvante ou une URL `current` comme une version de production. Conservez les contraintes Python, le lockfile IaC, les empreintes des images et les SBOM à côté de ce fichier.
:::

## Architecture cible du guide

Tous les ateliers convergent vers la même architecture de référence. Elle est simplifiée : les API, bases, files de messages et réseaux empruntent des chemins distincts, et les données des volumes ne transitent pas par les contrôleurs.

```text
  Utilisateurs / Horizon / CLI / SDK / IaC / CI-CD
                         │
               VIP API publique HTTPS
                  HAProxy + VRRP (Keepalived)
                         │
          ┌──────────────┴───────────────┐
          │ Keystone ◄── IdP OIDC/SAML   │
          │ Nova API / Scheduler         │
          │ Placement / Neutron / Glance │   Plan de contrôle
          │ Cinder / Octavia / Heat      │   (3 hôtes)
          │ MariaDB Galera / RabbitMQ    │
          │ OVN NB/SB DB                 │
          └──────────────┬───────────────┘
                         │
          ┌──────────────┴───────────────┐
          │                              │
   Computes KVM + OVS             Gateway chassis OVN     Plan de données
   nova-compute, ovn-controller   réseau externe, NAT
          │                              │
          └────── Underlay / Geneve ─────┘
          │
   Ceph externe : MON / MGR / OSD — RBD
   pools images (Glance), vms (Nova), volumes (Cinder), backups

   Transverse : PKI │ journaux │ métriques │ SIEM │ sauvegardes hors cluster
```

L'IdP (Keycloak, ADFS…) ne remplace pas Keystone : il authentifie, Keystone traduit l'identité en droits OpenStack. Les gateway chassis ne remplacent pas les computes : ils portent la sortie vers le réseau externe.

### Profils de laboratoire

| Profil | Dimensionnement de départ | Objectif et limites |
|---|---|---|
| **L0 — DevStack** | 1 VM, 4 à 8 vCPU, 8 à 16 Gio RAM, 80 à 120 Gio SSD | Découverte jetable, aucune haute disponibilité |
| **L1 — Kolla tout-en-un** | 1 hôte, 8 à 12 vCPU, 24 à 32 Gio RAM, 150 à 250 Gio SSD | Apprendre le cycle de déploiement réel |
| **L2 — Multi-nœuds** | 1 ou 3 contrôleurs, 2 computes, stockage de lab séparé | Flux réels ; HA seulement si les hôtes physiques le permettent |
| **L3 — Production** | 3 contrôleurs, computes dimensionnés N+1, Ceph distribué, réseaux redondants | Capacité, disponibilité, sécurité, PRA |

:::caution[Trois VM ne font pas une haute disponibilité]
Trois contrôleurs virtuels hébergés sur un seul Proxmox ou un seul poste restent **un seul domaine de panne**. Ces chiffres sont des estimations de départ, pas des minimums éditeur. Ne greffez jamais un lab sur une infrastructure existante sans autorisation ni isolation.
:::

### Plan réseau indicatif

| VLAN | Réseau | CIDR d'exemple | Rôle |
|---:|---|---|---|
| 10 | OOB | 10.10.10.0/24 | Cartes BMC/Redfish ; accès administrateurs restreint |
| 20 | Provisioning | 10.10.20.0/24 | PXE/iPXE, Ironic ; DHCP isolé |
| 30 | Management | 10.10.30.0/24 | SSH, configuration, déploiement |
| 40 | Internal API | 10.10.40.0/24 | API internes et échanges entre services |
| 50 | Underlay overlay | 10.10.50.0/24 | Tunnels Geneve entre chassis |
| 60 | Storage public | 10.10.60.0/24 | Accès des clients Ceph |
| 70 | Storage cluster | 10.10.70.0/24 | Réplication Ceph (si réseau dédié) |
| 80 | Provider / externe | 10.10.80.0/24 | Floating IP de lab, trafic nord-sud |
| 90 | Backup | 10.10.90.0/24 | Sauvegardes hors domaine de panne |
| 100 | Observabilité | 10.10.100.0/24 | Collecte et supervision |

Ce plan est illustratif. Un VLAN n'exige pas une interface physique dédiée : plusieurs VLAN passent sur un même lien agrégé (*bond*) en mode trunk. La MTU doit être cohérente de bout en bout (partie 9).

## Le projet fil rouge : Groupe Altair (fictif)

Le **Groupe Altair** est une organisation **fictive** de 4 000 salariés. Elle exploite une centaine d'applications sur VMware, dont certaines anciennes, et veut :

1. ouvrir une IaaS privée en libre-service pour ses équipes de développement ;
2. migrer progressivement ses VM VMware vers KVM ;
3. proposer ensuite des clusters Kubernetes à la demande ;
4. démontrer sa conformité (données personnelles, continuité d'activité) avec des preuves.

Chaque partie fait avancer ce projet. La partie 16 le transforme en projet final complet.

## Sommaire

**I — Fondamentaux et compréhension**

1. Du mainframe au cloud et à la transformation numérique
2. Fondamentaux du cloud et architecture fonctionnelle
3. Écosystème cloud et OpenStack fin 2026
4. Socle Linux, virtualisation, réseau, stockage et middleware
5. Architecture distribuée et services OpenStack

**II — Construction et architecture**

6. OpenStack par la pratique : du lab au POC
7. Conception en production — *Design for Failure*
8. Déploiement et gestion du cycle de vie
9. Réseau avancé — OVS, OVN et Octavia
10. Stockage avancé — Ceph et OpenStack

**III — Industrialisation et DevSecOps**

11. IaC, SDK, Golden Images et automatisation DevSecOps
12. IAM, sécurité et conformité

**IV — RUN, SRE et résilience**

13. Administration, troubleshooting et SRE
14. Sauvegardes, PCA/PRA, mises à niveau et validation

**V — Transformation et expertise**

15. Migration et Platform Engineering sur OpenStack
16. Projet final, préparation professionnelle et annexes

---

## Partie 1 — Du mainframe au cloud et à la transformation numérique

🎓 **Junior** · ⏱️ ~45 min · Étape **COMPRENDRE**

**Objectifs.** À la fin de cette partie, vous saurez :

- situer le cloud dans l'histoire du calcul partagé et distinguer calcul parallèle, distribué, en cluster et en grille ;
- énoncer la définition du NIST, ses cinq caractéristiques, et ce qu'elle **n'impose pas** ;
- choisir et justifier une stratégie de migration (les 7 R) pour une application ;
- lire une application avec la grille des douze facteurs et ses compléments modernes ;
- positionner OpenStack dans une architecture de données et d'IA.

**Prérequis :** aucun.

### 1.1 Pourquoi commencer par l'histoire ?

Un cloud privé n'est pas « un datacenter virtualisé ». C'est un **ensemble d'API en libre-service** posé sur des ressources mutualisées, avec mesure de la consommation. Beaucoup de projets échouent parce qu'ils installent OpenStack comme on installait un parc VMware, avec des tickets et des validations manuelles : ils obtiennent la complexité du cloud sans ses bénéfices. Comprendre d'où viennent les idées permet d'éviter ce piège.

### 1.2 Du mainframe au partage des ressources

Dans les années 1960, un ordinateur coûtait des millions et occupait une salle entière. Une organisation n'en possédait qu'un : le **mainframe**. Pour le rentabiliser, on invente le **temps partagé** (*time-sharing*) : des dizaines d'utilisateurs se connectent par des terminaux sans intelligence, et le système d'exploitation leur distribue à tour de rôle de courtes tranches de temps processeur. Le système CTSS du MIT (1961) en est un pionnier.

En 1961, John McCarthy prédit que le calcul pourrait un jour être organisé comme un **service public**, à la manière de l'électricité. Il faudra près de cinquante ans pour que l'idée devienne un produit.

À la fin des années 1960, IBM développe les premiers hyperviseurs (CP-40, CP-67, puis VM/370 en 1972) : chaque utilisateur dispose d'une **machine virtuelle** complète. La virtualisation est donc bien plus ancienne que VMware.

```text
   Terminal A ──┐
   Terminal B ──┼──► [ Mainframe ]  ◄── un seul processeur,
   Terminal C ──┘    temps partagé       des tranches de temps distribuées
```

> 💡 **Analogie** — Un professeur unique qui passe deux minutes avec chaque élève d'une classe, si vite que chacun a l'impression d'être suivi personnellement.
> **Limite :** un processeur moderne n'alterne pas seulement ; il exécute réellement plusieurs flux en parallèle sur plusieurs cœurs.

### 1.3 Quatre façons de répartir le calcul

Les quatre familles suivantes ne sont **pas exclusives** : un calcul scientifique peut être à la fois parallèle (plusieurs cœurs), distribué (plusieurs machines) et exécuté sur un cluster.

| Famille | Idée | Couplage | Exemple | Limite principale |
|---|---|---|---|---|
| **Parallèle** | Découper un calcul en morceaux exécutés simultanément | Fort (mémoire partagée ou réseau très rapide) | Rendu d'image sur 64 cœurs | La partie séquentielle bride le gain |
| **Distribué** | Faire coopérer des machines autonomes via le réseau | Faible | Base de données répliquée sur trois sites | Latence, pannes partielles, cohérence |
| **Cluster** | Gérer un ensemble de machines comme un seul système | Fort, administration commune | Supercalculateur, cluster de bases | Le réseau d'interconnexion et l'ordonnanceur |
| **Grille** | Fédérer des ressources appartenant à plusieurs organisations | Très faible, multi-propriétaires | Grille de calcul scientifique mondiale du LHC (CERN) | Gouvernance, hétérogénéité, sécurité |

:::caution[Idées reçues corrigées]
Un cluster **n'est pas forcément homogène** ni limité à une salle : on construit des clusters à nœuds différents et étendus sur plusieurs salles. Et le calcul parallèle ne s'oppose pas au calcul distribué : un programme MPI sur un cluster est les deux à la fois.
:::

🔬 **Pourquoi on ne peut pas accélérer indéfiniment.** La **loi d'Amdahl** donne le gain maximal d'un programme dont une fraction `p` est parallélisable sur `n` processeurs :

```text
gain(n) = 1 / ((1 − p) + p / n)

Exemple : p = 0,90 (90 % parallélisable)
  n = 10   → gain ≈ 5,3
  n = 100  → gain ≈ 9,2
  n = ∞    → gain = 10   (plafond imposé par les 10 % séquentiels)
```

Dans un système distribué s'ajoutent la **latence** réseau, les **pannes partielles** (une machine répond, l'autre non) et la difficulté de garder des données **cohérentes** quand le réseau se coupe. Le théorème CAP résume ce dernier arbitrage : en cas de partition réseau, un système doit choisir entre rester disponible et rester cohérent. Ces trois contraintes se retrouvent partout dans OpenStack : quorum de la base de données, files de messages répliquées, cluster Ceph.

> 💡 **Analogie** — Une brigade de cuisine : à 4 cuisiniers on sert vite, à 40 on se marche dessus si un seul passe-plat (la partie séquentielle) reste le goulot.
> **Limite :** l'analogie ne montre pas les pannes partielles, cœur de la difficulté des systèmes distribués.

### 1.4 Le cloud computing : définition NIST

La définition de référence est celle du NIST (publication SP 800-145, 2011) : un modèle d'accès **à la demande**, **par le réseau**, à un **ensemble partagé** de ressources configurables, **provisionnées et libérées rapidement** avec un effort de gestion minimal.

Elle pose **5 caractéristiques essentielles**, **3 modèles de service** (IaaS, PaaS, SaaS) et **4 modèles de déploiement** (public, privé, communautaire, hybride).

| Caractéristique NIST | En clair | Comment OpenStack la réalise |
|---|---|---|
| Libre-service à la demande | Je crée une ressource sans passer par un humain | API REST, CLI, Horizon, IaC |
| Accès réseau large | J'y accède depuis des clients standards | Endpoints HTTPS publiés dans le catalogue Keystone |
| Mutualisation des ressources | Plusieurs locataires partagent un même parc | Projets isolés, Nova et Placement, réseaux virtuels |
| Élasticité rapide | La capacité suit la demande | Quotas, API, groupes auto-scalés, capacité N+1 |
| Service mesuré | La consommation est mesurée | Métriques (Prometheus, Ceilometer), refacturation (CloudKitty) |

**Ce que la définition n'impose pas** — et qu'on lit pourtant souvent :

- **La virtualisation.** Un cloud peut fournir des serveurs physiques à la demande : c'est le rôle d'**Ironic** dans OpenStack (partie 8). Il peut aussi fournir des conteneurs.
- **Internet public.** Un cloud privé est souvent accessible uniquement par un réseau d'entreprise.
- **Une localisation inconnue.** Les fournisseurs proposent des régions choisies par le client, et la localisation peut être contractualisée.
- **Une facturation monétaire.** Dans un cloud privé, la mesure sert souvent à de la *showback* (montrer la consommation) ou de la *chargeback* (refacturer en interne).

:::caution[Hébergement dédié n'est pas cloud]
Un serveur loué sans API de provisionnement, sans libre-service et sans élasticité reste de l'**hébergement dédié**, même si l'offre commerciale le nomme « cloud privé ». C'est précisément pour donner ces propriétés à une infrastructure privée qu'OpenStack existe.
:::

**Quelques jalons :**

| Année | Événement |
|---|---|
| 2006 | Amazon lance S3 (stockage objet) puis EC2 (machines virtuelles) |
| 2008 | Google App Engine (PaaS) |
| 2010 | Microsoft Azure disponible ; naissance d'OpenStack (NASA et Rackspace) |
| 2013 | Docker popularise les conteneurs |
| 2014–2015 | Kubernetes est publié en open source, puis confié à la CNCF |

### 1.5 Les quatre idées fondatrices

**Partage des ressources.** Le temps partagé des mainframes devient la mutualisation à l'échelle d'un datacenter : un même serveur physique héberge des machines de plusieurs équipes, sans qu'elles se voient.

**Virtualisation.** Un hyperviseur découpe une machine physique en machines virtuelles isolées. C'est le mécanisme dominant, pas une obligation (voir 1.4).

> 💡 **Analogie** — Un immeuble découpé en appartements : chaque famille a sa porte et ses clés, mais tout le monde partage les fondations et la chaudière.
> **Limite :** dans un immeuble, un voisin bruyant s'entend ; dans un cloud, le « voisin bruyant » se manifeste par une contention CPU ou disque qu'il faut mesurer pour la voir (partie 13).

**Localisation abstraite.** L'utilisateur choisit une région ou une zone, pas un serveur. Cette abstraction améliore la résilience, mais elle oblige à **documenter** où sont les données quand la réglementation l'exige.

**Ressources à la demande.** On passe d'un investissement lourd et anticipé (**CAPEX**) à une consommation au fil de l'eau (**OPEX**).

:::note[Nuance propre au cloud privé]
Dans un cloud privé, le CAPEX ne disparaît pas : l'organisation achète toujours ses serveurs. Ce sont les **équipes consommatrices** qui voient une logique OPEX, à travers la refacturation interne. L'équipe plateforme, elle, porte l'investissement et le risque de capacité.
:::

### 1.6 Transformer le SI : migration d'infrastructure et transformation applicative

Le système d'information classique d'une entreprise ressemble à ceci :

```text
┌──────────────────────────────────────────────┐
│            Datacenter interne                │
│  ERP    CRM    Messagerie    Web    BI    BD │
│  Baies SAN   │   Commutateurs   │  Pare-feu  │
└──────────────────────────────────────────────┘
```

| Difficulté | Effet concret |
|---|---|
| Surdimensionnement | Matériel acheté pour le pic annuel, sous-utilisé le reste du temps |
| Délais | Plusieurs semaines entre la demande et le serveur disponible |
| Obsolescence | Renouvellement par vagues, migrations lourdes tous les 5 à 7 ans |
| Processus manuels | Chaque demande passe par un ticket et une intervention humaine |
| Coûts fixes | Énergie, refroidissement, locaux, supervision 24 h/24 |

L'**infogérance** (*outsourcing*) a longtemps été la réponse : on confie l'exploitation à un prestataire. Elle apporte des compétences, mais avec des contrats longs, peu de flexibilité et pas de libre-service.

Il faut distinguer deux choses que l'on confond souvent :

- la **migration d'infrastructure** : déplacer des machines vers une nouvelle plateforme ;
- la **transformation applicative** : modifier l'application pour exploiter les propriétés du cloud.

Une migration réussie d'infrastructure ne rend pas une application « cloud native ».

### 1.7 Les stratégies de migration : les 7 R

Le cadre historique des **6 R** (popularisé par Gartner puis AWS) s'est enrichi d'un septième, **Relocate**. Pour chaque application, on choisit une stratégie.

> 💡 **Analogie filée : le déménagement.** Chaque application est un meuble à déplacer dans une nouvelle maison.

| Stratégie | Ce qu'on fait | Analogie | Effort | Gain cloud |
|---|---|---|---|---|
| **Retire** | Décommissionner l'application | On jette le meuble inutile | Très faible | Économie directe |
| **Retain** | Garder l'application où elle est, pour l'instant | On laisse le meuble chez les parents | Nul | Aucun |
| **Rehost** (*lift and shift*) | Déplacer la VM telle quelle | On transporte le meuble sans le toucher | Faible | Faible |
| **Relocate** | Déplacer la plateforme entière sans modifier les VM | On déplace la pièce entière avec ses meubles | Faible | Faible à moyen |
| **Replatform** | Adapter quelques briques (BD managée, stockage objet) | On change les ampoules en profitant du déménagement | Moyen | Moyen |
| **Repurchase** | Remplacer par une solution SaaS | On vend le meuble et on loue un meublé | Moyen | Variable |
| **Refactor / Re-architect** | Réécrire pour le cloud (services, conteneurs) | On reconstruit un meuble sur mesure | Élevé | Élevé |

:::note[Relocate dans un contexte OpenStack]
Relocate désigne historiquement le déplacement d'un environnement VMware vers une offre VMware hébergée chez un fournisseur. Une migration **VMware vers KVM/OpenStack** est, elle, un *rehost* avec **conversion** des disques et des pilotes (partie 15).
:::

**Arbre de décision simplifié :**

```text
L'application est-elle encore utilisée ?
 ├─ Non ─────────────────────────────────────────────► RETIRE
 └─ Oui
     Une contrainte bloque-t-elle la migration (certification, licence, matériel) ?
      ├─ Oui ────────────────────────────────────────► RETAIN (avec date de réexamen)
      └─ Non
          Existe-t-il un SaaS équivalent acceptable (fonctions, données, conformité) ?
           ├─ Oui ───────────────────────────────────► REPURCHASE
           └─ Non
               L'application doit-elle évoluer fortement (échelle, fréquence de livraison) ?
                ├─ Oui ──────────────────────────────► REFACTOR
                └─ Non
                    Un service managé réduit-il l'exploitation (BD, stockage, LB) ?
                     ├─ Oui ─────────────────────────► REPLATFORM
                     └─ Non ─────────────────────────► REHOST
```

**Critères à documenter pour chaque décision :** coût total sur 3 à 5 ans, dette technique, dépendances réseau et applicatives, compétences, **licences** (certaines licences logicielles changent de règles sur un hyperviseur différent), contraintes réglementaires et fenêtre d'interruption acceptable.

🏢 **Cas fictif — transport.** Un opérateur ferroviaire fictif, *RailEst*, doit libérer un datacenter vieillissant en 18 mois. Il classe 400 applications : 15 % sont retirées, 10 % gardées temporairement (logiciels de signalisation certifiés), 60 % rehostées par vagues vers OpenStack, 15 % replatformées (bases vers un service managé, fichiers vers du stockage objet). Le rehost libère le site dans les délais ; la transformation applicative se poursuit ensuite.

🏢 **Cas fictif — santé.** Un hôpital fictif garde sur son infrastructure actuelle un logiciel d'imagerie qualifié comme **dispositif médical**. Le déplacer imposerait une requalification par l'éditeur. La décision *Retain* est documentée avec une date de réexamen, liée à la prochaine version du logiciel.

### 1.8 Le replatforming en pratique

Le replatforming consiste à **adapter quelques briques** sans réécrire l'application.

| Composant | Avant | Après | Service OpenStack ou complément |
|---|---|---|---|
| Base de données | MySQL installé à la main sur une VM | Base gérée avec sauvegardes et réplication | Trove si qualifié, ou opérateur de base sur Kubernetes |
| Fichiers partagés | Export NFS d'un serveur | Partage géré | Manila (CephFS ou NFS) |
| Fichiers statiques, archives | Disque local | Stockage objet | Swift ou Ceph RGW (API S3) |
| Répartition de charge | HAProxy configuré à la main | Load balancer en libre-service | Octavia |
| Secrets | Fichier `.env` dans le dépôt | Gestionnaire de secrets | Barbican ou Vault |
| Journaux | Fichiers locaux | Collecte centralisée | Pile de journalisation (partie 13) |

:::caution[Vérifier la maturité avant de promettre un service]
Trove, Manila ou Octavia n'ont pas tous la même maturité ni les mêmes prérequis selon les déploiements. Un service n'entre au catalogue qu'une fois **qualifié** dans votre version (partie 5.9).
:::

### 1.9 La méthode Twelve-Factor et ses compléments modernes

Publiée en 2011 par des ingénieurs de Heroku, la méthode **Twelve-Factor App** décrit douze règles pour des applications adaptées au cloud. Elle reste une excellente grille de lecture.

| # | Facteur | Question de contrôle | Conséquence côté plateforme |
|---|---|---|---|
| 1 | Base de code | Un seul dépôt versionné, plusieurs déploiements ? | Pipelines identiques pour tous les environnements |
| 2 | Dépendances | Toutes déclarées et figées ? | Images reproductibles, SBOM |
| 3 | Configuration | Séparée du code, fournie par l'environnement ? | Variables, fichiers montés, gestionnaire de secrets |
| 4 | Services externes | BD, cache, file traités comme ressources attachables ? | Changer d'instance sans modifier le code |
| 5 | Build, release, run | Trois étapes séparées ? | Artefacts immuables, promotion entre environnements |
| 6 | Processus | Sans état local ? | Les VM ou pods peuvent être recréés à tout moment |
| 7 | Association de ports | L'application expose elle-même son port ? | Le load balancer cible un port connu |
| 8 | Concurrence | On ajoute des processus pour monter en charge ? | Montée en charge horizontale |
| 9 | Jetable | Démarrage rapide, arrêt propre sur `SIGTERM` ? | Maintenance et auto-scaling sans casse |
| 10 | Parité dev/prod | Environnements proches ? | Même image, même version de BD |
| 11 | Journaux | Écrits en flux sur la sortie standard ? | Collecte par la plateforme |
| 12 | Tâches d'administration | Exécutées comme des processus ponctuels du même build ? | Migrations de schéma reproductibles |

**Compléments indispensables en 2026 :**

| Complément | Pourquoi |
|---|---|
| **Identité de workload** | L'application s'authentifie avec une identité dédiée et révocable, pas avec un compte humain |
| **Secrets externalisés** | Une variable d'environnement peut fuiter dans un journal ou un dump : préférer un fichier monté ou un gestionnaire de secrets |
| **Chaîne d'approvisionnement** | Images signées, SBOM, scans de vulnérabilités, provenance vérifiable |
| **Télémétrie** | Métriques, traces et journaux corrélés (OpenTelemetry) |
| **Sondes de santé** | Points `liveness` et `readiness` pour que l'orchestrateur décide correctement |
| **Résilience** | Délais d'expiration, reprises avec attente croissante, coupe-circuit, opérations idempotentes |
| **API d'abord** | Contrats versionnés et documentés entre services |

```python
# Configuration : valeur non sensible par variable, secret par fichier monté
import os
from pathlib import Path

DB_HOST = os.environ["DB_HOST"]                       # facteur 3
DB_PASSWORD = Path(os.environ["DB_PASSWORD_FILE"]).read_text().strip()
# Le fichier est fourni par la plateforme (Barbican, Vault, secret Kubernetes)
# et n'est jamais versionné ni affiché dans les journaux.
```

### 1.10 Cloud, Big Data et IA

On parle de **Big Data** quand les données dépassent les outils classiques. On le décrit par les **5 V** : volume, vélocité (vitesse d'arrivée), variété (formats), véracité (fiabilité) et valeur.

```text
┌───────────────────────────────────────────────────────┐
│ VISUALISATION   Grafana, Superset                      │
├───────────────────────────────────────────────────────┤
│ ANALYSE / IA    Trino, Spark SQL, entraînement GPU     │
├───────────────────────────────────────────────────────┤
│ TRAITEMENT      Spark (lots), Flink (flux), Airflow    │
├───────────────────────────────────────────────────────┤
│ INGESTION       Kafka, connecteurs                     │
├───────────────────────────────────────────────────────┤
│ STOCKAGE        Objet S3 (Ceph RGW, Swift), blocs      │
├───────────────────────────────────────────────────────┤
│ INFRASTRUCTURE  OpenStack (VM, GPU, réseau) + K8s      │
├───────────────────────────────────────────────────────┤
│ GOUVERNANCE     catalogue, traçabilité, droits, RGPD   │
└───────────────────────────────────────────────────────┘
```

| Besoin | Brique OpenStack |
|---|---|
| Lac de données (*data lake*) | Ceph RGW (API S3) ou Swift |
| Disques de bases et de moteurs | Cinder sur Ceph RBD |
| Fichiers partagés | Manila |
| Clusters Kubernetes pour Spark ou Trino | CAPO ou Magnum avec driver Cluster API (partie 15) |
| GPU | Nova : passthrough PCI, vGPU, partitionnement selon le matériel ; Placement expose les ressources et les traits |

🔬 **Arbitrages à expliciter :** la *gravité des données* (on déplace le calcul vers les données, rarement l'inverse), le coût du trafic sortant chez un fournisseur public, le taux d'utilisation réel des GPU (un GPU acheté et inutilisé coûte cher) et la gouvernance (qui a le droit de lire quoi, combien de temps on garde).

🏢 **Cas fictif — énergie.** Un gestionnaire de réseau électrique fictif collecte plusieurs téraoctets de télémesures par jour. Il les stocke sur un cluster Ceph via l'API S3 et les traite avec Spark sur Kubernetes, dans son cloud privé, parce que le volume de données à relire chaque jour rendrait le trafic sortant coûteux chez un fournisseur public. Le calcul de ce coût fait partie du dossier de décision.

🏢 **Cas fictif — santé.** Un CHU fictif construit un entrepôt de données de santé sur OpenStack. Choisir OpenStack **ne rend pas l'hébergement conforme** : la certification HDS porte sur l'hébergeur et ses processus, et elle doit être obtenue ou fournie par un prestataire certifié (partie 12).

### 1.11 Atelier LAB-01 — Classer une application legacy

```text
Identifiant : LAB-01 | Niveau : débutant | Statut : proposé
Objectif : choisir une stratégie 7 R argumentée pour une application réelle ou fictive
Environnement : aucun (atelier papier ou tableur)
Préconditions : description de l'application, de ses dépendances et de ses contraintes
Étapes :
  1. Lister composants, versions d'OS, bases, flux entrants et sortants.
  2. Identifier contraintes : licence, certification, fenêtre d'interruption, données.
  3. Parcourir l'arbre de décision 1.7 et noter chaque réponse.
  4. Estimer effort, risques et bénéfice attendu.
  5. Comparer avec une API interactive et un traitement par lots : leurs besoins diffèrent-ils ?
Résultat attendu : une fiche d'une page — stratégie, justification, risques, prochaine étape.
Preuves : fiche datée, versionnée dans Git.
```

### À retenir

- Le cloud prolonge soixante ans de calcul partagé ; la virtualisation est son moyen dominant, **pas une obligation**.
- La définition NIST tient en cinq caractéristiques ; le **libre-service par API** est celle qui distingue un cloud d'un hébergement.
- Les **7 R** se décident application par application, avec des critères écrits.
- Migrer l'infrastructure ne transforme pas l'application.
- Les douze facteurs restent valables ; identité, secrets, supply chain et télémétrie les complètent.

---

## Partie 2 — Fondamentaux du cloud et architecture fonctionnelle

🎓→⚙️ **Junior à Intermédiaire** · ⏱️ ~50 min · Étape **COMPRENDRE**

**Objectifs.** Vous saurez :

- distinguer les modèles de déploiement et ce qu'ils garantissent réellement ;
- répartir les responsabilités entre fournisseur et client selon le modèle de service ;
- expliquer l'isolation multi-tenant et ses limites ;
- distinguer authentification, autorisation, annuaire et fédération ;
- décrire l'architecture fonctionnelle d'un cloud et la relier aux services OpenStack.

### 2.1 Deux questions à ne pas mélanger

- **Le modèle de service** (IaaS, PaaS, SaaS) répond à : *jusqu'où le fournisseur gère-t-il la pile ?*
- **Le modèle de déploiement** (public, privé, hybride…) répond à : *où vit l'infrastructure, qui l'exploite, et sous quel droit ?*

Une même organisation combine souvent plusieurs réponses : un SaaS public pour la messagerie, une IaaS privée pour le cœur de métier.

### 2.2 Les modèles de déploiement

| Modèle | Définition | Usage typique |
|---|---|---|
| **Public** | Infrastructure mutualisée entre clients, opérée par un fournisseur | Charges variables, projets rapides, dev/test |
| **Privé dédié** | Infrastructure réservée à une organisation, dans ses locaux | Contrôle fort, charges stables, contraintes spécifiques |
| **Privé managé** | Infrastructure réservée, opérée par un prestataire | Contrôle sans exploitation interne |
| **Communautaire** | Infrastructure partagée par des organisations ayant les mêmes contraintes | Recherche, santé multi-établissements, secteur public |
| **Hybride** | Combinaison de privé et public, avec interconnexion maîtrisée | Migration progressive, données sensibles séparées |
| **Multicloud** | Plusieurs fournisseurs utilisés en parallèle | Optimisation par service, héritage de fusions |

On parle aussi de **cloud souverain** : ce n'est pas un modèle technique supplémentaire mais une **propriété** (juridiction, contrôle opérationnel, qualification) qu'un cloud public ou privé peut avoir ou non.

> 💡 **Analogie filée : se garer en ville.**
> Le cloud public est un **parking public** : on paie à la minute et on ne choisit pas sa place.
> Le cloud privé est un **garage personnel** : cher à construire, mais on y range ce qu'on veut.
> L'hybride, c'est garder la voiture de collection au garage et garer les voitures des invités au parking.
> **Limite :** un parking public ne permet pas de choisir son quartier, alors qu'un fournisseur cloud permet de choisir sa **région**.

#### Cloud public

**Atouts :** pas d'achat de matériel, capacité disponible en minutes, catalogue de services managés très large, innovation rapide.

**Limites :** dépendance aux services propriétaires (*vendor lock-in*), coûts variables qui dérivent sans gouvernance (ressources oubliées, trafic sortant), moindre contrôle sur le matériel.

:::caution[Corrections d'idées reçues]
- **« Dans le cloud public, on ne sait pas où sont les données. »** Faux : on choisit une région, et la localisation peut être engagée contractuellement. La vraie question est la **juridiction** applicable au fournisseur (voir 2.4).
- **« Un fournisseur européen est automatiquement immunisé contre les lois extraterritoriales. »** Faux : cela dépend de son capital, de son contrôle effectif, de ses sous-traitants et de ses engagements. C'est ce que vérifient des qualifications comme SecNumCloud.
:::

#### Cloud privé

**Atouts :** contrôle du matériel, de l'hyperviseur et des configurations ; localisation démontrable ; performance prévisible ; personnalisation (GPU, réseaux spécifiques).

**Limites :** investissement initial, capacité finie, délais d'approvisionnement de plusieurs semaines à plusieurs mois, équipe d'exploitation compétente indispensable.

:::caution[Le « faux cloud privé »]
Des serveurs dans vos locaux ne font pas un cloud privé. Sans **API de provisionnement**, **libre-service**, **quotas** et **mesure**, vous avez un datacenter virtualisé. OpenStack existe précisément pour apporter ces propriétés.
:::

#### Cloud hybride

Le cloud hybride place chaque charge là où elle a le plus de sens. La frontière ne passe pas entre front-end et back-end mais entre **données soumises à contraintes** et données qui ne le sont pas.

```text
┌────────────────────────┐                ┌────────────────────────┐
│ CLOUD PUBLIC           │  VPN IPsec ou  │ CLOUD PRIVÉ OPENSTACK  │
│ Site vitrine, CDN      │  lien dédié    │ Base clients           │
│ Front-end élastique    │◄──────────────►│ Transactions           │
│ Pas de donnée sensible │                │ Données réglementées   │
└────────────────────────┘                └────────────────────────┘
```

Ses inconvénients sont **cumulatifs** : contraintes des deux mondes, coût et latence du lien, synchronisation des identités, surface d'attaque élargie. **N'allez vers l'hybride que si une contrainte objective l'impose.**

#### Multicloud

Trois situations dans l'ordre de fréquence réelle : multicloud **subi** après une fusion ; **optimisation** service par service ; **résilience** stratégique.

:::caution[Le multicloud n'assure pas la bascule automatique]
Utiliser deux fournisseurs ne garantit **aucune** reprise d'activité. Une bascule suppose des données répliquées, des déploiements reproductibles des deux côtés, un DNS et des identités prêts, et des exercices réguliers. Pour la plupart des organisations, un seul cloud bien exploité est plus simple, moins cher et aussi résilient. La portabilité repose sur les conteneurs et l'IaC, pas sur la duplication de tout.
:::

#### Cloud communautaire

Plusieurs organisations mutualisent une infrastructure parce qu'elles ont les mêmes contraintes : universités d'un réseau de recherche, établissements de santé d'un même territoire. Ce modèle **outille une communauté existante** ; sans gouvernance commune préalable (qui décide, qui finance, qui arbitre), il échoue.

### 2.3 Six dimensions à ne pas confondre

La plupart des débats « public ou privé ? » s'éclaircissent quand on sépare ces six dimensions **indépendantes** :

| Dimension | Question posée | Ce qu'elle n'implique pas |
|---|---|---|
| **Modèle de déploiement** | Public, privé, hybride, communautaire ? | Aucun texte n'impose directement un modèle |
| **Résidence** | Dans quel pays sont stockées les données ? | Ne dit rien du droit applicable au fournisseur |
| **Juridiction** | Quel droit s'applique au fournisseur et à sa maison mère ? | Ne se déduit pas de l'adresse du datacenter |
| **Certification** | Le fournisseur est-il audité sur un référentiel (ISO 27001, HDS) ? | Elle existe aussi en cloud public |
| **Qualification** | L'État reconnaît-il le service pour un usage (SecNumCloud) ? | Ne vaut que pour l'usage et le périmètre visés |
| **Contrôle des clés** | Qui détient et utilise les clés de chiffrement ? | Se traite indépendamment du modèle |

### 2.4 Ce que disent réellement les référentiels

:::note[Ceci n'est pas un avis juridique]
Les éléments suivants décrivent des référentiels publics. La qualification juridique de vos traitements relève de votre direction juridique et de votre délégué à la protection des données. Vérifiez toujours la version en vigueur.
:::

| Idée reçue | Ce que dit le texte |
|---|---|
| « Le RGPD impose un cloud privé, ou des données en France. » | Le RGPD n'impose ni modèle ni localisation nationale. Il encadre les **transferts hors de l'Union** (décision d'adéquation, clauses contractuelles types, règles d'entreprise contraignantes). |
| « PCI DSS exige un cloud privé. » | PCI DSS est un référentiel contractuel des réseaux de cartes. Il traite explicitement les environnements cloud ; des organisations conformes utilisent le cloud public. |
| « Les données de santé exigent un cloud privé. » | En France, le code de la santé publique impose un **hébergeur certifié HDS**. La liste publique des hébergeurs certifiés comprend des fournisseurs de cloud public. |
| « SecNumCloud est obligatoire pour toutes les banques. » | SecNumCloud est une **qualification** de l'ANSSI, exigée par la doctrine de l'État pour certaines données publiques sensibles. Le secteur financier est encadré par d'autres textes, notamment le règlement DORA. |

**Lois extraterritoriales.** Le *CLOUD Act* américain (2018) permet aux autorités des États-Unis d'exiger d'un fournisseur soumis à leur droit des données qu'il contrôle, où qu'elles soient stockées. La section 702 du *FISA* encadre la collecte de renseignement visant des personnes étrangères. D'autres États disposent de lois comparables. C'est la **juridiction** du fournisseur et le **contrôle effectif** des données et des clés qui déterminent l'exposition, pas l'adresse du datacenter.

**Neuf questions pour décider**, plutôt que de partir du secteur d'activité :

1. Quelle est la classification de la donnée ?
2. Une résidence est-elle exigée, et par quel texte précisément ?
3. Les transferts hors UE sont-ils autorisés, sous quel mécanisme ?
4. Une qualification de l'État est-elle exigée pour cet usage ?
5. Qui doit détenir et utiliser les clés de chiffrement ?
6. Quel droit d'audit le contrat doit-il prévoir ?
7. Quelle latence l'application supporte-t-elle ?
8. Le catalogue du fournisseur couvre-t-il le besoin ?
9. Quelle réversibilité faut-il garantir, en combien de temps ?

Un cloud privé devient la bonne réponse quand **plusieurs** de ces contraintes se cumulent au point qu'aucune offre du marché n'y répond, ou quand l'échelle et la stabilité de la charge le rendent économiquement plus intéressant. C'est une conclusion qu'on **démontre**.

### 2.5 Les modèles de service et la responsabilité partagée

> 💡 **Analogie : la pizza.**
> **Sur site** : vous faites tout, du four à la pâte. **IaaS** : on vous fournit la cuisine équipée, vous préparez la pizza. **PaaS** : on vous fournit la pâte et le four réglé, vous garnissez. **SaaS** : on vous livre la pizza.
> **Limite :** dans tous les cas, **vos données et vos accès restent votre responsabilité**, même avec un SaaS.

| Couche | Sur site | IaaS | CaaS | PaaS | SaaS |
|---|---|---|---|---|---|
| Données, comptes, droits d'accès | Client | Client | Client | Client | Client |
| Application | Client | Client | Client | Client | Fournisseur |
| Runtime, middleware | Client | Client | Client | Fournisseur | Fournisseur |
| Conteneurs, orchestrateur | Client | Client | Fournisseur | Fournisseur | Fournisseur |
| Système d'exploitation | Client | Client | Fournisseur | Fournisseur | Fournisseur |
| Virtualisation, réseau, stockage | Client | Fournisseur | Fournisseur | Fournisseur | Fournisseur |
| Matériel, datacenter | Client | Fournisseur | Fournisseur | Fournisseur | Fournisseur |

Autres familles en *aaS* : **DBaaS** (base gérée, ex. Trove), **LBaaS** (répartiteur de charge, ex. Octavia), **FaaS** (fonctions déclenchées par événement).

:::tip[Dans un cloud privé, le « fournisseur » est une équipe interne]
L'équipe plateforme joue le rôle du fournisseur. Écrivez la matrice de responsabilités : qui patche l'OS des VM invitées ? Qui sauvegarde les volumes ? Qui répond à 3 h du matin ? Sans ce document, chaque incident devient un conflit.
:::

### 2.6 Locataire unique et multi-locataire

Un **locataire** (*tenant*) est une entité qui possède des ressources isolées. Dans OpenStack, c'est le **projet**.

| Critère | Locataire unique | Multi-locataire |
|---|---|---|
| Isolation | Physique (matériel dédié) | Logique (hyperviseur, réseaux virtuels, politiques) |
| Coût | Élevé | Mutualisé |
| Capacité | Limitée au matériel dédié | Partagée, plus élastique |
| Standardisation | Faible, configurations sur mesure | Forte, mêmes versions pour tous |
| Risque principal | Sous-utilisation | Voisin bruyant, faille d'isolation |

OpenStack est multi-locataire par conception et permet aussi des formes d'isolation plus fortes : **agrégats d'hôtes** réservés à un projet, flavors privés, réseaux provider dédiés, voire bare metal avec Ironic.

> 💡 **Analogie** — Une maison individuelle contre un immeuble. **Limite :** dans un cloud, les « murs » sont logiciels ; leur solidité dépend des correctifs de l'hyperviseur et de la configuration réseau.

### 2.7 Identité, accès et Zero Trust

| Notion | Question | Exemple OpenStack |
|---|---|---|
| **Identité** | Qui est-ce ? | Utilisateur, groupe, compte de service |
| **Authentification** | Prouve-t-il qui il est ? | Mot de passe, MFA chez l'IdP, Application Credential |
| **Autorisation** | A-t-il le droit de faire cette action ? | Rôle sur un projet + politiques du service |
| **Annuaire** | Où sont stockées les identités ? | SQL Keystone, LDAP, Active Directory |
| **Fédération** | Qui authentifie, et comment l'identité est-elle transmise ? | OIDC ou SAML 2.0 depuis un IdP |

:::caution[LDAP n'est pas un protocole de fédération]
LDAP est un **protocole d'annuaire** : Keystone peut y lire des utilisateurs et des groupes. Il ne fournit ni authentification unique web ni assertions signées. L'authentification unique fédérée repose sur **OIDC** ou **SAML 2.0**, avec un fournisseur d'identité (Keycloak, ADFS, Entra ID…). La partie 12 détaille les deux approches.
:::

**Moindre privilège.** Chaque identité reçoit uniquement les droits nécessaires, sur le périmètre nécessaire, pour la durée nécessaire. On attribue les rôles à des **groupes**, pas à des personnes.

**Zero Trust.** L'ancien modèle « château fort » faisait confiance à tout ce qui était à l'intérieur du pare-feu : un attaquant entré avait tout. Le modèle **Zero Trust** (décrit par le NIST SP 800-207) vérifie chaque requête : identité, droits, contexte, et journalise.

```text
Requête ─► identité vérifiée ─► droit vérifié ─► contexte évalué ─► décision ─► journal
```

🏢 **Cas fictif — banque.** La banque fictive *Banque Hexa* fédère son cloud OpenStack avec son IdP d'entreprise : MFA exigée par l'IdP, groupes synchronisés, aucun compte humain local hormis un compte d'urgence (*break-glass*) scellé et audité. Les droits d'administration sont accordés temporairement par un outil de gestion des accès à privilèges.

### 2.8 L'architecture fonctionnelle d'un cloud

```text
┌────────────────────────────────────────────────┐
│ UTILISATEUR   Horizon, CLI, SDK, IaC, CI/CD    │
├────────────────────────────────────────────────┤
│ ACCÈS         Endpoints HTTPS, catalogue,      │
│               VIP, liaisons inter-cloud        │
├────────────────────────────────────────────────┤
│ SERVICES      Keystone, Nova, Neutron, Cinder, │
│               Glance, Heat, Octavia…           │
├────────────────────────────────────────────────┤
│ RESSOURCES    VM, volumes, réseaux virtuels,   │
│               ordonnancement (Placement)       │
├────────────────────────────────────────────────┤
│ INFRASTRUCTURE Serveurs, commutateurs, disques │
└────────────────────────────────────────────────┘
  TRANSVERSE : sécurité, performance, gestion, gouvernance
```

| Couche | Rôle | Équivalent OpenStack |
|---|---|---|
| Utilisateur | Interfaces de consommation | Horizon (ou Skyline), `openstack`, openstacksdk, Terraform |
| Accès | Points d'entrée, routage des appels | Catalogue Keystone, HAProxy et VIP, VPN pour l'inter-cloud |
| Services | Logique métier du cloud, orchestration | Services API ; Heat pour l'orchestration de ressources |
| Ressources | Objets virtuels et leur placement | Instances, volumes, ports ; Placement et ordonnanceur Nova |
| Infrastructure | Matériel physique | Computes, nœuds de stockage, réseau physique |
| Transverse | Sécurité, mesure, gestion | Barbican, journaux d'audit, Prometheus, CloudKitty |

| Service OpenStack | Rôle | Équivalent fonctionnel AWS |
|---|---|---|
| Keystone | Identité, catalogue | IAM |
| Nova | Machines virtuelles | EC2 |
| Neutron | Réseaux virtuels | VPC |
| Cinder | Volumes bloc | EBS |
| Glance | Images | AMI |
| Swift / Ceph RGW | Stockage objet | S3 |
| Heat | Orchestration | CloudFormation |
| Octavia | Répartition de charge | ELB |

Ces équivalences sont **fonctionnelles** : les API, limites et comportements diffèrent, et un outil écrit pour l'un ne fonctionne pas tel quel sur l'autre.

### 2.9 Gouvernance d'un cloud privé

Un cloud sans gouvernance devient vite un datacenter désordonné. Les éléments minimaux :

- **Catalogue de services** : flavors, images, types de volumes, réseaux proposés, avec leur niveau de service.
- **Quotas** par projet : instances, vCPU, RAM, volumes, Floating IP.
- **Étiquetage** : propriétaire, environnement, application, centre de coût.
- **Mesure et refacturation** : *showback* pour sensibiliser, *chargeback* pour refacturer (CloudKitty ou outillage externe).
- **Cycle de vie** : revue des ressources inactives, dates d'expiration pour les environnements temporaires.
- **Coût complet** du cloud privé : matériel amorti, énergie, locaux, support, licences, **personnel**, formation, outillage.

🏢 **Cas fictif — éducation.** Une université fictive donne à chaque laboratoire un projet avec des quotas, et à chaque cours de travaux pratiques un projet temporaire détruit en fin de semestre. Un rapport mensuel de consommation est envoyé aux responsables : la consommation inutile a baissé dès que les chiffres ont été visibles.

### 2.10 Atelier LAB-05 — Concevoir trois environnements isolés

L'atelier est conçu ici, puis exécuté après la partie 6 sur un lab Kolla.

```bash
# MODIFICATION LAB — profil d'administrateur de lab, jamais en production sans revue
export OS_CLOUD=lab-admin

# Un domaine pour l'application, trois projets, des groupes plutôt que des personnes
openstack domain create altair
for env in dev rec prod; do
  openstack project create --domain altair "app-$env"
done
openstack group create --domain altair app-devs
openstack group create --domain altair app-ops
openstack group create --domain altair app-auditors

# Rôles par périmètre (scope) : développeurs membres en dev, lecteurs en prod
openstack role add --group app-devs --group-domain altair \
  --project app-dev --project-domain altair member
openstack role add --group app-devs --group-domain altair \
  --project app-prod --project-domain altair reader
openstack role add --group app-ops --group-domain altair \
  --project app-prod --project-domain altair member
openstack role add --group app-auditors --group-domain altair \
  --project app-prod --project-domain altair reader

# Quotas différenciés — on vise le projet par son ID pour éviter toute ambiguïté de nom
DEV_ID=$(openstack project show --domain altair app-dev -f value -c id)
PROD_ID=$(openstack project show --domain altair app-prod -f value -c id)
openstack quota set --instances 10 --cores 20 --ram 40960 "$DEV_ID"
openstack quota set --instances 30 --cores 60 --ram 122880 "$PROD_ID"
```

**Pourquoi ces commandes :** le domaine `altair` regroupe les identités de l'organisation ; les rôles s'attribuent à un **groupe**, sur un **projet** (le *scope*). Un même groupe peut être `member` dans un projet et `reader` dans un autre.

**Résultats attendus :** `openstack role assignment list --names --project app-prod --project-domain altair` liste trois affectations. Test négatif : un membre de `app-devs` qui tente de créer une instance dans `app-prod` reçoit une erreur **403** (interdit par la politique).

**Nettoyage :** supprimer les projets puis les groupes, uniquement ceux créés par l'atelier.

### À retenir

- Modèle de service et modèle de déploiement sont deux questions différentes.
- Région choisie ≠ juridiction maîtrisée ; fournisseur européen ≠ immunité automatique ; multicloud ≠ bascule automatique.
- Aucun texte n'impose un cloud privé : on part des contraintes, pas du secteur.
- LDAP est un annuaire, OIDC et SAML sont des protocoles de fédération.
- Rôles affectés à des groupes, sur un périmètre, au strict nécessaire.

---

## Partie 3 — Écosystème cloud et OpenStack fin 2026

🎓→⚙️ **Junior à Intermédiaire** · ⏱️ ~40 min · Étape **COMPRENDRE**

**Objectifs.** Vous saurez :

- situer les grands fournisseurs publics et leurs équivalences fonctionnelles avec OpenStack ;
- distinguer virtualisation, IaaS et gestion de cloud parmi les solutions privées ;
- lire le cycle de vie d'OpenStack (versions, SLURP, maintenance, avis de sécurité) ;
- comparer les outils et distributions de déploiement ;
- rédiger une décision d'architecture argumentée (ADR).

### 3.1 Les fournisseurs de cloud public

Les montants de parts de marché varient selon les cabinets d'étude et les périmètres mesurés ; retenez les positions relatives et vérifiez les chiffres à la source avant de les citer.

| Fournisseur | Repères | Points forts | Points d'attention |
|---|---|---|---|
| **AWS** | Lancé en 2006 (S3, EC2), leader historique | Catalogue le plus large, maturité, écosystème | Complexité tarifaire, trafic sortant, soumis au droit américain |
| **Microsoft Azure** | Disponible depuis 2010 | Intégration Microsoft (Entra ID, Microsoft 365), présence entreprise | Tarification complexe, soumis au droit américain |
| **Google Cloud** | Offre IaaS généralisée vers 2012–2013 | Données et IA, réseau, Kubernetes (GKE) | Couverture entreprise moindre, soumis au droit américain |
| **Alibaba Cloud** | Lancé en 2009, leader en Chine | Présence en Asie | Soumis au droit chinois (loi sur le renseignement de 2017) |
| **OVHcloud** | Société française fondée en 1999 | Tarifs prévisibles, trafic souvent inclus, **Public Cloud construit sur OpenStack**, offre qualifiée SecNumCloud (selon périmètre) | Catalogue de services managés plus restreint |

Autres acteurs européens à connaître : Scaleway, OUTSCALE (Dassault Systèmes), Infomaniak (Suisse, cloud public sur OpenStack), Open Telekom Cloud (Deutsche Telekom, construit sur OpenStack), Cleura. La liste des offres qualifiées SecNumCloud évolue : consultez le catalogue de l'ANSSI à la date de votre projet, **offre par offre**.

:::tip[Pourquoi OVHcloud et Infomaniak intéressent un utilisateur d'OpenStack]
Leurs clouds publics exposent les API OpenStack. Les compétences, scripts et modules IaC écrits pour votre cloud privé y sont largement réutilisables : c'est un argument concret de **réversibilité** et de stratégie hybride.
:::

**Équivalences fonctionnelles (et non interchangeabilité) :**

| Besoin | OpenStack | AWS | Azure | Google Cloud |
|---|---|---|---|---|
| Identité | Keystone | IAM | Entra ID + RBAC | Cloud IAM |
| VM | Nova | EC2 | Virtual Machines | Compute Engine |
| Réseau | Neutron | VPC | VNet | VPC |
| Bloc | Cinder | EBS | Managed Disks | Persistent Disk |
| Objet | Swift / Ceph RGW | S3 | Blob Storage | Cloud Storage |
| Load balancer | Octavia | ELB | Load Balancer | Cloud Load Balancing |
| Orchestration | Heat | CloudFormation | ARM / Bicep | Deployment Manager / Infrastructure Manager |
| Kubernetes | CAPO, Magnum | EKS | AKS | GKE |

### 3.2 Les solutions de cloud privé

Trois niveaux à ne pas confondre :

```text
┌───────────────────────────────────────────────────────┐
│ GESTION DE CLOUD  libre-service, multi-tenant, API,   │
│                   quotas, catalogue, mesure           │  ← OpenStack, Cloud Director
├───────────────────────────────────────────────────────┤
│ IaaS / ORCHESTRATION DE VIRTUALISATION                │  ← vCenter, SCVMM, Proxmox VE
├───────────────────────────────────────────────────────┤
│ HYPERVISEUR       KVM, ESXi, Hyper-V                   │
└───────────────────────────────────────────────────────┘
```

| Solution | Nature | Remarques |
|---|---|---|
| **VMware Cloud Foundation / Cloud Director** | Pile propriétaire complète | Depuis le rachat par Broadcom (finalisé fin 2023), passage aux souscriptions groupées et fin des licences perpétuelles ; de nombreuses organisations et associations professionnelles ont publiquement signalé de fortes hausses de coûts. Chiffrez sur **vos** contrats. |
| **Hyper-V / System Center (SCVMM)** | Virtualisation Microsoft et gestion | Cohérent dans un environnement Microsoft |
| **Proxmox VE** | Gestion de virtualisation KVM et conteneurs LXC | Très apprécié pour les petites et moyennes infrastructures ; libre-service multi-tenant plus limité qu'OpenStack |
| **OpenNebula** | Gestion de cloud open source, plus légère | Plus simple à opérer, écosystème plus restreint |
| **OpenStack** | Gestion de cloud open source modulaire | Le plus complet en multi-tenant, API et services ; exige une vraie compétence d'exploitation |

> 💡 **Analogie** — L'hyperviseur est le moteur, la gestion de virtualisation est le tableau de bord, la gestion de cloud est l'agence de location qui laisse les clients prendre une voiture eux-mêmes avec leur badge et leur forfait.
> **Limite :** une agence de location ne gère pas la sécurité des passagers ; un cloud doit, lui, isoler strictement ses clients.

### 3.3 OpenStack : gouvernance et cycle de vie

**Origine.** OpenStack naît en juillet 2010 de l'association du calcul de la NASA (projet Nebula) et du stockage objet de Rackspace (Cloud Files, devenu Swift). Le projet est sous licence Apache 2.0, gouverné par un comité technique élu. La fondation qui l'héberge, devenue OpenInfra Foundation, a annoncé en 2025 son rattachement à la Linux Foundation.

**Cadence.** Une version tous les six mois, nommée par année et numéro, avec un nom de code alphabétique :

| Version | Nom | SLURP |
|---|---|---|
| 2023.1 | Antelope | Oui |
| 2023.2 | Bobcat | Non |
| 2024.1 | Caracal | Oui |
| 2024.2 | Dalmatian | Non |
| 2025.1 | Epoxy | Oui |
| 2025.2 | Flamingo | Non |
| 2026.1 | Gazpacho | Oui |
| **2026.2** | **Hibiscus** | Non |

**SLURP** (*Skip Level Upgrade Release Process*) : les versions `.1` permettent de passer directement de l'une à la suivante (par exemple de 2026.1 à 2027.1) sans installer la version intermédiaire. Une organisation en 2026.2 Hibiscus montera donc vers 2027.1 de façon classique, sans saut.

**Phases de maintenance.** Une série est d'abord *maintained* (correctifs publiés par la communauté), puis *unmaintained* (branche ouverte, correctifs non garantis), puis *end of life*. Les **avis de sécurité** (OSSA) sont publiés pour les séries maintenues.

**Microversions.** Les API de Nova, Cinder, Placement ou Ironic évoluent par **microversions** : un client demande explicitement une version d'API, ce qui garantit un comportement stable même quand le serveur évolue.

```bash
# LECTURE SEULE — connaître la plage de microversions supportée par Nova
openstack --os-cloud lab-operator versions show --service compute
```

### 3.4 Outils et distributions de déploiement

OpenStack est gratuit, mais l'installer et le faire vivre est complexe. Plusieurs outils et distributions s'en chargent.

> 💡 **Analogie** — Comme Linux : on peut compiler le noyau soi-même, ou prendre une distribution qui assemble, teste et supporte l'ensemble.
> **Limite :** changer de distribution Linux est simple ; changer d'outil de déploiement OpenStack sur une plateforme en production est un projet de migration.

| Outil / distribution | Modèle | Pour qui | Statut fin 2026 |
|---|---|---|---|
| **Kolla-Ansible** | Services en conteneurs, déployés par Ansible | Équipes qui veulent l'upstream reproductible | **Parcours principal de ce guide** |
| **Kayobe** | Kolla-Ansible + provisionnement bare metal (Bifrost) | Déploiements de bout en bout sur serveurs nus | Actif |
| **OpenStack-Ansible** | Services en conteneurs LXC ou directement sur l'hôte | Équipes à l'aise avec Ansible, besoin de souplesse | Actif |
| **OpenStack-Helm** | Services sur Kubernetes via Helm | Équipes très Kubernetes | Actif |
| **Canonical Sunbeam** | Plan de contrôle sur Kubernetes, paquets snap | Environnements Ubuntu, support Canonical | Successeur de Charmed OpenStack |
| **Mirantis MOSK** | OpenStack sur Kubernetes, support commercial | Entreprises avec contrat Mirantis | Commercial |
| **Red Hat RHOSP 17.1** | TripleO / Director | Parcs existants | **Dernière version fondée sur TripleO** — parcours legacy |
| **Red Hat RHOSO 18** | Plan de contrôle sur OpenShift, data plane géré par Ansible | Clients Red Hat | Successeur de RHOSP |

:::caution[TripleO n'est plus un parcours pour un nouveau déploiement]
Le projet TripleO a été retiré en amont et RHOSP 17.1 est la dernière version Red Hat à l'utiliser. Les concepts restent utiles pour exploiter l'existant (annexe A). Pour un nouveau projet communautaire, ce guide utilise Kolla-Ansible ; pour un projet Red Hat, suivez RHOSO et sa documentation.
:::

### 3.5 SaaS et PaaS : deux illustrations

**Salesforce (SaaS).** Fondé en 1999, pionnier du logiciel en ligne par abonnement, multi-locataire. Ses « clouds » (Sales, Service, Marketing, Commerce…) sont des produits SaaS, pas des infrastructures. Il illustre ce qu'un client **ne gère plus** : serveurs, mises à jour, disponibilité — mais il garde ses données, ses accès et sa configuration.

**OpenShift (PaaS Kubernetes).** Plateforme Kubernetes de Red Hat, avec construction d'images, multi-locataire, opérateurs et outillage GitOps. Deux montages à ne pas confondre :

```text
OpenShift SUR OpenStack                OpenStack SUR OpenShift (RHOSO)
┌─────────────────────┐                ┌─────────────────────┐
│ Applications        │                │ VM des locataires   │
├─────────────────────┤                ├─────────────────────┤
│ OpenShift           │                │ Services OpenStack  │
├─────────────────────┤                │ (conteneurs)        │
│ VM fournies par     │                ├─────────────────────┤
│ OpenStack (IaaS)    │                │ OpenShift           │
└─────────────────────┘                └─────────────────────┘
OpenStack fournit les VM               OpenShift héberge le plan de contrôle
à un cluster Kubernetes                d'OpenStack
```

### 3.6 Grille de choix

| Critère | Questions |
|---|---|
| Support | Qui répond en cas d'incident majeur ? Contrat, communauté, prestataire ? |
| Coût total | Matériel, licences, support, personnel, formation, outillage, sur 5 ans |
| Compétences | L'équipe sait-elle exploiter cette pile ? Peut-elle recruter ? |
| Matériel | Serveurs et réseau compatibles ? Matrice de support ? |
| Compatibilité | Services nécessaires disponibles et maintenus dans la version visée ? |
| Migration | Outils pour importer l'existant (VMware, physique) ? |
| Réversibilité | Données et automatisations exportables ? Format ouvert ? |
| Exploitation | Mises à niveau, correctifs, sauvegardes : procédure documentée et testée ? |

### 3.7 Atelier — Rédiger une ADR de choix de plateforme

Pour le Groupe Altair (fictif), qui possède un parc VMware et des exigences d'isolation entre filiales :

```markdown
# ADR-01 — Outil de déploiement du cloud privé

## Contexte
120 applications sur VMware, renouvellement de contrat dans 18 mois,
exigence d'isolation entre trois filiales, équipe de 6 ingénieurs Linux.

## Contraintes
Support 24/7 souhaité pour la production ; budget plafonné ;
réversibilité exigée par la direction.

## Options étudiées
1. Rester sur VMware (renouvellement)
2. OpenStack avec Kolla-Ansible + prestataire de support
3. Distribution commerciale (RHOSO ou Sunbeam avec support éditeur)
4. Proxmox VE

## Décision
Option 2 pour le lab et la préproduction ; réévaluation de l'option 3
avant la production, sur la base du coût de support réel.

## Conséquences
Montée en compétences de l'équipe ; BOM et procédures à maintenir ;
dépendance à un prestataire à contractualiser.

## Risques
Compétences OVN et Ceph rares ; capacité de l'équipe à tenir l'astreinte.

## Critères de révision
Résultats des tests de résilience en préproduction ; offre de support reçue.

## Preuves
Comparatif de coûts, résultats du LAB-04 et du LAB-16.
```

### À retenir

- Les équivalences entre clouds sont fonctionnelles, pas des compatibilités d'API.
- Virtualisation, IaaS et gestion de cloud sont trois niveaux distincts.
- OpenStack sort deux versions par an ; les versions `.1` sont SLURP ; 2026.2 Hibiscus est la référence de ce guide.
- TripleO relève de l'historique ; Kolla-Ansible est le fil conducteur ; RHOSO est la voie Red Hat.
- Un choix de plateforme s'écrit dans une ADR, avec ses risques et ses critères de révision.

---

## Partie 4 — Socle Linux, virtualisation, réseau, stockage et middleware

⚙️ **Intermédiaire** · ⏱️ ~60 min · Étape **COMPRENDRE**

**Objectifs.** Vous saurez :

- expliquer le rôle de KVM, QEMU et libvirt, et les formats de disques ;
- distinguer machine virtuelle et conteneur, et situer Docker, Podman, Compose et Kubernetes ;
- raisonner en couches réseau, VLAN, overlay et MTU ;
- choisir un mode de stockage et lire ses métriques (IOPS, débit, latence) ;
- comprendre la messagerie RPC et les bases de données utilisées par OpenStack.

Cette partie se concentre sur ce qui est **utile pour OpenStack**. Les fondamentaux réseau génériques sont approfondis dans les guides réseau du site.

### 4.1 Virtualisation

#### Pourquoi la virtualisation a gagné

Au début des années 2000, la plupart des serveurs physiques étaient faiblement utilisés. La virtualisation a permis de consolider plusieurs serveurs sur une même machine, d'isoler les applications, de déplacer une VM à chaud, de prendre des instantanés et de provisionner en minutes.

> 💡 **Analogie** — Un immeuble découpé en appartements : la même surface loge beaucoup plus de familles.
> **Limite :** si toutes les familles font la lessive à la même heure, la chaudière sature : c'est la **contention**, qu'il faut mesurer (partie 13).

#### KVM, QEMU, libvirt : trois rôles distincts

```text
┌──────────────────────────────────────────┐
│ nova-compute                             │  décide (OpenStack)
├──────────────────────────────────────────┤
│ libvirt (API, définitions XML)           │  gère le cycle de vie
├──────────────────────────────────────────┤
│ QEMU (un processus par VM)               │  émule les périphériques
├──────────────────────────────────────────┤
│ KVM (module du noyau Linux)              │  exécute le CPU virtuel
├──────────────────────────────────────────┤
│ Matériel avec Intel VT-x / AMD-V         │
└──────────────────────────────────────────┘
```

- **KVM** transforme le noyau Linux en hyperviseur de type 1 grâce aux extensions matérielles.
- **QEMU** fournit les périphériques virtuels (disques, cartes réseau) ; chaque VM est un processus QEMU.
- **libvirt** offre une API stable et décrit chaque VM dans un document XML. Nova pilote libvirt.

| Type d'hyperviseur | Exemples | Usage |
|---|---|---|
| Type 1 (sur le matériel) | KVM, ESXi, Hyper-V | Production |
| Type 2 (sur un OS hôte) | VirtualBox, VMware Workstation | Poste de travail, découverte |

#### Formats, pilotes et performances

| Format | Caractéristiques | Usage typique |
|---|---|---|
| **RAW** | Image brute, simple, performante | Recommandé avec Ceph RBD (clones copy-on-write) |
| **QCOW2** | Allocation à la demande, instantanés internes | Disque local, téléchargement d'images |
| **VMDK** | Format VMware | Import lors d'une migration (à convertir) |

- **VirtIO** : pilotes paravirtualisés pour disque et réseau. Indispensables à la performance ; à installer dans les images Windows (partie 11).
- **NUMA** : sur un serveur multi-processeur, chaque processeur a sa mémoire « proche ». Une VM placée à cheval sur deux nœuds NUMA perd en performance (partie 7).
- **Virtualisation imbriquée** (*nested*) : faire tourner KVM dans une VM. Utile en lab, dépend du processeur et de l'hyperviseur hôte, déconseillée pour mesurer des performances.

```bash
# LECTURE SEULE — vérifier qu'un hôte peut faire de la virtualisation matérielle
grep -Ec '(vmx|svm)' /proc/cpuinfo        # > 0 : extensions présentes
ls -l /dev/kvm                            # le périphérique doit exister
cat /sys/module/kvm_intel/parameters/nested 2>/dev/null \
  || cat /sys/module/kvm_amd/parameters/nested   # Y ou 1 : nested activé
```

### 4.2 Conteneurisation

#### Namespaces et cgroups

Un conteneur n'est pas une VM : c'est un **processus isolé** qui partage le noyau de l'hôte. L'isolation repose sur deux mécanismes du noyau Linux.

| Mécanisme | Rôle | Exemples |
|---|---|---|
| **Namespaces** | Ce que le processus **voit** | `pid`, `net`, `mnt`, `uts`, `ipc`, `user`, `cgroup` |
| **cgroups v2** | Ce que le processus **consomme** | Limites CPU, mémoire, I/O ; mesure de pression |

> 💡 **Analogie** — Un open space avec des cloisons (namespaces) et des compteurs individuels de chauffage et d'électricité (cgroups).
> **Limite :** tout le monde partage le même bâtiment (le noyau). Une faille du noyau concerne tous les occupants, ce qui explique pourquoi l'isolation d'une VM reste plus forte.

```bash
# MODIFICATION LAB — un espace de noms réseau isolé, puis nettoyage
sudo ip netns add demo
sudo ip netns exec demo ip link show     # seule l'interface lo apparaît
sudo ip netns delete demo
```

#### LXC, LXD, Incus, OCI, Docker, Podman

- **LXC** : conteneurs « système » (un OS complet dans un conteneur). **LXD** l'a enrichi ; **Incus** est un fork communautaire de LXD apparu en 2023.
- **OCI** : standard ouvert des images et des runtimes de conteneurs.
- **Docker** a popularisé les conteneurs applicatifs (2013) ; **containerd** est son runtime ; **Podman** est une alternative sans démon, compatible OCI.
- Kolla-Ansible exécute les services OpenStack dans des conteneurs (Docker ou Podman selon la configuration).

| Aspect | Machine virtuelle | Conteneur |
|---|---|---|
| Noyau | Propre à chaque VM | Partagé avec l'hôte |
| Démarrage | Dizaines de secondes à minutes | Secondes ou moins |
| Isolation | Forte (frontière matérielle virtualisée) | Plus faible, à durcir |
| Densité | Dizaines par serveur | Centaines par serveur |

#### Orchestrateurs

**Docker Compose** décrit plusieurs conteneurs sur **un seul hôte**. Ce n'est pas un orchestrateur distribué : il ne déplace rien en cas de panne de la machine.

```yaml
# compose.yaml — exemple de lab ; images figées, secret lu depuis un fichier
services:
  web:
    image: docker.io/library/nginx:1.27.3
    ports:
      - "8080:80"
  db:
    image: docker.io/library/postgres:17.2
    environment:
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
    secrets:
      - db_password
secrets:
  db_password:
    file: ./secrets/db_password.txt   # fichier hors Git, droits 600
```

La clé `version:` en tête des anciens fichiers Compose est historique et inutile avec la spécification actuelle.

- **Docker Swarm / UCP** : orchestration Docker historique, peu utilisée pour les nouveaux projets.
- **Rancher** : gestion de plusieurs clusters Kubernetes.
- **Kubernetes** : orchestrateur distribué de référence (pods, deployments, services, ingress, namespaces). La partie 15 détaille Kubernetes sur OpenStack.

**Conteneurs et CI/CD :** code versionné → construction d'une image → tests et scans → signature → publication dans un registre → déploiement. Les images sont **immuables** : on ne corrige pas un conteneur en place, on en déploie une nouvelle version.

### 4.3 Réseau

#### Modèles OSI et TCP/IP

> 💡 **Analogie** — Un colis international : le contenu (application), l'emballage et la langue (présentation), le suivi de la livraison (transport), l'adresse postale (réseau), l'étiquette du transporteur local (liaison), le camion et la route (physique).
> **Limite :** les protocoles réels ne respectent pas strictement les sept couches ; TLS, par exemple, se place entre transport et application.

| Couche OSI | Exemples | Unité de données | Ce qui compte pour OpenStack |
|---|---|---|---|
| 7 Application | HTTP, DNS, SSH | Message | API REST, metadata |
| 6 Présentation | TLS, JSON | — | Chiffrement des endpoints |
| 5 Session | — | — | Peu utile en pratique |
| 4 Transport | TCP, UDP | Segment / datagramme | VXLAN et Geneve circulent en UDP |
| 3 Réseau | IPv4, IPv6, ICMP | Paquet | Sous-réseaux, routeurs, Floating IP |
| 2 Liaison | Ethernet, VLAN | Trame | Ports, bridges, adresses MAC |
| 1 Physique | Câbles, optiques | Bits | Liens agrégés, redondance |

**Diffusion :** *unicast* (un vers un), *broadcast* (un vers tous, utilisé par ARP et DHCP), *multicast* (un vers un groupe).

#### Routage, DHCP, DNS

```bash
# LECTURE SEULE — table de routage et adresses d'un hôte Linux
ip route show
ip -br address
```

- **Routage** : statique, ou dynamique avec **OSPF** (interne) et **BGP** (entre systèmes autonomes, et de plus en plus dans les datacenters).
- **DHCP** suit le cycle DORA : *Discover*, *Offer*, *Request*, *Acknowledge*. Avec ML2/OVN, OVN répond lui-même aux requêtes DHCP des VM.
- **DNS** : indispensable à OpenStack (endpoints, certificats). Un DNS défaillant produit des erreurs trompeuses dans tous les services.
- **IPv6** : supporté par Neutron (SLAAC, DHCPv6, délégation de préfixe) ; à prévoir dès la conception.

#### SDN, NFV, OpenFlow

| Terme | Signification |
|---|---|
| **SDN** | Séparer le plan de contrôle (décisions) du plan de données (acheminement), et programmer le réseau par logiciel |
| **NFV / VNF** | Remplacer des boîtiers réseau (pare-feu, routeur, load balancer) par des fonctions logicielles |
| **OpenFlow** | Protocole qui programme les tables de flux d'un commutateur ; Open vSwitch l'utilise |

#### VLAN, liens agrégés et bridges

Un **VLAN** (IEEE 802.1Q) découpe un réseau physique en réseaux logiques isolés, identifiés par un numéro de 1 à 4094.

| Mode de port | Rôle |
|---|---|
| *Access* | Le port appartient à un seul VLAN, trames non étiquetées |
| *Trunk* | Le port transporte plusieurs VLAN, trames étiquetées |
| *Hybrid* | Mélange (terminologie de certains constructeurs) |

- **Bond / LACP** (802.3ad) : agréger plusieurs liens pour la redondance et le débit.
- **Bridge Linux** : commutateur logiciel dans le noyau. **Open vSwitch** : commutateur logiciel programmable (partie 9).

#### Underlay, overlay et MTU

Le nombre de VLAN est limité et chaque VLAN doit être configuré sur les commutateurs. Les **réseaux overlay** encapsulent les trames des VM dans des paquets IP qui circulent sur le réseau physique (l'*underlay*).

| Encapsulation | Identifiants | Usage dans OpenStack |
|---|---|---|
| **GRE** | — | Historique |
| **VXLAN** (UDP 4789) | 24 bits, ~16 millions | Réseaux de projet avec ML2/OVS |
| **Geneve** (UDP 6081) | 24 bits + options extensibles | **Réseaux de projet avec ML2/OVN** |

:::caution[VXLAN n'est pas « le » standard d'OpenStack]
Le type d'overlay dépend du pilote réseau : VXLAN est courant avec ML2/OVS, **Geneve** est utilisé par ML2/OVN, que retient ce guide. Le pilote ML2/LinuxBridge a été retiré en 2025.1.
:::

```text
┌───────────────────────────────────────────────────┐
│ Ethernet + IP + UDP de l'underlay (hôte à hôte)   │
│ En-tête Geneve (identifiant de réseau + options)  │
│   └─ Trame Ethernet d'origine de la VM            │
└───────────────────────────────────────────────────┘
```

**La MTU, source d'incidents classiques.** L'encapsulation ajoute des octets. Avec une MTU de 1500 sur l'underlay, Neutron attribue typiquement une MTU d'environ **1442** aux réseaux Geneve et **1450** aux réseaux VXLAN. Si une VM envoie des paquets plus grands que la MTU réelle du chemin, les petits échanges passent mais les gros transferts bloquent : SSH se connecte, puis se fige dès qu'on affiche un long fichier. La solution durable est une MTU plus grande sur l'underlay (souvent 9000) et une valeur cohérente partout (partie 9).

> 💡 **Analogie** — Mettre une lettre dans une enveloppe, puis dans un colis : le colis doit être plus grand que la lettre.
> **Limite :** contrairement à la Poste, le réseau ne prévient pas toujours qu'un colis est trop gros ; il le jette parfois sans message.

**BGP et EVPN** : dans les grands datacenters, l'underlay est souvent routé (BGP) et les overlays peuvent être annoncés par EVPN. OpenStack sait s'intégrer à ces architectures (partie 9.8).

### 4.4 Stockage

#### Trois modes d'accès

| Mode | Principe | Protocoles | Usage | Service OpenStack |
|---|---|---|---|---|
| **Bloc** | Un disque brut que l'OS formate | iSCSI, FC, NVMe-oF, RBD | Bases, disques système | Cinder |
| **Fichier** | Arborescence partagée | NFS, SMB, CephFS | Partages applicatifs | Manila |
| **Objet** | Objets + métadonnées via HTTP | S3, Swift | Archives, sauvegardes, data lake | Swift, Ceph RGW |

> 💡 **Analogies** — Le **bloc** est un coffre vide que vous aménagez à votre façon. Le **fichier** est une bibliothèque rangée par rayons. L'**objet** est un vestiaire : on vous remet un ticket, vous récupérez l'objet avec ce ticket.
> **Limite :** un vestiaire ne permet pas de modifier un manteau sur place ; en stockage objet, on réécrit l'objet entier.

#### Mécanismes

- **DAS** : disques attachés au serveur. Simples et rapides, non partagés.
- **NAS** : serveur de fichiers en réseau.
- **SAN** : réseau dédié au stockage bloc.
- **SDS** (*Software-Defined Storage*) : logiciel distribué sur des serveurs standards. **Ceph** fournit bloc, fichier et objet dans un même cluster (partie 10).

#### Lire une performance de stockage

| Métrique | Définition | Question associée |
|---|---|---|
| **IOPS** | Opérations d'entrée-sortie par seconde | Combien de petites lectures/écritures ? (bases de données) |
| **Débit** | Volume par seconde (Mo/s) | Combien de données en flux ? (sauvegardes, vidéo) |
| **Latence** | Temps d'une opération (ms ou µs) | Combien de temps attend l'application ? |

Ces trois valeurs dépendent de la taille des blocs, de la profondeur de file et du mélange lecture/écriture : un chiffre d'IOPS sans ces paramètres ne veut rien dire.

**Allocation fine** (*thin provisioning*) : on alloue plus d'espace que disponible, en pariant que tout ne sera pas consommé ; à surveiller de près.
**Réplication et sauvegarde** ne sont pas la même chose : la réplication recopie aussi une suppression accidentelle ou un chiffrement par rançongiciel ; seule une sauvegarde isolée et testée protège de ces cas (partie 14).

### 4.5 Messagerie : AMQP et RabbitMQ

Les services OpenStack communiquent entre eux par **RPC** (appel de procédure à distance) au-dessus d'une file de messages, via la bibliothèque **oslo.messaging**.

> 💡 **Analogie** — Un restaurant : le serveur pose la commande sur la pique de la cuisine, le cuisinier la prend quand il est libre.
> **Limite :** si la pique tombe (le broker), plus aucune commande ne circule entre la salle et la cuisine : la messagerie est un composant critique à rendre hautement disponible.

| Élément AMQP | Rôle |
|---|---|
| *Producer* | Publie un message |
| *Exchange* | Reçoit et route selon des règles |
| *Binding* | Relie un exchange à une file |
| *Queue* | Stocke les messages |
| *Consumer* | Lit et traite les messages |

```text
nova-api ──► exchange ──(binding)──► file "conductor" ──► nova-conductor
```

**Deux modes RPC :** `cast` (envoi sans attendre de réponse) et `call` (attente d'une réponse, avec délai d'expiration).

:::note[Précision sur les versions du protocole]
RabbitMQ implémente historiquement **AMQP 0-9-1** ; le standard ISO/IEC 19464 correspond à **AMQP 1.0**, que RabbitMQ 4.x prend en charge nativement. OpenStack utilise RabbitMQ via oslo.messaging.
:::

**Notions à maîtriser pour la production :**

- **Files quorum** : répliquées par consensus Raft sur une majorité de nœuds. Les anciennes files classiques « mirroirées » ont été **supprimées dans RabbitMQ 4.0** : toute procédure utilisant `ha-mode` est obsolète (parties 7 et 13).
- **Reprises et idempotence** : un message peut être livré deux fois ; le traitement doit le supporter.
- **Contre-pression** (*backpressure*) : quand les consommateurs ne suivent pas, les files grossissent ; il faut le voir avant la saturation mémoire ou disque.

### 4.6 Bases de données

| Famille | Exemples | Usage |
|---|---|---|
| **Relationnelle** | MariaDB, MySQL, PostgreSQL | Données structurées, transactions |
| **Clé-valeur** | Redis, Valkey, Memcached | Cache, sessions |
| **Colonnes** | Cassandra, ScyllaDB | Très gros volumes en écriture |
| **Documents** | MongoDB, CouchDB | Données semi-structurées |
| **Graphes** | Neo4j | Relations complexes |

**Pour le plan de contrôle d'OpenStack**, la base de référence est **MariaDB avec Galera** (réplication synchrone multi-primaire, partie 7), fournie par l'outil de déploiement. Ne présentez pas PostgreSQL comme une alternative universelle pour les bases internes des services : la compatibilité dépend des projets et des outils de déploiement. PostgreSQL reste un excellent choix **pour les applications des locataires**.

**Memcached** sert de cache à Keystone et à plusieurs services (validation des jetons, notamment).

🏢 **Cas fictif — banque.** *Banque Hexa* héberge sur OpenStack une base PostgreSQL pour ses transactions (cohérence forte) et un cluster Cassandra pour l'historique consulté en masse. Les deux reposent sur des volumes Cinder de classes différentes (partie 10).

### 4.7 Atelier LAB-02 — KVM et réseaux Linux en bac à sable

```text
Identifiant : LAB-02 | Niveau : débutant | Statut : proposé
Objectif : démarrer une VM KVM et construire un bridge avec VLAN dans des espaces de noms
Environnement : VM ou poste Linux dédié, jamais un hôte de production
Préconditions : /dev/kvm présent, paquets qemu-kvm, libvirt, virtinst, iproute2
```

```bash
# MODIFICATION LAB — bridge avec filtrage VLAN entre deux espaces de noms
sudo ip netns add ns1
sudo ip netns add ns2
sudo ip link add br-lab type bridge vlan_filtering 1
sudo ip link set br-lab up

for n in 1 2; do
  sudo ip link add "veth$n" type veth peer name "veth${n}-br"
  sudo ip link set "veth$n" netns "ns$n"
  sudo ip link set "veth${n}-br" master br-lab up
  # Le port côté bridge est un port access sur le VLAN 100
  sudo bridge vlan add dev "veth${n}-br" vid 100 pvid untagged
  sudo bridge vlan del dev "veth${n}-br" vid 1
  sudo ip netns exec "ns$n" ip addr add "192.168.100.$n/24" dev "veth$n"
  sudo ip netns exec "ns$n" ip link set "veth$n" up
done

bridge vlan show                                # LECTURE SEULE : vérifier le VLAN 100
sudo ip netns exec ns1 ping -c 3 192.168.100.2  # attendu : réponses
```

**Test négatif :** placez `veth2-br` dans le VLAN 200 au lieu de 100 ; le ping doit échouer.

```bash
# MODIFICATION LAB — nettoyage ciblé des seuls objets créés
sudo ip netns delete ns1
sudo ip netns delete ns2
sudo ip link delete br-lab
```

**Mesure de stockage sur un fichier dédié** (jamais sur un périphérique brut contenant des données) :

```bash
# MODIFICATION LAB — génère de la charge disque ; fichier de test dédié
fio --name=randrw --filename=/var/tmp/fio-lab.test --size=2G \
    --rw=randrw --rwmixread=70 --bs=4k --iodepth=16 --numjobs=2 \
    --direct=1 --runtime=60 --time_based --group_reporting
rm -f /var/tmp/fio-lab.test
```

Résultat attendu : un rapport d'IOPS, de débit et de latence, à interpréter avec les paramètres utilisés.

### À retenir

- KVM exécute, QEMU émule, libvirt gère, Nova décide.
- Un conteneur partage le noyau de l'hôte ; Compose n'est pas un orchestrateur distribué.
- L'overlay dépend du pilote : Geneve pour ML2/OVN ; la MTU doit être cohérente de bout en bout.
- Une valeur d'IOPS n'a de sens qu'avec ses paramètres de mesure.
- RabbitMQ 4.x : files quorum, plus de files mirroirées. MariaDB Galera pour le plan de contrôle.

---

## Partie 5 — Architecture distribuée et services OpenStack

⚙️→🔬 **Intermédiaire à Expert** · ⏱️ ~90 min · Étape **COMPRENDRE**

**Objectifs.** Vous saurez :

- décrire l'architecture physique et logique d'OpenStack (plan de contrôle, plan de données) ;
- suivre la création d'une VM de bout en bout, avec ses états asynchrones et ses identifiants de requête ;
- expliquer Keystone (domaines, scopes, jetons, politiques), Glance, Placement, Nova, Neutron et Cinder ;
- situer les services complémentaires et leur niveau de maturité ;
- relier une ressource OpenStack aux journaux des services.

### 5.1 Le parti pris d'OpenStack

OpenStack est un **ensemble de services indépendants**. Chacun expose une API REST, possède sa base de données et communique avec les autres par API (synchrone) ou par messages (asynchrone).

> 💡 **Analogie** — Une grande cuisine de restaurant : chaque poste (entrées, viandes, pâtisserie) a son chef et son matériel, et tous coopèrent pour servir un menu.
> **Limite :** en cuisine, on se parle à voix haute ; dans OpenStack, une partie des échanges est asynchrone et un message peut arriver en retard, en double ou jamais. Toute l'exploitation repose sur cette réalité.

| Principe | Conséquence pratique |
|---|---|
| Services découplés | On n'active que ce dont on a besoin ; chaque service a son cycle de vie |
| API REST + microversions | Automatisation complète, compatibilité contrôlée |
| Messages via oslo.messaging | Opérations longues asynchrones ; RabbitMQ devient critique |
| Pilotes (*drivers*) | Le même service s'adosse à KVM, Ceph, OVN, un SAN… |

**Services d'infrastructure** dont OpenStack dépend :

| Besoin | Composant de référence | Rôle |
|---|---|---|
| État persistant des services | MariaDB Galera | Bases `nova`, `neutron`, `keystone`… |
| Communication interne | RabbitMQ (files quorum) | RPC et notifications |
| Cache | Memcached | Validation de jetons, cache de services |
| Point d'entrée hautement disponible | HAProxy + Keepalived | VIP et répartition des appels API |
| Base de données réseau | OVN NB/SB (ovsdb en cluster Raft) | État logique et physique du réseau |
| Stockage | Ceph | Images, disques de VM, volumes |

### 5.2 Architecture physique et logique

```text
                    ┌─────────────────────────────────────┐
                    │ PLAN DE CONTRÔLE (3 contrôleurs)    │
                    │ API : Keystone Nova Neutron Glance  │
                    │       Cinder Placement Heat Octavia │
                    │ Scheduler, Conductor                │
                    │ MariaDB Galera, RabbitMQ, OVN DB    │
                    │ HAProxy + VIP                       │
                    └──────────────────┬──────────────────┘
                                       │ API, RPC, OVSDB
        ┌──────────────────────────────┼──────────────────────────────┐
        │                              │                              │
┌───────┴────────┐            ┌────────┴───────┐             ┌────────┴────────┐
│ COMPUTE        │            │ GATEWAY OVN    │             │ STOCKAGE CEPH   │
│ nova-compute   │◄─Geneve──► │ ovn-controller │             │ MON MGR OSD     │
│ libvirt / KVM  │            │ sortie externe │             │ (cluster        │
│ ovn-controller │            │ NAT, FIP       │             │  externe)       │
│ OVS            │            └────────────────┘             └────────▲────────┘
└───────┬────────┘                                                    │
        └─────────────── accès RBD direct (QEMU / librbd) ─────────────┘
```

**Plan de contrôle** : décisions, API, état. **Plan de données** : trafic des VM, lectures et écritures disque. Les données d'un volume Ceph ne transitent **pas** par les contrôleurs : le compute parle directement au cluster Ceph.

### 5.3 Création d'une VM de bout en bout

Voici la séquence simplifiée d'un démarrage depuis une image, avec ML2/OVN et Ceph. L'ordre exact varie selon la source de démarrage, le stockage et la version.

```text
Client           Keystone   nova-api   conductor  scheduler  Placement  nova-compute  Neutron/OVN  Glance/Ceph
  │ 1. jeton ───────►│
  │◄── jeton + catalogue
  │ 2. POST /servers ──────────►│
  │                             │ valide le jeton (cache), politique, quotas
  │◄── 202 Accepted + ID serveur + x-openstack-request-id
  │                             │ 3. RPC ──►│
  │                                         │ 4. select_destinations ─►│
  │                                         │                          │ 5. GET /allocation_candidates ─►│
  │                                         │                          │◄── hôtes candidats ────────────│
  │                                         │                          │ 6. filtres + pondération
  │                                         │                          │ 7. réclame les allocations ────►│
  │                                         │◄── hôte choisi + alternatives
  │                                         │ 8. enregistre l'instance dans la cellule
  │                                         │ 9. RPC build_and_run_instance ─────────────►│
  │                                                                                        │ 10. crée/lie le port ─►│
  │                                                                                        │ 11. disque : clone RBD ou téléchargement ─►│
  │                                                                                        │ 12. libvirt + QEMU démarrent la VM
  │                                                                                        │◄─ 13. événement network-vif-plugged
  │                                                                                        │ 14. état ACTIVE
  │ 15. (dans la VM) cloud-init interroge le service metadata
```

**Ce qu'il faut retenir de cette séquence :**

- **L'API répond avant que la VM existe.** Le `202 Accepted` signifie « demande acceptée », pas « VM prête ». Tout le reste est asynchrone.
- **Placement propose, le Scheduler décide.** Placement renvoie des hôtes candidats qui ont les ressources et les traits demandés ; le Scheduler de Nova applique ses filtres et pondérations, choisit, puis **réclame les allocations** dans Placement (étapes 5 à 7).
- **Le réseau est préparé par Neutron** et Nova attend un événement confirmant que l'interface est branchée avant de déclarer la VM active.
- **`ACTIVE` ne veut pas dire « application prête ».** cloud-init peut encore s'exécuter, ou échouer.
- **En cas d'échec sur l'hôte choisi**, Nova peut replanifier vers un hôte alternatif, dans la limite configurée ; sinon la VM passe en `ERROR`.

```bash
# LECTURE SEULE — suivre une création et retrouver ses identifiants de requête
openstack --os-cloud lab-app server show lab-app-vm \
  -c status -c OS-EXT-STS:task_state -c OS-EXT-STS:vm_state -c fault
openstack --os-cloud lab-app server event list lab-app-vm
openstack --os-cloud lab-app server event show lab-app-vm <request-id>
```

L'identifiant `req-…` se propage entre services (identifiant global de requête) : il permet de retrouver la même opération dans les journaux de Nova, Neutron et Cinder (atelier 5.10).

### 5.4 Keystone — identité, catalogue et politiques

> 💡 **Analogie** — Le poste d'accueil d'un siège social : il vérifie votre identité, vous remet un badge temporaire, et chaque porte vérifie ensuite ce que votre badge autorise.
> **Limite :** les portes (les services) gardent en mémoire les badges récemment vérifiés pendant quelques minutes ; un badge révoqué peut donc rester accepté un court moment selon la configuration du cache.

#### Les objets

| Objet | Définition | Règle importante |
|---|---|---|
| **Domaine** | Conteneur administratif d'identités et de projets | Un utilisateur **appartient à un seul domaine** |
| **Projet** | Conteneur de ressources (le « locataire ») | Appartient à un domaine ; peut avoir des sous-projets |
| **Utilisateur** | Identité humaine ou technique | Défini dans le domaine (SQL, LDAP ou fédéré) |
| **Groupe** | Ensemble d'utilisateurs | On attribue les rôles aux groupes |
| **Rôle** | Nom porteur de droits | Les droits réels sont définis par les **politiques** de chaque service |
| **Scope** | Périmètre d'une affectation ou d'un jeton | Projet, domaine ou **système** |

```text
Affectation de rôle = (utilisateur OU groupe) + rôle + scope

  groupe "app-ops"  ──member──►  projet "app-prod" (domaine altair)
  groupe "auditors" ──reader──►  domaine "altair"
  groupe "cloud-ops" ──admin──►  système (opérations globales)
```

**Rôles par défaut :** `reader` ⊂ `member` ⊂ `admin`. Les versions récentes ajoutent un rôle `manager` pour la gestion d'un projet ou d'un domaine, et un rôle `service` pour les échanges entre services ; vérifiez leur prise en compte service par service.

:::danger[La portée réelle du rôle admin]
Historiquement, de nombreux services considèrent qu'un utilisateur ayant le rôle `admin` **sur n'importe quel projet** est administrateur **de tout le cloud**. Les nouvelles politiques par défaut et l'application des scopes corrigent ce comportement, mais leur activation dépend des services et de la configuration (`enforce_scope`, `enforce_new_defaults`). Règle pratique : **ne donnez jamais `admin` à un utilisateur de projet**, et traitez ce rôle comme global.
:::

#### Jetons, cache et rotation des clés

- Le type de jeton par défaut est **Fernet** (jetons chiffrés, non stockés en base). Le format **JWS** est une alternative signée.
- Durée de vie par défaut : une heure (`[token] expiration`).
- Les services ne contactent pas Keystone à chaque requête : le **middleware keystonemiddleware** valide le jeton puis le **met en cache** (Memcached) quelques minutes. La révocation n'est donc pas instantanée partout.
- Les clés Fernet doivent être **tournées** régulièrement et **identiques sur tous les contrôleurs**. Kolla-Ansible gère cette rotation et cette distribution ; les clés font partie de ce qu'il faut sauvegarder (partie 14).

#### Catalogue et endpoints

Keystone publie le **catalogue** : pour chaque service et chaque région, les URL **public**, **internal** et **admin**.

```bash
# LECTURE SEULE
openstack --os-cloud lab-operator catalog list
openstack --os-cloud lab-operator endpoint list --service identity
```

:::caution[Port 35357 : historique]
L'ancien port d'administration de Keystone (35357) appartient à l'API v2, retirée depuis longtemps. Avec l'API **v3**, l'identité est servie sur le endpoint configuré (port 5000 ou URL HTTPS derrière le proxy).
:::

#### Politiques

Chaque service décide de ce qu'un rôle permet, via **oslo.policy**. Les règles par défaut sont dans le code ; une organisation peut les surcharger par un fichier `policy.yaml`. Toute surcharge doit être versionnée, revue et testée : une erreur de politique ouvre ou ferme des droits silencieusement.

🏢 **Cas fictif — banque.** *Banque Hexa* n'a aucun utilisateur humain dans la base SQL de Keystone hormis un compte d'urgence. Les identités viennent de l'IdP par fédération OIDC ; les groupes de l'IdP sont traduits en groupes Keystone ; les rôles sont affectés à ces groupes. Chaque émission de jeton est journalisée pour l'audit (partie 12).

### 5.5 Glance — le catalogue d'images

> 💡 **Analogie** — Une bibliothèque de modèles de documents validés : chacun part d'un modèle approuvé plutôt que d'une feuille blanche.
> **Limite :** un modèle obsolète reste disponible tant qu'on ne le retire pas ; le cycle de vie des images doit être géré activement.

```text
┌───────────────────────────────┐
│ glance-api                    │
├───────────────────────────────┤
│ Métadonnées (MariaDB)         │  nom, format, visibilité, propriétés, empreinte
├───────────────────────────────┤
│ Store : Ceph RBD, Swift, fichier, Cinder…   (multi-store possible)
└───────────────────────────────┘
```

| Notion | Détail |
|---|---|
| Formats de disque | `raw`, `qcow2`, `vmdk`, `iso`… Avec Ceph, préférez **RAW** pour permettre les clones copy-on-write |
| Visibilité | `private` (le projet), `shared` (projets invités), `community` (tous peuvent l'utiliser sans la voir listée), `public` (tous) |
| Cycle de vie | `queued` → `saving` (ou `importing`) → `active` ; `deactivated` pour bloquer ; suppression |
| Empreintes | `os_hash_algo` (SHA-512 par défaut) et `os_hash_value` calculées à l'import |
| Signature | Propriétés `img_signature*` et certificat dans Barbican ; Nova peut vérifier la signature au démarrage |
| Propriétés `hw_*` | Indiquent le bus disque, le modèle de carte réseau, le firmware, l'agent invité… |

:::danger[Une image téléchargée n'est pas une image validée]
Ne publiez jamais en `public` une image téléchargée sans vérification. Vérifiez sa **provenance** (signature de l'éditeur), son **empreinte**, puis importez-la en **privé**. Elle n'est promue (partagée ou publique) qu'après qualification (partie 11).
:::

```bash
# MODIFICATION LAB — importer une image Ubuntu vérifiée, en privé
# Pour une version figée, utiliser le répertoire daté "release-AAAAMMJJ".
BASE=https://cloud-images.ubuntu.com/releases/noble/release
curl -fLO "$BASE/ubuntu-24.04-server-cloudimg-amd64.img"
curl -fLO "$BASE/SHA256SUMS"
curl -fLO "$BASE/SHA256SUMS.gpg"

# 1. Authenticité de la liste d'empreintes (clé publique officielle d'Ubuntu
#    importée au préalable, empreinte vérifiée sur la page de sécurité d'Ubuntu)
gpg --verify SHA256SUMS.gpg SHA256SUMS
# 2. Intégrité du fichier téléchargé
sha256sum --ignore-missing -c SHA256SUMS
# 3. Conversion en RAW pour un backend Ceph
qemu-img convert -p -f qcow2 -O raw \
  ubuntu-24.04-server-cloudimg-amd64.img ubuntu-24.04.raw

# 4. Import privé avec propriétés explicites
openstack --os-cloud lab-app image create ubuntu-24.04-candidate \
  --private --disk-format raw --container-format bare \
  --file ubuntu-24.04.raw \
  --property os_distro=ubuntu --property os_version=24.04 \
  --property hw_disk_bus=virtio --property hw_vif_model=virtio \
  --property hw_qemu_guest_agent=yes
```

**Exemple de sortie attendue (extrait)** de `openstack image show ubuntu-24.04-candidate -c status -c visibility` : `status active`, `visibility private`.

🏢 **Cas fictif — santé.** Le CHU fictif *CHU Horizon* tient un catalogue d'images durcies et validées par la sécurité. Les équipes ne voient que les images partagées avec leur projet. Toute image candidate passe un pipeline de scan et de test de démarrage avant promotion.

### 5.6 Placement et l'ordonnanceur de Nova

> 💡 **Analogie** — Un hôtel : Placement est le **registre** des chambres (taille, équipements, occupation) ; l'ordonnanceur de Nova est le **réceptionniste** qui choisit la chambre selon les préférences du client puis inscrit la réservation dans le registre.
> **Limite :** un réceptionniste humain voit la chambre ; Nova ne voit que les données déclarées. Un inventaire faux produit des choix faux.

#### Les objets de Placement

| Objet | Définition | Exemple |
|---|---|---|
| **Fournisseur de ressources** | Entité qui possède des ressources | Un compute, un GPU, une carte réseau (fournisseurs imbriqués) |
| **Inventaire** | Quantité par classe de ressource | `VCPU total=64 allocation_ratio=4.0`, `MEMORY_MB`, `DISK_GB` |
| **Classe de ressource** | Type de ressource | `VCPU`, `PCPU`, `MEMORY_MB`, `VGPU`, `CUSTOM_*` |
| **Trait** | Capacité qualitative | `HW_CPU_X86_AVX2`, `COMPUTE_STATUS_DISABLED`, `CUSTOM_SSD` |
| **Agrégat** | Regroupement de fournisseurs | Lié aux agrégats d'hôtes et aux zones de disponibilité |
| **Allocation** | Ressources consommées par une instance | La VM X consomme 2 VCPU et 4096 Mo sur l'hôte Y |

#### Comment l'ordonnanceur décide

1. **Pré-filtres de Nova** : Nova traduit certaines contraintes (zone de disponibilité, agrégat réservé à un projet, compute désactivé, type d'image supporté) en critères de la requête envoyée à Placement.
2. **Candidats Placement** : Placement renvoie les fournisseurs qui ont la capacité et les traits demandés.
3. **Filtres Nova** : affinement sur les hôtes candidats.
4. **Pondération** : classement des hôtes restants.
5. **Réclamation** : l'ordonnanceur inscrit les allocations dans Placement pour l'hôte retenu.

| Filtre courant | Rôle |
|---|---|
| `ComputeFilter` | Écarte les services compute arrêtés ou désactivés |
| `ComputeCapabilitiesFilter` | Compare les extra specs du flavor aux capacités |
| `ImagePropertiesFilter` | Respecte les propriétés de l'image (architecture, hyperviseur) |
| `ServerGroupAffinityFilter` / `ServerGroupAntiAffinityFilter` | Applique les groupes de serveurs |

La liste des filtres activés par défaut évolue selon les versions (certains filtres historiques sont remplacés par des pré-filtres) : consultez `enabled_filters` de votre déploiement.

| Pondérateur courant | Effet |
|---|---|
| `RAMWeigher`, `CPUWeigher`, `DiskWeigher` | Répartir (ou empiler, selon le multiplicateur) |
| `IoOpsWeigher` | Éviter les hôtes très sollicités |
| `BuildFailureWeigher` | Pénaliser les hôtes qui échouent récemment |

```bash
# LECTURE SEULE — explorer Placement (plugin osc-placement, profil opérateur)
openstack --os-cloud lab-operator resource provider list
openstack --os-cloud lab-operator resource provider inventory list <rp-uuid>
openstack --os-cloud lab-operator resource provider usage show <rp-uuid>
openstack --os-cloud lab-operator allocation candidate list \
  --resource VCPU=2 --resource MEMORY_MB=4096 --resource DISK_GB=20
```

#### Anti-affinité : séparer des répliques

```bash
# MODIFICATION LAB — trois répliques sur trois hôtes différents
GROUP_ID=$(openstack --os-cloud lab-app server group create \
  --policy anti-affinity db-ha -f value -c id)

for i in 1 2 3; do
  openstack --os-cloud lab-app server create --wait \
    --image ubuntu-24.04-validated --flavor lab.small \
    --network lab-app-net --key-name lab-app-key \
    --security-group lab-app-sg \
    --hint group="$GROUP_ID" "db-node-$i"
done

# Vérification côté utilisateur : hostId est une empreinte de l'hôte propre au projet ;
# trois valeurs différentes = trois hôtes différents
for i in 1 2 3; do
  openstack --os-cloud lab-app server show "db-node-$i" -c name -c hostId
done
```

- Le *hint* attend l'**UUID** du groupe, pas son nom.
- Avec la politique `anti-affinity` stricte, s'il y a moins d'hôtes disponibles que de répliques, la création échoue (`NoValidHost`). La politique `soft-anti-affinity` répartit au mieux sans échouer.
- L'anti-affinité ne protège que contre la panne d'**un hôte**. Pour une panne de baie ou de salle, il faut des zones de disponibilité qui correspondent à de vrais domaines de panne (partie 7).

🏢 **Cas fictif — transport.** *RailEst* place les trois nœuds de sa base de réservation en anti-affinité stricte et répartit ses computes sur trois baies alimentées séparément. Lors d'une maintenance électrique d'une baie, deux nœuds restent actifs et le service continue.

### 5.7 Nova — le cycle de vie des instances

> 💡 **Analogie** — Un chef de chantier : il reçoit un plan (flavor + image), réserve l'emplacement, fait venir les réseaux et les matériaux, puis livre la maison.
> **Limite :** le chef de chantier ne s'occupe pas de l'intérieur une fois la maison livrée : le système invité reste sous la responsabilité du locataire.

| Composant | Rôle |
|---|---|
| `nova-api` | API REST, quotas, politiques |
| `nova-conductor` | Orchestration des opérations, accès base pour les computes |
| `nova-scheduler` | Choix de l'hôte (avec Placement) |
| `nova-compute` | Un par hyperviseur ; pilote libvirt |
| `nova-novncproxy` / serial proxy | Console distante |
| Service metadata | Fournit à la VM ses métadonnées (clé SSH, user-data) |

#### Cells v2

```text
                 ┌────────────────────────────┐
                 │ Base API (nova_api)        │  ← requêtes, flavors, mappings
                 │ Superconducteur            │
                 └─────────────┬──────────────┘
             ┌─────────────────┼─────────────────┐
     ┌───────┴──────┐  ┌───────┴──────┐  ┌───────┴──────┐
     │ cell0        │  │ cell1        │  │ cell2        │
     │ (échecs de   │  │ base + file  │  │ base + file  │
     │ planification)│  │ + computes   │  │ + computes   │
     └──────────────┘  └──────────────┘  └──────────────┘
```

Toute installation utilise Cells v2, au minimum avec `cell0` et `cell1`. Les instances dont la planification a échoué sont enregistrées dans `cell0`. Les cellules supplémentaires servent à passer à très grande échelle et à **isoler les pannes** de base et de messagerie.

#### Métadonnées et cloud-init

La VM interroge `http://169.254.169.254/` (ou lit un *config drive*). Avec ML2/OVN, un agent metadata sur chaque compute relaie la requête vers le service metadata de Nova. Le contenu (*user-data*) est lisible par **tout processus de la VM** : n'y placez jamais de secret durable (partie 11).

#### États d'une instance

| Champ | Exemples | Signification |
|---|---|---|
| `status` | `BUILD`, `ACTIVE`, `SHUTOFF`, `ERROR` | Synthèse affichée |
| `vm_state` | `building`, `active`, `stopped`, `error` | État stable |
| `task_state` | `scheduling`, `networking`, `spawning`, `deleting` | Opération en cours |
| `power_state` | `RUNNING`, `SHUTDOWN` | État vu par l'hyperviseur |

#### Flavors

| Exemple | vCPU | RAM | Disque | Usage |
|---|---|---|---|---|
| `gp.small` | 2 | 4 Gio | 20 Gio | Usage général |
| `gp.large` | 8 | 32 Gio | 80 Gio | Applications métier |
| `cpu.dedicated.large` | 8 | 32 Gio | 0 (démarrage sur volume) | Charges sensibles à la latence |

Les **extra specs** ajoutent des exigences : `hw:cpu_policy=dedicated` (cœurs dédiés), `hw:mem_page_size=large` (huge pages), `hw:numa_nodes=1`, `quota:disk_total_iops_sec` (limitation côté hyperviseur). Un flavor **privé** n'est visible que des projets autorisés.

```bash
# MODIFICATION LAB — flavor privé réservé à un projet
openstack --os-cloud lab-admin flavor create cpu.dedicated.large \
  --vcpus 8 --ram 32768 --disk 0 --private \
  --property hw:cpu_policy=dedicated --property hw:numa_nodes=1
openstack --os-cloud lab-admin flavor set cpu.dedicated.large --project <project-id>
```

🏢 **Cas fictif — énergie.** L'opérateur fictif *Énergis Réseau* réserve un **agrégat d'hôtes** à ses applications de supervision industrielle : flavors privés associés à cet agrégat, réseau provider dédié sans accès Internet, volumes chiffrés. Il utilise aussi **SR-IOV** pour la performance réseau de ces applications.

:::caution[SR-IOV n'est pas du chiffrement]
SR-IOV donne à une VM un accès quasi direct à une fonction virtuelle de la carte réseau : c'est un mécanisme de **performance**. Il ne chiffre rien, contourne en général les groupes de sécurité Neutron et limite certaines opérations (migration à chaud). Le chiffrement se traite ailleurs : TLS applicatif, IPsec/MACsec, volumes LUKS gérés par Barbican.
:::

### 5.8 Neutron — le réseau en tant que service

> 💡 **Analogie** — L'électricien-plombier du cloud : il tire les câbles, pose les prises, installe les disjoncteurs (groupes de sécurité) et les compteurs.
> **Limite :** avec OVN, il n'y a plus un ouvrier par pièce : un « plan » central est appliqué localement sur chaque hôte (partie 9).

#### Les objets

| Objet | Rôle | Points d'attention |
|---|---|---|
| **Réseau** | Segment de niveau 2 | *Provider* (lié à un réseau physique, créé par l'admin) ou *self-service* (overlay du projet) ; `shared`, `external` |
| **Sous-réseau** | Plage IP, passerelle, DNS, pools | Gestion des adresses (IPAM) par Neutron |
| **Port** | Point de connexion (VM, routeur, DHCP, LB) | Porte les IP, la MAC, les groupes de sécurité, le *binding* |
| **Routeur** | Relie des sous-réseaux et la sortie externe | SNAT pour la sortie, interfaces internes |
| **Floating IP** | IP du réseau externe associée à un port | NAT 1:1 vers l'IP privée |
| **Groupe de sécurité** | Filtrage *stateful* par port | Par défaut : entrées refusées sauf depuis le même groupe, sorties autorisées |
| **RBAC réseau** | Partage contrôlé d'un réseau entre projets | Préférable à `shared` pour tous |

#### ML2 : pilotes de type et pilotes de mécanisme

| Catégorie | Valeurs | Remarques |
|---|---|---|
| Pilotes de **type** | `flat`, `vlan`, `vxlan`, `geneve`, `gre` | Comment le réseau est segmenté |
| Pilotes de **mécanisme** | `ovn` (référence de ce guide), `openvswitch` (historique), `sriovnic`, pilotes bare metal | Qui met en œuvre le réseau sur les hôtes |

Le pilote ML2/LinuxBridge a été retiré en 2025.1 : les environnements qui l'utilisent doivent migrer.

#### Le *port binding*

Quand Nova place une VM, il indique à Neutron l'hôte cible. Le pilote de mécanisme « lie » le port : il détermine le type d'interface (VIF) et prépare le chemin réseau. Si la liaison échoue (`binding_failed`), la VM passe en erreur. C'est l'une des premières choses à vérifier quand une VM n'obtient pas de réseau.

```bash
# LECTURE SEULE — l'état d'un port de VM
openstack --os-cloud lab-app port list --server lab-app-vm \
  -c ID -c "Fixed IP Addresses" -c Status
openstack --os-cloud lab-operator port show <port-id> \
  -c binding_host_id -c binding_vif_type -c status
```

#### Services réseau complémentaires

| Service | Rôle |
|---|---|
| **Octavia** | Répartition de charge (partie 9) |
| **Designate** | DNS en tant que service |
| **QoS** | Limitation et garantie de bande passante |
| **neutron-dynamic-routing / ovn-bgp-agent** | Annonce BGP des réseaux |
| **VPNaaS** | VPN IPsec (selon support du pilote) |

🏢 **Cas fictif — éducation.** L'université fictive *Université Alpha* crée un projet par groupe de travaux pratiques : chaque étudiant reçoit un réseau, un routeur et deux VM. Les groupes de sécurité n'autorisent SSH que depuis le réseau de la salle informatique. En fin de semestre, un script supprime les projets **nommément listés** après export des notes.

### 5.9 Cinder — les volumes bloc

> 💡 **Analogie** — Un garde-meuble : on loue un box, on y range, on peut le rattacher à une autre maison.
> **Limite :** le box n'est pas une assurance. Si le garde-meuble brûle, le contenu est perdu : un instantané stocké au même endroit n'est pas une sauvegarde.

```text
cinder-api ─► cinder-scheduler ─► cinder-volume (pilote du backend) ─► Ceph RBD, SAN…
                                └► cinder-backup ─► cible distincte (autre cluster, S3)
```

| Notion | Détail |
|---|---|
| **Type de volume** | Associe un backend et des propriétés (`ssd`, `standard`, `encrypted`) |
| **QoS** | Limites d'IOPS ou de débit, côté backend ou côté hyperviseur |
| **Chiffrement** | Type de volume avec LUKS ; clé dans Barbican |
| **Démarrage sur volume** | Le disque système est un volume Cinder |
| **Multi-attachement** | Un volume attaché à plusieurs VM (nécessite un système de fichiers en cluster) |
| **Instantané** | Copie à un instant T, **sur le même backend**, cohérente « comme après une coupure de courant » |
| **Sauvegarde** | Copie **vers une autre cible**, éventuellement incrémentale, restaurable même si le backend est perdu |

| | Instantané | Sauvegarde |
|---|---|---|
| Emplacement | Même backend | Cible distincte |
| Rapidité | Quasi immédiate | Proportionnelle aux données |
| Protège contre la perte du backend | **Non** | Oui, si la cible est indépendante |
| Usage | Point de retour avant une modification | Protection et restauration |

#### Persistance : attention au paramètre de suppression

Un volume Cinder **survit** à la suppression de la VM **sauf** s'il a été créé avec `delete_on_termination=true`. Choisissez explicitement :

```bash
# MODIFICATION LAB — démarrage sur volume, conservé après suppression de la VM
IMAGE_ID=$(openstack --os-cloud lab-app image show ubuntu-24.04-validated -f value -c id)
openstack --os-cloud lab-app server create --wait \
  --flavor lab.small --network lab-app-net \
  --key-name lab-app-key --security-group lab-app-sg \
  --block-device uuid="$IMAGE_ID",source_type=image,destination_type=volume,volume_size=20,boot_index=0,delete_on_termination=false \
  lab-app-bfv
```

#### Attacher et identifier un volume sans ambiguïté

```bash
# MODIFICATION LAB — créer et attacher un volume de données
openstack --os-cloud lab-app volume create --size 50 --type standard lab-data
openstack --os-cloud lab-app volume show lab-data -c status   # attendu : available
openstack --os-cloud lab-app server add volume lab-app-vm lab-data
VOL_ID=$(openstack --os-cloud lab-app volume show lab-data -f value -c id)
echo "Préfixe à rechercher dans la VM : ${VOL_ID:0:20}"
```

Dans la VM, **ne devinez pas** le nom du disque (`/dev/vdb` peut changer d'un démarrage à l'autre). Avec le bus virtio-blk, le numéro de série du disque correspond aux 20 premiers caractères de l'ID du volume :

```bash
# Dans la VM — LECTURE SEULE d'abord
lsblk -o NAME,SIZE,SERIAL,FSTYPE,MOUNTPOINT
ls -l /dev/disk/by-id/ | grep "virtio-<20-premiers-caracteres-de-l-id>"
```

```bash
# Dans la VM — DESTRUCTIF / IRRÉVERSIBLE : formater uniquement le disque identifié
DISK=/dev/disk/by-id/virtio-<20-premiers-caracteres-de-l-id>
if sudo blkid "$DISK" >/dev/null 2>&1; then
  echo "ARRÊT : ce disque contient déjà un système de fichiers, vérifier avant toute action"
else
  sudo mkfs.ext4 -L data "$DISK"
  sudo mkdir -p /data && sudo mount "$DISK" /data
fi
```

#### Agrandir, déplacer, protéger

```bash
# MODIFICATION LAB — agrandir par l'API Cinder (jamais par une commande directe sur Ceph)
openstack --os-cloud lab-app volume set --size 100 lab-data
# Puis, dans la VM : agrandir le système de fichiers (resize2fs, xfs_growfs)

# Instantané puis restauration sur un volume distinct
openstack --os-cloud lab-app volume snapshot create --volume lab-data --force lab-data-snap
openstack --os-cloud lab-app volume create --snapshot lab-data-snap --size 100 lab-data-restore

# Sauvegarde vers la cible cinder-backup
openstack --os-cloud lab-app volume backup create --name lab-data-bkp --force lab-data
```

L'agrandissement à chaud d'un volume attaché dépend du pilote et de la microversion de l'API ; vérifiez-le pour votre backend. `--force` permet l'instantané ou la sauvegarde d'un volume attaché : la cohérence applicative n'est alors pas garantie (partie 14).

🏢 **Cas fictif — banque.** *Banque Hexa* propose trois types de volumes : `gold` (NVMe, chiffré, QoS élevée), `silver` (SSD, chiffré) et `bronze` (capacitif, archives). Chaque type a un coût interne différent, visible dans les rapports de consommation.

### 5.10 Services complémentaires

| Service | Rôle | Statut et précautions |
|---|---|---|
| **Swift** | Stockage objet natif | Mature ; compatibilité S3 **partielle** via le middleware `s3api` |
| **Ceph RGW** | Stockage objet S3 et Swift | Alternative courante quand Ceph est déjà présent ; compatibilité à tester selon les fonctions S3 utilisées |
| **Manila** | Partages de fichiers (CephFS, NFS) | Mature ; dépend du backend |
| **Trove** | Bases de données gérées | Activité réduite : qualifier avant d'en faire un service catalogue |
| **Octavia** | Répartition de charge | Mature (partie 9) |
| **Designate** | DNS | Mature |
| **Barbican** | Secrets et clés | Indispensable au chiffrement de volumes et à TLS dans Octavia |
| **Heat** | Orchestration de ressources | Mature (partie 8) |
| **Ironic** | Bare metal | Mature (partie 8) |
| **Ceilometer / Aodh** | Mesure et alarmes | Backends de stockage des métriques à choisir selon la release |
| **CloudKitty** | Valorisation et refacturation | Optionnel |
| **Magnum** | Clusters Kubernetes | **Driver Heat retiré en 2026.2** ; utiliser un driver Cluster API |
| **Zun** | Conteneurs sans Kubernetes | Optionnel, activité faible : à qualifier |
| **Masakari** | Haute disponibilité d'instances | Optionnel ; nécessite une stratégie d'isolement (*fencing*) |
| **Skyline** | Tableau de bord moderne | Alternative à Horizon selon le déploiement |

Magnum n'équivaut pas à un service Kubernetes managé d'hyperscaler : il crée et met à jour des clusters, mais l'exploitation (mises à niveau, sauvegardes, supervision) reste à organiser.

### 5.11 Atelier — Tracer une demande de VM

```text
Identifiant : LAB-07 (partie traçage) | Niveau : intermédiaire | Statut : proposé
Objectif : relier une VM à ses identifiants de requête et aux journaux des services
Environnement : lab Kolla (partie 6), profil lab-app et accès opérateur aux journaux
```

```bash
# LECTURE SEULE — 1. relever l'identifiant de requête de la création
openstack --os-cloud lab-app server event list lab-app-vm
# Exemple de sortie attendue :
# | Request ID                               | Server ID | Action | Start Time |
# | req-3f1c...                              | 9b2e...   | create | 2026-...   |

# 2. sur un contrôleur et sur le compute (journaux Kolla)
sudo grep -h "req-3f1c" /var/log/kolla/nova/*.log | head -n 20
sudo grep -h "req-3f1c" /var/log/kolla/neutron/*.log | head -n 20
```

**Résultat attendu :** un tableau qui associe, pour cette VM, l'ID du serveur, l'ID du port Neutron, l'hôte choisi, l'ID de l'image et les étapes horodatées (planification, réseau, démarrage). Les extraits de journaux conservés comme preuves sont **expurgés** de tout jeton ou secret.

### À retenir

- Plan de contrôle et plan de données sont séparés ; les données de volumes ne passent pas par les contrôleurs.
- La création d'une VM est asynchrone : `202` puis états successifs, avec un identifiant de requête traçable.
- Keystone : utilisateur dans un domaine, rôles sur un scope, politiques par service ; `admin` est à traiter comme global.
- Placement fournit inventaires, traits et candidats ; le Scheduler de Nova choisit et réclame les allocations.
- Images privées par défaut, vérifiées, puis promues.
- Instantané ≠ sauvegarde ; volume persistant sous réserve de `delete_on_termination` ; on modifie un volume par l'API Cinder.

---

## Partie 6 — OpenStack par la pratique : du lab au POC

⚙️ **Intermédiaire** · ⏱️ ~3 h d'ateliers · Étape **CONSTRUIRE**

**Objectifs.** Vous saurez :

- préparer et vérifier un environnement de laboratoire isolé ;
- installer DevStack sur une branche stable, puis Kolla-Ansible en tout-en-un ;
- configurer des profils d'accès sans mot de passe en clair dans les scripts ;
- réaliser le même scénario dans Horizon et en ligne de commande, avec un test négatif et un nettoyage propre ;
- structurer un POC multi-nœuds et vérifier chaque service d'infrastructure.

### 6.1 Préparer l'environnement

Trois niveaux à ne pas confondre :

| Niveau | Objectif | Ce qu'il ne prouve pas |
|---|---|---|
| **Lab** | Apprendre, casser, recommencer | Ni la tenue en charge, ni la haute disponibilité |
| **POC haute disponibilité** | Valider l'architecture et les bascules | La capacité de production réelle |
| **Production** | Servir des utilisateurs | — (c'est elle qu'on qualifie) |

**Vérifications avant d'allouer des ressources :**

```bash
# LECTURE SEULE — sur l'hôte ou la VM de lab
grep -Ec '(vmx|svm)' /proc/cpuinfo        # virtualisation matérielle
ls -l /dev/kvm                            # KVM disponible
timedatectl show -p NTPSynchronized       # NTPSynchronized=yes attendu
hostname -f && getent hosts "$(hostname -f)"   # nom complet résolu
ip -br link && ip -br address             # interfaces et adresses
lsblk                                     # disques disponibles, sans deviner
```

:::caution[Ne désactivez pas la sécurité du système pour « faire marcher »]
Désactiver SELinux ou AppArmor pendant l'installation est une mauvaise habitude héritée d'anciens tutoriels. Les outils de déploiement actuels fonctionnent avec ces protections ; QEMU est confiné par elles (sVirt). Une désactivation n'est envisageable qu'en lab, temporairement, justifiée et documentée.
:::

**Isolement :** une VM ou un hôte **dédié**, sans accès à des réseaux de production. Prenez un instantané de la VM de lab avant installation : c'est votre retour arrière le plus fiable.

### 6.2 DevStack — découvrir en une VM jetable

DevStack installe OpenStack à partir des sources pour le développement et la découverte. Il n'est **pas** conçu pour durer : un redémarrage ou une mise à jour du système peut le casser.

> 💡 **Analogie** — Une maquette d'architecte : idéale pour comprendre les volumes et les circulations, inhabitable.
> **Limite :** une maquette ne vieillit pas ; un DevStack, si, et il ne sait pas se mettre à jour proprement.

```bash
# MODIFICATION LAB — VM dédiée Ubuntu 24.04, jetable
sudo useradd -s /bin/bash -d /opt/stack -m stack
sudo chmod +x /opt/stack
echo "stack ALL=(ALL) NOPASSWD: ALL" | sudo tee /etc/sudoers.d/stack   # acceptable sur VM jetable uniquement
sudo -u stack -i

git clone https://opendev.org/openstack/devstack -b stable/2026.2
cd devstack

# Un mot de passe unique, généré pour cette installation
LAB_PW=$(openssl rand -base64 24 | tr -d '/+=' | cut -c1-24)
cat > local.conf <<EOF
[[local|localrc]]
ADMIN_PASSWORD=$LAB_PW
DATABASE_PASSWORD=$LAB_PW
RABBIT_PASSWORD=$LAB_PW
SERVICE_PASSWORD=$LAB_PW
HOST_IP=<ip-de-la-vm>
EOF
chmod 600 local.conf
./stack.sh
```

**Ce que fait chaque partie :** l'utilisateur `stack` isole l'installation ; la branche `stable/2026.2` fige la série (sans elle, vous installez la branche de développement) ; `local.conf` porte la configuration, protégé en lecture. La durée dépend du réseau et des ressources : ne vous fiez pas à un chiffre fixe.

**Résultat attendu :** le script affiche l'URL d'Horizon et les commandes d'accès. DevStack déploie par défaut Keystone, Nova, Neutron (ML2/OVN), Glance, Cinder, Placement et Horizon ; d'autres services s'ajoutent par `enable_plugin` dans `local.conf`.

**Nettoyage :** `./unstack.sh` arrête les services, `./clean.sh` supprime une grande partie de l'installation. La méthode la plus fiable reste de **restaurer l'instantané** de la VM ou de la détruire.

🏢 **Cas fictif — éducation.** *Université Alpha* fournit à chaque étudiant une VM DevStack issue d'un modèle, réinitialisée par instantané au début de chaque séance. Les étudiants peuvent tout casser sans conséquence.

### 6.3 Vagrant, libvirt et Ansible — des VM de lab reproductibles

Pour un lab multi-nœuds, on décrit les VM dans un fichier versionné.

```ruby
# Vagrantfile — lab multi-nœuds (fournisseur libvirt) ; box et version à figer
Vagrant.configure("2") do |config|
  config.vm.box = "bento/ubuntu-24.04"
  config.vm.box_version = "<version-figée>"

  nodes = {
    "ctl01" => { ip: "10.10.30.11", cpus: 8, mem: 24576 },
    "cmp01" => { ip: "10.10.30.21", cpus: 8, mem: 16384 },
    "cmp02" => { ip: "10.10.30.22", cpus: 8, mem: 16384 },
  }

  nodes.each do |name, spec|
    config.vm.define name do |node|
      node.vm.hostname = "#{name}.lab.example.org"
      # Réseau de management avec IP
      node.vm.network "private_network", ip: spec[:ip]
      # Réseau externe sans IP, réservé à Neutron
      node.vm.network "private_network", auto_config: false,
        libvirt__network_name: "lab-external", libvirt__dhcp_enabled: false
      node.vm.provider "libvirt" do |lv|
        lv.cpus = spec[:cpus]
        lv.memory = spec[:mem]
        lv.nested = true          # dépend du processeur et de l'hôte
        lv.cpu_mode = "host-passthrough"
      end
    end
  end
end
```

La virtualisation imbriquée fonctionne seulement si le processeur et l'hyperviseur hôte la permettent ; sinon, Nova peut utiliser l'émulation QEMU pure, beaucoup plus lente, suffisante pour démarrer de petites images de test.

### 6.4 Kolla-Ansible tout-en-un (LAB-04)

C'est le cœur pratique du guide : le **même outil** servira au POC et à la production.

> 💡 **Analogie** — Une cuisine centrale qui livre des plats sous vide : chaque service OpenStack arrive dans un conteneur préparé et testé, Ansible le dépose et le branche au bon endroit.
> **Limite :** un plat sous vide se réchauffe toujours de la même façon ; une plateforme, elle, dépend de votre réseau et de vos disques. Les *prechecks* sont là pour détecter les écarts.

#### Prérequis

- Hôte Ubuntu 24.04 dédié, deux interfaces : `network_interface` (avec IP, management) et `neutron_external_interface` (**sans IP**, réservée à Neutron).
- Une adresse IP **libre** sur le réseau de management pour la VIP interne.
- Accès console de secours : une erreur de configuration réseau peut couper SSH.

#### Installation de l'outil

```bash
# MODIFICATION LAB — environnement Python isolé, version figée
sudo apt-get update
sudo apt-get install -y git python3-dev python3-venv libffi-dev gcc libssl-dev

python3 -m venv ~/venvs/kolla-2026.2
source ~/venvs/kolla-2026.2/bin/activate
python -m pip install --upgrade pip
# Remplacer par le tag exact retenu dans versions.lock.yml
python -m pip install 'git+https://opendev.org/openstack/kolla-ansible@stable/2026.2'

sudo mkdir -p /etc/kolla
sudo chown "$(id -u):$(id -g)" /etc/kolla
cp -r "$VIRTUAL_ENV/share/kolla-ansible/etc_examples/kolla/." /etc/kolla/
cp "$VIRTUAL_ENV/share/kolla-ansible/ansible/inventory/all-in-one" ./all-in-one

kolla-ansible install-deps      # collections Ansible requises
kolla-genpwd                    # génère /etc/kolla/passwords.yml
chmod 600 /etc/kolla/passwords.yml
```

:::danger[passwords.yml est un coffre-fort]
Ce fichier contient tous les secrets de la plateforme. Il ne doit **jamais** être versionné en clair, copié dans un ticket ou affiché. En production, chiffrez-le (Ansible Vault) ou stockez-le dans un gestionnaire de secrets (partie 12).
:::

#### Configuration minimale

```yaml
# /etc/kolla/globals.yml — extrait à adapter ; ce n'est PAS une configuration complète
kolla_base_distro: "ubuntu"
network_interface: "<interface-management>"
neutron_external_interface: "<interface-externe-sans-ip>"
kolla_internal_vip_address: "<ip-libre-du-reseau-management>"
neutron_plugin_agent: "ovn"
# Optionnel en lab sans Ceph : volumes LVM sur un disque dédié (voir ci-dessous)
# enable_cinder: "yes"
# enable_cinder_backend_lvm: "yes"
```

Si vous activez le backend LVM de lab, il attend un groupe de volumes `cinder-volumes` créé sur un disque **dédié et vide** :

```bash
# DESTRUCTIF / IRRÉVERSIBLE — efface le disque ciblé ; vérifier deux fois avec lsblk
sudo pvcreate /dev/disk/by-id/<disque-dedie-vide>
sudo vgcreate cinder-volumes /dev/disk/by-id/<disque-dedie-vide>
```

#### Déploiement

```bash
# MODIFICATION LAB — après revue de l'inventaire et de globals.yml
kolla-ansible bootstrap-servers -i ./all-in-one   # prépare l'hôte (moteur de conteneurs, utilisateurs)
kolla-ansible prechecks -i ./all-in-one           # contrôle ports, interfaces, configuration
kolla-ansible pull -i ./all-in-one                # télécharge les images
kolla-ansible deploy -i ./all-in-one              # déploie les services
kolla-ansible post-deploy -i ./all-in-one         # génère admin-openrc.sh et clouds.yaml
```

| Étape | Ce qu'elle vérifie ou produit | En cas d'échec |
|---|---|---|
| `bootstrap-servers` | Moteur de conteneurs, paquets de base | Lire la tâche en erreur ; souvent un accès dépôt ou DNS |
| `prechecks` | Interfaces, VIP libre, ports, versions | **Ne pas continuer** tant qu'un precheck échoue |
| `pull` | Images disponibles et accessibles | Registre, proxy, espace disque |
| `deploy` | Conteneurs démarrés et configurés | Journaux dans `/var/log/kolla/<service>/` |
| `post-deploy` | Fichiers d'authentification dans `/etc/kolla/` | Vérifier leurs permissions |

Installez le client dans un environnement séparé, avec les contraintes de la série :

```bash
# MODIFICATION LAB
python3 -m venv ~/venvs/osc-2026.2
source ~/venvs/osc-2026.2/bin/activate
python -m pip install python-openstackclient osc-placement \
  -c https://releases.openstack.org/constraints/upper/2026.2
```

#### Profils d'accès sans secret dans les scripts

Séparez la configuration (`clouds.yaml`) des secrets (`secure.yaml`), tous deux en droits `600`.

```yaml
# ~/.config/openstack/clouds.yaml
clouds:
  lab-admin:
    auth:
      auth_url: http://<vip-interne>:5000/v3     # HTTPS dès la partie 12
      username: admin
      project_name: admin
      user_domain_name: Default
      project_domain_name: Default
    region_name: RegionOne
    interface: public
    identity_api_version: 3
  lab-app:
    auth:
      auth_url: http://<vip-interne>:5000/v3
      username: lab-app-user
      project_name: lab-app
      user_domain_name: Default
      project_domain_name: Default
    region_name: RegionOne
    interface: public
    identity_api_version: 3
```

```yaml
# ~/.config/openstack/secure.yaml — chmod 600, jamais versionné
clouds:
  lab-admin:
    auth:
      password: "<lu-dans-passwords.yml-keystone_admin_password>"
  lab-app:
    auth:
      password: "<mot-de-passe-de-lab-app-user>"
```

Le profil `lab-operator` utilisé dans le guide désigne une identité d'exploitation en lecture. Selon les politiques actives de votre version, il s'agit d'un utilisateur ayant `reader` à portée système ; à défaut, en lab uniquement, du profil administrateur. Les automatisations utiliseront des **Application Credentials** (partie 12).

#### Préparer le scénario applicatif (administrateur)

```bash
# MODIFICATION LAB — profil administrateur
export OS_CLOUD=lab-admin

# Réseau externe de lab : plage privée, pas une plage Internet
openstack network create public --external \
  --provider-network-type flat --provider-physical-network physnet1
openstack subnet create public-subnet --network public --no-dhcp \
  --subnet-range 10.10.80.0/24 --gateway 10.10.80.1 \
  --allocation-pool start=10.10.80.100,end=10.10.80.199

# Projet, utilisateur non administrateur, flavor
openstack project create lab-app
openstack user create --project lab-app --password-prompt lab-app-user
openstack role add --project lab-app --user lab-app-user member
openstack flavor create lab.small --vcpus 1 --ram 2048 --disk 20
```

`physnet1` est le nom de réseau physique que Kolla associe par défaut à l'interface externe ; vérifiez-le dans votre configuration. L'image `ubuntu-24.04-validated` est l'image vérifiée en partie 5, promue pour le projet.

#### Tests de fumée de la plateforme

```bash
# LECTURE SEULE — profil d'exploitation
openstack --os-cloud lab-operator catalog list
openstack --os-cloud lab-operator endpoint list
openstack --os-cloud lab-operator compute service list
openstack --os-cloud lab-operator hypervisor list
openstack --os-cloud lab-operator network agent list
openstack --os-cloud lab-operator image list
openstack --os-cloud lab-operator volume service list
```

**Exemple de sortie attendue :** tous les services compute à l'état `up` et `enabled`. Avec ML2/OVN, `network agent list` affiche des agents de type *OVN Controller* et *OVN Metadata*, pas les agents L3 et DHCP de ML2/OVS. La présence des services ne suffit pas : seul le scénario complet ci-dessous prouve que la plateforme fonctionne.

### 6.5 Le scénario dans Horizon

1. **Connexion :** domaine `Default`, utilisateur `lab-app-user` (pas l'administrateur).
2. **Images :** vérifier que `ubuntu-24.04-validated` est visible. Ne pas téléverser d'image non vérifiée.
3. **Réseau :** *Projet → Réseau → Réseaux → Créer un réseau* `lab-app-net`, sous-réseau `10.42.0.0/24`, DHCP activé.
4. **Routeur :** créer `lab-app-router`, passerelle externe `public`, puis *Ajouter une interface* sur `lab-app-subnet`.
5. **Clé SSH :** *Paires de clés → Importer une clé publique*. Préférez importer votre clé publique plutôt que laisser générer une clé privée par le navigateur.
6. **Groupe de sécurité :** `lab-app-sg`, règle entrante TCP 22 **depuis votre CIDR d'administration uniquement**.
7. **Instance :** *Lancer une instance*, source `ubuntu-24.04-validated`, gabarit `lab.small`, réseau `lab-app-net`, clé et groupe ci-dessus.
8. **Floating IP :** associer une IP du pool `public`.
9. **Volume :** créer un volume de 10 Gio et l'attacher.

États successifs attendus : `Planification → Mise en réseau → Création → Actif`.

### 6.6 Le même scénario en ligne de commande

```bash
# MODIFICATION LAB — projet dédié, profil non administrateur
export OS_CLOUD=lab-app

openstack network create lab-app-net
openstack subnet create --network lab-app-net --subnet-range 10.42.0.0/24 lab-app-subnet
openstack router create lab-app-router
openstack router add subnet lab-app-router lab-app-subnet
openstack router set --external-gateway public lab-app-router
openstack keypair create --public-key ~/.ssh/id_ed25519.pub lab-app-key
openstack security group create lab-app-sg

# CIDR d'administration explicitement autorisé ; la commande échoue s'il n'est pas défini
: "${ADMIN_CIDR:?Définir ADMIN_CIDR, par exemple 10.10.30.0/24}"
openstack security group rule create --ingress --protocol tcp \
  --dst-port 22 --remote-ip "$ADMIN_CIDR" lab-app-sg

openstack server create --wait --image ubuntu-24.04-validated \
  --flavor lab.small --network lab-app-net --key-name lab-app-key \
  --security-group lab-app-sg lab-app-vm

# On capture l'adresse réellement allouée, on ne la suppose pas
FIP=$(openstack floating ip create public -f value -c floating_ip_address)
openstack server add floating ip lab-app-vm "$FIP"
openstack server show lab-app-vm -c status -c addresses
openstack port list --server lab-app-vm
```

**Pourquoi chaque étape :**

- le routeur relie le sous-réseau privé au réseau externe et fait le SNAT des sorties ;
- la règle SSH est limitée à un CIDR : jamais `0.0.0.0/0` par habitude ;
- `--wait` bloque jusqu'à un état stable (`ACTIVE` ou `ERROR`) ;
- l'adresse flottante est **lue** dans la sortie de création.

**Vérifications :**

```bash
# LECTURE SEULE
ssh -o StrictHostKeyChecking=ask ubuntu@"$FIP" 'cloud-init status --wait; hostname'
```

- Comparez l'empreinte de la clé d'hôte SSH avec celle affichée dans la console de la VM (`openstack console log show lab-app-vm | grep -A5 "BEGIN SSH HOST KEY"`) avant d'accepter.
- `cloud-init status --wait` doit renvoyer `status: done`. `ACTIVE` ne prouve pas que cloud-init a terminé.
- **Test négatif :** depuis une machine hors du CIDR autorisé, la connexion SSH doit expirer.

**Nettoyage dans l'ordre des dépendances :**

```bash
# MODIFICATION LAB — ne supprime que les objets créés par le scénario
openstack server remove floating ip lab-app-vm "$FIP"
openstack floating ip delete "$FIP"
openstack server delete --wait lab-app-vm
openstack router unset --external-gateway lab-app-router
openstack router remove subnet lab-app-router lab-app-subnet
openstack router delete lab-app-router
openstack subnet delete lab-app-subnet
openstack network delete lab-app-net
openstack security group delete lab-app-sg
openstack keypair delete lab-app-key
```

#### Astuces de la CLI

```bash
# LECTURE SEULE
openstack server list -f json                       # sortie exploitable par jq
openstack server list -c Name -c Status -f value    # colonnes choisies, sans cadre
openstack server list --status ERROR                # filtrer
```

:::danger[--debug affiche des informations sensibles]
L'option `--debug` détaille les requêtes HTTP et peut révéler des jetons ou des en-têtes d'authentification, même si certaines versions les masquent partiellement. Ne la copiez jamais telle quelle dans un ticket, un chat ou un dépôt ; expurgez-la.
:::

### 6.7 Le POC multi-nœuds

Le POC valide l'architecture de la partie 7 avec les mêmes outils.

```ini
# multinode — inventaire Kolla-Ansible (extrait)
[control]
ctl01 network_interface=<if-mgmt>
ctl02 network_interface=<if-mgmt>
ctl03 network_interface=<if-mgmt>

[network]
# Gateway chassis OVN : contrôleurs ou nœuds dédiés selon l'architecture
ctl01
ctl02
ctl03

[compute]
cmp01
cmp02

[monitoring]
ctl01

[storage]
# Vide si Ceph est externe (partie 10)

[deployment]
localhost ansible_connection=local
```

Kolla-Ansible déploie et configure en haute disponibilité **MariaDB Galera**, **RabbitMQ** (files quorum), **HAProxy + Keepalived** et les bases **OVN NB/SB** en cluster. Le stockage Ceph est installé **à part**, avec cephadm (partie 10), puis branché.

**Vérifier chaque service d'infrastructure** (adaptez `ENGINE` à `docker` ou `podman`, et vérifiez les noms de conteneurs avec `sudo $ENGINE ps`) :

```bash
# LECTURE SEULE — sur un contrôleur
ENGINE=docker

# Galera : taille du cluster et état (le mot de passe est demandé, jamais passé en argument)
sudo $ENGINE exec -it mariadb mariadb -uroot -p -e \
  "SHOW GLOBAL STATUS WHERE Variable_name IN \
   ('wsrep_cluster_size','wsrep_cluster_status','wsrep_local_state_comment','wsrep_ready');"
# Attendu : cluster_size=3, cluster_status=Primary, Synced, ready=ON

# RabbitMQ : membres du cluster et type des files
sudo $ENGINE exec rabbitmq rabbitmqctl cluster_status
sudo $ENGINE exec rabbitmq rabbitmqctl list_queues name type consumers | head -n 20
# Attendu : 3 nœuds en marche, files de type quorum pour les services

# VIP : quel contrôleur la porte ?
ip -br address | grep "<ip-vip>"

# OVN : état logique et chassis enregistrés
sudo $ENGINE exec ovn_northd ovn-nbctl --no-leader-only show | head -n 30
sudo $ENGINE exec ovn_northd ovn-sbctl --no-leader-only show
```

Les noms de conteneurs et la disponibilité des clients OVN dans chaque conteneur varient selon les images : adaptez les commandes à votre déploiement.

### 6.8 Et l'installation manuelle ?

Installer chaque service à la main (création des bases, utilisateurs, endpoints, fichiers de configuration) reste **formateur pour comprendre les dépendances**. Mais une installation manuelle partielle n'est **pas** une procédure de production : elle oublie facilement l'authentification interservices, le TLS, les mappings de cellules ou la haute disponibilité. Cette lecture commentée est déplacée en **annexe B**.

### À retenir

- Lab, POC et production n'apportent pas les mêmes preuves.
- DevStack sur une branche **stable**, avec un mot de passe unique, dans une VM jetable.
- Kolla-Ansible : `bootstrap-servers`, `prechecks`, `pull`, `deploy`, `post-deploy` — et on n'ignore jamais un precheck en échec.
- `clouds.yaml` + `secure.yaml` ; un utilisateur non administrateur pour les scénarios applicatifs.
- SSH limité à un CIDR, adresse flottante lue et non supposée, test négatif, nettoyage dans l'ordre.

---

## Partie 7 — Conception en production : *Design for Failure*

🔬 **Expert** · ⏱️ ~75 min · Étape **CONCEVOIR**

**Objectifs.** Vous saurez :

- construire un catalogue de services et dimensionner une plateforme en N+1 ;
- utiliser régions, cellules, zones de disponibilité et agrégats en les reliant à de **vrais** domaines de panne ;
- dimensionner le calcul (surallocation, cœurs dédiés, NUMA, huge pages, GPU) à partir de mesures ;
- distinguer la haute disponibilité de l'API, des composants à état, du stockage et des charges applicatives ;
- exprimer des objectifs de service (SLI, SLO) et un budget d'erreur.

### 7.1 Le principe

> « Everything fails, all the time. » — Werner Vogels, directeur technique d'Amazon

On ne conçoit pas une plateforme pour qu'elle ne tombe jamais en panne ; on la conçoit pour qu'une panne **attendue** n'interrompe pas le service, et qu'une panne **inattendue** soit détectée, contenue et réparée.

> 💡 **Analogie** — Un immeuble prévoit plusieurs escaliers, des portes coupe-feu et un groupe électrogène, parce qu'il suppose qu'un incendie ou une coupure arrivera un jour.
> **Limite :** un immeuble ne se reconfigure pas tout seul ; une plateforme peut basculer automatiquement, mais seulement pour les pannes qu'on a prévues et testées.

### 7.2 Commencer par le catalogue

| Élément | Questions à trancher |
|---|---|
| **Personas** | Qui consomme (équipes projet), qui opère (plateforme), qui audite (sécurité, conformité) ? |
| **Flavors** | Familles (usage général, CPU dédié, mémoire, GPU), tailles, nommage stable |
| **Images** | Systèmes supportés, cycle de mise à jour, durée de support |
| **Types de volumes** | Performance, chiffrement, sauvegarde incluse ou non |
| **Réseaux** | Réseaux de projet, réseaux provider, accès externe, DNS |
| **Quotas** | Par défaut et sur demande, processus d'augmentation |
| **Objectifs de disponibilité** | Pour l'API, le provisionnement, le stockage — **pas** pour les applications des locataires |

Sans catalogue, chaque équipe crée ses propres conventions et la plateforme devient ingérable.

### 7.3 Architecture physique et dimensionnement

**Règles de base :**

| Domaine | Règle | Raison |
|---|---|---|
| Plan de contrôle | 3 contrôleurs (nombre impair) | Quorum de Galera, RabbitMQ et des bases OVN |
| Calcul | Capacité **N+1** au minimum | Absorber la perte ou la maintenance d'un hôte |
| Stockage Ceph | Au moins 3 hôtes, 4 ou plus pour pouvoir re-répliquer après la perte d'un hôte | Réplication ×3 par domaine de panne « hôte » |
| Alimentation | Double alimentation sur deux circuits | Panne d'un circuit |
| Réseau | Liens agrégés vers deux commutateurs | Panne d'un lien ou d'un commutateur |
| Emplacement | Contrôleurs répartis sur plusieurs baies | Panne d'une baie |

**Calcul N+1 — exemple :**

```text
10 computes × 512 Gio de RAM, 16 Gio réservés par hôte (système, conteneurs)
Capacité utile par hôte      = 512 − 16 = 496 Gio
Capacité totale              = 10 × 496 = 4 960 Gio
Capacité N+1 (un hôte perdu) = 9 × 496  = 4 464 Gio
→ Alerte de capacité à ~85 % de 4 464 Gio ≈ 3 794 Gio alloués
```

Ce calcul suppose que les VM d'un hôte défaillant **peuvent** être relancées ailleurs (voir 7.7). Mesurez aussi la consommation réelle : un dimensionnement fondé seulement sur les flavors surestime ou sous-estime selon les profils.

### 7.4 Ségrégation : régions, cellules, zones, agrégats

| Mécanisme | Ce que c'est | Isolation obtenue | Usage |
|---|---|---|---|
| **Région** | Déploiement OpenStack complet et autonome | Forte : bases, messagerie, API séparées | Sites distincts, contraintes réglementaires |
| **Cellule (Cells v2)** | Partition de Nova avec sa base et sa file | Panne de base ou de file contenue à une cellule | Très grande échelle |
| **Zone de disponibilité** | Étiquette exposée aux utilisateurs sur un agrégat d'hôtes | **Logique** : vaut ce que vaut le domaine physique sous-jacent | Répartir des répliques |
| **Agrégat d'hôtes** | Groupe d'hôtes avec métadonnées | Aucune en soi ; outil de placement | Matériel spécifique, hôtes réservés |

```text
Région PARIS                                   Région LYON
├── Cellule 1                                  └── ...
│    ├── AZ "salle-A"  (agrégat : baies A1-A4, circuit électrique A)
│    └── AZ "salle-B"  (agrégat : baies B1-B4, circuit électrique B)
└── Cellule 2
     └── ...
Keystone : partagé entre régions, ou fédéré
```

:::caution[Une zone de disponibilité n'est pas automatiquement un domaine de panne]
Dans OpenStack, une zone de disponibilité Nova est **une étiquette sur un agrégat**. Elle ne protège que si les hôtes qu'elle regroupe partagent réellement une alimentation, un réseau et un refroidissement **distincts** de ceux des autres zones. Les zones de Cinder et de Neutron sont des notions séparées de celles de Nova : alignez-les explicitement.
:::

🏢 **Cas fictif — transport.** *RailEst* exploite trois régions (une par pays) avec une fédération d'identité au niveau du groupe. Dans chaque région, deux zones correspondent à deux salles alimentées par des postes électriques différents. Les applications critiques déploient leurs répliques dans les deux zones.

### 7.5 Le calcul avancé

#### Surallocation : un choix mesuré, pas une constante

La surallocation consiste à allouer plus de ressources virtuelles que physiques, en pariant que toutes les VM ne consomment pas tout en même temps.

> 💡 **Analogie** — Une compagnie aérienne qui vend un peu plus de billets que de sièges, parce que certains passagers ne viennent pas.
> **Limite :** pour le CPU, un excès se traduit par de la lenteur ; pour la **mémoire**, par l'arrêt brutal de VM ou un échange disque catastrophique.

| Ressource | Point de départ courant | Quand le réduire |
|---|---|---|
| vCPU | 2:1 à 4:1 pour un usage général | Latence sensible, CPU steal mesuré élevé |
| Mémoire | **1:1** | Presque toujours ; une surallocation mémoire exige une maîtrise fine |
| Disque | 1:1 | Allocation fine seulement avec supervision stricte |

Ces valeurs sont des points de départ, pas des normes. Les ratios s'expriment dans l'inventaire Placement de chaque hôte (paramètres `cpu_allocation_ratio`, `ram_allocation_ratio` et leurs variantes `initial_*`), ce qui permet des ratios différents selon les agrégats.

#### Cœurs dédiés, NUMA, huge pages

```ini
# nova.conf d'un compute dédié aux charges sensibles (extrait, via les surcharges Kolla)
[compute]
cpu_dedicated_set = 4-31,36-63     # cœurs réservés aux vCPU dédiés (PCPU)
cpu_shared_set = 2-3,34-35         # cœurs pour les vCPU partagés et l'émulation
[DEFAULT]
reserved_host_memory_mb = 16384
```

```bash
# MODIFICATION LAB — flavor qui consomme des cœurs dédiés sur un seul nœud NUMA
openstack --os-cloud lab-admin flavor create cpu.dedicated.medium \
  --vcpus 4 --ram 16384 --disk 0 --private \
  --property hw:cpu_policy=dedicated \
  --property hw:numa_nodes=1 \
  --property hw:mem_page_size=large
```

Les huge pages doivent être réservées au démarrage de l'hôte (paramètres du noyau). Les cœurs dédiés réduisent la gigue ; ils diminuent aussi la densité et compliquent la migration à chaud (hôte cible compatible requis).

#### GPU et accélérateurs

| Mode | Principe | Points d'attention |
|---|---|---|
| Passthrough PCI | Un GPU entier attribué à une VM | Simple, pas de partage, migration limitée |
| vGPU (*mediated devices*) | Un GPU découpé en vGPU par le pilote constructeur | Licences constructeur, profils fixes |
| Partitionnement matériel | Selon les capacités du GPU | Dépend du modèle et du pilote |

Placement expose ces ressources (classes `VGPU`, `PCI_DEVICE` ou classes personnalisées) et des traits ; les flavors les réclament.

#### Choisir l'hyperviseur

KVM est le choix par défaut et le mieux couvert. La matrice de support de Nova liste les autres pilotes et leurs fonctions (le pilote VMware vCenter y figure encore ; certains pilotes historiques ont été retirés) : vérifiez-la pour la version visée avant toute décision. Ironic fournit du bare metal par la même API.

### 7.6 Stockage et réseau : décisions de conception

| Décision | Options | Critères |
|---|---|---|
| Backend bloc | Ceph RBD, baie SAN avec pilote Cinder | Coût, compétences, échelle, dépendance éditeur |
| Disque des VM | Éphémère local, éphémère sur Ceph, démarrage sur volume | Migration à chaud, performance, persistance |
| Routage | OVN distribué avec gateway chassis | Simplicité, performance est-ouest |
| MTU | Underlay 9000 si possible | Éviter la fragmentation et les blocages silencieux |
| Plan de flux | Matrice des flux autorisés entre réseaux | Pare-feu, audits, dépannage |

:::note[Démarrer sur volume ne suffit pas à rendre une application disponible]
Un disque sur Ceph survit à la perte d'un compute et facilite la migration. Mais la VM elle-même s'arrête avec son hôte, et ne redémarre ailleurs que si un mécanisme l'y relance (7.7). Distinguez la disponibilité **de l'API**, **du stockage** et **de l'application**.
:::

### 7.7 Haute disponibilité du plan de contrôle

#### Services sans état et composants à état

| Composant | Nature | Mécanisme de HA | À surveiller |
|---|---|---|---|
| API (Nova, Neutron, Keystone…) | Sans état | Plusieurs instances actives derrière HAProxy | Codes 5xx, latence |
| Scheduler, conductor | Sans état (état en base) | Plusieurs instances | Files de messages |
| **MariaDB Galera** | À état | Réplication synchrone, quorum majoritaire | Taille du cluster, état `Primary`/`Synced` |
| **RabbitMQ** | À état | Files quorum (Raft), majorité | Quorum par file, mémoire, disque |
| **Bases OVN NB/SB** | À état | Cluster ovsdb Raft | Leader, membres |
| Memcached | Cache | Plusieurs instances indépendantes | Taux d'éviction |
| `cinder-volume` | À état selon le pilote | Actif/passif, ou actif/actif avec coordination selon le pilote | Service up, verrous |
| `nova-compute` | Lié à un hôte | Aucune : il gère les VM de son hôte | État du service |

**Galera.** Galera est **multi-primaire** : chaque nœud peut accepter des écritures, validées par un mécanisme de certification. Des écritures concurrentes sur la même ligne via deux nœuds provoquent des **conflits de certification** (transactions annulées). C'est pourquoi Kolla configure HAProxy pour envoyer le trafic SQL vers **un seul nœud actif**, les autres en secours : c'est un **choix d'exploitation**, pas une limite de Galera. Le cluster reste opérationnel tant qu'une **majorité** de nœuds se voit.

**RabbitMQ.** Les files *quorum* répliquent chaque message sur une majorité de nœuds. Avec 3 nœuds, une file supporte la perte d'un nœud. Les files classiques mirroirées et la politique `ha-mode` n'existent plus dans RabbitMQ 4.x.

**VIP et Keepalived.** Keepalived (protocole VRRP) déplace l'adresse IP virtuelle vers un contrôleur sain. Ce n'est **pas** un mécanisme de quorum : il ne protège ni Galera ni RabbitMQ d'une partition réseau. Une mauvaise configuration (même `virtual_router_id` que d'autres équipements, VRRP filtré) peut produire deux porteurs de VIP simultanés.

```text
          VIP 10.10.40.10 (VRRP)
                  │
            ┌─────┴─────┐
            │  HAProxy  │  sur chaque contrôleur
            └─────┬─────┘
     ┌────────────┼────────────┐
  API ctl01    API ctl02    API ctl03      ← actif/actif
  Galera ●     Galera ○     Galera ○       ← trafic SQL vers un nœud (●), quorum 2/3
  RabbitMQ     RabbitMQ     RabbitMQ       ← files quorum, majorité 2/3
  OVN DB       OVN DB       OVN DB         ← Raft, majorité 2/3
```

#### HAProxy : modes et algorithmes

| Mode | Niveau | Usage |
|---|---|---|
| `tcp` | 4 | Flux non HTTP (base de données, AMQP) |
| `http` | 7 | API REST : vérifications de santé HTTP, en-têtes, terminaison TLS |

| Algorithme | Comportement | Usage |
|---|---|---|
| `roundrobin` | À tour de rôle | API sans état |
| `leastconn` | Vers le moins chargé | Connexions longues |
| `source` | Selon l'IP source (affinité) | Cas nécessitant une affinité de session |

Les vérifications de santé (*health checks*) doivent tester le service, pas seulement le port TCP.

#### Les gateway chassis OVN

La sortie vers le réseau externe (SNAT, Floating IP centralisées) passe par des **gateway chassis**. Déclarez-en plusieurs avec des priorités : en cas de perte, OVN bascule le port de passerelle du routeur vers le suivant.

### 7.8 Haute disponibilité des charges de travail

:::caution[OpenStack ne redémarre pas automatiquement vos VM]
Par défaut, si un compute tombe, ses VM s'arrêtent avec lui. Elles ne repartent ailleurs que si un opérateur, un outil ou un service (Masakari) déclenche une **évacuation**, et seulement si l'ancien hôte est **isolé** de façon certaine (*fencing*) — sinon deux copies de la même VM pourraient écrire sur le même disque.
:::

| Stratégie | Principe | Limites |
|---|---|---|
| **Résilience applicative** | Plusieurs instances derrière un load balancer, données répliquées par l'application | La bonne réponse pour les applications modernes |
| **Anti-affinité + zones** | Répliques sur des hôtes et domaines différents | Ne relance rien, évite la perte simultanée |
| **Évacuation manuelle** | `openstack server evacuate` après isolement de l'hôte | Délai humain |
| **Masakari** | Détection de panne d'hôte ou d'instance et évacuation automatique | Exige un fencing fiable et des tests ; optionnel |

#### SLI, SLO, SLA et budget d'erreur

- **SLI** : indicateur mesuré (taux de requêtes API réussies).
- **SLO** : objectif interne (99,9 % sur 30 jours).
- **SLA** : engagement contractuel, avec conséquences ; plus prudent que le SLO.
- **Budget d'erreur** : ce que le SLO autorise comme échec.

```text
Budget (SLI mesuré en temps, fenêtre de 30 jours) = 30 × 24 × 60 × (1 − SLO)
  99,9 %  → 43,2 minutes
  99,95 % → 21,6 minutes
  99,99 % → 4,32 minutes

Sur une année : 99,9 % → ~8,76 heures ; 99,99 % → ~52,6 minutes
```

Pour un SLI fondé sur des requêtes, le budget se calcule en nombre de requêtes en échec autorisées, pas en minutes. Ces valeurs sont des exemples pédagogiques : un SLO se négocie selon le besoin et se démontre par la mesure (partie 13).

### 7.9 Sécurité par conception et coût

**Sécurité dès la conception :** réseaux séparés (management, API, stockage, BMC), TLS sur les endpoints, identité fédérée, journaux d'audit centralisés, sauvegardes hors domaine de panne, réseau BMC inaccessible depuis les locataires (partie 12).

**Coût complet d'un cloud privé :**

| Poste | Exemples |
|---|---|
| Investissement | Serveurs, commutateurs, disques, amortis sur 5 ans |
| Hébergement | Énergie, refroidissement, surface, connectivité |
| Logiciels et support | Support d'une distribution, prestataire, licences invitées |
| **Personnel** | Ingénieurs plateforme, astreinte, sécurité |
| Formation et outillage | Supervision, sauvegarde, CI/CD |
| Capacité inutilisée | Réserve N+1, croissance anticipée |

🏢 **Cas fictif — banque, architecture de référence.**

```text
Banque Hexa — région principale
├── 3 contrôleurs (Galera, RabbitMQ quorum, OVN DB Raft, HAProxy/VIP) sur 3 baies
├── 2 zones de disponibilité alignées sur deux salles et deux arrivées électriques
├── Computes "généraux" (ratio vCPU 3:1) et "sensibles" (cœurs dédiés, agrégat réservé)
├── Ceph : 6 hôtes, réplication ×3, domaine de panne "baie"
├── Sauvegardes vers un cluster distinct sur un autre site
└── Supervision hébergée hors du cloud supervisé

Objectifs annoncés à démontrer en exercice : RTO 1 h, RPO 15 min pour les données
critiques ; SLO API 99,9 % sur 30 jours.
```

### 7.10 Atelier — Tolérer la perte d'un contrôleur et d'un compute

```text
Identifiant : LAB-16 (conception) | Niveau : avancé | Statut : proposé
Objectif : concevoir puis éprouver une topologie qui survit à la perte d'un contrôleur et d'un compute
Environnement : POC multi-nœuds sur hôtes physiques distincts (sinon, résultats non probants)
Étapes :
  1. Dessiner la topologie et la matrice des flux.
  2. Écrire ce qui doit rester disponible et ce qui sera interrompu.
  3. Couper un contrôleur : vérifier VIP, quorum Galera (2/3), RabbitMQ, OVN DB, API.
  4. Couper un compute : constater l'arrêt de ses VM, dérouler l'évacuation documentée.
  5. Mesurer la capacité restante et la comparer au calcul N+1.
Résultats attendus (à écrire AVANT le test) :
  - API disponible, éventuellement quelques requêtes en échec pendant la bascule de VIP ;
  - VM du compute arrêté indisponibles jusqu'à évacuation ou bascule applicative ;
  - aucune perte de données sur les volumes Ceph.
Garde-fous : environnement autorisé, sauvegarde préalable, critère d'arrêt écrit.
```

### À retenir

- Catalogue d'abord, matériel ensuite ; dimensionnement N+1 calculé et mesuré.
- Une zone de disponibilité ne vaut que si elle correspond à un domaine de panne physique.
- Surallocation : mesurée, prudente sur le CPU, presque toujours nulle sur la mémoire.
- VRRP déplace une IP ; le quorum de Galera, RabbitMQ et OVN repose sur une majorité.
- Galera est multi-primaire ; écrire sur un seul nœud est un choix d'exploitation.
- Aucune VM ne redémarre seule après la perte d'un hôte : la résilience se conçoit au niveau applicatif.

---

## Partie 8 — Déploiement et gestion du cycle de vie

🔬 **Expert** · ⏱️ ~90 min · Étape **CONSTRUIRE**

**Objectifs.** Vous saurez :

- organiser un déploiement Kolla-Ansible multi-nœuds (inventaire, surcharges, secrets, registre) ;
- appliquer un changement maîtrisé et vérifier la configuration produite ;
- comparer les outils de déploiement sans mélanger leurs procédures ;
- provisionner du bare metal avec Ironic en maîtrisant les opérations destructrices ;
- écrire une stack Heat complète, la mettre à jour et la supprimer proprement ;
- situer TripleO et la transition RHOSP → RHOSO.

:::note[Changement par rapport aux versions précédentes du guide]
Le parcours de déploiement nominal n'est plus TripleO : le projet a été retiré en amont et RHOSP 17.1 est la dernière version Red Hat qui l'utilise. **Heat** et **Ironic**, que TripleO utilisait, sont présentés ici comme des services autonomes. Les procédures TripleO sont conservées, datées et isolées, en **annexe A**.
:::

### 8.1 Kolla-Ansible multi-nœuds

> 💡 **Analogie** — Une partition d'orchestre : l'inventaire dit qui joue quel instrument, `globals.yml` fixe la tonalité, les surcharges sont les annotations du chef pour certains musiciens.
> **Limite :** un orchestre improvise un peu ; un déploiement doit être strictement reproductible, d'où la BOM et Git.

#### Organisation des fichiers

```text
/etc/kolla/
├── globals.yml              # paramètres globaux (versionné, sans secret)
├── passwords.yml            # secrets (chiffré, jamais en clair dans Git)
└── config/                  # surcharges, fusionnées avec la configuration générée
    ├── nova.conf            # s'applique à tous les services Nova
    ├── nova/
    │   ├── nova-compute.conf        # à un service précis
    │   └── cmp01/nova.conf          # à un hôte précis
    ├── neutron/ml2_conf.ini
    └── glance/ceph.conf ...         # fichiers Ceph (partie 10)
inventaires/
├── lab/multinode
├── preprod/multinode
└── prod/multinode
```

Les surcharges au format INI sont **fusionnées** avec la configuration générée : on n'écrit que les options qui diffèrent.

#### Images et registre

En production, ne tirez pas les images directement d'Internet à chaque déploiement : **répliquez-les** dans un registre interne (Harbor, par exemple), avec des étiquettes immuables, des scans de vulnérabilités et une liste d'empreintes conservée avec la BOM. `globals.yml` pointe alors vers ce registre (variables de registre et d'étiquette d'image, à vérifier dans la référence de votre version).

#### Secrets

`passwords.yml` peut être chiffré avec Ansible Vault ; la CLI Kolla-Ansible permet de fournir le mot de passe du coffre lors de l'exécution (option à vérifier selon la version). Le mot de passe du coffre lui-même vit dans un gestionnaire de secrets, pas sur le poste de l'administrateur.

### 8.2 Le cycle de vie avec Kolla-Ansible

| Commande | Usage | Effet |
|---|---|---|
| `bootstrap-servers` | Préparer de nouveaux hôtes | Installe le moteur de conteneurs et les prérequis |
| `prechecks` | Avant tout déploiement ou changement | Contrôles sans modification |
| `pull` | Avant un déploiement | Télécharge les images |
| `deploy` | Première installation, ajout d'hôtes | Crée et démarre les conteneurs |
| `post-deploy` | Après installation | Fichiers d'authentification administrateur |
| `genconfig` | Vérifier un changement | **Génère la configuration sans redémarrer** les services |
| `reconfigure` | Appliquer un changement de configuration | Régénère et redémarre les services concernés |
| `upgrade` | Changer de série OpenStack | Migrations de schéma, redémarrages ordonnés (partie 14) |
| `mariadb_recovery` | Après un arrêt complet de Galera | Redémarrage contrôlé du cluster |
| `mariadb_backup` | Sauvegarde des bases | Sauvegarde avec mariabackup |
| `stop` | Arrêter des services sur des hôtes | Arrête les conteneurs |
| `destroy` | Supprimer le déploiement | **Destructif** : exige une confirmation explicite |

Options utiles : `--limit <hôte>` pour cibler des hôtes, `--tags <service>` pour cibler des services.

#### Atelier — Un changement maîtrisé

```text
Identifiant : LAB-16 (changement) | Niveau : avancé | Statut : proposé
Objectif : modifier une option de Nova et vérifier la configuration rendue avant application
```

```bash
# MODIFICATION LAB — exemple : ratio de surallocation vCPU d'un compute
mkdir -p /etc/kolla/config/nova/cmp01
cat > /etc/kolla/config/nova/cmp01/nova.conf <<'EOF'
[DEFAULT]
cpu_allocation_ratio = 3.0
EOF
git -C /srv/openstack-lab add kolla/config && git -C /srv/openstack-lab commit -m "nova: ratio vCPU 3.0 sur cmp01"

# 1. Générer sans redémarrer, puis vérifier le fichier produit sur l'hôte
kolla-ansible genconfig -i ./multinode --limit cmp01 --tags nova
ssh cmp01 "sudo grep -n cpu_allocation_ratio /etc/kolla/nova-compute/nova.conf"

# 2. Appliquer
kolla-ansible reconfigure -i ./multinode --limit cmp01 --tags nova
```

```bash
# LECTURE SEULE — 3. vérifier l'effet dans Placement
openstack --os-cloud lab-operator resource provider inventory show <rp-uuid-cmp01> VCPU
```

**Résultat attendu :** l'option apparaît dans la configuration rendue, puis `allocation_ratio` vaut 3.0 dans l'inventaire de l'hôte. `cpu_allocation_ratio` impose la valeur à chaque mise à jour de l'inventaire ; la variante `initial_cpu_allocation_ratio` ne s'applique qu'à la création de l'inventaire et laisse ensuite la main à l'API Placement. Choisissez **une** source de vérité et vérifiez toujours l'effet réel.

**Retour arrière :** `git revert` du commit, puis `reconfigure` sur le même périmètre.

### 8.3 Les autres outils de déploiement

| Outil | Modèle | Ce qu'il implique |
|---|---|---|
| **OpenStack-Ansible** | Services dans des conteneurs LXC ou sur l'hôte | Rôles Ansible très configurables |
| **Kayobe** | Kolla-Ansible + Bifrost (Ironic autonome) | Provisionnement des serveurs nus inclus |
| **OpenStack-Helm** | Services en charts Helm sur Kubernetes | Compétences Kubernetes indispensables |
| **Canonical Sunbeam** | Plan de contrôle sur Kubernetes, snaps | Écosystème et support Canonical |
| **Red Hat RHOSO** | Plan de contrôle sur OpenShift, data plane EDPM | Écosystème et support Red Hat |

:::caution[Ne mélangez pas les procédures]
Chaque outil a ses propres fichiers, noms de services, chemins de journaux et commandes d'exploitation. Une procédure écrite pour Kolla ne s'applique pas à OpenStack-Ansible ou à RHOSO. Documentez l'outil et la version en tête de chaque runbook.
:::

### 8.4 Ironic : le bare metal à la demande

> 💡 **Analogie** — Un service de location de camions plutôt que de voitures partagées : on vous remet un véhicule entier, que vous conduisez seul, puis il est nettoyé avant le client suivant.
> **Limite :** le « nettoyage » d'un serveur peut effacer définitivement ses disques ; ce n'est pas un détail logistique.

#### Pourquoi le bare metal

- Charges qui supportent mal la virtualisation (bases très intensives, HPC, latence extrême).
- Accès direct au matériel (GPU, cartes spécialisées).
- Provisionnement des hôtes de l'infrastructure elle-même (computes, nœuds Ceph).

#### Les briques

| Brique | Rôle |
|---|---|
| **BMC** | Contrôleur de gestion du serveur (iDRAC, iLO, XClarity…) |
| **Redfish** | API REST moderne de gestion des BMC ; **à privilégier** |
| **IPMI** | Protocole historique de gestion à distance, faiblesses de sécurité connues ; à limiter |
| **PXE / iPXE / virtual media** | Démarrage réseau ou par média virtuel |
| **DHCP** | Adresse temporaire pendant le provisionnement |
| **IPA** (*Ironic Python Agent*) | Système temporaire en mémoire qui inspecte, nettoie et écrit l'image |
| `ironic-api`, `ironic-conductor` | API et orchestration des opérations |

```text
┌────────────┐  Redfish (réseau OOB isolé)  ┌──────────────┐
│ ironic-    │─────────────────────────────►│ BMC serveur  │
│ conductor  │                              └──────┬───────┘
│            │  PXE/iPXE ou virtual media          │ démarrage
│            │─────────────────────────────►┌──────┴───────┐
│            │◄──── API de l'agent IPA ─────│ IPA en RAM   │
└────────────┘                              │ écrit l'image│
      ▲                                     └──────────────┘
      │ Nova (flavor bare metal), Neutron (réseau de provisionnement), Glance (image)
```

#### Le cycle d'états d'un nœud

```text
enroll ──manage──► manageable ──inspect──► (inspection) ──► manageable
                        │
                     provide ──► cleaning ──► available ──deploy──► active
                                    ▲                                 │
                                    └──────── undeploy / suppression ─┘
```

:::danger[Le nettoyage automatique efface des disques]
Le passage `provide` et la suppression d'une instance bare metal déclenchent, si le nettoyage automatique est activé, l'**effacement des métadonnées** ou des **disques entiers**. Vérifiez la configuration du nettoyage, ciblez le nœud par son nom ou son UUID, et ne lancez jamais ces opérations sur un serveur dont les données n'ont pas été sauvegardées.
:::

#### Enrôler un nœud avec Redfish

Les identifiants BMC ne doivent pas apparaître dans l'historique du shell. On décrit les nœuds dans un fichier généré à partir d'un coffre, puis on l'importe :

```yaml
# nodes.yaml — généré depuis le coffre, droits 600, supprimé après import
nodes:
  - name: bm-01
    driver: redfish
    resource_class: baremetal.gold
    driver_info:
      redfish_address: https://10.10.10.21
      redfish_system_id: /redfish/v1/Systems/1
      redfish_username: "<depuis-le-coffre>"
      redfish_password: "<depuis-le-coffre>"
      redfish_verify_ca: /etc/ironic/bmc-ca.pem
    ports:
      - address: "<mac-de-la-carte-de-provisionnement>"
```

```bash
# MODIFICATION LAB — enrôlement et inspection
openstack --os-cloud lab-admin baremetal create nodes.yaml
shred -u nodes.yaml
openstack --os-cloud lab-admin baremetal node manage bm-01
openstack --os-cloud lab-admin baremetal node inspect --wait bm-01
openstack --os-cloud lab-admin baremetal node show bm-01 -c provision_state -c properties
```

```bash
# DESTRUCTIF / IRRÉVERSIBLE — nettoyage puis mise à disposition de bm-01 uniquement
openstack --os-cloud lab-admin baremetal node provide --wait bm-01
```

#### L'exposer aux utilisateurs via Nova

```bash
# MODIFICATION LAB — un flavor qui réclame exactement un nœud de classe "baremetal.gold"
openstack --os-cloud lab-admin flavor create bm.gold \
  --ram 1 --vcpus 1 --disk 0 --private \
  --property resources:CUSTOM_BAREMETAL_GOLD=1 \
  --property resources:VCPU=0 \
  --property resources:MEMORY_MB=0 \
  --property resources:DISK_GB=0
```

La classe de ressource `baremetal.gold` devient `CUSTOM_BAREMETAL_GOLD` dans Placement. Les ressources standard sont mises à zéro : on réserve **un nœud entier**, pas des vCPU.

**Bonnes pratiques :** réseau BMC isolé et inaccessible aux locataires ; identifiants BMC propres à chaque serveur et renouvelés ; certificats BMC vérifiés ; journalisation des opérations d'alimentation ; nettoyage documenté et testé.

### 8.5 Heat : l'orchestration native

> 💡 **Analogie** — Une recette de cuisine : la liste des ingrédients (ressources), les quantités (paramètres) et l'ordre imposé par les dépendances.
> **Limite :** une recette ne dit pas comment rattraper un plat raté ; une mise à jour de stack peut **remplacer** une ressource, avec perte de son contenu.

```text
openstack stack ... ──► heat-api ──► heat-engine ──► API Nova, Neutron, Cinder, Octavia…
                                         │
                                    base "heat" (état des stacks)
```

| Notion | Rôle |
|---|---|
| **Template HOT** | Fichier YAML décrivant les ressources |
| **Paramètres / sorties** | Entrées et valeurs exportées |
| **Dépendances** | Implicites (`get_resource`, `get_attr`) ou explicites (`depends_on`) |
| **Stack** | Instance d'un template |
| **Politique de suppression** | `Delete`, `Retain` ou `Snapshot` par ressource |
| **Mise à jour** | En place, ou **remplacement** selon la propriété modifiée |

:::caution[Un outil par objet]
Si Heat gère une ressource, ne la modifiez pas avec Terraform ni à la main : l'état de Heat deviendrait faux et la prochaine mise à jour imprévisible. La partie 11 précise le rôle de chaque outil.
:::

#### Une vraie application 3-tiers

Le template suivant crée réseau, routeur, groupes de sécurité, deux serveurs web derrière un load balancer Octavia avec contrôle de santé, un serveur applicatif et un serveur de base de données avec un volume conservé à la suppression.

```yaml
heat_template_version: 2021-04-16

description: >
  Application 3-tiers de laboratoire. Deux web derrière Octavia, un serveur
  applicatif, une base PostgreSQL avec volume conservé à la suppression.

parameters:
  image:
    type: string
    default: ubuntu-24.04-validated
  flavor:
    type: string
    default: lab.small
  key_name:
    type: string
  public_net:
    type: string
    default: public
  admin_cidr:
    type: string
    description: CIDR autorisé en SSH
  db_password:
    type: string
    hidden: true
    constraints:
      - length: {min: 16}
  dns_servers:
    type: comma_delimited_list
    default: "10.10.30.53"

resources:
  # --- Réseau -------------------------------------------------------------
  net:
    type: OS::Neutron::Net
  subnet:
    type: OS::Neutron::Subnet
    properties:
      network: {get_resource: net}
      cidr: 10.50.0.0/24
      dns_nameservers: {get_param: dns_servers}
  router:
    type: OS::Neutron::Router
    properties:
      external_gateway_info:
        network: {get_param: public_net}
  router_if:
    type: OS::Neutron::RouterInterface
    properties:
      router: {get_resource: router}
      subnet: {get_resource: subnet}

  # --- Groupes de sécurité ------------------------------------------------
  sg_web:
    type: OS::Neutron::SecurityGroup
    properties:
      rules:
        # Avec le provider Amphora, le trafic arrive depuis le sous-réseau ;
        # avec le provider OVN, l'IP source du client est conservée : adapter.
        - {protocol: tcp, port_range_min: 80, port_range_max: 80, remote_ip_prefix: 10.50.0.0/24}
        - {protocol: tcp, port_range_min: 22, port_range_max: 22, remote_ip_prefix: {get_param: admin_cidr}}
  sg_app:
    type: OS::Neutron::SecurityGroup
    properties:
      rules:
        - {protocol: tcp, port_range_min: 8080, port_range_max: 8080,
           remote_mode: remote_group_id, remote_group_id: {get_resource: sg_web}}
  sg_db:
    type: OS::Neutron::SecurityGroup
    properties:
      rules:
        - {protocol: tcp, port_range_min: 5432, port_range_max: 5432,
           remote_mode: remote_group_id, remote_group_id: {get_resource: sg_app}}

  # --- Tier web -----------------------------------------------------------
  web1_port:
    type: OS::Neutron::Port
    properties:
      network: {get_resource: net}
      fixed_ips: [{subnet: {get_resource: subnet}}]
      security_groups: [{get_resource: sg_web}]
  web1:
    type: OS::Nova::Server
    properties:
      image: {get_param: image}
      flavor: {get_param: flavor}
      key_name: {get_param: key_name}
      networks: [{port: {get_resource: web1_port}}]
      user_data_format: RAW
      user_data: |
        #cloud-config
        packages: [nginx]
        runcmd:
          - systemctl enable --now nginx

  web2_port:
    type: OS::Neutron::Port
    properties:
      network: {get_resource: net}
      fixed_ips: [{subnet: {get_resource: subnet}}]
      security_groups: [{get_resource: sg_web}]
  web2:
    type: OS::Nova::Server
    properties:
      image: {get_param: image}
      flavor: {get_param: flavor}
      key_name: {get_param: key_name}
      networks: [{port: {get_resource: web2_port}}]
      user_data_format: RAW
      user_data: |
        #cloud-config
        packages: [nginx]
        runcmd:
          - systemctl enable --now nginx

  # --- Tier applicatif ----------------------------------------------------
  app_port:
    type: OS::Neutron::Port
    properties:
      network: {get_resource: net}
      fixed_ips: [{subnet: {get_resource: subnet}}]
      security_groups: [{get_resource: sg_app}]
  app:
    type: OS::Nova::Server
    properties:
      image: {get_param: image}
      flavor: {get_param: flavor}
      key_name: {get_param: key_name}
      networks: [{port: {get_resource: app_port}}]

  # --- Tier base de données -----------------------------------------------
  db_port:
    type: OS::Neutron::Port
    properties:
      network: {get_resource: net}
      fixed_ips: [{subnet: {get_resource: subnet}}]
      security_groups: [{get_resource: sg_db}]
  db_volume:
    type: OS::Cinder::Volume
    deletion_policy: Retain          # le volume survit à la suppression de la stack
    properties:
      size: 20
      volume_type: standard
  db:
    type: OS::Nova::Server
    properties:
      image: {get_param: image}
      flavor: {get_param: flavor}
      key_name: {get_param: key_name}
      networks: [{port: {get_resource: db_port}}]
      user_data_format: RAW
      user_data:
        str_replace:
          template: |
            #cloud-config
            packages: [postgresql]
            runcmd:
              - sudo -u postgres psql -c "ALTER USER postgres PASSWORD '__DB_PASSWORD__';"
          params:
            __DB_PASSWORD__: {get_param: db_password}
  db_attach:
    type: OS::Cinder::VolumeAttachment
    properties:
      instance_uuid: {get_resource: db}
      volume_id: {get_resource: db_volume}

  # --- Répartition de charge ----------------------------------------------
  lb:
    type: OS::Octavia::LoadBalancer
    properties:
      vip_subnet: {get_resource: subnet}
  listener:
    type: OS::Octavia::Listener
    properties:
      loadbalancer: {get_resource: lb}
      protocol: HTTP
      protocol_port: 80
  pool:
    type: OS::Octavia::Pool
    properties:
      listener: {get_resource: listener}
      lb_algorithm: ROUND_ROBIN
      protocol: HTTP
  monitor:
    type: OS::Octavia::HealthMonitor
    properties:
      pool: {get_resource: pool}
      type: HTTP
      url_path: /
      delay: 5
      timeout: 3
      max_retries: 3
  member_web1:
    type: OS::Octavia::PoolMember
    properties:
      pool: {get_resource: pool}
      address: {get_attr: [web1_port, fixed_ips, 0, ip_address]}
      protocol_port: 80
      subnet: {get_resource: subnet}
  member_web2:
    type: OS::Octavia::PoolMember
    properties:
      pool: {get_resource: pool}
      address: {get_attr: [web2_port, fixed_ips, 0, ip_address]}
      protocol_port: 80
      subnet: {get_resource: subnet}
  lb_fip:
    type: OS::Neutron::FloatingIP
    depends_on: router_if            # la FIP exige un routeur relié au sous-réseau
    properties:
      floating_network: {get_param: public_net}
      port_id: {get_attr: [lb, vip_port_id]}

outputs:
  url:
    description: URL publique de l'application
    value:
      str_replace:
        template: http://HOST/
        params:
          HOST: {get_attr: [lb_fip, floating_ip_address]}
  db_volume_id:
    description: Volume de la base, conservé à la suppression de la stack
    value: {get_resource: db_volume}
```

:::danger[Mot de passe et user-data]
Ce template transmet le mot de passe par *user-data* pour rester autonome. Le user-data est **lisible par tout processus de la VM** via le service metadata et conservé par Nova. En production, la VM récupère le secret depuis Barbican ou Vault avec une identité dédiée (partie 12), et la configuration fine (montage du volume, paramétrage PostgreSQL) est confiée à Ansible (partie 11).
:::

```bash
# MODIFICATION LAB — cycle de vie de la stack (client Heat installé)
: "${ADMIN_CIDR:?}" ; DB_PW=$(openssl rand -base64 24)
openstack --os-cloud lab-app orchestration template validate -t three-tier.yaml
openstack --os-cloud lab-app stack create --wait -t three-tier.yaml \
  --parameter key_name=lab-app-key --parameter admin_cidr="$ADMIN_CIDR" \
  --parameter db_password="$DB_PW" app3t
openstack --os-cloud lab-app stack output show app3t url
openstack --os-cloud lab-app stack resource list app3t

# Avant toute mise à jour : voir ce qui serait modifié ou REMPLACÉ
openstack --os-cloud lab-app stack update --dry-run -t three-tier-v2.yaml --existing app3t

# Suppression ; le volume de base est conservé (deletion_policy: Retain)
openstack --os-cloud lab-app stack delete --wait --yes app3t
```

**Tests :** l'URL répond en alternant entre web1 et web2 ; arrêter nginx sur web1 le fait passer `ERROR` dans le pool en quelques secondes et le trafic bascule sur web2 ; après suppression, le volume `db_volume_id` existe toujours (à supprimer explicitement s'il n'est plus utile).

#### Mise à l'échelle automatique

Un groupe auto-scalé (`OS::Heat::AutoScalingGroup`) réplique un **template imbriqué** qui crée à la fois le serveur et son `PoolMember`. Le déclenchement automatique repose sur des alarmes de télémétrie (Aodh, avec un backend de métriques adapté à la release) ; sans télémétrie, une politique de mise à l'échelle peut être déclenchée par un appel signé (webhook) depuis votre supervision.

```yaml
# Extrait — le groupe réplique web_member.yaml (serveur + PoolMember)
web_group:
  type: OS::Heat::AutoScalingGroup
  properties:
    min_size: 2
    max_size: 6
    resource:
      type: web_member.yaml
      properties:
        pool: {get_resource: pool}
        subnet: {get_resource: subnet}
        security_group: {get_resource: sg_web}
scale_out:
  type: OS::Heat::ScalingPolicy
  properties:
    auto_scaling_group_id: {get_resource: web_group}
    adjustment_type: change_in_capacity
    scaling_adjustment: 1
    cooldown: 120
```

🏢 **Cas fictif — transport.** La billetterie en ligne de *RailEst* utilise un groupe auto-scalé de 4 à 20 serveurs web, déclenché par le taux de requêtes mesuré par sa supervision. Avant chaque ouverture de ventes, l'équipe force manuellement le minimum à 12 : l'autoscaling réagit en minutes, un pic de connexions en secondes.

### 8.6 TripleO et la transition vers RHOSO

**TripleO** (*OpenStack On OpenStack*) déployait OpenStack avec OpenStack : un **undercloud** (petit OpenStack d'installation, avec Ironic et Heat) provisionnait et configurait l'**overcloud** (le cloud de production).

```text
┌──────────────┐  Ironic (bare metal) + Heat/Ansible (configuration)
│  Undercloud  │──────────────────────────────────────────────┐
└──────────────┘                                              ▼
                                              ┌────────────────────────────┐
                                              │ Overcloud : contrôleurs,   │
                                              │ computes, nœuds Ceph       │
                                              └────────────────────────────┘
```

Ses concepts (provisionnement bare metal, rôles, réseaux composables, déploiement déclaratif) restent utiles pour comprendre les parcs existants. L'**annexe A** détaille, en mode historique et versionné, l'installation de l'undercloud, le déploiement de l'overcloud et l'ajout ou le retrait de computes sous RHOSP 17.1.

**Transition RHOSP 17.1 → RHOSO 18.** Red Hat propose une **adoption** : le plan de contrôle est recréé sur OpenShift, les données des services sont reprises, puis les nœuds existants (computes, réseau) sont adoptés comme data plane géré par Ansible. Points clés : contrôle de compatibilité préalable, sauvegardes vérifiées, période de coexistence, validation du data plane, et **suivi strict de la documentation et du support éditeur** de la version visée.

### À retenir

- Kolla-Ansible : inventaire par environnement, surcharges fusionnées, secrets chiffrés, registre interne.
- `genconfig` pour voir, `reconfigure` pour appliquer, `--limit` et `--tags` pour cibler.
- Un outil de déploiement, une procédure : on ne les mélange pas.
- Ironic : Redfish plutôt qu'IPMI, réseau BMC isolé, nettoyage = effacement.
- Heat : dépendances explicites, `--dry-run` avant mise à jour, `deletion_policy: Retain` pour les données.
- TripleO relève de l'annexe historique ; RHOSO est la voie Red Hat actuelle.

---

## Partie 9 — Réseau avancé : OVS, OVN et Octavia

🔬 **Expert** · ⏱️ ~90 min · Étape **CONSTRUIRE**

**Objectifs.** Vous saurez :

- lire la configuration d'Open vSwitch et la relier aux ports Neutron ;
- expliquer l'architecture d'OVN, de Neutron jusqu'aux flux OpenFlow ;
- suivre un paquet est-ouest et nord-sud, et diagnostiquer avec `ovn-trace` et des captures ciblées ;
- reconnaître un problème de MTU et le corriger durablement ;
- déployer un load balancer Octavia et choisir entre les providers Amphora et OVN ;
- connaître les contraintes de SR-IOV, DPDK, QoS, BGP et IPv6.

:::danger[Règle d'exploitation]
Sur un cloud en service, **ne modifiez jamais à la main** les bridges, ports ou flux OVS/OVN : Neutron et OVN les recréent ou, pire, l'état diverge et provoque des coupures difficiles à expliquer. Les commandes de cette partie sont en **lecture seule** sur un cloud réel ; les manipulations se font dans un **bac à sable** dédié.
:::

### 9.1 Open vSwitch

> 💡 **Analogie** — Un commutateur programmable : au lieu d'apprendre seul où envoyer les trames, il suit des règles qu'un contrôleur lui écrit.
> **Limite :** un commutateur physique a des ports visibles ; OVS crée et détruit des ports virtuels en permanence, au rythme des VM.

```text
┌───────────────────────────────────────────────┐
│ ovsdb-server     base de configuration         │  bridges, ports, interfaces
├───────────────────────────────────────────────┤
│ ovs-vswitchd     démon, tables OpenFlow        │  ← programmé par ovn-controller
├───────────────────────────────────────────────┤
│ datapath         noyau (ou DPDK en espace utilisateur)
└───────────────────────────────────────────────┘
```

| Objet | Rôle | Dans OpenStack (ML2/OVN) |
|---|---|---|
| **Bridge** | Commutateur virtuel | `br-int` (intégration, VM et tunnels), `br-ex` (sortie externe) |
| **Port / interface** | Point de connexion | Interface `tap` de chaque VM ; interface de tunnel Geneve |
| **Patch port** | Relie deux bridges | `br-int` ↔ `br-ex` pour les réseaux provider |
| **Tables OpenFlow** | Règles de traitement | Écrites par `ovn-controller` |

Chaque interface de VM porte dans OVS l'identifiant du port Neutron (`external_ids:iface-id`) : c'est le lien entre le monde OpenStack et le commutateur.

```bash
# LECTURE SEULE — sur un compute Kolla (adapter ENGINE et les noms de conteneurs)
ENGINE=docker
sudo $ENGINE exec openvswitch_vswitchd ovs-vsctl show
sudo $ENGINE exec openvswitch_vswitchd ovs-vsctl --columns=name,external_ids find Interface \
  external_ids:iface-id=<port-uuid-neutron>
sudo $ENGINE exec openvswitch_vswitchd ovs-ofctl -O OpenFlow15 dump-flows br-int | head -n 20
```

Avec OVN, les tables de `br-int` sont nombreuses et générées : on ne les lit pas pour comprendre la logique, on utilise `ovn-trace` (9.4). `ovs-appctl ofproto/trace` reste utile pour confirmer ce que fait réellement le datapath d'un hôte.

### 9.2 Linux bridge

Le bridge Linux reste utile pour les réseaux de l'hôte (bonds, VLAN de management) et en lab. Le pilote ML2/LinuxBridge a été **retiré** : ne l'utilisez pas pour un nouveau déploiement Neutron.

```bash
# LECTURE SEULE
ip -d link show type bridge
bridge link
bridge vlan show
```

L'outil `brctl` (paquet `bridge-utils`) est historique : sachez le lire dans d'anciens scripts, utilisez `ip` et `bridge` pour tout nouveau travail.

### 9.3 Bac à sable OVS

```text
Identifiant : LAB-08 (préparation) | Niveau : intermédiaire | Statut : proposé
Environnement : VM dédiée, paquet openvswitch-switch, aucune connexion à un cloud réel
```

```bash
# MODIFICATION LAB — deux espaces de noms reliés par un bridge OVS
sudo ovs-vsctl add-br br-lab
for n in 1 2; do
  sudo ip netns add "ns$n"
  sudo ip link add "veth$n" type veth peer name "veth${n}-ovs"
  sudo ip link set "veth$n" netns "ns$n"
  sudo ovs-vsctl add-port br-lab "veth${n}-ovs"
  sudo ip link set "veth${n}-ovs" up
  sudo ip netns exec "ns$n" ip addr add "10.99.0.$n/24" dev "veth$n"
  sudo ip netns exec "ns$n" ip link set "veth$n" up
done
sudo ip netns exec ns1 ping -c 3 10.99.0.2            # attendu : réponses

# Test négatif : une règle qui jette le trafic de ns1, observée puis retirée
sudo ovs-ofctl add-flow br-lab "priority=100,in_port=veth1-ovs,actions=drop"
sudo ip netns exec ns1 ping -c 2 -W 1 10.99.0.2       # attendu : échec
sudo ovs-ofctl del-flows br-lab "in_port=veth1-ovs"
sudo ovs-ofctl add-flow br-lab "priority=0,actions=NORMAL"

# Nettoyage ciblé
sudo ovs-vsctl del-br br-lab
sudo ip netns delete ns1 && sudo ip netns delete ns2
```

### 9.4 OVN : l'architecture

> 💡 **Analogie** — Un plan de ville centralisé (le nord) traduit en instructions de navigation (le sud) que chaque GPS embarqué (`ovn-controller`) applique localement.
> **Limite :** si le serveur de plans est indisponible, les GPS continuent avec les instructions déjà reçues, mais aucun nouveau trajet (nouvelle VM, nouveau port) n'est calculé.

```text
neutron-server (pilote ML2/OVN)
        │  écrit l'état logique
        ▼
OVN Northbound DB ── réseaux = logical switches, routeurs = logical routers,
        │            groupes de sécurité = ACL, FIP/SNAT = NAT, DHCP_Options
        ▼
   ovn-northd ─────── traduit le logique en flux logiques
        │
        ▼
OVN Southbound DB ── flux logiques, chassis, port bindings
        │
        ▼
ovn-controller (sur chaque chassis : computes et gateways)
        │  programme
        ▼
OVS br-int (OpenFlow) + tunnels Geneve entre chassis
```

| Élément | Rôle |
|---|---|
| **Chassis** | Hôte exécutant `ovn-controller` (compute ou gateway) |
| **Logical switch** | Un réseau Neutron (nommé `neutron-<uuid-du-réseau>`) |
| **Logical router** | Un routeur Neutron, **distribué** sur les chassis |
| **ACL / port groups** | Les groupes de sécurité |
| **DHCP natif** | OVN répond lui-même aux requêtes DHCP des VM (pas de dnsmasq) |
| **Gateway chassis** | Hôtes portant la sortie vers les réseaux externes |
| **Metadata** | Un agent sur chaque compute relaie les requêtes vers Nova via un espace de noms `ovnmeta-<réseau>` ; selon la release, il s'agit de l'agent metadata OVN dédié ou d'une extension de l'agent OVN de Neutron |

Les bases NB et SB fonctionnent en **cluster Raft de trois membres** : la majorité est nécessaire pour écrire.

#### Quand on crée un port de VM

1. Neutron écrit un *logical switch port* dans la base NB.
2. `ovn-northd` génère les flux logiques correspondants dans la base SB.
3. Nova branche l'interface `tap` dans `br-int` avec l'`iface-id` du port.
4. L'`ovn-controller` de ce compute voit l'interface, **revendique le port** (port binding) et programme les flux.
5. Neutron reçoit la confirmation et prévient Nova (événement `network-vif-plugged`).

### 9.5 Suivre un paquet

#### Est-ouest

```text
Même réseau, deux computes :
VM-A ─tap─► br-int (cmp01) ─ pipeline du logical switch ─► tunnel Geneve ─► br-int (cmp02) ─tap─► VM-B

Deux réseaux reliés par un routeur :
VM-A ─► br-int (cmp01) ─ switch A ─ routeur (traité localement sur cmp01) ─ switch B ─► Geneve ─► cmp02 ─► VM-B
```

Le routage est **distribué** : il est calculé sur le chassis source, sans passer par un nœud réseau central.

#### Nord-sud

```text
Sortie SNAT (VM sans FIP) :
VM ─► br-int (compute) ─ routeur ─► Geneve ─► gateway chassis ─ SNAT ─► br-ex ─► réseau externe

Floating IP :
  centralisée   : NAT effectué sur le gateway chassis
  distribuée    : NAT effectué sur le compute de la VM, sortie directe par son br-ex
                  (option enable_distributed_floating_ip ; exige l'accès externe sur les computes)
```

Le port de passerelle de chaque routeur est lié à un gateway chassis prioritaire ; en cas de panne, OVN le déplace vers le suivant. Déclarez **plusieurs** gateway chassis.

#### Outils de diagnostic

```bash
# LECTURE SEULE — depuis un conteneur disposant des clients OVN (ovn_northd par exemple)
ovn-nbctl --no-leader-only show                     # vue logique : switches, routeurs, ports
ovn-sbctl --no-leader-only show                     # chassis et ports liés
ovn-sbctl --no-leader-only find Port_Binding logical_port=<port-uuid>
ovn-nbctl --no-leader-only acl-list pg_<uuid_du_groupe_de_securite_avec_underscores>

# Simuler un paquet ICMP de VM-A vers VM-B dans le pipeline logique
ovn-trace --summary neutron-<uuid-du-reseau> \
  'inport == "<port-uuid-vm-a>" && eth.src == <mac-vm-a> && eth.dst == <mac-vm-b> &&
   ip4.src == 10.42.0.10 && ip4.dst == 10.42.0.20 && ip.ttl == 64 && icmp4.type == 8'
```

`ovn-trace` indique à quelle étape un paquet est accepté, routé ou **rejeté**, par exemple par une ACL issue d'un groupe de sécurité. C'est l'outil le plus rapide pour distinguer un problème de règle d'un problème physique.

#### Capturer avec méthode

```bash
# LECTURE SEULE — capture limitée, en-têtes seulement, fichier protégé
sudo tcpdump -ni <interface-underlay> -c 50 -s 128 udp port 6081 -w /var/tmp/geneve.pcap
sudo chmod 600 /var/tmp/geneve.pcap
```

Une capture contient des adresses, parfois des données : limitez le nombre de paquets (`-c`) et la longueur capturée (`-s`), protégez le fichier, supprimez-le après analyse. Wireshark sait décoder Geneve et afficher la trame de la VM encapsulée.

### 9.6 La MTU, cause d'incidents silencieux

```text
Underlay MTU 1500
  − en-têtes IP + UDP + Geneve (avec options OVN) ≈ 58 octets
  = MTU des réseaux de projet ≈ 1442
```

**Symptôme typique :** SSH se connecte mais se fige dès qu'une commande affiche beaucoup de texte ; un `curl` de petite page fonctionne, un téléchargement bloque.

```bash
# Dans une VM — tester le plus grand paquet non fragmentable (ICMP = taille + 28 octets)
ping -M do -s 1414 -c 3 10.42.0.20   # 1414 + 28 = 1442 : doit passer
ping -M do -s 1472 -c 3 10.42.0.20   # 1500 : doit échouer proprement sur un réseau Geneve
```

**Correction durable :** une MTU de 9000 sur l'underlay (interfaces, bonds, commutateurs, **de bout en bout**), puis `global_physnet_mtu` cohérent dans Neutron. Neutron calcule alors la MTU des réseaux de projet et la transmet aux VM par DHCP. Une MTU incohérente sur un seul commutateur suffit à reproduire le problème.

🏢 **Cas fictif — transport.** Après le remplacement d'un commutateur, les sauvegardes nocturnes de *RailEst* échouent alors que la supervision « ping » reste verte. Le nouveau commutateur avait une MTU de 1500 au lieu de 9000. Le diagnostic a été établi en dix minutes avec un `ping -M do` de taille croissante entre deux computes. Depuis, la supervision teste aussi un ping de grande taille.

### 9.7 ML2/OVS et DVR : l'historique à connaître

Beaucoup de clouds en service utilisent encore ML2/OVS. Son fonctionnement diffère :

| Aspect | ML2/OVS | ML2/OVN |
|---|---|---|
| Agents | L2 (OVS), L3, DHCP, metadata | `ovn-controller` + agent metadata |
| Routeurs | Espaces de noms `qrouter-` sur des nœuds réseau | Distribués dans le pipeline OVN |
| DHCP | dnsmasq dans `qdhcp-` | Natif OVN |
| HA des routeurs | VRRP entre agents L3, ou DVR | Gateway chassis avec priorités |
| Overlay | VXLAN (le plus souvent) | Geneve |

Le **DVR** (*Distributed Virtual Router*) de ML2/OVS distribue le routage est-ouest et les Floating IP sur les computes (`agent_mode = dvr`), le SNAT restant centralisé (`dvr_snat`). La migration de ML2/OVS vers ML2/OVN suit une **procédure officielle** spécifique, à répéter intégralement en préproduction.

### 9.8 Octavia : la répartition de charge

> 💡 **Analogie** — L'agent d'accueil d'un stade qui oriente les spectateurs vers les portes ouvertes et fluides, et ferme l'accès aux portes bloquées.
> **Limite :** l'agent ne vérifie que ce qu'on lui demande de vérifier ; un contrôle de santé trop superficiel envoie du trafic vers un serveur qui répond mal.

| Composant | Rôle |
|---|---|
| `octavia-api` | API LBaaS |
| `octavia-worker` | Crée et configure les load balancers |
| `octavia-health-manager` | Reçoit les battements des amphoras, déclenche les bascules |
| `octavia-housekeeping` | Tâches de fond, rotation des certificats des amphoras |

| Objet | Définition |
|---|---|
| **Load balancer** | Entité avec une VIP |
| **Listener** | Port et protocole d'écoute |
| **Pool** | Groupe de membres et algorithme |
| **Member** | Un serveur (IP, port) |
| **Health monitor** | Test de santé des membres |
| **L7 policy** | Règles de routage applicatif (chemin, en-tête) |

#### Deux providers aux fonctions différentes

| Critère | Provider **Amphora** | Provider **OVN** |
|---|---|---|
| Mise en œuvre | VM de service (HAProxy) par load balancer | Répartition intégrée au pipeline OVN |
| Protocoles | HTTP, HTTPS, TCP, UDP, SCTP selon version | TCP, UDP, SCTP (niveau 4) |
| Terminaison TLS, règles L7 | Oui | Non |
| Haute disponibilité | Topologie actif/secours | Distribuée par conception |
| Coût en ressources | Une ou deux VM par load balancer | Faible |
| IP source vue par les membres | Celle de l'amphora | Celle du client |

#### Atelier LAB-10

```bash
# MODIFICATION LAB — deux serveurs web existants (web1, web2) dans lab-app-subnet
export OS_CLOUD=lab-app
openstack loadbalancer create --name web-lb --vip-subnet-id lab-app-subnet --wait
openstack loadbalancer listener create --name web-http --protocol HTTP \
  --protocol-port 80 --wait web-lb
openstack loadbalancer pool create --name web-pool --lb-algorithm ROUND_ROBIN \
  --listener web-http --protocol HTTP --wait
openstack loadbalancer healthmonitor create --name web-hm --type HTTP \
  --url-path /healthz --delay 5 --timeout 3 --max-retries 3 --wait web-pool
for ip in <ip-web1> <ip-web2>; do
  openstack loadbalancer member create --subnet-id lab-app-subnet \
    --address "$ip" --protocol-port 80 --wait web-pool
done
openstack loadbalancer status show web-lb
```

**Résultats attendus :** `provisioning_status ACTIVE`, membres `ONLINE`. **Test de retrait :** arrêter le service web sur web1 ; en une quinzaine de secondes (délai × tentatives), son statut passe à `ERROR` et le trafic ne va plus que vers web2 ; redémarrer le service le remet `ONLINE`.

**Terminaison TLS :** le certificat et sa clé sont stockés dans **Barbican** (conteneur PKCS#12), Octavia y accède avec son identité de service (ACL Barbican), et le listener utilise le protocole `TERMINATED_HTTPS` avec une référence au secret. Ne copiez jamais une clé privée dans un template ou une variable de CI.

### 9.9 Performances et intégrations réseau

| Technologie | Apport | Contraintes |
|---|---|---|
| **SR-IOV** | Fonction virtuelle de carte réseau attribuée à la VM : latence et débit proches du physique | Contourne en général les groupes de sécurité ; migration à chaud limitée ; matériel compatible ; **ne chiffre pas** |
| **OVS-DPDK** | Datapath en espace utilisateur, haut débit | Cœurs et huge pages réservés ; exploitation plus complexe |
| **QoS** | Limitation de débit, marquage DSCP, bande passante minimale garantie (via Placement) | Support variable selon pilote et direction du trafic |
| **BGP** | Annonce des réseaux et Floating IP aux routeurs physiques (neutron-dynamic-routing, ovn-bgp-agent) | Coordination avec l'équipe réseau, filtrage des annonces |
| **EVPN** | Extension de réseaux de niveau 2/3 sur une fabrique routée | Architecture de datacenter adaptée |
| **IPv6** | SLAAC, DHCPv6, délégation de préfixe | Plan d'adressage, groupes de sécurité IPv6 à écrire explicitement |

🏢 **Cas fictif — énergie.** *Énergis Réseau* utilise SR-IOV pour des applications de mesure à faible latence. Comme les groupes de sécurité ne s'appliquent pas à ces interfaces, le filtrage est assuré par le pare-feu physique du réseau provider dédié, documenté dans la matrice des flux.

### À retenir

- OVS est le commutateur ; OVN en est le cerveau distribué. On ne modifie ni l'un ni l'autre à la main en production.
- Chaîne OVN : Neutron → NB → `ovn-northd` → SB → `ovn-controller` → OVS.
- `ovn-trace` d'abord, capture ciblée ensuite, et une capture est une donnée sensible.
- MTU cohérente de bout en bout ; un `ping -M do` de grande taille fait partie de la supervision.
- Octavia : Amphora pour TLS et L7, OVN pour du niveau 4 léger ; contrôles de santé significatifs.
- SR-IOV accélère, il ne protège pas.

---

## Partie 10 — Stockage avancé : Ceph et OpenStack

🔬 **Expert** · ⏱️ ~90 min · Étape **CONSTRUIRE**

**Objectifs.** Vous saurez :

- expliquer RADOS, les démons Ceph, les placement groups, les pools et CRUSH ;
- déployer un cluster avec cephadm en version figée et en ciblant explicitement les disques ;
- dimensionner un cluster et choisir entre réplication et code à effacement ;
- intégrer Ceph à Glance, Nova et Cinder avec des droits minimaux ;
- exploiter Cinder **par son API** et réserver les commandes Ceph au diagnostic ;
- maintenir, mettre à niveau, sauvegarder et répliquer.

### 10.1 L'architecture de Ceph

> 💡 **Analogie** — Un réseau d'entrepôts qui stocke chaque colis en trois exemplaires dans des bâtiments différents, avec un plan de rangement que tout le monde sait **calculer** au lieu de le demander à un bureau central.
> **Limite :** les entrepôts doivent communiquer vite ; si l'un est loin, chaque dépôt attend la confirmation des trois copies.

```text
     Clients : RBD (QEMU/librbd), CephFS, RGW (S3/Swift)
                         │
                         ▼
┌──────────────────────────────────────────────────────────┐
│ RADOS — stockage d'objets fiable et distribué            │
│                                                          │
│  MON ×3 ou ×5  carte du cluster, quorum                  │
│  MGR ×2        modules (orchestrateur, métriques)        │
│  OSD ×N        un démon par disque, stockage BlueStore   │
│  MDS           métadonnées CephFS (si utilisé)           │
│  RGW           passerelle objet (si utilisée)            │
└──────────────────────────────────────────────────────────┘
```

| Notion | Définition |
|---|---|
| **OSD** | Démon qui gère un disque ; réplique, récupère et rééquilibre les données |
| **BlueStore** | Format de stockage des OSD, directement sur le disque |
| **Pool** | Espace logique avec sa règle de protection (réplication ou code à effacement) |
| **Placement group (PG)** | Unité de répartition : les objets d'un pool sont répartis entre des PG, et chaque PG sur un ensemble d'OSD |
| **CRUSH** | Algorithme qui calcule l'emplacement des PG selon la topologie (hôte, baie, salle) |
| **Domaine de panne** | Niveau de la topologie à travers lequel les copies sont séparées |

**Pourquoi CRUSH est important :** aucun annuaire central ne dit où est chaque objet ; chaque client calcule l'emplacement à partir de la carte du cluster. Pas de goulot d'étranglement, et une règle CRUSH peut imposer que les trois copies soient dans trois baies ou trois salles différentes.

### 10.2 Déployer avec cephadm, en version figée

:::caution[Corrections par rapport aux anciennes procédures]
Ceph Quincy est archivé, Squid arrive en fin de vie : visez **Tentacle (20.2.x) ou Umbrella (21.2.x)** selon votre qualification. N'exécutez pas un script téléchargé depuis une branche mouvante. Ne laissez pas l'orchestrateur **consommer automatiquement tous les disques disponibles**.
:::

```bash
# MODIFICATION LAB — sur le premier nœud Ceph ; version figée dans la BOM
CEPH_VERSION="<20.2.x>"
CEPH_RELEASE="<tentacle>"
curl --fail --silent --show-error --location --remote-name \
  "https://download.ceph.com/rpm-${CEPH_VERSION}/el9/noarch/cephadm"
chmod +x cephadm
# Installer ensuite cephadm depuis le dépôt signé de la release choisie
sudo ./cephadm add-repo --release "$CEPH_RELEASE"
sudo ./cephadm install
sudo cephadm version

sudo cephadm bootstrap \
  --mon-ip 10.10.60.11 \
  --cluster-network 10.10.70.0/24
```

Le bootstrap affiche les identifiants initiaux du tableau de bord : traitez-les comme un secret et changez-les. Les prérequis (moteur de conteneurs, LVM, synchronisation horaire, Python) sont décrits dans la documentation de la release.

```bash
# MODIFICATION LAB — ajouter les hôtes et répartir les moniteurs
sudo ssh-copy-id -f -i /etc/ceph/ceph.pub root@ceph-02
sudo ssh-copy-id -f -i /etc/ceph/ceph.pub root@ceph-03
sudo ceph orch host add ceph-02 10.10.60.12
sudo ceph orch host add ceph-03 10.10.60.13
sudo ceph orch apply mon --placement="ceph-01,ceph-02,ceph-03"
sudo ceph orch apply mgr --placement="ceph-01,ceph-02"

# Empêcher la consommation automatique des disques
sudo ceph orch apply osd --all-available-devices --unmanaged=true
```

```bash
# LECTURE SEULE — inventaire des disques vus par l'orchestrateur
sudo ceph orch device ls --wide
```

```bash
# DESTRUCTIF / IRRÉVERSIBLE — chaque disque est nommé explicitement par son identifiant stable
sudo ceph orch daemon add osd ceph-01:/dev/disk/by-id/<nvme-disque-1>
sudo ceph orch daemon add osd ceph-02:/dev/disk/by-id/<nvme-disque-1>
sudo ceph orch daemon add osd ceph-03:/dev/disk/by-id/<nvme-disque-1>
```

#### Une topologie qui reflète les vrais domaines de panne

```bash
# MODIFICATION LAB — déclarer les baies et une règle qui sépare les copies par baie
sudo ceph osd crush add-bucket baie-1 rack
sudo ceph osd crush add-bucket baie-2 rack
sudo ceph osd crush add-bucket baie-3 rack
for r in baie-1 baie-2 baie-3; do sudo ceph osd crush move "$r" root=default; done
sudo ceph osd crush move ceph-01 rack=baie-1
sudo ceph osd crush move ceph-02 rack=baie-2
sudo ceph osd crush move ceph-03 rack=baie-3
sudo ceph osd crush rule create-replicated repli-par-baie default rack
sudo ceph osd tree     # LECTURE SEULE : vérifier la hiérarchie
```

### 10.3 Protection et capacité

| Méthode | Principe | Surcoût | Usage |
|---|---|---|---|
| **Réplication ×3** | Trois copies complètes | 200 % | Blocs (RBD), performances, cas général |
| **Code à effacement k+m** | Données découpées en k fragments + m fragments de parité | m/k (ex. 4+2 = 50 %) | Objet (RGW), archives ; pour RBD, nécessite un pool de données EC et un pool de métadonnées répliqué |

**Seuils à connaître :** à 85 % (*nearfull*) Ceph alerte, à 90 % (*backfillfull*) il refuse de recopier des données vers l'OSD, à 95 % (*full*) les écritures s'arrêtent.

```text
Exemple : 4 hôtes × 6 disques × 7,68 To = 184,3 To bruts, réplication ×3

Capacité nette théorique               : 184,3 / 3          ≈ 61,4 To
Pour re-répliquer après perte d'un hôte : 3 hôtes restants  → 138,2 / 3 ≈ 46,1 To
En restant sous le seuil nearfull       : 46,1 × 0,85       ≈ 39 To utilisables

Avec seulement 3 hôtes et un domaine de panne "hôte", la perte d'un hôte laisse
le cluster dégradé : il n'existe aucun troisième emplacement pour recopier.
```

**Placement groups :** laissez l'**autoscaler** gérer leur nombre et indiquez-lui la part attendue de chaque pool.

```bash
# LECTURE SEULE puis MODIFICATION LAB — une fois les pools créés (10.4)
sudo ceph osd pool autoscale-status
sudo ceph osd pool set volumes target_size_ratio 0.6
```

### 10.4 Intégrer Ceph à OpenStack

```text
Glance ──► pool "images"   (client.glance)
Nova   ──► pool "vms"      (client.cinder, disques éphémères sur Ceph)
Cinder ──► pool "volumes"  (client.cinder)
Cinder backup ──► pool "backups" (client.cinder-backup) — idéalement sur un AUTRE cluster
```

```bash
# MODIFICATION LAB — pools et identités CephX à droits minimaux
for p in images vms volumes backups; do
  sudo ceph osd pool create "$p"
  sudo ceph osd pool set "$p" crush_rule repli-par-baie
  sudo rbd pool init "$p"
done

sudo ceph auth get-or-create client.glance \
  mon 'profile rbd' osd 'profile rbd pool=images' mgr 'profile rbd pool=images'
sudo ceph auth get-or-create client.cinder \
  mon 'profile rbd' \
  osd 'profile rbd pool=volumes, profile rbd pool=vms, profile rbd-read-only pool=images' \
  mgr 'profile rbd pool=volumes, profile rbd pool=vms'
sudo ceph auth get-or-create client.cinder-backup \
  mon 'profile rbd' osd 'profile rbd pool=backups' mgr 'profile rbd pool=backups'

# Fichiers à transmettre au déploiement OpenStack (droits 600, jamais dans Git en clair)
sudo ceph config generate-minimal-conf > ceph.conf
sudo ceph auth get client.glance -o ceph.client.glance.keyring
sudo ceph auth get client.cinder -o ceph.client.cinder.keyring
sudo ceph auth get client.cinder-backup -o ceph.client.cinder-backup.keyring
chmod 600 ceph.client.*.keyring
```

**Côté Kolla-Ansible** (Ceph externe) : les fichiers `ceph.conf` et les keyrings sont placés dans `/etc/kolla/config/` sous les répertoires de Glance, Cinder (volume et backup) et Nova, et les backends Ceph sont activés dans `globals.yml`. Les noms exacts des variables et l'arborescence attendue évoluent : suivez la référence de configuration externe Ceph de la release 2026.2.

**Pourquoi des images RAW :** avec Ceph, Nova et Cinder créent les disques par **clone copy-on-write** de l'image Glance, instantanément et sans copie. Une image QCOW2 doit d'abord être convertie, ce qui fait perdre cet avantage.

### 10.5 Cinder sur Ceph : toujours par l'API

:::danger[Ne modifiez pas directement un volume géré par Cinder]
`rbd resize`, `rbd snap create` ou `rbd rm` sur une image `volume-<uuid>` contournent Cinder : la base de Cinder ne correspond plus à la réalité (taille, instantanés, état), ce qui provoque des erreurs ultérieures, voire des pertes de données. Les commandes `rbd` servent au **diagnostic en lecture seule** et aux ateliers Ceph indépendants.
:::

```bash
# LECTURE SEULE — diagnostic côté Ceph d'un volume Cinder
sudo rbd -p volumes ls | head
sudo rbd info volumes/volume-<uuid>
sudo rbd status volumes/volume-<uuid>      # clients attachés (watchers)
```

**Types de volumes et qualité de service :**

```bash
# MODIFICATION LAB — profil administrateur
export OS_CLOUD=lab-admin
openstack volume type create --property volume_backend_name=<nom-backend-ceph> silver
openstack volume qos create --consumer front-end \
  --property total_iops_sec=3000 --property total_bytes_sec=209715200 qos-silver
openstack volume qos associate qos-silver silver

# Type chiffré : la clé de chaque volume est créée dans Barbican
openstack volume type create --property volume_backend_name=<nom-backend-ceph> \
  --encryption-provider luks --encryption-cipher aes-xts-plain64 \
  --encryption-key-size 256 --encryption-control-location front-end gold-chiffre
```

Les opérations courantes (créer, attacher, agrandir, instantané, clone, sauvegarde, restauration) sont décrites en **5.9**. Une QoS `front-end` est appliquée par l'hyperviseur, une QoS `back-end` par le stockage ; vérifiez ce que votre pilote supporte.

### 10.6 Fichiers et objets

| Besoin | Service | Points d'attention |
|---|---|---|
| Partages de fichiers | **Manila** avec CephFS (natif ou via NFS) | Accès réseau des VM au réseau de stockage ou passerelle NFS |
| Objet API S3 | **Ceph RGW** | Couverture S3 large mais pas totale : tester les fonctions utilisées (versionnage, verrou d'objet, politiques) |
| Objet API Swift | **Swift** ou RGW avec API Swift | Authentification Keystone possible dans les deux cas |

### 10.7 Exploiter le cluster

```bash
# LECTURE SEULE — l'état de santé
sudo ceph -s
sudo ceph health detail
sudo ceph osd tree
sudo ceph osd df tree
sudo ceph pg stat
sudo ceph orch ps
```

| État | Signification |
|---|---|
| `HEALTH_OK` | Rien à signaler |
| `HEALTH_WARN` | Anomalie non bloquante (OSD lent, PG dégradés, quasi-plein) : à traiter |
| `HEALTH_ERR` | Problème grave : données indisponibles ou risque immédiat |

**Maintenance d'un hôte :**

```bash
# CHANGEMENT PRODUCTION AUTORISÉ — un hôte à la fois, cluster HEALTH_OK au départ
sudo ceph orch host maintenance enter ceph-02    # empêche la re-réplication inutile pour cet hôte
# ... intervention ...
sudo ceph orch host maintenance exit ceph-02
sudo ceph -s                                      # attendre le retour à HEALTH_OK
```

:::caution[Les drapeaux globaux ne s'automatisent pas]
`noout` au niveau du cluster se justifie pour un arrêt complet planifié ; préférez-le limité à un hôte ou un groupe. `nodown`, `norebalance` ou `nobackfill` masquent des problèmes réels : ils ne s'utilisent qu'à bon escient, temporairement, et ne figurent jamais dans un script automatique.
:::

**Remplacer un disque :**

```bash
# DESTRUCTIF / IRRÉVERSIBLE — OSD 7 uniquement, après vérification que ses données sont re-répliquées
sudo ceph orch osd rm 7 --replace
sudo ceph orch osd rm status
# Une fois le disque physique remplacé, le nouvel OSD est créé avec l'identifiant conservé
```

**Mise à niveau :**

```bash
# CHANGEMENT PRODUCTION AUTORISÉ — après lecture des notes de version et test en préproduction
sudo ceph orch upgrade start --ceph-version <20.2.y>
sudo ceph orch upgrade status
```

Les clients Ceph intégrés aux images OpenStack doivent rester compatibles avec la version du cluster : vérifiez la matrice avant chaque changement de part et d'autre.

### 10.8 Sauvegarde et réplication entre sites

- **cinder-backup** vers un autre cluster ou un stockage objet : protège contre la perte du cluster principal, si la cible est réellement indépendante.
- **Réplication RBD asynchrone** (*mirroring* par instantanés) : un démon `rbd-mirror` copie les images vers un cluster distant. En cas de sinistre, on **promeut** l'image distante ; au retour, on rétrograde et resynchronise.
- **Prévenir le split-brain :** une image ne doit jamais être primaire sur deux sites à la fois. La procédure de bascule doit imposer la rétrogradation (ou l'isolement certain) du site d'origine avant la promotion.
- Cinder sait exploiter une réplication de backend (paramètres de réplication du pilote et bascule de l'hôte de volumes) ; le support dépend du pilote et doit être testé.

🏢 **Cas fictif — santé.** *CHU Horizon* répartit son cluster Ceph sur **trois salles** proches, avec une règle CRUSH par salle et des moniteurs dans chaque salle. La latence entre salles reste sous la milliseconde : chaque écriture attend les trois copies. Les sauvegardes Cinder partent vers un cluster distinct sur un second site, et une restauration est testée chaque mois.

### 10.9 Ateliers

```text
LAB-09 | Intermédiaire | Statut : proposé
Objectif : prouver la persistance et la restauration d'un volume
  1. Créer un volume, l'attacher, écrire un fichier témoin avec son empreinte sha256.
  2. Supprimer la VM (volume créé avec delete_on_termination=false), recréer une VM,
     rattacher le volume, vérifier l'empreinte.
  3. Instantané, puis restauration sur un volume DISTINCT ; vérifier l'empreinte.
  4. Sauvegarde cinder-backup, restauration sur un nouveau volume ; vérifier.
Test négatif : le profil reader du projet ne peut ni attacher ni supprimer le volume (403).
Nettoyage : supprimer uniquement les volumes, instantanés et sauvegardes créés.

LAB-15 | Avancé | Statut : proposé
Objectif : maintenance et panne d'un OSD sans perte de données de test
  1. HEALTH_OK et charge fio contrôlée sur un volume de test.
  2. Mise en maintenance d'un hôte, puis sortie ; mesurer la durée de retour à HEALTH_OK.
  3. Arrêt d'un OSD dans un lab dédié : observer PG dégradés et récupération.
  4. Vérifier l'intégrité des données de test.
```

### À retenir

- Ceph : MON en quorum, OSD par disque, PG et CRUSH pour une répartition calculée.
- cephadm en version figée ; jamais de consommation automatique de tous les disques.
- Dimensionner pour survivre à la perte d'un domaine de panne **et** rester sous 85 %.
- Droits CephX minimaux par service ; images RAW pour les clones instantanés.
- Les volumes Cinder se gèrent par l'API Cinder ; `rbd` sert au diagnostic.
- Maintenance hôte par hôte, drapeaux globaux exceptionnels, sauvegardes sur une cible indépendante.

---

## Partie 11 — IaC, SDK, Golden Images et automatisation DevSecOps

⚙️→🔬 **Intermédiaire à Expert** · ⏱️ ~2 h · Étape **INDUSTRIALISER**

**Objectifs.** Vous saurez :

- appliquer les principes de l'IaC en connaissant ses limites (état, dérive, retour arrière) ;
- écrire des modules OpenTofu/Terraform pour OpenStack, avec état chiffré et verrouillé ;
- configurer les systèmes invités avec Ansible et un inventaire dynamique ;
- écrire des scripts SDK robustes et non destructifs par défaut ;
- fabriquer des images de référence (Packer, DIB) pour Linux et Windows ;
- construire un pipeline qui construit, analyse, signe, qualifie et promeut ces images.

### 11.1 L'Infrastructure as Code et ses limites

> 💡 **Analogie** — Un plan d'architecte versionné : on peut reconstruire le bâtiment à l'identique et savoir qui a modifié quoi.
> **Limite :** un plan ne démolit pas proprement ; « revenir à la version précédente » d'une infrastructure peut détruire des données ou être impossible (migration de schéma, suppression déjà faite).

| Notion | Définition | Ce qu'il faut savoir |
|---|---|---|
| **Déclaratif** | On décrit l'état voulu | OpenTofu/Terraform, Heat, Kubernetes |
| **Impératif** | On décrit les étapes | Scripts, SDK |
| **Mutable** | On modifie les serveurs en place | Risque de dérive |
| **Immuable** | On remplace par une nouvelle version | Exige des images et des données externalisées |
| **Idempotence** | Rejouer produit le même résultat | **Pas garantie** par l'outil : elle dépend de ce qu'on écrit |
| **État** (*state*) | Ce que l'outil croit avoir créé | Fichier sensible, à chiffrer, verrouiller, sauvegarder |
| **Dérive** (*drift*) | Écart entre l'état et la réalité | À détecter régulièrement |

**Règle de partage des rôles :**

| Outil | Gère |
|---|---|
| Kolla-Ansible | La **plateforme** OpenStack elle-même |
| OpenTofu / Terraform **ou** Heat | Les **ressources dans** OpenStack (réseaux, VM, volumes) — jamais les deux sur les mêmes objets |
| Ansible | La configuration des **systèmes invités** |
| Packer / DIB | Les **images** |
| Argo CD | Les **charges Kubernetes** |

Puppet a longtemps servi à configurer les services OpenStack (modules puppet-openstack, utilisés par TripleO) ; il reste présent dans des parcs existants.

### 11.2 OpenTofu / Terraform pour OpenStack

#### Structure

```text
terraform/
├── modules/
│   ├── network/   (réseau, sous-réseau, routeur, interface)
│   └── compute/   (groupe de sécurité, port, instance, Floating IP)
└── environments/
    ├── lab/
    ├── preprod/
    └── prod/      (états, identités et accès distincts par environnement)
```

#### Version, état chiffré et verrouillé

```hcl
# environments/lab/versions.tf
terraform {
  required_version = ">= 1.10"
  required_providers {
    openstack = {
      source  = "terraform-provider-openstack/openstack"
      version = "~> 3.0"
    }
  }

  # État dans un stockage objet compatible S3 (Ceph RGW), avec verrou natif
  backend "s3" {
    bucket                      = "tfstate-lab"
    key                         = "lab-app/terraform.tfstate"
    region                      = "RegionOne"
    endpoints                   = { s3 = "https://s3.lab.example.org" }
    use_path_style              = true
    use_lockfile                = true
    skip_credentials_validation = true
    skip_region_validation      = true
    skip_requesting_account_id  = true
    skip_s3_checksum            = true
  }
}

provider "openstack" {
  cloud = "lab-app"      # lu dans clouds.yaml ; le secret vient de secure.yaml ou d'un Application Credential
}
```

Le fichier `.terraform.lock.hcl` (empreintes des providers) **est versionné**. L'état, lui, ne l'est **jamais** : il contient des identifiants et parfois des secrets. Avec OpenTofu, activez en plus le **chiffrement de l'état** (bloc `encryption`, clé issue d'un KMS ou d'un coffre).

#### Module réseau

```hcl
# modules/network/main.tf
data "openstack_networking_network_v2" "external" {
  name = var.external_network
}

resource "openstack_networking_network_v2" "this" {
  name = "${var.name}-net"
}

resource "openstack_networking_subnet_v2" "this" {
  name            = "${var.name}-subnet"
  network_id      = openstack_networking_network_v2.this.id
  cidr            = var.cidr
  dns_nameservers = var.dns_servers
}

resource "openstack_networking_router_v2" "this" {
  name                = "${var.name}-router"
  external_network_id = data.openstack_networking_network_v2.external.id
}

resource "openstack_networking_router_interface_v2" "this" {
  router_id = openstack_networking_router_v2.this.id
  subnet_id = openstack_networking_subnet_v2.this.id
}

output "network_id" { value = openstack_networking_network_v2.this.id }
output "subnet_id"  { value = openstack_networking_subnet_v2.this.id }
```

#### Module compute

```hcl
# modules/compute/main.tf
resource "openstack_networking_secgroup_v2" "this" {
  name = "${var.name}-sg"
}

resource "openstack_networking_secgroup_rule_v2" "ssh" {
  direction         = "ingress"
  ethertype         = "IPv4"
  protocol          = "tcp"
  port_range_min    = 22
  port_range_max    = 22
  remote_ip_prefix  = var.admin_cidr
  security_group_id = openstack_networking_secgroup_v2.this.id
}

resource "openstack_networking_port_v2" "this" {
  name               = "${var.name}-port"
  network_id         = var.network_id
  security_group_ids = [openstack_networking_secgroup_v2.this.id]
  fixed_ip {
    subnet_id = var.subnet_id
  }
}

resource "openstack_compute_instance_v2" "this" {
  name        = var.name
  image_id    = var.image_id          # ID figé d'une image promue, pas un nom mouvant
  flavor_name = var.flavor
  key_pair    = var.key_pair
  network {
    port = openstack_networking_port_v2.this.id
  }
  metadata = {
    owner       = var.owner
    environment = var.environment
  }
}

resource "openstack_networking_floatingip_v2" "this" {
  pool = var.external_network
}

resource "openstack_networking_floatingip_associate_v2" "this" {
  floating_ip = openstack_networking_floatingip_v2.this.address
  port_id     = openstack_networking_port_v2.this.id
}
```

```hcl
# environments/lab/main.tf
module "network" {
  source           = "../../modules/network"
  name             = "lab-app"
  cidr             = "10.42.0.0/24"
  external_network = "public"
  dns_servers      = ["10.10.30.53"]
}

module "vm" {
  source           = "../../modules/compute"
  name             = "lab-app-vm"
  network_id       = module.network.network_id
  subnet_id        = module.network.subnet_id
  image_id         = var.image_id
  flavor           = "lab.small"
  key_pair         = "lab-app-key"
  admin_cidr       = var.admin_cidr
  external_network = "public"
  owner            = "equipe-app"
  environment      = "lab"
  # La Floating IP n'est associable qu'une fois l'interface du routeur créée
  depends_on = [module.network]
}
```

#### Le cycle plan / revue / application

```bash
# LECTURE SEULE
tofu init
tofu fmt -check -recursive
tofu validate
tofu plan -out=tfplan
tofu show -json tfplan > tfplan.json      # pour la revue et la policy as code
```

```bash
# MODIFICATION LAB — après revue du plan
tofu apply tfplan

# LECTURE SEULE — un second plan ne doit proposer aucun changement
tofu plan -detailed-exitcode   # code 0 : aucune modification ; 2 : changements ; 1 : erreur
```

**Ce qu'un plan ne garantit pas :** que l'application réussira (quotas, capacité), ni qu'un retour arrière sera simple. Un remplacement de ressource annoncé (`-/+`) sur une VM ou un volume doit déclencher une revue spécifique.

**Policy as code** — refuser automatiquement un plan dangereux :

```rego
# policy/securite.rego — évalué par conftest sur tfplan.json
package main

import rego.v1

deny contains msg if {
  rc := input.resource_changes[_]
  rc.type == "openstack_networking_secgroup_rule_v2"
  rc.change.after.remote_ip_prefix == "0.0.0.0/0"
  rc.change.after.port_range_min <= 22
  rc.change.after.port_range_max >= 22
  msg := sprintf("%s : SSH ouvert à tout Internet", [rc.address])
}
```

```bash
# LECTURE SEULE
conftest test tfplan.json --policy policy/
```

**Reprendre l'existant** : les blocs `import` permettent d'intégrer une ressource créée à la main, puis de vérifier qu'un plan ne propose aucun changement.

### 11.3 Ansible pour les systèmes invités

```yaml
# inventories/lab/openstack.yml — inventaire dynamique (collection openstack.cloud)
plugin: openstack.cloud.openstack
only_clouds:
  - lab-app
expand_hostvars: false
fail_on_errors: true
keyed_groups:
  - key: openstack.metadata.role
    prefix: role
```

```bash
# LECTURE SEULE
ansible-galaxy collection install openstack.cloud
ansible-inventory -i inventories/lab/openstack.yml --graph
```

```yaml
# playbooks/base.yml — configuration idempotente d'un invité
- name: Socle des serveurs applicatifs
  hosts: role_app
  become: true
  tasks:
    - name: Paquets de base
      ansible.builtin.apt:
        name: [chrony, auditd]
        state: present
        update_cache: true
    - name: Service de synchronisation horaire actif
      ansible.builtin.service:
        name: chrony
        state: started
        enabled: true
```

**Test d'idempotence :** une seconde exécution doit afficher `changed=0`. Les secrets passent par Ansible Vault ou un gestionnaire externe, jamais par des variables en clair dans le dépôt.

### 11.4 Le SDK Python, sans destruction implicite

```python
#!/usr/bin/env python3
"""Rapport des instances en ERROR, avec suppression nominative optionnelle.

Par défaut : LECTURE SEULE. La suppression exige --delete <ID>, une instance
réellement en ERROR et une confirmation interactive par saisie de son nom.
"""
import argparse
import sys

import openstack
from openstack import exceptions


def lister_en_erreur(conn):
    # Le générateur gère la pagination de l'API
    for srv in conn.compute.servers(details=True, status="ERROR"):
        cause = (srv.fault or {}).get("message", "")
        yield srv.id, srv.name, cause[:100]


def supprimer(conn, server_id):
    srv = conn.compute.find_server(server_id, ignore_missing=True)
    if srv is None:
        print(f"Aucune instance {server_id}", file=sys.stderr)
        return 1
    srv = conn.compute.get_server(srv.id)
    if srv.status != "ERROR":
        print(f"Refus : {srv.name} est en {srv.status}, pas en ERROR", file=sys.stderr)
        return 1
    saisie = input(f"Taper le nom '{srv.name}' pour confirmer la suppression : ")
    if saisie != srv.name:
        print("Confirmation incorrecte, rien n'est supprimé.", file=sys.stderr)
        return 1
    conn.compute.delete_server(srv)
    conn.compute.wait_for_delete(srv, interval=5, wait=300)
    print(f"Supprimée : {srv.id} {srv.name}")
    return 0


def main():
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument("--cloud", default="lab-reader")
    parser.add_argument("--delete", metavar="SERVER_ID")
    args = parser.parse_args()
    try:
        conn = openstack.connect(cloud=args.cloud)
        lignes = list(lister_en_erreur(conn))
        for ligne in lignes:
            print("\t".join(ligne))
        print(f"{len(lignes)} instance(s) en ERROR", file=sys.stderr)
        if args.delete:
            return supprimer(conn, args.delete)
        return 0
    except exceptions.ResourceTimeout:
        print("Délai dépassé : vérifier l'état de l'instance", file=sys.stderr)
        return 3
    except exceptions.SDKException as exc:
        print(f"Erreur API : {exc}", file=sys.stderr)
        return 2


if __name__ == "__main__":
    sys.exit(main())
```

**Bonnes pratiques illustrées :** profil `clouds.yaml` en lecture par défaut, aucune action de masse, vérification de l'état avant action, confirmation, délai d'attente borné, codes de retour exploitables en CI. La cause d'une erreur n'est **pas** présumée : elle est affichée pour diagnostic.

**Créer avec un délai borné :**

```python
server = conn.compute.create_server(
    name="sdk-demo", image_id=image.id, flavor_id=flavor.id,
    networks=[{"uuid": net.id}], key_name="lab-app-key",
)
server = conn.compute.wait_for_server(server, status="ACTIVE",
                                      failures=["ERROR"], interval=5, wait=600)
```

### 11.5 Les images de référence (*Golden Images*)

> 💡 **Analogie** — Un moule de fonderie contrôlé : toutes les pièces sorties du moule sont identiques et conformes.
> **Limite :** un moule s'use ; une image vieillit dès sa publication (nouvelles vulnérabilités). Elle a une **date de péremption**.

| Outil | Méthode | Points forts |
|---|---|---|
| **Packer** | Démarre une VM temporaire dans OpenStack, la configure, la capture | Réutilise Ansible, simple à comprendre |
| **diskimage-builder (DIB)** | Construit l'image hors ligne par assemblage d'**éléments** | Reproductible, sans VM, utilisé pour les images d'Ironic et d'Octavia |

#### Packer

```hcl
# packer/linux/ubuntu.pkr.hcl
packer {
  required_plugins {
    openstack = {
      source  = "github.com/hashicorp/openstack"
      version = "~> 1.1"
    }
    ansible = {
      source  = "github.com/hashicorp/ansible"
      version = "~> 1.1"
    }
  }
}

variable "git_sha"          { type = string }
variable "build_network_id" { type = string }
variable "source_image_id"  { type = string }

source "openstack" "ubuntu" {
  cloud               = "lab-build"
  source_image        = var.source_image_id
  flavor              = "lab.small"
  networks            = [var.build_network_id]
  floating_ip_network = "public"
  ssh_username        = "ubuntu"
  image_name          = "golden-ubuntu-24.04-${var.git_sha}"
  image_visibility    = "private"
  metadata = {
    os_distro    = "ubuntu"
    os_version   = "24.04"
    build_commit = var.git_sha
  }
}

build {
  sources = ["source.openstack.ubuntu"]

  provisioner "ansible" {
    playbook_file = "../../ansible/playbooks/golden.yml"
  }

  # Généraliser : l'image ne doit porter ni identité de machine ni journaux de build
  provisioner "shell" {
    inline = [
      "sudo cloud-init clean --logs --machine-id",
      "sudo rm -f /etc/ssh/ssh_host_*",
      "sudo truncate -s 0 /etc/machine-id",
    ]
  }
}
```

#### diskimage-builder et ses phases

Un **élément** est un répertoire de scripts rangés par phase. Les scripts d'une phase s'exécutent dans l'ordre de leur préfixe numérique.

```text
elements/altair-base/
├── element-deps            # éléments dont celui-ci dépend
├── package-installs.yaml   # paquets à installer
├── install.d/
│   └── 50-configure-chrony
└── post-install.d/
    └── 80-enable-services
```

| Phase | Où elle s'exécute | Rôle |
|---|---|---|
| `root.d` | Hors chroot | Construire ou adapter le système de fichiers racine initial |
| `extra-data.d` | Hors chroot | Récupérer des fichiers depuis l'hôte de build vers une zone partagée |
| `pre-install.d` | Dans le chroot | Préparer : dépôts, clés de dépôts |
| `install.d` | Dans le chroot | Installer logiciels et configurations |
| `post-install.d` | Dans le chroot | Finaliser la configuration (services activés) |
| `post-root.d` | Hors chroot | Ajuster la racine une fois construite |
| `block-device.d` | Hors chroot | Personnaliser le périphérique bloc (la disposition est désormais décrite surtout par la configuration de périphérique bloc de DIB) |
| `pre-finalise.d` | Hors chroot | Avant la finalisation, image montée |
| `finalise.d` | Dans le chroot de l'image montée | Derniers réglages (chargeur de démarrage, fichiers système) |
| `cleanup.d` | Hors chroot | Nettoyer les fichiers temporaires du build |

L'ordre et le contexte exacts dépendent de la version de DIB : vérifiez la documentation de la version figée dans la BOM.

```bash
#!/bin/bash
# elements/altair-base/install.d/50-configure-chrony
set -eu
set -o pipefail
install -m 0644 /dev/stdin /etc/chrony/sources.d/altair.sources <<'EOF'
server ntp1.example.org iburst
server ntp2.example.org iburst
EOF
```

```bash
# MODIFICATION LAB — construire une image Ubuntu avec cloud-init et l'élément maison
export ELEMENTS_PATH=./elements
export DIB_RELEASE=noble
export DIB_CLOUD_INIT_DATASOURCES="ConfigDrive, OpenStack"
disk-image-create -o golden-ubuntu-24.04 -t raw ubuntu vm cloud-init-datasources altair-base
```

#### cloud-init : ce qui se passe au premier démarrage

cloud-init lit ses données depuis le **service metadata** ou un **config drive**, puis applique la configuration.

```yaml
#cloud-config
# user-data d'exemple — AUCUN secret ici : lisible par tout processus de la VM
hostname: web-01
users:
  - name: exploit
    groups: [sudo]
    shell: /bin/bash
    sudo: "ALL=(ALL) NOPASSWD: /usr/bin/systemctl"
    ssh_authorized_keys:
      - "<cle-publique-ssh>"
packages: [nginx]
runcmd:
  - systemctl enable --now nginx
```

```bash
# Dans la VM — LECTURE SEULE
cloud-init status --long
sudo less /var/log/cloud-init.log
sudo less /var/log/cloud-init-output.log
```

**Limites :** les modules s'exécutent pour l'essentiel au **premier** démarrage ; une erreur peut passer inaperçue si l'on ne vérifie pas `cloud-init status` ; les secrets doivent être obtenus autrement (identité de la VM et coffre, partie 12).

#### Windows

| Étape | Détail |
|---|---|
| Pilotes | Pilotes **VirtIO** (disque, réseau, ballon mémoire) installés pendant ou après l'installation |
| Agent cloud | **Cloudbase-init** (équivalent de cloud-init) configuré pour le service metadata OpenStack |
| Licence | Vérifier le modèle de licence applicable (activation par KMS, licences par hôte, offres d'hébergeur) : c'est une responsabilité contractuelle |
| Généralisation | `sysprep /generalize /oobe /shutdown` avec un fichier de réponse, puis capture |
| Propriétés d'image | `os_type=windows`, `hw_disk_bus=virtio`, `hw_vif_model=virtio`, firmware (`hw_firmware_type=uefi`) et type de machine selon l'image |
| Test | Démarrage, obtention de l'IP, application du mot de passe ou de la clé, joignabilité RDP selon les règles |

### 11.6 Le pipeline d'images DevSecOps

```text
Git (MR revue) ─► validate ─► build ─► scan ─► SBOM ─► sign ─► publish (privé)
                                                                  │
                                       promote ◄── approbation ◄── qualify
                                  (partage aux projets)          (démarrage, tests)
```

```yaml
# .gitlab-ci.yml — squelette ; chaque job utilise une identité limitée (Application Credential)
stages: [validate, build, scan, sign, publish, qualify, promote]

validate:
  stage: validate
  script:
    - packer init packer/linux && packer validate packer/linux
    - ansible-lint ansible/

build:
  stage: build
  script:
    - packer build -var "git_sha=$CI_COMMIT_SHORT_SHA" packer/linux
    # Exporter l'image produite pour l'analyse (ID lu dans le manifeste Packer)

scan:
  stage: scan
  script:
    # Analyse du système de fichiers de l'image montée en lecture seule
    - trivy rootfs --exit-code 1 --severity CRITICAL,HIGH ./rootfs
    - syft scan dir:./rootfs -o cyclonedx-json > sbom.cdx.json
  artifacts:
    paths: [sbom.cdx.json]

sign:
  stage: sign
  script:
    - sha256sum golden.raw > golden.raw.sha256
    - cosign sign-blob --yes --output-signature golden.raw.sha256.sig golden.raw.sha256

publish:
  stage: publish
  script:
    - openstack image set --property sbom_ref="$CI_JOB_URL" --tag "commit-$CI_COMMIT_SHORT_SHA" "$IMAGE_ID"

qualify:
  stage: qualify
  script:
    - ./tests/smoke/boot-test.sh "$IMAGE_ID"    # démarrage, metadata, réseau, SSH, cloud-init

promote:
  stage: promote
  when: manual                                 # approbation humaine, séparation des rôles
  script:
    - openstack image set --shared "$IMAGE_ID"
    - openstack image add project "$IMAGE_ID" "$TARGET_PROJECT_ID"
```

Ce squelette est volontairement incomplet (export de l'image, montage en lecture seule, gestion des identités) : il fixe les **étapes** et les **preuves** attendues. Glance peut aussi vérifier une signature d'image adossée à un certificat stocké dans Barbican (5.5).

| Étape | Preuve conservée |
|---|---|
| Revue | Merge request approuvée |
| Build | Journal Packer/DIB, commit source |
| Scan | Rapport de vulnérabilités, exceptions motivées et datées |
| SBOM | Fichier CycloneDX ou SPDX |
| Signature | Empreinte signée |
| Qualification | Résultats des tests de démarrage |
| Promotion | Approbateur, date, projets cibles |

### 11.7 GitOps et libre-service

- **Pour l'infrastructure OpenStack** : la CI applique les plans IaC (modèle *push*) après revue et approbation.
- **Pour Kubernetes** : Argo CD **réconcilie** en continu l'état du cluster avec Git (modèle *pull*). Ne lui confiez pas les ressources OpenStack, sauf à introduire un outil conçu pour cela et à l'exploiter comme tel.
- **Libre-service** : une équipe ouvre une merge request sur un modèle (réseau + VM standard), la CI vérifie les politiques et les quotas, un approbateur valide, la CI applique. La partie 15 étend ce modèle à une plateforme interne.

🏢 **Cas fictif — banque.** Chez *Banque Hexa*, aucune modification de production ne part d'un poste d'administrateur : tout passe par une merge request, un plan relu par une seconde personne, une politique automatique (pas de port d'administration ouvert à Internet, chiffrement obligatoire des volumes) et un job d'application déclenché manuellement par l'équipe d'exploitation. Les identités de CI sont des Application Credentials limités au projet et renouvelés chaque trimestre.

### 11.8 Ateliers

```text
LAB-11 | Intermédiaire | Statut : proposé
Objectif : réseau + VM par OpenTofu, état distant verrouillé
Réussite : plan relu, apply, second plan sans changement (code 0), nettoyage ciblé.
Test négatif : la politique conftest rejette une règle SSH 0.0.0.0/0.

LAB-12 | Intermédiaire | Statut : proposé
Objectif : configurer les invités avec Ansible et produire un rapport SDK en lecture seule
Réussite : seconde exécution changed=0 ; le script SDK n'effectue aucune écriture sans --delete.

LAB-13 | Avancé | Statut : proposé
Objectif : Golden Image Linux (et Windows si licences disponibles)
Réussite : démarrage, metadata et cloud-init validés ; aucun secret, aucune clé d'hôte SSH,
machine-id vide dans l'image ; SBOM et empreinte signée conservés ; image privée puis promue.
```

### À retenir

- L'IaC décrit l'état voulu ; elle ne garantit ni l'idempotence ni le retour arrière.
- État distant, chiffré, verrouillé ; lockfile des providers versionné ; un outil par objet.
- Dépendances explicites (Floating IP après l'interface du routeur) ; second plan vide comme preuve.
- Scripts SDK : lecture seule par défaut, actions nominatives et confirmées.
- Les images se construisent, s'analysent, se signent, se qualifient, puis se promeuvent ; le user-data ne contient jamais de secret.

---

## Partie 12 — IAM, sécurité et conformité

🔬 **Expert** · ⏱️ ~2 h · Étape **SÉCURISER**

**Objectifs.** Vous saurez :

- concevoir le modèle de droits d'un cloud OpenStack (rôles, scopes, politiques, comptes techniques) ;
- fédérer Keystone avec un fournisseur d'identité OIDC ou SAML, et intégrer un annuaire LDAP ;
- utiliser des Application Credentials pour l'automatisation, et gérer un compte d'urgence ;
- chiffrer les flux (TLS), les volumes (Barbican) et gérer les clés ;
- durcir les hôtes et isoler les locataires ;
- relier les exigences RGPD, HDS, SecNumCloud, DORA, NIS2, ISO 27001 et PCI DSS à des preuves.

### 12.1 Les trois piliers

| Pilier | Question | Moyens OpenStack et autour |
|---|---|---|
| **Contrôler l'accès** | Qui peut faire quoi, où, et jusqu'à quand ? | Keystone, fédération, politiques, Application Credentials |
| **Protéger les données** | Qui peut lire les données, où sont-elles, qui détient les clés ? | TLS, chiffrement des volumes, Barbican, souveraineté |
| **Détecter** | Que se passe-t-il, et le saurons-nous à temps ? | Journaux d'audit, SIEM, supervision, réponse à incident |

Corriger une faille découverte en conception coûte bien moins cher qu'en production : c'est le principe du **shift-left**. Les contrôles de cette partie s'intègrent au pipeline de la partie 11.

### 12.2 Keystone en profondeur : rôles, scopes et politiques

#### Personas et scopes

| Persona | Rôle | Scope | Peut |
|---|---|---|---|
| Auditeur de projet | `reader` | Projet | Lister et lire les ressources du projet |
| Développeur | `member` | Projet | Créer et gérer les ressources du projet |
| Responsable de projet | `manager` (si supporté) | Projet ou domaine | Gérer certains aspects du projet (selon les services) |
| Opérateur en lecture | `reader` | Système | Consulter l'état global (services, hyperviseurs) |
| Administrateur cloud | `admin` | Système | Opérations globales |
| Service OpenStack | `service` (+ rôles requis) | Projet `service` | Appels entre services |

```bash
# LECTURE SEULE — inventaire des affectations
openstack --os-cloud lab-admin role assignment list --names --project app-prod --project-domain altair
openstack --os-cloud lab-admin role assignment list --names --system all
```

#### Les politiques par défaut et leur activation

Chaque service définit ses règles dans le code (oslo.policy). Les **nouvelles politiques par défaut** distinguent proprement les scopes et les rôles `reader`/`member`/`admin` ; leur application dépend des options `enforce_scope` et `enforce_new_defaults` de chaque service et de la release. **Vérifiez l'état réel** service par service, puis testez-le (12.9).

```bash
# LECTURE SEULE — obtenir les règles par défaut d'un service (outil d'oslo.policy)
oslopolicy-sample-generator --namespace nova --output-file nova-policy-defaults.yaml
```

Une surcharge (`policy.yaml`, placée dans `/etc/kolla/config/<service>/` avec Kolla) se versionne, se revoit à deux et se teste avec un utilisateur de chaque persona.

#### Annuaires : SQL et LDAP par domaine

Keystone peut associer un **backend d'identité par domaine** :

| Domaine | Backend | Usage |
|---|---|---|
| `Default` | SQL | Comptes des services OpenStack, compte d'urgence, comptes techniques |
| `corp` | LDAP / Active Directory en **lecture seule** | Utilisateurs et groupes d'entreprise |
| `altair` | Fédéré (OIDC/SAML) | Utilisateurs authentifiés par l'IdP |

```ini
# keystone.corp.conf — configuration de domaine (extrait). Fichier généré au déploiement
# depuis le coffre, droits restreints ; le mot de passe de liaison n'est jamais versionné.
[identity]
driver = ldap

[ldap]
url = ldaps://ad.example.org
use_tls = false
tls_cacertfile = /etc/keystone/ad-ca.pem
user = CN=svc-keystone,OU=Services,DC=example,DC=org
password = <injecte-depuis-le-coffre>
suffix = DC=example,DC=org
user_tree_dn = OU=Utilisateurs,DC=example,DC=org
user_objectclass = person
user_id_attribute = sAMAccountName
user_name_attribute = sAMAccountName
group_tree_dn = OU=Groupes,DC=example,DC=org
group_objectclass = group
user_enabled_attribute = userAccountControl
user_enabled_mask = 2
user_enabled_default = 512
```

LDAP fournit un **annuaire**, pas l'authentification unique web ni la MFA : pour cela, on fédère.

### 12.3 La fédération d'identité

> 💡 **Analogie** — Un festival accepte la carte d'identité délivrée par la mairie au lieu de créer sa propre carte : il **fait confiance** à l'émetteur et lit sur la carte ce dont il a besoin.
> **Limite :** le festival décide quand même de l'accès aux coulisses ; Keystone, de même, traduit l'identité en droits OpenStack par ses **règles de mapping**.

```text
Navigateur / CLI
     │ 1. accède à Horizon ou à Keystone
     ▼
 Keystone (Apache + mod_auth_openidc ou SAML) ── 2. redirige ──► IdP (Keycloak, ADFS…)
     ▲                                                             │ 3. authentification + MFA
     └──────────── 4. assertion signée (claims, groupes) ──────────┘
     │ 5. règles de mapping : utilisateur fédéré → groupes Keystone → rôles sur projets
     ▼
 Jeton Keystone (scopé sur un projet)
```

```bash
# MODIFICATION LAB — enregistrement côté Keystone (profil administrateur)
openstack identity provider create keycloak \
  --remote-id https://sso.example.org/realms/altair --domain altair
openstack mapping create altair-mapping --rules rules.json
openstack federation protocol create openid \
  --identity-provider keycloak --mapping altair-mapping
```

```json
[
  {
    "local": [
      {"user": {"name": "{0}", "email": "{1}"}},
      {"groups": "{2}", "domain": {"name": "altair"}}
    ],
    "remote": [
      {"type": "OIDC-preferred_username"},
      {"type": "OIDC-email"},
      {"type": "OIDC-groups", "whitelist": ["app-devs", "app-ops", "app-auditors"]}
    ]
  }
]
```

**Lecture de la règle :** le nom et l'e-mail viennent des *claims* de l'IdP ; seuls les groupes listés en `whitelist` sont transmis et associés aux groupes Keystone de même nom dans le domaine `altair` ; les rôles sont portés par ces groupes (partie 2). Les noms des attributs distants dépendent du préfixe configuré dans le module Apache : vérifiez-les dans votre déploiement. Kolla-Ansible sait configurer la fédération (fournisseurs, mappings, protocole) à partir de variables dédiées : suivez la référence de la release.

**Horizon** propose l'authentification unique web (WebSSO). **En ligne de commande**, évitez le flux « mot de passe » OIDC, qui contourne la MFA : l'utilisateur se connecte à Horizon puis crée un **Application Credential** personnel et expirant, ou utilise un flux d'autorisation par appareil si le client et l'IdP le supportent.

### 12.4 Application Credentials et compte d'urgence

Un **Application Credential** est un identifiant secondaire, rattaché à un utilisateur et à un projet, avec un sous-ensemble de ses rôles, une date d'expiration et, optionnellement, des règles d'accès limitant les API appelables.

```bash
# MODIFICATION LAB — identité de CI pour OpenTofu sur le projet lab-app
openstack --os-cloud lab-app-ci-owner application credential create ci-lab-app \
  --role member \
  --expiration 2027-03-31T00:00:00 \
  --description "CI OpenTofu — projet lab-app — propriétaire équipe plateforme"
# Le secret n'est affiché qu'une fois : il part directement dans le coffre de la CI.
```

```yaml
# clouds.yaml — entrée utilisée par la CI ; le secret vient d'une variable masquée ou d'un coffre
clouds:
  ci-lab-app:
    auth_type: v3applicationcredential
    auth:
      auth_url: https://api.lab.example.org:5000/v3
      application_credential_id: "<id>"
    region_name: RegionOne
    interface: public
```

| Propriété | Bonne pratique |
|---|---|
| Rôles | Le minimum (`member`, voire `reader` pour la supervision) |
| Expiration | Toujours ; rotation planifiée avant l'échéance |
| Restriction | Garder le mode **restreint** par défaut (il ne peut pas créer d'autres identifiants) |
| Règles d'accès | Pour les usages étroits (lecture d'une API précise) |
| Propriétaire | Un utilisateur **technique** dédié, pas une personne qui peut quitter l'organisation |
| Révocation | `openstack application credential delete <nom>` : l'authentification suivante échoue en **401** |

**Compte d'urgence (*break-glass*)** : un administrateur local (domaine SQL `Default`) pour le jour où l'IdP est indisponible. Mot de passe long, scellé dans un coffre à **double contrôle**, toute utilisation déclenche une alerte, changé après chaque usage, testé à intervalle régulier.

🏢 **Cas fictif — santé.** *CHU Horizon* a perdu l'accès à son IdP pendant une panne réseau du site principal. L'équipe a utilisé le compte d'urgence (ouverture du coffre par deux personnes, alerte automatique au RSSI), rétabli le service, puis changé le mot de passe et rédigé un compte rendu. L'exercice suivant a montré qu'il fallait aussi documenter l'accès à la console de secours des contrôleurs.

### 12.5 PKI, TLS et rotation des secrets

| Flux | Protection | Avec Kolla-Ansible |
|---|---|---|
| Utilisateurs → API publiques | TLS sur la VIP externe | TLS externe activable, certificat de l'AC d'entreprise |
| Services → API internes | TLS sur la VIP interne | TLS interne activable |
| HAProxy → services | TLS jusqu'aux services | TLS « backend » selon support des services |
| Services → RabbitMQ, MariaDB | TLS selon support | À activer et tester service par service |
| BMC | HTTPS Redfish avec certificat vérifié | Configuration Ironic |

Les certificats proviennent d'une **AC interne** (Vault PKI, FreeIPA, autre) avec des noms alternatifs (SAN) corrects pour chaque FQDN et adresse d'accès. La commande Kolla qui génère des certificats auto-signés est réservée au **lab**.

```bash
# LECTURE SEULE — vérifier la chaîne, le nom et l'échéance d'un endpoint
openssl s_client -connect api.lab.example.org:5000 -servername api.lab.example.org \
  -verify_return_error </dev/null 2>/dev/null \
  | openssl x509 -noout -subject -issuer -enddate -ext subjectAltName
```

**Rotations à organiser :**

- **Clés Fernet** de Keystone : rotation automatique par l'outil de déploiement ; le nombre de clés conservées doit couvrir la durée de vie des jetons.
- **Certificats** : renouvellement automatisé et alerte bien avant l'échéance (partie 13).
- **Mots de passe des services** (`passwords.yml`) : procédure propre à chaque release, à répéter en préproduction, car certains secrets sont aussi stockés dans les bases ou chez les clients.
- **Clés CephX, identifiants BMC, Application Credentials** : calendrier documenté.

### 12.6 Barbican et le chiffrement des données

> 💡 **Analogie** — Le coffre de la banque garde les clés des coffres individuels ; le coffre principal est lui-même scellé par une clé maîtresse.
> **Limite :** si la clé maîtresse est perdue, **toutes** les données chiffrées deviennent illisibles. La sauvegarde de cette clé fait partie du PRA.

| Backend Barbican | Usage |
|---|---|
| Chiffrement logiciel simple (clé maîtresse dans la configuration) | Lab uniquement |
| HSM via PKCS#11 | Production exigeante |
| Coffre externe (Vault) | Production, selon support et qualification |

| Donnée | Mécanisme |
|---|---|
| Volumes Cinder | Type de volume chiffré (LUKS), clé par volume dans Barbican (10.5) |
| Disques Ceph | Chiffrement des OSD au repos (dm-crypt) |
| Sauvegardes | Chiffrement de la cible ou des sauvegardes elles-mêmes |
| Certificats TLS d'Octavia | Conteneurs de secrets Barbican |

Séparez les clés des données : les clés ne sont jamais sauvegardées au même endroit que les volumes qu'elles protègent.

### 12.7 Durcissement et isolation

| Domaine | Mesures |
|---|---|
| **Hôtes** | Guide de configuration (CIS, guide de l'ANSSI pour GNU/Linux) ; SSH par clés via bastion avec MFA ; `auditd` ; correctifs réguliers |
| **Hyperviseur** | Confinement de QEMU par AppArmor ou SELinux (**ne pas désactiver**) ; firmware et microcode à jour |
| **Conteneurs de la plateforme** | Savoir lesquels sont privilégiés (libvirt, OVS, Neutron) ; l'accès au moteur de conteneurs équivaut à root |
| **Réseau d'administration** | Réseaux management, API interne, stockage et BMC **inaccessibles** aux locataires |
| **Locataires** | Groupes de sécurité restrictifs, sécurité des ports (anti-usurpation), quotas, partage de réseaux par RBAC |
| **Metadata** | Pas de secrets dans le user-data ; accès au service limité aux VM |
| **Images** | Golden Images, analyses, SBOM, signatures (partie 11) |

**Responsabilité partagée dans un cloud privé** — à écrire explicitement :

| Élément | Équipe plateforme | Équipe projet |
|---|---|---|
| Hôtes, hyperviseur, services OpenStack | ✔ | |
| Images de référence | ✔ (fournit et met à jour) | |
| Système des VM après déploiement | Selon l'offre | ✔ par défaut |
| Groupes de sécurité, données, comptes applicatifs | | ✔ |
| Sauvegarde des volumes | Selon l'offre (service de sauvegarde) | ✔ pour la cohérence applicative |

### 12.8 Journaux d'audit, détection et réponse

- **Audit des API** : un filtre d'audit au format **CADF** (keystonemiddleware) enregistre qui a appelé quelle API, quand, avec quel résultat.
- **Collecte centralisée** : Kolla-Ansible propose une journalisation centrale ; les journaux sont aussi transmis à un système **indépendant** de la plateforme, en écriture seule, pour qu'un attaquant administrateur ne puisse pas les effacer.
- **SIEM** : Wazuh (ou équivalent) sur les hôtes, corrélation avec l'audit des API et de l'IdP.
- **Détection réseau** : Suricata aux points de passage pertinents (réseau d'administration, sortie nord-sud), pas sur chaque compute.
- **Rétention** : définie avec le juridique, selon les obligations applicables.
- **Réponse à incident** : procédure écrite (isoler un projet, révoquer des identifiants, conserver les preuves, prévenir), exercée.

🏢 **Cas fictif — énergie.** *Énergis Réseau* est un opérateur d'importance vitale fictif. Ses systèmes d'information d'importance vitale relèvent d'obligations réglementaires spécifiques (homologation, détection, notification d'incidents). Son cloud privé héberge ces systèmes sur un agrégat dédié, dans des réseaux sans accès Internet, avec une sonde de détection sur le réseau d'administration et des journaux transmis à un SOC externe.

### 12.9 Conformité : exigences, contribution d'OpenStack, preuves

:::caution[Aucune conformité n'est automatique]
Déployer OpenStack ne rend conforme à rien. Les référentiels portent sur une **organisation**, ses **processus** et ses **preuves**. OpenStack fournit des mécanismes ; leur configuration, leur exploitation et la documentation font la conformité.
:::

| Référentiel | Exigence centrale | Ce qu'OpenStack apporte | Ce qui reste à faire | Exemples de preuves |
|---|---|---|---|---|
| **RGPD** | Protection des données personnelles, maîtrise des transferts | Localisation maîtrisée, chiffrement, isolation, journaux | Registre des traitements, base légale, contrats, AIPD | Registre, cartographie des données, matrice des accès |
| **HDS** | Hébergement de données de santé par un hébergeur **certifié** | Mécanismes de sécurité | Certification de l'organisation hébergeuse (ou recours à un hébergeur certifié) ; la version actuelle du référentiel renforce notamment les exigences de localisation et de transparence sur les accès depuis des pays tiers — vérifier la version applicable | Certificat, rapport d'audit |
| **SecNumCloud** | Qualification d'une **offre** d'un prestataire par l'ANSSI | Base technique possible | Le référentiel s'applique au prestataire ; un cloud privé interne n'est pas « qualifié » mais peut s'en inspirer | Attestation de qualification du prestataire |
| **DORA** | Résilience opérationnelle numérique des entités financières (applicable depuis janvier 2025) | Résilience, journalisation, tests | Gestion des risques TIC, notification d'incidents, tests de résilience, gestion des prestataires | Registre des prestataires, rapports de tests, plans |
| **NIS2** | Mesures de cybersécurité des entités essentielles et importantes | Mécanismes de sécurité | Gouvernance, gestion des risques, notification ; vérifier la transposition nationale applicable | Analyse de risques, politiques, preuves de mesures |
| **ISO 27001** | Système de management de la sécurité | Mesures techniques | SMSI, analyse de risques, déclaration d'applicabilité | Certificat, DdA, audits internes |
| **PCI DSS** | Protection des données de cartes | Segmentation, chiffrement, journaux | Périmètre réduit, tests, contrôles réguliers | Rapport de conformité, scans |

🏢 **Cas fictif — éducation.** *Université Alpha* traite des données d'étudiants (RGPD). Son DPO a fait documenter : localisation des données (cloud privé sur le campus), chiffrement des volumes contenant des données de scolarité, durée de conservation des projets de TP (suppression en fin de semestre), journaux d'accès administrateur conservés douze mois.

### 12.10 Ateliers

```text
LAB-05 (tests de droits) | Intermédiaire | Statut : proposé
  - Un utilisateur reader de app-prod tente de créer une instance → attendu : HTTP 403
    (« Policy doesn't allow … »).
  - Un utilisateur de app-dev demande une instance de app-prod par son ID → attendu : 404
    (la ressource n'existe pas de son point de vue ; c'est le signe d'une isolation correcte).
  - Un membre de app-dev ne voit pas les volumes de app-prod.

LAB-14 | Avancé | Statut : proposé
Objectif : fédération, Application Credentials, TLS
  1. Connexion WebSSO à Horizon via l'IdP de lab avec MFA ; vérifier groupes et rôles obtenus.
  2. Un utilisateur hors des groupes autorisés n'obtient aucun rôle (test négatif).
  3. Application Credential de CI : plan OpenTofu réussi, puis révocation → échec 401.
  4. Vérification de la chaîne TLS des endpoints publics et internes ; alerte d'échéance active.
Preuves : captures expurgées, sorties de commandes, date et versions.
```

### À retenir

- Rôles affectés à des groupes, sur un scope ; `admin` traité comme global ; politiques vérifiées par des tests.
- LDAP est un annuaire ; la fédération OIDC/SAML apporte l'authentification unique et la MFA.
- Automatisation par Application Credentials limités et expirants ; compte d'urgence scellé et surveillé.
- TLS avec une AC interne, rotations planifiées ; clés de chiffrement séparées des données et sauvegardées.
- Réseaux d'administration et BMC isolés ; confinement de l'hyperviseur conservé.
- La conformité se démontre par des processus et des preuves, jamais par le seul choix d'OpenStack.

---

## Partie 13 — Administration, troubleshooting et SRE

⚙️→🔬 **Intermédiaire à Expert** · ⏱️ ~2 h · Étape **EXPLOITER**

**Objectifs.** Vous saurez :

- diagnostiquer avec méthode, en lecture seule d'abord, en corrélant identifiants de requête et journaux ;
- réparer une VM qui ne démarre plus sans écrire sur un disque en cours d'utilisation ;
- arrêter, redémarrer et maintenir contrôleurs, stockage et computes sans perte de quorum ni de données ;
- ajouter et retirer un compute avec Kolla-Ansible ;
- mettre en place l'observabilité, des SLO, des alertes utiles et des runbooks ;
- conduire un incident jusqu'au postmortem.

### 13.1 La méthode avant les outils

> 💡 **Analogie** — Un médecin interroge, observe et mesure avant de prescrire ; il ne commence pas par opérer.
> **Limite :** un patient se plaint ; une plateforme, non : sans supervision, la panne est découverte par les utilisateurs.

**Principes :**

1. **Lecture seule d'abord.** Collecter l'état avant d'agir.
2. **Une hypothèse à la fois**, vérifiée par une mesure.
3. **Une action corrective à la fois**, réversible si possible, consignée.
4. **Des preuves** : commandes, sorties expurgées, horodatage, identifiants.
5. **Escalader** selon des critères écrits, pas à l'intuition.

### 13.2 La boîte à outils

| Outil | Usage | Précaution |
|---|---|---|
| `openstack … show`, `server event list` | État et historique d'une ressource | Utiliser un profil en lecture quand c'est possible |
| Identifiants `req-…` | Corrélation entre services | Les rechercher dans `/var/log/kolla/<service>/` |
| `ip`, `ss`, `bridge` | Réseau de l'hôte | — |
| Outils OVS/OVN | Réseau virtuel (partie 9) | Lecture seule sur un cloud réel |
| `tcpdump`, `dhcpdump`, Wireshark | Paquets | Capture limitée, fichier protégé, supprimé après analyse |
| `virsh` | Vue de l'hyperviseur | **Diagnostic uniquement** pour les VM gérées par Nova |
| `ceph` | Stockage (partie 10) | Lecture seule hors procédure |

```bash
# LECTURE SEULE — retrouver tout ce qui concerne une requête sur un contrôleur
sudo grep -rh "req-<identifiant>" /var/log/kolla/ | sort | head -n 50

# Capture DHCP limitée sur l'interface d'un hôte de lab
sudo timeout 60 dhcpdump -i <interface>
```

:::danger[Sorties de diagnostic sensibles]
Une capture réseau, une trace `--debug` ou un extrait de journal peuvent contenir des jetons, des adresses, des noms et des données. Avant de les partager : **expurger**, limiter à ce qui est nécessaire, stocker avec des droits restreints, supprimer après usage.
:::

#### libvirt : regarder sans toucher

```bash
# LECTURE SEULE — sur le compute (conteneur nova_libvirt avec Kolla)
openstack --os-cloud lab-admin server show <server> -c OS-EXT-SRV-ATTR:host -c OS-EXT-SRV-ATTR:instance_name
sudo docker exec nova_libvirt virsh list --all
sudo docker exec nova_libvirt virsh domstats <instance-0000xxxx>
sudo docker exec nova_libvirt virsh dumpxml <instance-0000xxxx> | less
```

:::caution[Toutes les actions passent par Nova]
`virsh migrate`, `virsh destroy`, `virsh undefine` ou une modification du XML d'une instance gérée par Nova créent une divergence entre Nova, Placement, Neutron et la réalité. Démarrer, arrêter, migrer ou réparer une VM se fait **par l'API Nova**.
:::

### 13.3 Réparer une VM qui ne démarre plus

**Cas : la VM reste bloquée sur l'invite GRUB après une mise à jour du noyau.**

La méthode supportée est le **mode rescue** de Nova : la VM redémarre sur une image de secours, avec son disque d'origine attaché en second disque.

```bash
# CHANGEMENT PRODUCTION AUTORISÉ — avec accord du propriétaire de la VM
openstack server rescue --image <image-de-secours-id> <server>
openstack console url show <server>          # accès console
```

Dans la console de secours :

```bash
# Identifier le disque d'origine (ne pas supposer son nom)
lsblk -o NAME,SIZE,LABEL,FSTYPE,MOUNTPOINT
sudo mount /dev/<partition-racine-origine> /mnt
for d in dev proc sys; do sudo mount --bind /$d /mnt/$d; done
sudo chroot /mnt /bin/bash -c "grub-install /dev/<disque-origine> && update-grub"
for d in sys proc dev; do sudo umount /mnt/$d; done
sudo umount /mnt
```

```bash
openstack server unrescue <server>
```

**Analyse hors ligne avec libguestfs (expertise, analyse forensique) :** on ne travaille **jamais** en écriture sur un disque utilisé par une VM en marche. On travaille sur une **copie** :

```bash
# LECTURE SEULE — analyse d'une copie, par exemple un volume créé depuis un instantané
# et attaché à une VM d'analyse, ou un export du disque vers un fichier
guestfish --ro -a copie-disque.raw -i <<'EOF'
cat /etc/fstab
ls /boot
EOF
virt-tar-out -a copie-disque.raw /var/log journaux.tar      # extraire pour analyse
```

Une copie contient toutes les données de la VM : elle se protège et se supprime comme une donnée sensible. Avant de réattacher un disque modifié, validez la modification sur la copie.

### 13.4 L'exploitation courante avec Kolla-Ansible

| Contrôle quotidien | Comment |
|---|---|
| Conteneurs arrêtés ou en redémarrage | `sudo docker ps -a --filter status=exited --filter status=restarting` |
| Services OpenStack | `compute service list`, `network agent list`, `volume service list` |
| Infrastructure | Galera (`wsrep_*`), RabbitMQ (`cluster_status`), OVN (chassis), Ceph (`ceph -s`) |
| Capacité | Placement (inventaires et usages), Ceph (`ceph df`) |
| Certificats | Échéances via la supervision |
| Sauvegardes | Dernière réussite **et** dernier test de restauration |

**Correctifs de sécurité de la plateforme :** reconstruire ou récupérer les images corrigées de la **même** série, les répliquer dans le registre interne, puis déployer **hôte par hôte** (`--limit`), en vérifiant les tests de fumée entre chaque étape. Les correctifs du système hôte suivent la procédure de maintenance des computes (13.5).

**Journaux :** chaque service écrit dans `/var/log/kolla/<service>/` ; la rotation est gérée par l'outil ; la collecte centrale envoie une copie hors de la plateforme.

### 13.5 Arrêts, redémarrages et maintenances

#### Les contrôleurs

**Maintenance d'un contrôleur** (cas normal) : un seul à la fois, le cluster garde la majorité.

```bash
# LECTURE SEULE — avant d'arrêter ctl02, vérifier que le quorum survivra
sudo docker exec rabbitmq rabbitmq-queues check_if_node_is_quorum_critical
sudo docker exec -it mariadb mariadb -uroot -p -e "SHOW STATUS LIKE 'wsrep_cluster_size';"
```

**Arrêt complet** (rare : déménagement, coupure électrique planifiée) :

| Ordre d'arrêt | Ordre de redémarrage |
|---|---|
| 1. Prévenir, geler les changements | 1. Réseau, DNS, NTP vérifiés |
| 2. Arrêter les VM selon le plan des équipes | 2. Ceph (si interne au périmètre) jusqu'à `HEALTH_OK` |
| 3. Arrêter les computes | 3. Contrôleurs |
| 4. Arrêter les contrôleurs | 4. Récupération Galera contrôlée, vérification RabbitMQ et OVN |
| 5. Ceph en dernier (procédure Ceph) | 5. Computes, puis tests de fumée, puis VM |

Après un arrêt complet, Galera ne redémarre pas seul : le nœud qui a la **dernière transaction validée** doit relancer le cluster. Avec Kolla-Ansible, la commande `mariadb_recovery` automatise cette détermination ; sinon, on examine l'état réel de chaque nœud (`grastate.dat`, numéro de séquence, indicateur `safe_to_bootstrap`) avant toute décision. **Ne forcez jamais** le démarrage d'un nœud au hasard : vous risquez de perdre les dernières transactions.

#### Le stockage

Voir 10.7 : maintenance hôte par hôte avec le mode maintenance de l'orchestrateur ; drapeaux globaux réservés à l'arrêt complet planifié.

#### Les computes : vider un hôte (*drain*)

```bash
# CHANGEMENT PRODUCTION AUTORISÉ — ticket et approbation préalables
HOST=cmp02
export OS_CLOUD=lab-admin

# 1. Plus aucune nouvelle VM sur cet hôte
openstack compute service set --disable --disable-reason "CHG-1234 maintenance" "$HOST" nova-compute

# 2. Inventaire COMPLET, tous projets confondus
openstack server list --all-projects --host "$HOST" -c ID -c Name -c Status -f value

# 3. Migrer une instance à la fois et vérifier après chacune
openstack server migrate --live-migration --wait <server-id>
openstack server show <server-id> -c OS-EXT-SRV-ATTR:host -c status
```

**Règles du runbook :**

1. Identifier les cas particuliers : GPU, SR-IOV, disque local, cœurs dédiés. Certains ne migrent pas à chaud ; ils exigent une migration à froid (avec confirmation) ou un accord d'arrêt.
2. Vérifier avant de commencer que les hôtes cibles ont la **capacité** et la **compatibilité CPU** nécessaires.
3. En cas d'échec d'une migration : **arrêter** le drain, conserver les preuves, diagnostiquer. Ne jamais éteindre un hôte qui contient encore des instances actives.
4. Ne pas confondre : *migration* (hôte sain, VM déplacée) et *évacuation* (hôte en panne et **isolé**, VM reconstruite ailleurs).
5. Après la maintenance : tests de fumée, puis réactivation (`--enable`), puis vérification de la capacité.

### 13.6 Ajouter et retirer un compute avec Kolla-Ansible

#### Ajouter `cmp03`

```bash
# CHANGEMENT PRODUCTION AUTORISÉ — hôte préparé (réseau, NTP, DNS, disques) et ajouté
# au groupe [compute] de l'inventaire, commit relu
kolla-ansible bootstrap-servers -i ./multinode --limit cmp03
kolla-ansible prechecks -i ./multinode --limit cmp03
kolla-ansible pull -i ./multinode --limit cmp03
kolla-ansible deploy -i ./multinode --limit cmp03
```

```bash
# LECTURE SEULE — vérifications
openstack --os-cloud lab-operator compute service list --service nova-compute
openstack --os-cloud lab-operator hypervisor list
openstack --os-cloud lab-operator resource provider list --name cmp03
openstack --os-cloud lab-operator network agent list --host cmp03
```

Le nouvel hôte doit être **associé à une cellule** : l'outil de déploiement déclenche cette découverte ; si l'hôte apparaît sans être utilisé par l'ordonnanceur, vérifiez le mapping des hôtes de Cells v2. Avant d'ouvrir l'hôte aux utilisateurs, testez une VM ciblée (zone ou agrégat de test), puis rattachez-le aux agrégats et zones prévus.

#### Retirer `cmp02`

```bash
# CHANGEMENT PRODUCTION AUTORISÉ — après drain complet (13.5) et liste vide
openstack --os-cloud lab-admin server list --all-projects --host cmp02   # doit être vide

kolla-ansible stop -i ./multinode --yes-i-really-really-mean-it --limit cmp02

SERVICE_ID=$(openstack --os-cloud lab-admin compute service list \
  --host cmp02 --service nova-compute -f value -c ID)
openstack --os-cloud lab-admin compute service delete "$SERVICE_ID"
openstack --os-cloud lab-admin network agent list --host cmp02
openstack --os-cloud lab-admin network agent delete <agent-id>   # agents listés ci-dessus uniquement
```

Ensuite : vérifier que le fournisseur de ressources a disparu de Placement et que le chassis n'apparaît plus dans OVN (sinon, le supprimer selon la procédure OVN), retirer l'hôte de l'inventaire et des agrégats, effacer les disques de l'hôte selon la politique de sortie de matériel. La procédure équivalente sous RHOSP 17.1 figure en annexe A.

### 13.7 Observabilité

```text
Exporteurs (nœuds, HAProxy, MariaDB, RabbitMQ, libvirt, OpenStack, Ceph)
        │
   Prometheus ──► Alertmanager ──► astreinte, chat, tickets
        │
   Grafana (tableaux de bord)      Thanos (rétention longue, si justifié)

Journaux : collecte locale ──► stockage central (OpenSearch ou Loki) ──► copie au SIEM
Sondes externes : API, provisionnement, certificats — exécutées HORS du cloud supervisé
```

Kolla-Ansible sait déployer Prometheus, des exporteurs et Grafana. Installez au minimum la **supervision critique** (sondes externes, alertes) dans un domaine de panne distinct : une supervision hébergée sur le cloud qu'elle surveille tombe avec lui.

| Service | Indicateurs et questions |
|---|---|
| Keystone / API | Taux et latence des 401, 403, 5xx ; échecs de fédération ; échéance TLS |
| Nova / Placement | Durée de provisionnement, instances en ERROR, `NoValidHost`, capacité N+1 |
| Neutron / OVN | Ports DOWN, échecs de binding, chassis, connexions NB/SB, pertes, MTU |
| Ceph / Cinder | Santé, OSD/PG, slow ops, espace, IOPS, latence, volumes en erreur |
| RabbitMQ | Quorum, profondeur des files, messages non acquittés, consommateurs, mémoire, disque |
| Galera | Membres, état Primary/Synced, *flow control*, erreurs |
| Hyperviseurs | CPU steal, saturation, pression (PSI), mémoire, I/O, réseau |
| Octavia | Statuts de provisionnement et opérationnel, membres en erreur |
| Sauvegardes | Dernière sauvegarde valide, dernier test de restauration, écart au RPO |

```yaml
# Règles d'alerte d'exemple — noms de métriques à vérifier selon les exporteurs et leurs versions
groups:
  - name: plateforme-openstack
    rules:
      - alert: CephSanteEnErreur
        expr: ceph_health_status == 2
        for: 5m
        labels: {severity: critical, equipe: plateforme}
        annotations:
          summary: "Ceph en HEALTH_ERR"
          runbook_url: "https://wiki.example.org/runbooks/INC-08"
      - alert: CertificatBientotExpire
        expr: (probe_ssl_earliest_cert_expiry - time()) < 21 * 86400
        for: 1h
        labels: {severity: warning, equipe: plateforme}
        annotations:
          summary: "Certificat expirant dans moins de 21 jours sur {{ $labels.instance }}"
          runbook_url: "https://wiki.example.org/runbooks/INC-13"
```

Chaque alerte a un **propriétaire**, une **sévérité**, un **seuil justifié**, une **fenêtre d'observation** et un **lien vers son runbook**. Une alerte sans action possible est du bruit.

### 13.8 SRE : mesurer ce qui compte

| Cadre | S'applique à | Questions |
|---|---|---|
| **Signaux d'or** | Services | Latence, trafic, erreurs, saturation |
| **USE** | Ressources | Utilisation, saturation, erreurs |
| **RED** | API | Débit, erreurs, durée |

**Exemples de SLO pédagogiques** (à négocier pour la production) :

| Parcours | SLI | SLO de lab |
|---|---|---|
| Accès API | Part des requêtes synthétiques valides réussies | 99,9 % sur 30 jours |
| Provisionnement | Part des demandes de VM standard abouties en moins de 5 min | 99 % |
| Stockage | Part des créations et attachements réussis en moins de 2 min | 99 % |
| Restauration | RTO et RPO mesurés lors d'un test | Exemple : RTO 1 h, RPO 15 min, à démontrer |

**Alertes sur le taux de consommation du budget** (*burn rate*) : au lieu d'alerter sur chaque erreur, on alerte quand le budget d'erreur se consomme trop vite, en combinant une fenêtre longue et une fenêtre courte. Une pratique répandue consiste à alerter l'astreinte à partir d'environ 14 fois le rythme normal (sur 1 h et 5 min), et à ouvrir un ticket à partir d'environ 6 fois (sur 6 h et 30 min).

**Indicateurs d'incident :** MTTD (délai de détection), MTTR (délai de rétablissement), nombre d'incidents par service, part détectée par la supervision plutôt que par les utilisateurs.

### 13.9 Runbooks

| ID | Symptôme | Premier diagnostic en lecture seule |
|---|---|---|
| INC-01 | VM bloquée en BUILD ou en ERROR | `server show` (champ `fault`), `server event list`, journaux nova-conductor et nova-compute par request ID |
| INC-02 | `NoValidHost` | Démarche détaillée ci-dessous |
| INC-03 | VM sans adresse IP | Port Neutron et binding, DHCP OVN, journaux cloud-init : IP **allouée** ou **configurée** ? |
| INC-04 | SSH injoignable | Groupe de sécurité, route, FIP, pare-feu invité, `sshd` : isoler la couche fautive |
| INC-05 | Pertes, blocages sur gros transferts | MTU de bout en bout (`ping -M do`), tunnels, captures ciblées |
| INC-06 | Volume en `creating` ou `error` | Scheduler et backend Cinder, santé Ceph, capacité, clés CephX |
| INC-07 | IOPS dégradées | Mesure `fio` contrôlée, slow ops Ceph, latence réseau, contention |
| INC-08 | OSD down, PG dégradés | `ceph -s`, `health detail`, `osd tree`, domaines de panne, récupération |
| INC-09 | Erreurs 5xx après la panne d'un contrôleur | VIP, HAProxy, Galera, RabbitMQ, capacité restante |
| INC-10 | Quorum RabbitMQ perdu | État du cluster et des files, partition, alarmes ; aucune réinitialisation hors procédure |
| INC-11 | Galera non primaire | Membres, état, journaux, numéros de séquence ; récupération contrôlée |
| INC-12 | Keystone 401 ou 403 | Heure, jeton, endpoint, scope, rôle, politique ; ne pas confondre authentification et autorisation |
| INC-13 | Certificat expiré | Chaîne, SAN, dates, horloge, renouvellement et propagation |
| INC-14 | Échec de migration à chaud | Compatibilité CPU, stockage, ports, ressources, état de la migration ; préserver la source |
| INC-15 | CPU steal élevé, compute saturé | `sar`, PSI, allocations Placement ; distinguer contention et usage légitime |
| INC-16 | Mise à niveau interrompue | Notes de version, journaux, migrations de schéma, compatibilité ; stratégie de reprise |
| INC-17 | Perte d'un site | Déclencher le PRA approuvé, isolement, dépendances, mesure RTO/RPO |
| INC-18 | Image compromise | Identifier l'image et les instances dérivées, isoler, révoquer, reconstruire, RCA |

Chaque runbook précise : impact, hypothèses, diagnostic en lecture seule, interprétation, critères d'escalade, actions autorisées et retour arrière. Les commandes exactes dépendent de l'outil de déploiement : un service conteneurisé par Kolla ne se diagnostique pas comme un service systemd installé par paquet.

#### Démarche : `NoValidHost`

1. Confirmer l'erreur (`server show`, champ `fault`) et relever l'identifiant de requête, sans publier de jeton.
2. Vérifier les computes `enabled` et `up`, le flavor (extra specs), la zone demandée, les traits, le groupe d'anti-affinité. Un dépassement de **quota** produit une erreur différente, avant la planification.
3. Examiner Placement : inventaires, allocations, capacité résiduelle, compatibilité NUMA et CPU dédiés, ressources réseau demandées par les ports.
4. Lire les journaux du scheduler et du conductor, corrélés à Placement. Un hôte qui paraît peu utilisé n'a pas forcément de capacité **allouable** (ratios, réservations, traits).
5. Corriger **la cause démontrée** : demande autorisée ajustée, ressources libérées, compute restauré, incohérence traitée par la procédure Nova supportée. Ne modifiez pas les ratios au hasard, ne supprimez pas d'allocations à la main.
6. Rejouer **un** scénario de test, consigner le diagnostic et une mesure de prévention.

#### Démarche : une VM sans réseau

```text
La VM a-t-elle une IP dans Neutron ?            openstack port list --server <vm>
   └─ Non → échec d'allocation (sous-réseau plein, quota de ports)
Le port est-il ACTIVE et lié au bon hôte ?      port show : status, binding_host_id, binding_vif_type
   └─ binding_failed → mécanisme ML2/OVN, chassis absent sur l'hôte
La VM a-t-elle configuré l'IP ?                 console log : DHCP, cloud-init
   └─ Non → DHCP OVN (options du sous-réseau), image sans DHCP, MTU
Le trafic est-il autorisé ?                     ovn-trace avec les ports réels
   └─ Rejet → groupe de sécurité, sécurité de port (usurpation d'adresse)
La sortie externe fonctionne-t-elle ?           routeur, gateway chassis, NAT, route de retour
```

#### Démarche : latence de stockage

1. Le symptôme est-il global (tous les volumes) ou local (un hôte, un pool) ?
2. `ceph -s`, `ceph health detail` : slow ops, OSD en récupération, PG dégradés.
3. `ceph osd perf` : un OSD ou un disque particulièrement lent ?
4. Réseau de stockage : erreurs d'interface, MTU, saturation des liens.
5. Côté compute : CPU steal, QoS appliquée, file d'I/O.
6. Mesure `fio` contrôlée sur un volume de test **dédié** pour quantifier, sans charger un volume de production.

### 13.10 Conduire un incident

| Rôle | Responsabilité |
|---|---|
| **Responsable d'incident** | Coordonne, décide, ne fait pas lui-même les manipulations |
| **Opérations** | Diagnostique et applique les actions validées |
| **Communication** | Informe les utilisateurs et la direction à intervalles réguliers |
| **Scribe** | Tient la chronologie horodatée |

**Postmortem sans recherche de coupable :**

```markdown
# Postmortem — <titre> — <date>
## Résumé et impact (utilisateurs, durée, données)
## Chronologie horodatée (détection, décisions, rétablissement)
## Cause racine et facteurs contributifs
## Ce qui a bien fonctionné / ce qui a manqué
## Actions (propriétaire, échéance, suivi)
## Preuves (graphes, journaux expurgés, identifiants)
```

🏢 **Cas fictif — transport.** Un vendredi soir, la création de VM échoue en `NoValidHost` sur la région de *RailEst*. Le diagnostic montre que deux computes ont été désactivés pour maintenance la veille et jamais réactivés, alors que la capacité N+1 était déjà consommée par une campagne de tests. Actions : réactivation après tests, alerte sur les services désactivés depuis plus de 12 h, et intégration de la vérification de capacité dans la checklist de maintenance.

### 13.11 Mesurer les performances

| Mesure | Où | Outil |
|---|---|---|
| CPU volé par l'hyperviseur | Dans la VM (`%st`) | `top`, `mpstat`, `sar` |
| Pression sur les ressources | Hôte ou VM | `/proc/pressure/cpu`, `memory`, `io` |
| Disque | VM ou hôte | `iostat -x`, `fio` sur fichier ou volume dédié |
| Réseau | Entre deux VM ou hôtes | `iperf3` |
| Plateforme | API OpenStack | Rally (scénarios de charge) en environnement contrôlé |

```bash
# MODIFICATION LAB — test de débit entre deux VM de test (serveur puis client)
iperf3 -s                          # sur la VM serveur
iperf3 -c 10.42.0.20 -P 4 -t 30    # sur la VM cliente
```

Une mesure de performance génère de la charge : elle se planifie, se limite dans le temps et ne se lance pas sur des ressources partagées en production sans accord.

### À retenir

- Lecture seule, une hypothèse à la fois, des preuves ; sorties de diagnostic expurgées.
- `virsh` pour regarder ; Nova pour agir ; mode rescue pour réparer ; libguestfs sur une copie.
- Galera après arrêt complet : récupération contrôlée, jamais de démarrage forcé au hasard.
- Drain d'un compute : tous projets, une VM à la fois, arrêt au premier échec.
- Ajout et retrait d'hôtes avec Kolla `--limit`, vérifiés dans Nova, Placement, Neutron et OVN.
- Alertes actionnables reliées à des runbooks ; SLO mesurés ; postmortems sans coupable.

---

## Partie 14 — Sauvegardes, PCA/PRA, mises à niveau et validation

🔬 **Expert** · ⏱️ ~90 min · Étape **EXPLOITER**

**Objectifs.** Vous saurez :

- partir des besoins métier (BIA, RTO, RPO) pour définir la protection ;
- identifier tout ce qu'il faut sauvegarder pour reconstruire la plateforme, pas seulement les VM ;
- construire une stratégie de sauvegarde vérifiable, isolée et testée ;
- concevoir un PRA multi-site avec bascule et retour ;
- préparer et conduire une mise à niveau de série OpenStack ;
- qualifier une plateforme avec Tempest, des tests de charge et des tests de résilience.

### 14.1 Partir du besoin métier

> 💡 **Analogie** — Une assurance habitation : on choisit les garanties selon ce que coûterait la perte, pas selon le prix du contrat seul.
> **Limite :** une assurance rembourse ; une sauvegarde ne rembourse rien si on ne l'a jamais restaurée.

| Terme | Définition | Exemple |
|---|---|---|
| **BIA** | Analyse d'impact sur l'activité | « Une heure d'indisponibilité de la billetterie coûte X » |
| **RTO** | Durée maximale acceptable d'interruption | 1 heure |
| **RPO** | Perte de données maximale acceptable, en temps | 15 minutes |
| **PCA** | Plan de continuité : continuer pendant l'incident | Bascule automatique, mode dégradé |
| **PRA** | Plan de reprise : redémarrer après un sinistre | Restauration sur un autre site |

**Scénarios à couvrir :**

| Scénario | Protection typique |
|---|---|
| Disque, OSD | Réplication Ceph |
| Hôte compute | Capacité N+1, résilience applicative |
| Contrôleur | Quorum à trois |
| Baie, salle | Zones de disponibilité, règles CRUSH |
| Site | Réplication vers un second site, PRA |
| **Erreur humaine, suppression** | **Sauvegarde** (la réplication recopie la suppression) |
| **Rançongiciel, compromission** | **Sauvegarde isolée et immuable**, identités séparées |
| Corruption logique | Sauvegardes à plusieurs dates |

**Partage des responsabilités :** l'équipe plateforme protège la **plateforme** et propose des **services** de sauvegarde ; les équipes projet assurent la **cohérence applicative** de leurs données, sauf offre gérée explicite.

### 14.2 Ce qu'il faut sauvegarder pour reconstruire la plateforme

| Élément | Pourquoi | Comment |
|---|---|---|
| Bases MariaDB des services | Tout l'état d'OpenStack | Sauvegarde Kolla (`mariadb_backup`, mariabackup), complète et incrémentale |
| Clés Fernet et clés de credentials de Keystone | Sans elles, jetons et identifiants chiffrés sont inutilisables | Copie chiffrée hors plateforme |
| Clé maîtresse / HSM de Barbican | Sans elle, **volumes chiffrés perdus** | Procédure HSM ou coffre, double contrôle |
| `/etc/kolla` (globals, surcharges), inventaires, BOM | Reconstruire à l'identique | Git (sans secrets) |
| `passwords.yml` (chiffré) | Secrets des services | Coffre, copie hors site |
| Bases OVN NB/SB | État réseau logique | Selon la procédure OVN de la version ; l'état NB est aussi reconstructible depuis Neutron |
| Configuration et keyrings Ceph | Reconnecter les clients | Copie chiffrée |
| Images Glance non reproductibles | Pas de pipeline pour les recréer | Export vers une cible indépendante |
| Volumes Cinder | Données des locataires | cinder-backup vers une cible indépendante |
| PKI (AC, certificats) | Restaurer TLS | Procédure de l'AC |

```bash
# CHANGEMENT PRODUCTION AUTORISÉ — sauvegarde des bases via Kolla-Ansible
kolla-ansible mariadb_backup -i ./multinode            # complète
kolla-ansible mariadb_backup -i ./multinode --incremental
# Les sauvegardes sont ensuite copiées hors de la plateforme, chiffrées, puis vérifiées.
```

### 14.3 Une stratégie de sauvegarde vérifiable

**La règle 3-2-1-1-0 :** trois copies, sur deux supports différents, dont une hors site, une **hors ligne ou immuable**, et **zéro** erreur lors des tests de restauration.

| Exigence | Mise en œuvre |
|---|---|
| **Cohérence applicative** | Agent invité QEMU (`hw_qemu_guest_agent=yes`) pour geler les systèmes de fichiers ; propriété `os_require_quiesce=yes` pour exiger ce gel lors des instantanés ; scripts de pré-sauvegarde des bases |
| **Isolation** | Cible de sauvegarde sur un autre cluster, avec des **identités distinctes** de la production |
| **Immuabilité** | Verrouillage d'objets (mode conformité) sur la cible S3, ou support hors ligne |
| **Chiffrement** | Données chiffrées, clés gérées séparément |
| **Rétention** | Quotidienne, hebdomadaire, mensuelle selon le besoin et les obligations |
| **Tests** | Restauration planifiée, mesurée, sur un environnement isolé |

Des outils comme restic ou rclone vers un stockage objet sont utiles pour les sauvegardes de fichiers et de configurations ; ils complètent cinder-backup et les sauvegardes de bases, sans les remplacer.

### 14.4 PRA multi-site

```text
SITE A (actif)                               SITE B (secours)
┌─────────────────────────┐                  ┌─────────────────────────┐
│ OpenStack région A      │                  │ OpenStack région B      │
│ Ceph A ── rbd-mirror ───┼── asynchrone ───►│ Ceph B (images non      │
│                         │                  │ primaires)              │
│ Sauvegardes ────────────┼─────────────────►│ Cible de sauvegarde     │
└─────────────────────────┘                  └─────────────────────────┘
Dépendances à prévoir des deux côtés : DNS, IdP, AC/PKI, NTP, registre d'images,
dépôts Git, coffre de secrets, supervision, accès réseau des utilisateurs
```

**Bascule (*failover*) :** décision formelle, isolement certain du site A (ou constat de sa perte), promotion des images sur B, redémarrage des applications selon leur ordre de dépendance, bascule DNS, mesure du RTO et du RPO réellement obtenus.

**Retour (*failback*) :** resynchronisation de B vers A, fenêtre de bascule planifiée, rétrogradation sur B, promotion sur A. Un retour mal préparé peut perdre les données écrites pendant la période de secours.

:::caution[Un PRA non exercé n'existe pas]
Un PRA se teste au moins une fois par an, avec des applications réelles, en mesurant le RTO et le RPO obtenus. Le premier exercice révèle presque toujours une dépendance oubliée (DNS, certificat, compte de service, règle de pare-feu).
:::

### 14.5 Mettre à niveau OpenStack

#### Comprendre le cadre

- **Une série tous les six mois.** Chaque série est d'abord maintenue, puis non maintenue, puis en fin de vie.
- **SLURP :** d'une version `.1` à la suivante (2026.1 → 2027.1) sans passer par la `.2`. Depuis 2026.2 Hibiscus, on monte vers 2027.1 de façon classique.
- **Compatibilité N/N-1 :** pendant la mise à niveau, des services de versions différentes coexistent ; les versions de RPC sont plafonnées (`[upgrade_levels]`) jusqu'à la fin.
- **Migrations de schéma :** certaines sont **irréversibles**. Le retour arrière, c'est la **restauration** des sauvegardes prises juste avant.
- **Composants indépendants :** RabbitMQ, Ceph, le système hôte suivent leurs propres procédures et calendriers.

#### La procédure avec Kolla-Ansible

```text
1. Lire les notes de version de la série cible (Kolla-Ansible et services activés)
2. Vérifier la matrice : OS hôte, Ceph clients, pilotes, services retirés
3. Sauvegarder et VÉRIFIER : bases, clés, configuration, passwords.yml
4. Répéter la procédure complète en préproduction, mesurer sa durée
5. Fenêtre de changement, go/no-go, communication
6. Nouvel environnement Python avec la version cible de Kolla-Ansible
7. Fusionner passwords.yml (nouveaux secrets) et adapter globals.yml
8. pull ─► prechecks ─► upgrade ─► post-deploy
9. Tests de fumée, Tempest ciblé, scénarios applicatifs
10. Surveillance renforcée, clôture ou déclenchement de la stratégie de reprise
```

```bash
# CHANGEMENT PRODUCTION AUTORISÉ — après répétition réussie en préproduction
python3 -m venv ~/venvs/kolla-<serie-cible>
source ~/venvs/kolla-<serie-cible>/bin/activate
python -m pip install 'git+https://opendev.org/openstack/kolla-ansible@<tag-cible>'
kolla-ansible install-deps

# Ajouter les nouveaux secrets sans écraser les existants
cp /etc/kolla/passwords.yml passwords.yml.old
cp "$VIRTUAL_ENV/share/kolla-ansible/etc_examples/kolla/passwords.yml" passwords.yml.new
kolla-genpwd -p passwords.yml.new
kolla-mergepwd --old passwords.yml.old --new passwords.yml.new --final /etc/kolla/passwords.yml
chmod 600 /etc/kolla/passwords.yml

kolla-ansible pull -i ./multinode
kolla-ansible prechecks -i ./multinode
kolla-ansible upgrade -i ./multinode
kolla-ansible post-deploy -i ./multinode
```

#### Les composants qui ont leur propre trajectoire

| Composant | Point d'attention |
|---|---|
| **RabbitMQ** | Le passage de la série 3.x à 4.x exige l'abandon préalable des files mirroirées au profit des files quorum ; suivre la procédure de l'outil de déploiement, ne pas convertir des files en place au hasard |
| **Ceph** | Mise à niveau orchestrée (10.7) ; compatibilité des clients intégrés aux images OpenStack |
| **OS hôte** | Changement de version majeure généralement par **réinstallation** hôte par hôte, après drain |
| **Ironic, Octavia** | Images de service (agent IPA, amphoras) à reconstruire pour la nouvelle série |

### 14.6 Qualifier la plateforme

| Type de test | Outil | Quand |
|---|---|---|
| Fumée | Script maison (VM, réseau, volume, FIP, suppression) | Après chaque changement |
| Conformité fonctionnelle | **Tempest** (sous-ensembles ciblés) | Après installation et mise à niveau |
| Charge de la plateforme | **Rally** | Avant mise en production, après changement majeur |
| Performance des ressources | `fio`, `iperf3` | Qualification du matériel et des types de service |
| Sécurité | Tests d'isolation, scans, revue des politiques | Régulièrement |
| Résilience | Pannes provoquées en préproduction | Avant production, puis périodiquement |

```bash
# MODIFICATION LAB — Tempest sur un cloud de lab (environnement dédié)
python3 -m venv ~/venvs/tempest && source ~/venvs/tempest/bin/activate
python -m pip install tempest python-tempestconf \
  -c https://releases.openstack.org/constraints/upper/2026.2
tempest init ~/tempest-lab && cd ~/tempest-lab
discover-tempest-config --os-cloud lab-admin --create
tempest run --smoke
```

`discover-tempest-config --create` crée des ressources de test (images, flavors) : exécutez-le sur un environnement de qualification. Conservez les rapports datés avec la BOM.

**Matrice de qualification par release :**

| Domaine | Test | Résultat | Date | Version |
|---|---|---|---|---|
| Compute | Création, migration à chaud, redimensionnement | | | |
| Réseau | Est-ouest, nord-sud, FIP, groupes de sécurité, MTU | | | |
| Stockage | Volume, instantané, sauvegarde, restauration | | | |
| Identité | Fédération, scopes, Application Credentials | | | |
| HA | Perte d'un contrôleur, d'un compute, d'un OSD | | | |
| PRA | Restauration d'une application sur site B | | | |

🏢 **Cas fictif — banque.** Le règlement DORA impose à *Banque Hexa* des tests de résilience opérationnelle. Chaque semestre, l'équipe restaure une application critique complète (VM, volumes, base) sur le site de secours, mesure le RTO et le RPO obtenus, et présente l'écart avec les objectifs au comité des risques. Le premier exercice a duré 4 h au lieu d'1 h : le certificat de l'application n'était pas disponible sur le site de secours.

### 14.7 Ateliers

```text
LAB-18 | Avancé | Statut : proposé
Objectif : restaurer une application et ses données sur un environnement distinct
  1. Application de test avec base et fichier témoin (empreintes connues).
  2. Sauvegarde (cinder-backup + export de base cohérent).
  3. Restauration dans un projet ou une région distincte.
  4. Vérification d'intégrité, mesure du RTO et du RPO.
Réussite : données identiques, RTO/RPO mesurés et comparés aux objectifs.

LAB-19 | Avancé | Statut : proposé
Objectif : répéter une mise à niveau sur une préproduction
  1. Tempest et fumée AVANT (référence).
  2. Sauvegardes vérifiées.
  3. Mise à niveau selon 14.5, durée mesurée par étape.
  4. Tempest et fumée APRÈS ; comparaison.
Réussite : aucune régression non expliquée ; runbook de mise à niveau mis à jour.
```

### À retenir

- Le besoin métier (BIA, RTO, RPO) précède la technique.
- Réplication ≠ sauvegarde ; seule une sauvegarde isolée, immuable et testée protège d'une erreur ou d'un rançongiciel.
- Sauvegardez aussi les clés (Fernet, Barbican), la configuration et les secrets de la plateforme.
- Un PRA se prouve par un exercice mesuré, retour compris.
- Mise à niveau : notes de version, sauvegarde vérifiée, répétition, `kolla-mergepwd`, `upgrade`, tests ; certaines migrations sont irréversibles.
- Qualification : fumée, Tempest, Rally, sécurité et résilience, avec des rapports datés.

---

## Partie 15 — Migration et Platform Engineering sur OpenStack

🔬 **Expert** · ⏱️ ~90 min · Étape **TRANSFORMER**

**Objectifs.** Vous saurez :

- préparer et conduire une migration de VMware vers KVM/OpenStack, par vagues, avec retour arrière ;
- convertir des disques et des systèmes Linux et Windows ;
- déployer Kubernetes sur OpenStack (CAPO ou Magnum avec Cluster API) avec ses intégrations CCM, CSI et Octavia ;
- distinguer OpenShift sur OpenStack et OpenStack sur OpenShift ;
- construire une plateforme interne en libre-service, gouvernée et mesurée.

### 15.1 Préparer la migration depuis VMware

> 💡 **Analogie** — Un déménagement d'entreprise : inventaire de chaque bureau, ordre de passage, essai avec un service pilote, nuit de bascule, et possibilité de revenir si le nouveau bâtiment pose problème.
> **Limite :** les meubles ne changent pas pendant le déménagement ; les données, si. Toute bascule doit gérer les écritures faites pendant la migration.

#### Inventaire et compatibilité

| À collecter | Pourquoi |
|---|---|
| VM, OS et versions, vCPU, RAM, disques, firmware (BIOS/UEFI), vTPM | Choisir flavors, images, propriétés |
| Dépendances réseau (flux entrants et sortants) | Concevoir les réseaux cibles, ordonner les vagues |
| Adresses IP figées dans les applications | Garder les IP (réseau provider) ou planifier leur changement |
| Licences (OS, bases, logiciels liés au matériel ou à l'hyperviseur) | Conformité contractuelle après migration |
| Outils VMware intégrés (agents, sauvegarde) | À retirer et remplacer |
| Contraintes d'interruption | Fenêtres, gel des écritures |

**Zone d'atterrissage (*landing zone*)** : projets et quotas, réseaux cibles (souvent un **réseau provider VLAN** qui prolonge le port group VMware pour conserver les adresses pendant la transition), types de volumes, images de secours, identités, supervision et sauvegarde **prêtes avant** la première VM.

#### Convertir

| Outil | Usage |
|---|---|
| **virt-v2v** | Conversion complète : copie des disques, installation des pilotes VirtIO, retrait des outils VMware, adaptation du démarrage ; sortie vers des fichiers locaux ou directement vers OpenStack |
| **qemu-img** | Conversion de format seule (VMDK → RAW/QCOW2), sans adaptation du système invité |
| Outils commerciaux | Migration en continu avec réplication (selon les éditeurs) |

```bash
# MODIFICATION LAB — conversion d'une VM éteinte depuis vCenter vers des fichiers locaux
# (identifiants lus depuis un fichier protégé ; vérification du certificat de vCenter en production)
virt-v2v -ic 'vpx://svc-migration@vcenter.example.org/DC1/Cluster1/esxi01.example.org' \
  -ip /run/secrets/vcenter-password \
  "app-legacy-01" \
  -o local -os /srv/conversion -of raw

# Import privé dans Glance, puis test de démarrage dans un projet de migration
openstack --os-cloud migration image create app-legacy-01-disk0 --private \
  --disk-format raw --container-format bare \
  --file /srv/conversion/app-legacy-01-sda
```

virt-v2v peut aussi écrire **directement** dans OpenStack (volumes Cinder) quand il s'exécute depuis une VM de conversion placée dans le projet cible. Le transfert depuis vCenter est accéléré par la bibliothèque VDDK de VMware, soumise à ses propres conditions de licence.

**Windows :** virt-v2v installe les pilotes VirtIO si le paquet des pilotes est présent sur la machine de conversion ; vérifiez ensuite l'activation de licence, les agents et la configuration réseau.
**Linux :** régénération de l'initramfs avec les modules VirtIO, contrôle de `/etc/fstab` (UUID plutôt que noms de périphériques).
**Applications à état** (bases de données) : pour réduire l'interruption, on préfère souvent une **réplication applicative** vers une nouvelle instance plutôt qu'une copie de disque à froid.

#### Conduire la migration

```text
Pilote (5 à 10 VM non critiques)
   └─► retours d'expérience, runbook ajusté
Vague 1, 2, 3… (regroupées par dépendances)
   pour chaque application :
   1. Pré-copie / conversion (source encore active si possible)
   2. Gel des écritures ou arrêt de la source, synchronisation finale
   3. Démarrage cible, tests techniques
   4. Validation MÉTIER signée
   5. Bascule DNS / flux
   6. Source conservée éteinte pendant la période de retour arrière
Décommissionnement après la période de garantie
```

:::caution[Le retour arrière doit gérer les données]
Revenir à la VM source après que la cible a reçu des écritures **perd** ces écritures, ou exige de les rejouer. Écrivez dans le runbook, pour chaque application, la limite après laquelle le retour arrière n'est plus possible et comment les données divergentes sont traitées.
:::

🏢 **Cas fictif — fil rouge.** Le *Groupe Altair* migre 120 VM en six vagues. Le pilote révèle que trois applications utilisent des licences liées à l'identifiant matériel de la VM : elles sont replanifiées après accord de l'éditeur. Les réseaux provider VLAN permettent de garder les adresses ; les flux sont basculés ensuite, application par application.

### 15.2 Kubernetes sur OpenStack

```text
┌─────────────────────────────────────────────────────────────┐
│ Cluster Kubernetes (VM OpenStack)                           │
│  plan de contrôle ×3     nœuds de travail (MachineDeployment)│
│                                                             │
│  cloud-controller-manager (OCCM)  ─► Octavia (Services LB)  │
│  Cinder CSI                      ─► volumes Cinder (PVC)    │
│  Manila CSI (optionnel)          ─► partages de fichiers    │
│  ExternalDNS (optionnel)         ─► Designate               │
└─────────────────────────────────────────────────────────────┘
          │ API OpenStack avec un Application Credential dédié
          ▼
   Nova, Neutron, Cinder, Octavia, Keystone
```

#### Deux façons de créer les clusters

| Option | Principe | Pour qui |
|---|---|---|
| **CAPO** (Cluster API Provider OpenStack) | Un cluster de gestion décrit les clusters cibles en ressources Kubernetes et les crée dans OpenStack | Équipes à l'aise avec Kubernetes et GitOps |
| **Magnum avec driver Cluster API** | API OpenStack de création de clusters, adossée à Cluster API (le driver Heat a été retiré en 2026.2) | Offre en libre-service via l'API OpenStack |

Le système des nœuds peut être une image kubeadm classique ou une distribution spécialisée (Talos, par exemple, avec ses fournisseurs Cluster API), selon l'intégration validée.

```bash
# MODIFICATION LAB — cluster de gestion temporaire puis initialisation de CAPO
kind create cluster --name capi-mgmt
clusterctl init --infrastructure openstack
# Les identifiants OpenStack (clouds.yaml avec Application Credential) sont fournis
# au cluster de gestion sous forme de secret Kubernetes, jamais dans Git en clair.
clusterctl generate cluster altair-dev --flavor <variante> \
  --kubernetes-version <version-qualifiee> \
  --control-plane-machine-count 3 --worker-machine-count 3 > altair-dev.yaml
kubectl apply -f altair-dev.yaml
```

#### Stockage persistant et exposition

```yaml
# StorageClass Cinder CSI — le type de volume "silver" existe dans OpenStack
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: cinder-silver
provisioner: cinder.csi.openstack.org
parameters:
  type: silver
allowVolumeExpansion: true
reclaimPolicy: Delete
volumeBindingMode: WaitForFirstConsumer
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: donnees-app
spec:
  accessModes: [ReadWriteOnce]
  storageClassName: cinder-silver
  resources:
    requests:
      storage: 20Gi
---
# Service exposé par un load balancer Octavia créé par OCCM
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  type: LoadBalancer
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 8080
```

**Points d'exploitation :** versions compatibles entre Kubernetes, CAPO, OCCM et Cinder CSI (matrice à figer dans la BOM) ; mises à niveau des clusters par remplacement progressif des nœuds ; sauvegarde de l'état des clusters et des volumes persistants ; quotas OpenStack dimensionnés pour les clusters (VM, volumes, load balancers).

### 15.3 OpenShift sur OpenStack, OpenStack sur OpenShift

| Montage | Qui fournit quoi | Équipe responsable |
|---|---|---|
| **OpenShift sur OpenStack** | OpenStack fournit VM, réseaux, volumes ; OpenShift y héberge des applications | Plateforme OpenStack + plateforme OpenShift |
| **OpenStack sur OpenShift (RHOSO)** | OpenShift héberge le **plan de contrôle** d'OpenStack ; les computes restent des hôtes | Une équipe qui maîtrise les deux couches |

Les deux montages peuvent coexister dans une organisation ; ne confondez pas leurs responsabilités ni leurs procédures.

### 15.4 Une plateforme interne pour les développeurs

> 💡 **Analogie** — Une cuisine centrale qui propose des menus éprouvés : chaque restaurant commande un menu, reçoit des plats conformes, sans connaître la chaîne du froid.
> **Limite :** un menu trop rigide pousse les équipes à cuisiner en cachette ; les chemins balisés doivent rester **attractifs**, pas obligatoires par la seule contrainte.

| Brique | Rôle | Exemple d'outillage |
|---|---|---|
| **Catalogue** | Montrer ce qui est disponible et qui en est responsable | Backstage (optionnel), wiki structuré |
| **Chemins balisés** (*golden paths*) | Modèles prêts à l'emploi | « VM applicative standard », « cluster Kubernetes d'équipe », « base PostgreSQL » |
| **Provisionnement en libre-service** | Demande → merge request → CI → OpenStack | OpenTofu, Ansible, pipelines |
| **Politiques en code** | Refuser automatiquement ce qui est non conforme | OPA/conftest sur les plans, Kyverno dans Kubernetes |
| **GitOps** | État des charges Kubernetes réconcilié depuis Git | Argo CD |
| **Mesure et refacturation** | Rendre les coûts visibles | CloudKitty, rapports par projet |

```text
Développeur ─► choisit un modèle dans le catalogue
            ─► formulaire → merge request générée (paramètres validés)
            ─► CI : plan + policy as code + quotas
            ─► approbation (automatique si conforme et sous seuil, humaine sinon)
            ─► application ─► ressources OpenStack + dépôt GitOps initialisé
            ─► tableau de bord : coûts, état, SLO
```

**Gouvernance multi-cluster et multi-locataire :** un projet OpenStack par équipe et par environnement, des clusters par équipe ou partagés avec des espaces de noms, des quotas aux deux niveaux, une politique de mises à niveau imposée, et un propriétaire identifié pour chaque cluster.

🏢 **Cas fictif — éducation.** *Université Alpha* propose aux laboratoires un modèle « cluster Kubernetes de recherche » : trois nœuds de travail, volumes Cinder, quotas par laboratoire, arrêt automatique des nœuds inutilisés le week-end. La demande passe d'une semaine par ticket à quinze minutes en libre-service, et la consommation est envoyée chaque mois aux responsables.

### 15.5 Ateliers

```text
LAB-20 | Avancé | Statut : proposé
Objectif : migrer une VM de test VMware vers OpenStack
Réussite : démarrage, réseau, services applicatifs ; validation métier signée ;
source conservée éteinte ; runbook de retour arrière écrit et testé.

LAB-21 | Avancé | Statut : proposé
Objectif : cluster Kubernetes sur OpenStack
Réussite : nœuds Ready, PVC Cinder lié et monté, Service LoadBalancer joignable
via Octavia, suppression du cluster sans ressource orpheline dans OpenStack.

LAB-22 | Expert | Statut : proposé
Objectif : libre-service et GitOps
Réussite : demande par merge request, politique bloquant une demande non conforme,
promotion d'une application de dev à recette par GitOps, traçabilité complète.
```

### À retenir

- Migration VMware : inventaire, zone d'atterrissage prête, pilote, vagues, validation métier, retour arrière qui gère les données.
- virt-v2v adapte le système invité ; qemu-img ne fait que convertir le format.
- Kubernetes sur OpenStack : CAPO ou Magnum avec Cluster API ; OCCM pour Octavia, Cinder CSI pour les volumes ; versions figées ensemble.
- OpenShift sur OpenStack et RHOSO sont deux montages différents.
- Une plateforme interne réussie offre des chemins balisés attractifs, gouvernés par des politiques en code et mesurés.

---

## Partie 16 — Projet final et préparation professionnelle

⚙️→🔬 **Intermédiaire à Expert** · ⏱️ projet de plusieurs semaines · Étape **TRANSFORMER**

**Objectifs.** Vous saurez :

- mener un projet complet de cloud privé, de la conception à l'exploitation, avec des preuves ;
- produire les documents attendus d'un architecte ou d'un ingénieur plateforme ;
- adapter une architecture à un secteur et à ses contraintes ;
- argumenter vos choix en situation d'entretien ;
- préparer une certification en partant des objectifs officiels.

### 16.1 Le projet final : Groupe Altair

**Contexte (fictif).** Le Groupe Altair exploite une centaine d'applications sur VMware. Il veut une IaaS privée en libre-service, puis une plateforme Kubernetes, sur trois environnements (dev, recette, production), avec utilisateurs fédérés, catalogue de flavors et d'images, une application 3-tiers de référence, du stockage persistant, une supervision et des sauvegardes hors domaine de panne.

Le projet se décline en **lab mono-hôte** (L1/L2) et en **architecture de production** (L3) : documentez les deux, sans confondre leurs garanties.

#### Démarche

| Étape | Travaux | Parties de référence |
|---|---|---|
| **BUILD** | Exigences non fonctionnelles, HLD/LLD, ADR, BOM, plan d'adressage, dimensionnement, déploiement Kolla et Ceph, tests des services | 6, 7, 8, 10 |
| **DEVSECOPS** | Identités fédérées, PKI, durcissement, tests d'isolation, Golden Images, IaC, pipeline | 11, 12 |
| **PLATFORM** | Cluster Kubernetes, CCM/CSI/Octavia, GitOps, catalogue en libre-service | 15 |
| **RUN** | Tableaux de bord, SLO, alertes, procédures de maintenance, incident simulé | 13 |
| **RÉSILIENCE** | Pannes de contrôleur, compute, OSD selon la topologie réelle ; restauration ; RTO/RPO mesurés | 7, 14 |
| **TRANSFORMATION** | Migration pilote, validation métier, plan par vagues, transfert aux équipes RUN | 15 |

#### Livrables et preuves

- HLD, LLD, plan réseau, matrice des flux, BOM et ADR.
- Inventaires et configurations non sensibles, modules IaC, playbooks, pipelines.
- Catalogue d'images versionnées, rapports d'analyse, SBOM.
- Rapports Tempest et de tests de fumée, tests d'isolation, de performance et de résilience, **datés et versionnés**.
- Tableaux de bord, règles d'alerte, runbooks, rapport d'incident et postmortem.
- Dossier de sauvegarde et restauration, PRA, stratégie de migration.
- README de reproductibilité, limites du lab, état des tests, travaux restants.

**Critère de réussite :** démontrer une plateforme **fonctionnelle et exploitée**, pas seulement des services installés. Les tests de panne se déroulent exclusivement dans un environnement explicitement autorisé.

### 16.2 Modèles de documents

#### Dossier d'architecture

```markdown
# HLD — Cloud privé Altair
1. Contexte, objectifs, périmètre, hors périmètre
2. Exigences non fonctionnelles (disponibilité, RTO/RPO, sécurité, performance, capacité)
3. Vue d'ensemble (schéma), choix structurants (renvois aux ADR)
4. Domaines de panne et haute disponibilité
5. Sécurité (identités, réseaux, chiffrement, journalisation)
6. Exploitation (supervision, sauvegarde, mises à niveau)
7. Risques et limites connues

# LLD — Cloud privé Altair
1. Inventaire matériel et BOM
2. Plan d'adressage, VLAN, MTU, routage, VIP
3. Matrice des flux (source, destination, port, justification)
4. Configuration Kolla (globals, surcharges), Ceph (règles CRUSH, pools)
5. Catalogue (flavors, images, types de volumes, quotas)
6. Procédures de déploiement et de validation
```

#### Décision d'architecture (ADR)

```markdown
# ADR-02 — Backend réseau
Statut : accepté — 2026-12-08
Contexte : nouveau déploiement 2026.2, besoin de routage distribué et d'un nombre
réduit d'agents à exploiter.
Options : ML2/OVN (Geneve) ; ML2/OVS (VXLAN, DVR).
Décision : ML2/OVN avec trois gateway chassis.
Conséquences : compétences OVN à acquérir ; outillage de diagnostic ovn-trace ;
Octavia provider OVN disponible pour le niveau 4.
Risques : maturité de certaines fonctions selon la release ; migration future
des clouds ML2/OVS existants.
Critères de révision : incidents réseau, résultats du LAB-08.
Preuves : rapport LAB-08 du <date>.
```

#### Runbook

```markdown
# RUN-COMPUTE-DRAIN — Vider un compute pour maintenance
Outil et version : Kolla-Ansible 23.x — OpenStack 2026.2
Impact : aucun si migrations à chaud réussies ; capacité réduite pendant l'opération
Prérequis : ticket approuvé, capacité N+1 vérifiée, liste des cas particuliers
Étapes : (13.5) — chaque étape avec commande, résultat attendu, critère d'arrêt
Retour arrière : réactiver le service, laisser les VM migrées en place
Preuves : liste avant/après, identifiants de requête, horodatage
```

### 16.3 Cas sectoriels de synthèse

Tous les cas ci-dessous sont **fictifs** ; ils illustrent des contraintes courantes, à vérifier pour chaque organisation réelle.

| Secteur | Contraintes dominantes | Choix d'architecture typiques | Points de vigilance |
|---|---|---|---|
| **Banque** (*Banque Hexa*) | DORA, régulateur, traçabilité, séparation des tâches | Fédération + MFA, Application Credentials pour la CI, volumes chiffrés, deux zones alignées sur deux salles, PRA testé deux fois par an | Gestion des prestataires TIC, preuves des tests de résilience |
| **Transport** (*RailEst*) | Pics de charge, applications anciennes certifiées, multi-pays | Régions par pays, anti-affinité, autoscaling de la billetterie, migration par vagues | MTU et réseau étendu, applications « Retain » documentées |
| **Énergie** (*Énergis Réseau*) | Systèmes d'importance vitale, isolation, faible latence | Agrégats dédiés, réseaux provider sans Internet, SR-IOV avec filtrage physique, SOC externe | SR-IOV contourne les groupes de sécurité ; homologation |
| **Santé** (*CHU Horizon*) | Données de santé, hébergement certifié, continuité des soins | Ceph sur trois salles, catalogue d'images validées, compte d'urgence, sauvegardes hors site testées | La certification HDS porte sur l'organisation hébergeuse |
| **Éducation** (*Université Alpha*) | Budgets contraints, populations temporaires, recherche | Projets par cours et par laboratoire, quotas, nettoyage en fin de semestre, clusters Kubernetes en libre-service | Données personnelles des étudiants, ressources orphelines |
| **Industrie** (cas libre) | Sites distants, OT/IT, longue durée de vie | Petites régions en périphérie, images durcies longue durée | Mises à jour et accès à distance maîtrisés |

### 16.4 Mises en situation d'entretien

Ces mises en situation servent à **s'entraîner à argumenter** ; les réponses proposées sont des pistes, pas des vérités uniques.

**1. « Un utilisateur dit que sa VM est ACTIVE mais injoignable en SSH. Que faites-vous ? »**
Je découpe par couches, en lecture seule : port Neutron et binding, IP réellement configurée dans la VM (console, cloud-init), groupe de sécurité et CIDR source, Floating IP et routeur, pare-feu invité et `sshd`. `ovn-trace` distingue rapidement un rejet par règle d'un problème physique. Je n'ouvre pas SSH à `0.0.0.0/0` « pour voir ».

**2. « Pourquoi trois contrôleurs et pas deux ? »**
Galera, RabbitMQ (files quorum) et les bases OVN reposent sur une **majorité**. À deux, la perte d'un nœud ou une coupure entre eux empêche toute majorité. À trois, on tolère la perte d'un nœud. VRRP ne remplace pas ce quorum : il ne fait que déplacer l'IP virtuelle.

**3. « Instantané ou sauvegarde ? »**
L'instantané reste sur le même backend : rapide, utile avant une modification, inutile si le cluster est perdu. La sauvegarde va vers une cible indépendante et se restaure ailleurs. Je prévois les deux, et je teste la restauration.

**4. « Un `NoValidHost` apparaît. Vous augmentez le ratio de surallocation ? »**
Non, pas avant d'avoir la cause : services compute désactivés, extra specs, zone, traits, anti-affinité, allocations Placement. Augmenter un ratio sans mesure déplace le problème vers la performance des VM existantes.

**5. « Comment donnez-vous l'accès à la CI ? »**
Un Application Credential rattaché à un utilisateur technique, limité au projet, avec le rôle minimal, une date d'expiration, stocké dans le coffre de la CI, révocable. Jamais le compte administrateur, jamais un mot de passe humain.

**6. « Le RGPD impose-t-il un cloud privé ? »**
Non. Il encadre les traitements et les transferts hors de l'Union. Le choix du modèle découle d'une analyse : résidence exigée par un texte précis, juridiction du fournisseur, contrôle des clés, besoins d'audit.

**7. « Faut-il TripleO pour un nouveau projet ? »**
Non : TripleO est retiré en amont et RHOSP 17.1 est sa dernière version Red Hat. Pour un projet communautaire, Kolla-Ansible ; pour un projet Red Hat, RHOSO. TripleO reste à connaître pour exploiter l'existant.

**8. « Comment éviter les incidents de MTU ? »**
MTU 9000 de bout en bout sur l'underlay, `global_physnet_mtu` cohérent, contrôle après chaque changement réseau et sonde de supervision avec un ping de grande taille non fragmentable.

**9. « Que sauvegardez-vous pour pouvoir reconstruire la plateforme ? »**
Les bases des services, les clés Fernet et de credentials de Keystone, la clé maîtresse de Barbican, la configuration Kolla et la BOM, `passwords.yml` chiffré, la configuration Ceph, la PKI, les images non reproductibles, et les volumes via cinder-backup. Et je teste la restauration.

**10. « Comment migrez-vous une base de données critique depuis VMware ? »**
Plutôt par réplication applicative vers une nouvelle instance sur OpenStack, avec une bascule courte, qu'une copie de disque à froid. Je définis la limite de retour arrière et le traitement des données écrites après la bascule.

**11. « Une VM tombe avec son compute. OpenStack la redémarre-t-il ? »**
Pas par défaut. Il faut une évacuation, manuelle ou automatisée (Masakari), avec un isolement certain de l'hôte défaillant. La vraie réponse de conception est la résilience applicative.

**12. « Comment savez-vous que votre plateforme va bien ? »**
Des SLO mesurés par des sondes externes (API, provisionnement, stockage), des alertes de consommation du budget d'erreur, des tableaux de bord par service, et des tests de restauration réussis récents.

### 16.5 Préparer une certification

**Certified OpenStack Administrator (COA)** — certification de l'OpenInfra Foundation. Ses **objectifs, son format, la release utilisée, sa durée et son prix évoluent** : consultez la page officielle avant de vous préparer et calez votre entraînement sur la version de l'examen, qui n'est pas forcément 2026.2. Les thèmes habituellement couverts : identité (projets, utilisateurs, rôles, quotas), images, compute, réseau, stockage bloc et objet, orchestration, dépannage.

**Certifications d'éditeurs** — Red Hat, Canonical et d'autres proposent des formations et certifications liées à **leur** distribution ; vérifiez leur disponibilité et la version de la plateforme ciblée dans leurs catalogues.

**Se préparer :**

1. **L'expérience d'exploitation** reste la meilleure préparation : un lab Kolla que l'on construit, casse et répare.
2. **Exercices chronométrés** sans interface graphique : créer un projet complet (utilisateur, rôles, quotas, réseau, routeur, VM, volume, FIP) en moins de 20 minutes, puis le supprimer proprement.
3. **Documentation officielle** de la release de l'examen : savoir y trouver vite une option de commande.
4. **Dépannage** : VM en ERROR, VM sans IP, volume en erreur, droits refusés.
5. **Ressources francophones** : le site de Stéphane Robert (stephane-robert.info) propose des parcours cloud, sécurité et DevSecOps détaillés, utiles en complément.

Aucune préparation ne garantit la réussite : entraînez-vous sur les objectifs officiels, pas sur un programme supposé.

### À retenir

- Le projet final prouve une plateforme exploitée : BUILD, DEVSECOPS, PLATFORM, RUN, RÉSILIENCE, TRANSFORMATION.
- HLD, LLD, ADR, BOM, runbooks : des documents courts, datés, versionnés.
- Un cas sectoriel se raisonne par contraintes, pas par étiquette de secteur.
- En entretien, on argumente un choix, ses risques et sa preuve.
- Une certification se prépare à partir de ses objectifs officiels à jour.

---

## Annexes

### Annexe A — Parcours historique : TripleO et RHOSP 17.1

:::caution[Contenu historique]
Cette annexe sert à **exploiter des parcs existants** sous Red Hat OpenStack Platform 17.1, dernière version fondée sur TripleO. Elle n'est pas un parcours pour un nouveau déploiement. Chaque commande doit être vérifiée dans la documentation Red Hat de **votre** version exacte et dans le cadre de votre contrat de support.
:::

#### A.1 Principes

| Élément | Rôle |
|---|---|
| **Undercloud** | Petit OpenStack d'installation (un hôte) : Ironic, Heat, Keystone, Glance, Neutron, Nova… |
| **Overcloud** | Cloud de production : contrôleurs, computes, nœuds Ceph, rôles composables |
| **Director** | Nom commercial de l'outillage TripleO chez Red Hat |
| **Plans et templates** | Templates Heat et fichiers d'environnement décrivant rôles, réseaux et paramètres |

#### A.2 Installer l'undercloud

Prérequis indicatifs : un hôte dédié (8 à 16 cœurs, 32 à 64 Gio de RAM, 200 à 500 Gio SSD), un nom de domaine complet résolu, un réseau de provisionnement isolé, l'accès aux dépôts de la souscription.

```ini
# undercloud.conf — extrait
[DEFAULT]
undercloud_hostname = undercloud.lab.example.org
local_ip = 10.10.20.1/24
undercloud_public_host = 10.10.20.2
undercloud_admin_host = 10.10.20.3
local_interface = <interface-provisioning>
generate_service_certificate = true

[ctlplane-subnet]
cidr = 10.10.20.0/24
dhcp_start = 10.10.20.50
dhcp_end = 10.10.20.99
inspection_iprange = 10.10.20.100,10.10.20.149
gateway = 10.10.20.1
```

```bash
# CHANGEMENT PRODUCTION AUTORISÉ — utilisateur "stack" de l'undercloud
openstack undercloud install
source ~/stackrc
```

#### A.3 Enrôler, inspecter, provisionner, déployer

```bash
# Images de déploiement fournies par la souscription
openstack overcloud image upload --image-path ~/images/

# Enrôlement depuis un fichier généré à partir du coffre (identifiants BMC)
openstack overcloud node import ~/nodes.yaml
```

```bash
# DESTRUCTIF / IRRÉVERSIBLE — l'inspection suivie de "provide" déclenche le nettoyage des disques
openstack overcloud node introspect --all-manageable --provide
```

Dans RHOSP 17.x, le nombre de nœuds par rôle et leur placement ne se passent plus par d'anciennes options en ligne de commande : ils sont décrits dans un fichier de déploiement bare metal, provisionnés, puis référencés au déploiement.

```bash
# CHANGEMENT PRODUCTION AUTORISÉ
openstack overcloud network provision --output ~/overcloud-networks-deployed.yaml ~/network_data.yaml
openstack overcloud network vip provision --stack overcloud \
  --output ~/overcloud-vip-deployed.yaml ~/vip_data.yaml
openstack overcloud node provision --stack overcloud \
  --network-config --output ~/overcloud-baremetal-deployed.yaml ~/overcloud-baremetal-deploy.yaml
openstack overcloud deploy --templates --stack overcloud \
  -e ~/overcloud-networks-deployed.yaml \
  -e ~/overcloud-vip-deployed.yaml \
  -e ~/overcloud-baremetal-deployed.yaml \
  -e ~/environnement-specifique.yaml
source ~/overcloudrc
```

#### A.4 Ajouter ou retirer un compute (RHOSP 17.1)

**Ajouter :** enrôler et inspecter le nœud, augmenter le nombre de computes dans le fichier de déploiement bare metal, relancer le provisionnement des nœuds puis le déploiement avec les mêmes fichiers d'environnement.

**Retirer :**

1. Désactiver le service `nova-compute` de l'hôte et migrer **toutes** ses instances (tous projets), comme en 13.5.
2. Dans le fichier de déploiement bare metal, marquer l'instance concernée comme non provisionnée et réduire le nombre.
3. Supprimer le nœud de la stack avec la commande de suppression de nœud de l'overcloud, en lui passant ce fichier.
4. Supprimer le service compute et les agents réseau restants, vérifier Placement et OVN.
5. Effacer ou réaffecter le serveur selon la politique de sortie de matériel (**destructif**).

#### A.5 Vers RHOSO

La transition vers Red Hat OpenStack Services on OpenShift se fait par **adoption** (8.6), selon la documentation et le support Red Hat.

### Annexe B — L'installation manuelle, en lecture commentée

Cette annexe explique ce qu'un outil de déploiement fait pour chaque service. Elle aide à comprendre une configuration et à diagnostiquer ; **ce n'est pas une procédure d'installation**.

#### B.1 Ce que chaque service API exige

| Besoin | Où | Exemple |
|---|---|---|
| Base de données dédiée | `[database] connection` | `mysql+pymysql://nova:<secret>@<vip-interne>/nova` |
| Utilisateur de service dans Keystone | Projet `service`, rôles `admin` ou `service` selon les besoins | `openstack user create --domain default nova` |
| Service et endpoints au catalogue | Keystone | Interfaces `public`, `internal`, `admin` |
| Validation des jetons | `[keystone_authtoken]` | `www_authenticate_uri`, `auth_url`, `memcached_servers`, identifiants du service |
| Messagerie | `[DEFAULT] transport_url` | `rabbit://<user>:<secret>@ctl01:5672,<user>:<secret>@ctl02:5672,…//` |
| Files quorum | `[oslo_messaging_rabbit]` | `rabbit_quorum_queue = true` |
| TLS | Endpoints et connexions | URL `https`, CA de confiance |

#### B.2 Nova

- Bases `nova_api`, `nova` (cell1) et `nova_cell0`.
- Sections `[placement]`, `[neutron]` et `[glance]` pour joindre les autres services (via le catalogue).
- Cellules : `nova-manage cell_v2 map_cell0`, `nova-manage cell_v2 create_cell --name cell1`, puis `nova-manage cell_v2 discover_hosts` à chaque ajout de compute (ou découverte périodique).
- Sur les computes : `[libvirt] virt_type = kvm`, et pour Ceph `images_type = rbd`, `images_rbd_pool`, `rbd_user`, `rbd_secret_uuid` (secret libvirt contenant la clé CephX).

#### B.3 Neutron avec ML2/OVN

```ini
# ml2_conf.ini (extrait)
[ml2]
type_drivers = flat,vlan,geneve
tenant_network_types = geneve
mechanism_drivers = ovn
extension_drivers = port_security

[ml2_type_geneve]
vni_ranges = 1:65536
max_header_size = 38

[ovn]
ovn_nb_connection = tcp:10.10.40.11:6641,tcp:10.10.40.12:6641,tcp:10.10.40.13:6641
ovn_sb_connection = tcp:10.10.40.11:6642,tcp:10.10.40.12:6642,tcp:10.10.40.13:6642
ovn_metadata_enabled = true
```

Sur chaque chassis, Open vSwitch reçoit son identité OVN par des `external_ids` : adresse des bases SB (`ovn-remote`), type et adresse d'encapsulation (`ovn-encap-type=geneve`, `ovn-encap-ip=<ip-underlay-de-cet-hôte>`), correspondance des réseaux physiques (`ovn-bridge-mappings=physnet1:br-ex`), et pour les gateways `ovn-cms-options=enable-chassis-as-gw`. **Chaque hôte a sa propre adresse** : ne copiez jamais une configuration d'un hôte à l'autre sans l'adapter. En production, les connexions OVN sont protégées par TLS.

#### B.4 Cinder avec Ceph

```ini
# cinder.conf (extrait)
[DEFAULT]
enabled_backends = rbd-1

[rbd-1]
volume_driver = cinder.volume.drivers.rbd.RBDDriver
volume_backend_name = rbd-1
rbd_pool = volumes
rbd_user = cinder
rbd_ceph_conf = /etc/ceph/ceph.conf
rbd_secret_uuid = <uuid-du-secret-libvirt>
backend_host = rbd-cluster-1
```

`backend_host` commun permet à plusieurs instances de `cinder-volume` de gérer le même backend en actif/passif ; l'actif/actif exige en plus une coordination (option de cluster et service de verrous distribués) supportée par le pilote.

#### B.5 Galera, en principe

Chaque nœud déclare **sa propre** adresse (`wsrep_node_address`) et la liste des membres (`wsrep_cluster_address`). Le premier démarrage d'un cluster neuf se fait par un amorçage explicite sur un seul nœud ; après un arrêt complet, l'amorçage se fait depuis le nœud le plus avancé (13.5). Sauvegarde et vérification du quorum font partie de la procédure.

### Annexe C — Ports et flux de référence

| Service | Port | Protocole | Remarque |
|---|---:|---|---|
| Keystone | 5000 | HTTPS | API v3 (35357 : historique, API v2 retirée) |
| Nova API | 8774 | HTTPS | |
| Nova metadata | 8775 | HTTP interne | Atteint via l'agent metadata |
| Nova noVNC proxy | 6080 | HTTPS | Console |
| Placement | 8778 | HTTPS | |
| Glance | 9292 | HTTPS | |
| Neutron | 9696 | HTTPS | |
| Cinder | 8776 | HTTPS | |
| Heat | 8004 | HTTPS | |
| Octavia | 9876 | HTTPS | |
| Barbican | 9311 | HTTPS | |
| Designate | 9001 | HTTPS | |
| Ironic | 6385 | HTTPS | |
| Manila | 8786 | HTTPS | |
| Magnum | 9511 | HTTPS | |
| Swift / RGW | 8080 (variable) | HTTPS | Selon le déploiement |
| Horizon | 443 | HTTPS | |
| MariaDB | 3306 | TCP | Interne |
| Galera | 4567, 4568, 4444 | TCP (4567 aussi UDP) | Réplication, IST, SST |
| RabbitMQ | 5672 / 5671 (TLS) | AMQP | Interne |
| RabbitMQ inter-nœuds | 4369, 25672 | TCP | epmd, distribution Erlang |
| RabbitMQ gestion | 15672 | HTTPS | Restreindre l'accès |
| Memcached | 11211 | TCP | Interne |
| OVN NB / SB | 6641 / 6642 | TCP ou TLS | Raft entre membres : 6643 / 6644 |
| Geneve | 6081 | UDP | Underlay entre chassis |
| VXLAN | 4789 | UDP | ML2/OVS |
| VRRP (Keepalived) | — | Protocole IP 112 | Entre contrôleurs |
| Ceph MON | 3300, 6789 | TCP | |
| Ceph OSD / MGR / MDS | 6800–7568 | TCP | Plage configurable |
| Redfish / BMC | 443 | HTTPS | Réseau OOB isolé |
| IPMI | 623 | UDP | À éviter, sinon réseau isolé |

Les ports exacts dépendent de la configuration ; cette table sert à construire la matrice des flux du LLD, pas à la remplacer.

### Annexe D — Glossaire et acronymes

| Terme | Définition |
|---|---|
| **ADR** | *Architecture Decision Record* : décision d'architecture documentée |
| **Amphora** | VM de service d'Octavia exécutant HAProxy |
| **AZ** | Zone de disponibilité : étiquette sur un agrégat d'hôtes |
| **BMC** | Contrôleur de gestion d'un serveur (iDRAC, iLO…) |
| **BOM** | Nomenclature des versions déployées |
| **CADF** | Format normalisé d'événements d'audit |
| **CAPO** | Cluster API Provider OpenStack |
| **Cells v2** | Partitionnement de Nova (bases et files par cellule) |
| **Chassis** | Hôte exécutant `ovn-controller` |
| **CRUSH** | Algorithme de placement des données de Ceph |
| **CSI / CCM** | Interfaces Kubernetes de stockage et de fournisseur cloud |
| **DIB** | diskimage-builder, fabrique d'images par éléments |
| **DORA** | Règlement européen sur la résilience opérationnelle numérique du secteur financier |
| **Fernet** | Format de jeton chiffré de Keystone |
| **FIP** | Floating IP : adresse externe associée à un port |
| **Galera** | Réplication synchrone multi-primaire de MariaDB |
| **Geneve** | Encapsulation overlay utilisée par OVN |
| **HDS** | Hébergement de données de santé (certification) |
| **HLD / LLD** | Dossiers d'architecture de haut niveau et détaillé |
| **HOT** | Format des templates Heat |
| **IdP** | Fournisseur d'identité |
| **IPA** | Ironic Python Agent |
| **ML2** | Couche modulaire de Neutron (pilotes de type et de mécanisme) |
| **MTU** | Taille maximale d'un paquet sur un lien |
| **NB / SB** | Bases Northbound et Southbound d'OVN |
| **N+1** | Capacité permettant de perdre un élément sans saturation |
| **OIDC / SAML** | Protocoles de fédération d'identité |
| **OSD** | Démon Ceph gérant un disque |
| **OVN / OVS** | Open Virtual Network / Open vSwitch |
| **PG** | Placement group de Ceph |
| **Placement** | Service d'inventaire et d'allocation des ressources |
| **PRA / PCA** | Plans de reprise et de continuité d'activité |
| **Quorum queue** | File RabbitMQ répliquée par consensus Raft |
| **RBD** | Périphérique bloc de Ceph |
| **RHOSO** | Red Hat OpenStack Services on OpenShift |
| **RTO / RPO** | Durée maximale d'interruption / perte de données maximale |
| **SBOM** | Inventaire des composants logiciels d'un artefact |
| **Scope** | Périmètre d'un rôle ou d'un jeton (projet, domaine, système) |
| **SecNumCloud** | Qualification de l'ANSSI pour des offres cloud |
| **SLI / SLO / SLA** | Indicateur, objectif et engagement de niveau de service |
| **SLURP** | Mécanisme de mise à niveau sautant une version |
| **SR-IOV** | Partage matériel d'une carte réseau entre VM |
| **TripleO** | Outil historique de déploiement « OpenStack sur OpenStack » |
| **VIF** | Interface virtuelle d'une VM |
| **VRRP** | Protocole de redondance d'adresse IP (Keepalived) |

### Annexe E — Traçabilité de l'audit

#### E.1 Les 47 écarts et leur traitement

| ID | Correction appliquée | Sections |
|---|---|---|
| A01 | La virtualisation n'est pas une obligation du cloud ; localisation contractualisable | 1.4, 1.5 |
| A02 | Familles de calcul non exclusives ; clusters hétérogènes possibles ; Amdahl, latence, cohérence | 1.3 |
| A03 | Ajout de Relocate (7 R) ; migration d'infrastructure ≠ transformation applicative | 1.6, 1.7 |
| A04 | Compléments modernes aux douze facteurs | 1.9 |
| A05 | Région ≠ juridiction ; européen ≠ immunité ; multicloud ≠ bascule | 2.2, 2.4 |
| A06 | LDAP ≠ fédération ; utilisateur dans un domaine ; rôles sur des scopes ; portée de `admin` | 2.7, 5.4, 12.2, 12.3 |
| A07 | Panorama des outils et distributions actualisé ; TripleO isolé | 3.4 |
| A08 | Compose sans clé `version`, images figées, secret par fichier | 4.2 |
| A09 | Overlay selon le pilote ; Geneve pour OVN ; LinuxBridge retiré | 4.3, 5.8, 9.2 |
| A10 | PostgreSQL non présenté comme alternative universelle pour les bases internes | 4.6 |
| A11 | Placement propose, le Scheduler choisit et réclame ; séquence asynchrone | 5.3, 5.6 |
| A12 | Cache de validation des jetons, rotation des clés, politiques | 5.4 |
| A13 | Vérification de provenance et d'empreinte ; image privée puis promue | 5.5, 11.6 |
| A14 | UUID du server group, réseau fourni, vérification par `hostId`, limites | 5.6 |
| A15 | SR-IOV n'est pas du chiffrement | 5.7, 9.9 |
| A16 | `delete_on_termination`, instantané ≠ sauvegarde, identification du disque, extension par Cinder | 5.9 |
| A17 | Statuts distincts des services ; Magnum et S3 qualifiés | 5.10, 15.2 |
| A18 | DevStack sur branche stable, mot de passe unique, VM isolée, pas de durée fixe | 6.2 |
| A19 | Nested dépendant du matériel ; Kolla complet (venv, inventaire, prechecks, post-deploy) | 6.3, 6.4 |
| A20 | `clouds.yaml` + `secure.yaml`, Application Credentials, état IaC chiffré | 6.4, 11.2, 12.4 |
| A21 | Floating IP capturée ; clé et groupe SSH limités à un CIDR ; test négatif | 6.6 |
| A22 | Lab, POC et production distingués ; SELinux/AppArmor conservés | 6.1 |
| A23 | Galera : adresse propre à chaque nœud, amorçage contrôlé, vérification du quorum | 6.7, 13.5, annexe B.5 |
| A24 | Files mirroirées supprimées dans RabbitMQ 4.0 ; files quorum | 4.5, 7.7, 14.5, annexe B.1 |
| A25 | Port 35357 historique ; API v3 sur l'endpoint configuré | 5.4, annexe C |
| A26 | Ceph en version figée, sélection explicite des OSD, CRUSH, autoscaler | 10.2, 10.3 |
| A27 | Installation manuelle déplacée en lecture commentée | 6.8, annexe B |
| A28 | VRRP ≠ quorum ; AZ logique ≠ domaine de panne ; Cells v2 détaillé | 5.7, 7.4, 7.7 |
| A29 | Limites de l'IaC ; état, verrou, dérive, tests ; dépendance sur l'interface du routeur | 11.1, 11.2, 8.5 |
| A30 | Ratios et matériel mesurés ; N+1, pinning, NUMA, huge pages, traits, matrice | 7.3, 7.5 |
| A31 | Comptes SQL utiles (services, urgence) ; fédération ; secret LDAP non statique | 12.2, 12.4 |
| A32 | Démarrage sur volume ≠ disponibilité ; HA API, stockage, application distinguées | 7.6, 7.8 |
| A33 | Galera multi-primaire ; écrivain unique = choix ; services à état ; pas de HA automatique des VM | 7.7, 7.8 |
| A34 | TripleO hors parcours nominal ; Heat et Ironic autonomes | 3.4, 8, 8.6, annexe A |
| A35 | Template Heat 3-tiers complet (réseau, contrôles de santé, dépendances, mot de passe utilisé, suppression) | 8.5 |
| A36 | Redfish/IPMI/BMC distingués ; réseau BMC isolé ; secrets protégés ; nettoyage destructif signalé | 8.4 |
| A37 | Script SDK en lecture seule, suppression nominative confirmée | 11.4 |
| A38 | Matrice des hyperviseurs ; `virsh` limité au diagnostic | 7.5, 13.2 |
| A39 | `brctl` historique ; bac à sable OVS isolé ; pas de modification manuelle d'un cloud actif | 9 (avertissement), 9.2, 9.3 |
| A40 | Pas de `rbd resize`/`snap` sur un volume Cinder ; autoscaler ; maintenance cephadm | 10.5, 10.7 |
| A41 | Ordre NB → northd → SB → controllers → OVS ; agent metadata ; Amphora vs OVN | 9.4, 9.8 |
| A42 | Captures limitées et protégées ; `--debug` sensible ; libguestfs sur copie en lecture seule | 6.6, 9.5, 13.2, 13.3 |
| A43 | Drapeaux Ceph non automatisés ; drain complet, tous projets, arrêt au premier échec | 10.7, 13.5 |
| A44 | DIB et Packer complémentaires ; phases DIB ; Windows (VirtIO, Sysprep, licences) ; promotion | 11.5, 11.6 |
| A45 | Ajout/retrait de compute par Kolla ; procédure RHOSP en annexe ; nettoyage destructif encadré | 13.6, annexe A.4 |
| A46 | COA : objectifs, format et prix à vérifier à la source | 16.5 |
| A47 | Cas sectoriels fictifs et signalés ; conformité jamais automatique ; affirmations non sourcées retirées | Conventions, 12.9, 16.3 |

#### E.2 Correspondance avec le sommaire historique

| Partie historique | Nouvelles parties | Ce qui a été conservé et modernisé |
|---|---|---|
| Du mainframe au cloud | 1, 15 | Calcul parallèle à cloud, 6 R + Relocate, Twelve-Factor, Big Data et IA |
| Fondamentaux du cloud | 2, 12 | Modèles, *aaS, tenants, IAM, architecture fonctionnelle ; RBAC et fédération approfondis |
| État de l'art | 3 | Fournisseurs, clouds privés, distributions, Salesforce, OpenShift ; cycle de vie OpenStack |
| Rappel technique | 4, 9, 10 | Virtualisation, conteneurs, OSI, routage, VLAN, overlay, stockage, AMQP, bases |
| Concepts OpenStack | 5, 9, 10, 12 | Tous les services historiques, création de VM de bout en bout, services complémentaires |
| OpenStack par la pratique | 6, 8 | DevStack, Vagrant/Ansible, Horizon, CLI, POC ; Kolla reproductible |
| OpenStack en production | 7, 11 à 14 | Design for Failure, IaC, compute, IAM, chiffrement, HA ; RUN et PRA |
| TripleO | 8, annexe A | Undercloud/Overcloud, Heat, Ironic ; déploiement moderne prioritaire |
| Notions avancées | 7, 9, 10, 11, 13 | SDK, VMware et libvirt, Linux bridge et OVS, Ceph, OVN, DVR, Octavia |
| Administration | 11, 13, 14, 16 | Outils, arrêts et reprises, DIB et cloud-init, images Linux et Windows, ajout/retrait de compute, certification |

### Annexe F — Catalogue des ateliers

| ID | Niveau | Atelier | Où | Critère de réussite |
|---|---|---|---|---|
| LAB-01 | Débutant | Stratégie 7 R | 1.11 | Choix argumenté, dépendances et risques |
| LAB-02 | Débutant | KVM et réseaux Linux | 4.7 | Bridge VLAN fonctionnel, test négatif |
| LAB-03 | Débutant | DevStack | 6.2 | CLI et Horizon, VM créée puis nettoyée |
| LAB-04 | Intermédiaire | Kolla tout-en-un | 6.4 | Prechecks, services et tests de fumée documentés |
| LAB-05 | Intermédiaire | Projets, rôles, quotas | 2.10, 12.10 | Isolation et refus attendus (403, 404) |
| LAB-06 | Intermédiaire | Glance et cloud-init | 5.5, 11.5 | Image vérifiée, metadata et cloud-init validés |
| LAB-07 | Intermédiaire | Nova et Placement | 5.6, 5.11 | Allocation expliquée, anti-affinité vérifiée |
| LAB-08 | Intermédiaire | Neutron et OVN | 9.3 à 9.6 | Flux est-ouest et nord-sud, FIP, ACL, MTU |
| LAB-09 | Intermédiaire | Cinder et Ceph | 10.9 | Persistance, restauration distincte |
| LAB-10 | Intermédiaire | Octavia | 9.8 | Deux membres, contrôle de santé, retrait simulé |
| LAB-11 | Intermédiaire | OpenTofu | 11.8 | Second plan sans changement, politique respectée |
| LAB-12 | Intermédiaire | Ansible et SDK | 11.8 | Idempotence, rapport en lecture seule |
| LAB-13 | Avancé | Golden Images | 11.8 | Démarrage, absence de secrets, provenance |
| LAB-14 | Avancé | Fédération et TLS | 12.10 | Mapping, scopes, MFA, révocation |
| LAB-15 | Avancé | Ceph HA et maintenance | 10.9 | Aucune perte de données de test |
| LAB-16 | Avancé | Kolla multi-nœuds et HA | 7.10, 8.2 | Bascule API, quorum conservé, changement maîtrisé |
| LAB-17 | Avancé | Observabilité et incident | 13.7 à 13.10 | Alerte routée, RCA, correction mesurée |
| LAB-18 | Avancé | Sauvegarde et PRA | 14.7 | Restauration isolée, RTO/RPO mesurés |
| LAB-19 | Avancé | Mise à niveau | 14.7 | Tempest avant/après, aucune régression |
| LAB-20 | Avancé | Migration VMware | 15.5 | Validation métier après conversion |
| LAB-21 | Avancé | Kubernetes sur OpenStack | 15.5 | Nœuds prêts, PVC, Service LoadBalancer |
| LAB-22 | Expert | Libre-service et GitOps | 15.5 | Pipeline approuvé, promotion traçable |
| LAB-23 | Expert | Projet final | 16.1 | Dossier complet et critères atteints |

**Fiche type :**

```text
Identifiant : LAB-XX | Niveau : débutant / intermédiaire / avancé
Objectif et compétence évaluée :
Version / BOM :                     Environnement :
Préconditions :                     Identité autorisée :
Vérifications préalables (lecture seule) :
Étapes et explications :
Résultats attendus et tests négatifs :
Risques, garde-fous, point de non-retour :
Nettoyage ciblé et vérification finale :
Preuves (journaux expurgés, commandes, identifiants, rapport) :
Statut : proposé / exécuté / validé / échec / non applicable
```

### Annexe G — Dépôt de référence et contrôles CI/CD

```text
openstack-lab/
├── README.md
├── versions.lock.yml
├── docs/
│   ├── architecture/        # HLD, LLD, ADR, réseau, flux
│   └── runbooks/            # incidents, maintenance, PRA
├── kolla/
│   ├── inventories/{lab,preprod,prod}/
│   ├── globals.d/
│   └── config/              # surcharges non sensibles
├── ceph/specs/              # disques et OSD explicitement ciblés
├── terraform/
│   ├── modules/{network,compute,storage,identity}/
│   └── environments/{lab,preprod,prod}/
├── ansible/{roles,playbooks}/
├── packer/{linux,windows}/
├── heat/
├── kubernetes/{cluster-api,gitops}/
├── tests/{smoke,tempest,resilience}/
├── ci/
├── reports/                 # résultats expurgés et datés
└── .gitignore               # secrets, états, sorties de debug exclus
```

| Étape | Contrôles et preuves |
|---|---|
| Revue Git | Merge request obligatoire, propriétaires, contrôle des changements sensibles |
| Validation statique | YAML, HCL, `ansible-lint`, `tofu fmt`/`validate`, policy as code |
| Sécurité | Détection de secrets, SBOM, analyses d'images, signatures et empreintes |
| Build | Images VM et OCI versionnées, registre interne, artefacts immuables |
| Plan | Plan IaC, prechecks Kolla, rapport d'impact |
| Approbation | Séparation des rôles, environnement vérifié, sauvegardes, go/no-go |
| Application | Agents isolés, identités limitées, journalisation |
| Qualification | Tempest ciblé, tests applicatifs, réseau, stockage, sécurité, résilience |
| RUN | Supervision, détection de dérive, tickets, métriques, RCA |

### Annexe H — Références

#### Documentation officielle

| Réf. | Source | Usage |
|---|---|---|
| R1 | [OpenStack Releases](https://releases.openstack.org/) et [Hibiscus](https://releases.openstack.org/hibiscus/) | Versions, cycle de vie |
| R2 | [Kolla-Ansible 2026.2](https://docs.openstack.org/kolla-ansible/2026.2/) | Série 23.x |
| R3 | [Matrice de support Kolla-Ansible](https://docs.openstack.org/kolla-ansible/2026.2/user/support-matrix) | OS hôtes |
| R4 | [Quickstart](https://docs.openstack.org/kolla-ansible/2026.2/user/quickstart) et [Operating Kolla](https://docs.openstack.org/kolla-ansible/2026.2/user/operating-kolla.html) | Installation, exploitation, mises à niveau |
| R5 | [Notes os-vif 2026.2](https://docs.openstack.org/releasenotes/os-vif/2026.2.html), [notes Kolla-Ansible 2026.2](https://docs.openstack.org/releasenotes/kolla-ansible/2026.2.html) | Retrait LinuxBridge, évolutions |
| R6 | [Ceph Releases](https://docs.ceph.com/en/latest/releases/) | Versions et fins de vie |
| R7 | [Notes Kolla 2026.2](https://docs.openstack.org/releasenotes/kolla/2026.2.html) | Versions intégrées (RabbitMQ) |
| R8 | [Notes Magnum 2026.2](https://docs.openstack.org/releasenotes/magnum/2026.2.html) | Retrait du driver Heat |
| R9 | [Matrice de support Nova](https://docs.openstack.org/nova/2026.2/user/support-matrix.html), [architecture Nova](https://docs.openstack.org/nova/2026.2/admin/architecture.html) | Hyperviseurs, composants |
| R10 | [RabbitMQ — fonctions retirées](https://www.rabbitmq.com/release-information/deprecated-features-list), [files quorum](https://www.rabbitmq.com/docs/4.2/quorum-queues) | Files mirroirées, Raft |
| R11 | [Référence de configuration Kolla](https://docs.openstack.org/kolla-ansible/2026.2/reference/) | Ceph externe, réseau, services |
| R12 | [Fédération Keystone 2026.2](https://docs.openstack.org/keystone/2026.2/admin/federation/configure_federation.html) | OIDC/SAML, mapping |
| R13 | [Red Hat RHOSO 18.0](https://docs.redhat.com/en/documentation/red_hat_openstack_services_on_openshift/18.0) | Adoption depuis RHOSP 17.1 |
| R14 | [Cycle de vie Canonical OpenStack](https://canonical.com/openstack/docs/latest/reference/release-cycle-and-supported-versions/) | Sunbeam |
| R15 | [Architecture de production Kolla](https://docs.openstack.org/kolla-ansible/2026.2/admin/production-architecture-guide.html) | Inventaire, HA, quorum |
| R16 | [Certified OpenStack Administrator](https://www.openstack.org/coa/) | Certification |
| R17 | [Notes Placement](https://docs.openstack.org/releasenotes/placement/), [ports avec demandes de ressources](https://docs.openstack.org/nova/2026.2/admin/ports-with-resource-requests.html) | Allocation, planification |

Compléments : [Neutron](https://docs.openstack.org/neutron/2026.2/), [Cinder](https://docs.openstack.org/cinder/2026.2/), [Glance](https://docs.openstack.org/glance/2026.2/), [Heat](https://docs.openstack.org/heat/2026.2/), [Ironic](https://docs.openstack.org/ironic/2026.2/), [Octavia](https://docs.openstack.org/octavia/2026.2/), [DevStack](https://docs.openstack.org/devstack/2026.2/), [Tempest](https://docs.openstack.org/tempest/latest/), [Ceph et OpenStack](https://docs.ceph.com/en/latest/rbd/rbd-openstack/), [CAPO](https://cluster-api-openstack.sigs.k8s.io/), [cloud-provider-openstack](https://github.com/kubernetes/cloud-provider-openstack), [gouvernance OpenStack](https://governance.openstack.org/tc/).

#### Lectures complémentaires (francophones)

- Stéphane Robert — [Modèles de déploiement cloud](https://www.stephane-robert.info/docs/cloud/fondamentaux/modeles-deploiement/)
- Stéphane Robert — [Définition du cloud et ses cinq caractéristiques](https://www.stephane-robert.info/docs/cloud/fondamentaux/definition-promesses/), [Sécurité cloud](https://www.stephane-robert.info/docs/cloud/securite/) et [surveillance](https://blog.stephane-robert.info/docs/cloud/securite/surveillance/)
- Stéphane Robert — [Stockage](https://blog.stephane-robert.info/docs/cloud/stockage/), [IOPS](https://blog.stephane-robert.info/docs/cloud/stockage/iops/), [scalabilité](https://blog.stephane-robert.info/docs/cloud/scalabilite/), [cloud-init](https://blog.stephane-robert.info/docs/cloud/cloud-init/), [serverless](https://blog.stephane-robert.info/docs/cloud/serverless/)
- Stéphane Robert — outils [s3cmd](https://blog.stephane-robert.info/docs/cloud/outils/s3cmd/), [restic](https://blog.stephane-robert.info/docs/cloud/outils/restic/), [rclone](https://blog.stephane-robert.info/docs/cloud/outils/rclone/)
- [Cas d'usage OpenStack](https://www.openstack.org/use-cases/) (témoignages publiés par la fondation)

Les références juridiques (RGPD, HDS, SecNumCloud, DORA, NIS2), le cadre NIST et les données de marché citées doivent être revérifiées à la date de publication.

### Annexe I — Historique et limites

| Version | Date | Contenu |
|---|---|---|
| 1.0 | Avril 2026 | Première documentation en 10 parties |
| 2.0 | Décembre 2026 | Refonte pédagogique : niveaux, analogies, modèles de déploiement |
| **3.0** | **8 décembre 2026** | Application de l'audit V2 : 16 parties, 47 écarts corrigés, OpenStack 2026.2, Kolla-Ansible, OVN, Ceph Tentacle/Umbrella, RabbitMQ 4.x, IaC, DevSecOps, SRE, PRA, migration, Platform Engineering |

**Limites connues de cette version :**

- Les commandes et configurations ont été rédigées d'après la documentation ; **aucune n'a été exécutée** pour cette version. Les ateliers sont au statut *proposé*.
- Les noms de variables Kolla-Ansible, de conteneurs et de métriques d'exporteurs varient selon les versions : vérifiez-les dans la référence de la release figée.
- Les données réglementaires et la liste des offres qualifiées évoluent ; vérifiez-les à la source.
- Les cas sectoriels sont fictifs.

**Prochaines étapes pour atteindre la *Definition of Done* de l'audit :** exécuter les ateliers sur un lab Kolla 2026.2, joindre les rapports datés, figer la BOM (tags, empreintes), compiler le site Astro Starlight et contrôler liens et ancres, puis faire relire techniquement les parties 7 à 14.

---

## Conclusion

OpenStack n'est ni un produit qu'on installe une fois, ni une collection de commandes. C'est une **plateforme** qui se **conçoit** (domaines de panne, capacité, sécurité), se **construit** de façon reproductible, s'**industrialise**, se **sécurise**, s'**exploite** avec des mesures et des preuves, puis se **transforme** en service pour les équipes.

**Dix repères pour la suite :**

1. Le libre-service par API distingue un cloud d'un datacenter virtualisé.
2. Aucun texte n'impose un modèle de cloud : on part des contraintes.
3. Placement propose, le Scheduler choisit ; tout est asynchrone et traçable.
4. Kolla-Ansible, versions figées, BOM et Git : la reproductibilité avant tout.
5. OVN, Geneve et une MTU cohérente de bout en bout.
6. Ceph se dimensionne pour survivre à un domaine de panne, et les volumes se gèrent par Cinder.
7. Quorum à trois, files quorum, Galera multi-primaire ; la HA des VM se conçoit dans l'application.
8. Identités fédérées, droits minimaux, Application Credentials, clés séparées des données.
9. Une sauvegarde n'existe que si sa restauration a été testée ; un PRA, que s'il a été exercé.
10. Lecture seule d'abord, une action à la fois, des preuves toujours.

*Fin du guide — OpenStack : architecture, déploiement et exploitation d'un cloud privé — version 3.0, 8 décembre 2026.*
