# Infrastructure AWS avec Terraform et GitLab CI/CD

## Description

Ce projet permet de déployer une infrastructure Cloud AWS en utilisant **Terraform**, avec une intégration continue automatisée via **GitLab CI/CD**.

L'infrastructure provisionnée comprend :
- Un **VPC** configuré selon les bonnes pratiques
- Des **sous-réseaux publics et privés**
- Des instances **EC2**
- Un bucket **S3**
- Des workflows automatisés avec **GitLab CI/CD**

---

## Prérequis

- Un compte AWS avec les permissions nécessaires
- Une paire de clés d'accès AWS (`AWS_ACCESS_KEY_ID` et `AWS_SECRET_ACCESS_KEY`)
- Terraform ≥ 1.6.4
- GitLab avec un **Runner** configuré

---
