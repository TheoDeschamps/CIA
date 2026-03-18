# CIA — Cloud Infrastructure Architects (personal lab)

> Infrastructure hybride sécurisée, déployée et reconstruite intégralement par IaC.  
> Approche personnelle en environnement émulé (Proxmox VE en nested VM).

## Contexte

Projet académique EPITECH — déploiement d'une infrastructure hybride multi-site 
avec sécurisation réseau, VPN inter-sites, supervision centralisée et automatisation 
complète de la reconstruction par IaC.

Cette version est mon lab personnel : l'infrastructure tourne sur Proxmox VE 9.1 
émulé (nested VM) sur une machine i9-14900KF / 64 GB RAM, là où le groupe utilise 
un serveur physique dédié. L'objectif est d'atteindre le même résultat dans un 
environnement contraint, puis d'explorer une interconnexion hybride entre les deux.

## Stack

| Couche | Outils |
|---|---|
| Hyperviseur | Proxmox VE 9.1 (nested) |
| Firewall / VPN | pfSense · OpenVPN · kill switch |
| IaC | Terraform · Ansible |
| Réseau / IPAM | NetBox |
| Supervision | Elasticsearch · Grafana |
| OS invités | Ubuntu 22.04 cloud-init |

## Architecture cible

Infrastructure hybride 2 sites reliés par tunnel OpenVPN :
- **Site A** — Proxmox local émulé (ce repo)
- **Site B** — Serveur physique du groupe (interconnexion prévue)

Chaque site dispose de son propre pfSense (firewall + routage), d'un bastion SSH, 
et d'un inventaire NetBox/IPAM. La supervision est centralisée via Elasticsearch.

## Objectif IaC

> `terraform destroy` → `terraform apply` → `ansible-playbook site.yml`  
> L'infra complète doit se reconstruire from scratch, sans intervention manuelle.

## État d'avancement

- [x] Proxmox VE installé et configuré (nested VM)
- [ ] Provider Terraform Proxmox — module `vm/`
- [ ] Déploiement pfSense Site A
- [ ] Tunnel OpenVPN inter-sites
- [ ] Kill switch pfSense
- [ ] Bastion SSH
- [ ] NetBox / IPAM
- [ ] Elasticsearch — supervision centralisée
- [ ] Ansible — playbooks de reconstruction

## Structure du repo
```
.
├── terraform/
│   ├── modules/vm/       # module générique VM (CPU, RAM, disk, cloud-init, NICs)
│   └── main.tf
├── ansible/
│   └── site.yml
├── docs/
│   └── architecture.md   # diagramme d'infrastructure
└── README.md
```

## Pourquoi nested Proxmox ?

Contrainte intéressante : répliquer une infrastructure de production dans un 
environnement sans accès à du bare metal. Ça force une rigueur sur le 
provisioning (cloud-init, Terraform) et permet de tester la portabilité de l'IaC 
avant déploiement sur le serveur physique du groupe.
