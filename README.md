# 🚀 TP Ansible – Déploiement Apache & Jenkins sur AWS

Ce projet a pour objectif d’automatiser le déploiement de **Apache** et **Jenkins** sur des instances **EC2 AWS** en utilisant **Ansible**, des rôles structurés et un inventaire dynamique.

---

## 📁 Structure du projet

```
tp-ansible-jenkins-hanine/
│
├── host_vars/
│   ├── 34.242.144.179.yml
│   └── 54.247.140.80.yml
│
├── roles/
│   ├── apache/
│   │   ├── tasks/main.yml
│   │   └── templates/index.html.j2
│   │
│   └── jenkins/
│       └── tasks/main.yml
│
├── aws_ec2.yml
├── site.yml
├── jenkins.yml
├── .gitignore
└── README.md
```

---

## 🧩 Description des rôles

### 🔵 Rôle Apache
- Installe Apache (`httpd` ou `apache2` selon OS)
- Démarre et active le service
- Déploie une page HTML personnalisée via un template Jinja2

### 🟠 Rôle Jenkins
- Installe Java (prérequis Jenkins)
- Ajoute le dépôt officiel Jenkins
- Installe Jenkins
- Active et démarre le service

---

## 🌍 Inventaire AWS (Dynamic Inventory)

Le fichier `aws_ec2.yml` permet d’utiliser l’inventaire dynamique AWS :

- Récupération automatique des instances EC2
- Groupement par tags
- Connexion via SSH + clé privée

---

## ▶️ Exécution du playbook principal

Pour déployer Apache + Jenkins :

```
ansible-playbook -i aws_ec2.yml site.yml
```

Pour déployer uniquement Jenkins :

```
ansible-playbook -i aws_ec2.yml jenkins.yml
```

---

## 🧪 Variables par hôte

Chaque serveur EC2 possède son fichier dans `host_vars/` :

Exemple :

```yaml
message: "Hello World 1"
```

Ces variables sont utilisées dans les templates ou les rôles.

---

## 📸 Résultat attendu

- Apache accessible via l’IP publique EC2  
- Jenkins accessible sur le port **8080**  
- Page HTML personnalisée affichant le message défini dans `host_vars`

---

## 🛠️ Technologies utilisées

- **Ansible**
- **AWS EC2**
- **Jinja2**
- **YAML**
- **Jenkins**
- **Apache**

---

## 👩‍💻 Auteur

**Hanine Makhloufi**  
Projet réalisé dans le cadre du TP DevOps (Ansible + Jenkins)

