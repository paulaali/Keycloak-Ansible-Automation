# Keycloak Ansible Automation

![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white)
![Keycloak](https://img.shields.io/badge/Keycloak-4D4D4D?style=for-the-badge&logo=keycloak&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![YAML](https://img.shields.io/badge/YAML-CB171E?style=for-the-badge&logo=yaml&logoColor=white)

> Automated provisioning and management of a Keycloak IAM instance using Ansible, including realms and clients.

---

## Prerequisites

- Ansible >= 2.14
- Docker (to run Keycloak locally)

---

## Project Structure

```
keycloak-ansible/
├── inventory/
│   └── hosts.ini             # Target server
├── roles/
│   └── keycloak/
│       ├── tasks/
│       │   ├── main.yml      # Entry point
│       │   ├── realm.yml     # Creates realm
│       │   └── client.yml    # Creates client
│       └── defaults/
│           └── main.yml      # Default variables
├── playbooks/
│   └── site.yml              # Master playbook
├── secrets.yml               # Admin credentials (encrypt this!)
├── vars.yml                  # Your configuration
└── README.md
```

---

## Start Keycloak with Docker

```bash
docker run -d \
  --name keycloak \
  -p 8080:8080 \
  -e KEYCLOAK_ADMIN=admin \
  -e KEYCLOAK_ADMIN_PASSWORD=admin \
  quay.io/keycloak/keycloak:latest \
  start-dev
```

Keycloak will be available at: `http://localhost:8080`

---

## Configure Your Variables

Edit `vars.yml` with your realm and client details:

```yaml
keycloak_url: "http://localhost:8080"
realm_name: "myrealm"
client_id: "myclient"
```

Edit `secrets.yml` with your Keycloak admin credentials:

```yaml
keycloak_admin_user: "SuperAdmin"
keycloak_admin_password: "your_password"
```

---

## Encrypt Secrets

Never commit plain text credentials. Always encrypt before pushing:

```bash
ansible-vault encrypt secrets.yml
```

---

## Run the Playbook

```bash
ansible-playbook playbooks/site.yml -i inventory/hosts.ini
```

## Run with Encrypted Secrets

```bash
ansible-playbook playbooks/site.yml -i inventory/hosts.ini --ask-vault-pass
```

## Run in Check Mode (Dry Run)

```bash
ansible-playbook playbooks/site.yml -i inventory/hosts.ini --check
```

---

## Expected Output

```
TASK [keycloak : Get Keycloak access token]  ok
TASK [keycloak : Create or update realm]     ok
TASK [keycloak : Create or update client]    changed
PLAY RECAP: ok=6  changed=1  failed=0
```

---

> **Tip:** Run the playbook a second time to verify idempotency — it should show `changed=0` with no errors.
