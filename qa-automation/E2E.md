# Per-student Showroom E2E

The entry point is **`/stream/qa/e2e` on the selected student's Showroom URL**.

```text
https://showroom-showroom-<guid>.apps.<cluster-domain>/stream/qa/e2e
```

The playbook is a self-contained Ansible journey that loads the student's
published provision fields from the Showroom user-data mount and validates the
key automated steps across Modules 3 and 4.  No Python journey runner, Dev
Spaces workspace, AAP job execution or destructive board operation is performed.

## What it checks

The playbook follows the learner journey described in the Showroom modules and
asserts each prerequisite that must hold before a student can begin.

### M3 — Play the Game

| Check | Detail |
| --- | --- |
| CTFd student login | Nonce extraction, POST, redirect to non-login URL |
| CTFd challenge count | At least 25 challenges loaded (matches `aia_event_challenge_count`) |
| CTFd categories | All six categories present: Warm Up, Let's get started, At the Beach, Treasure Hunt, Side Quest, Trivia |
| Warm Up content | "Write your name in the sand" challenge exists |
| Gitea student identity | Authenticated username matches `instructor-<guid>` |
| ansible-survival-kit main | `hello-world.yml`, `message-in-a-bottle.txt`, `.devfile.yaml` present |
| ansible-survival-kit treasurehunt | `hello-world.yml`, `secret-word.yml`, `apache/apache_role_install.yml` present |
| AAP organization | Instructor organization `instructor-<guid>` exists |
| AAP inventory | `Island Adventure` inventory in instructor organization |
| AAP rhel host | Host `rhel` present in inventory |
| AAP Machine credential | `Managed Node SSH` credential in instructor organization |
| Bastion SSH | EC2 SSH port open and reachable |
| Managed node web | Treasure route responds (HTTP 200/302/403/503) if `managed_node_web_url` is set |

### M4 — Explore the Environment

| Check | Detail |
| --- | --- |
| CTFd admin login | Admin session authenticated; `/api/v1/users/me` returns JSON with admin username |
| CTFd flag validation | Every loaded challenge has at least one nonempty, non-placeholder flag |
| OCP console | Console URL responds (200/302/403) |
| Dev Spaces | Dev Spaces route responds (200/302/403) |
| Keycloak OIDC | Realm discovery endpoint returns JSON with matching issuer |
| aia-instructor toolkit files | `deploy.yml`, `update-challenges.yml`, `generate-handouts.yml`, `ISLAND_ACCESS.md`, `tasks/discover.yml`, `tasks/content.yml`, `roles/ctfd/vars/challenges.yml`, `roles/ctfd/vars/flags.yml`, `.devfile.yaml` all present on the `main` branch |
| ISLAND_ACCESS.md | Decoded content contains this student's CTFd URL and Gitea survival-kit link |
| challenges.yml | Parseable YAML with at least 25 challenge definitions; `Ansible Docs` in Warm Up category |
| flags.yml | File is Ansible Vault encrypted (`$ANSIBLE_VAULT` header) |

### Showroom

| Check | Detail |
| --- | --- |
| Stream endpoint | `/stream/qa/e2e` itself responds (200/206) |

## What remains manual

The following require human action and are not automated:

- Dev Spaces workspace creation (two persistent workspaces, separate storage)
- Browser SSO login and consent flow
- CTFd game play, challenge submissions and scoring
- AAP project creation and job execution (Hello World, Secret Message, Apache)
- Personal board reset (`deploy.yml`) and content update (`update-challenges.yml`)
- Handout generation (`generate-handouts.yml`) and distribution
- Facilitation, timing, debrief and pipeline-to-leads discussion (Module 6)
- Advanced verifier challenges (`verifier_url: not.available.com` is not a live service)

## Input variables

The playbook loads student vars automatically from the Showroom mount at
`/user_data/user_data.yml`.  For local runs, place the student's published
provision fields in `.user_info.json` at the repository root (auto-detected
when `guid` is not already set), or pass them explicitly:

```bash
ansible-playbook qa-automation/e2e.yml -e @/private/student.yml
```

The fields consumed are the flat `agnosticd_user_info` output:

```
guid, apps_domain (or openshift_cluster_ingress_domain),
aap_url, aap_username, aap_password,
gitea_url, gitea_username, gitea_password,
ctfd_url, ctfd_admin_username, ctfd_admin_password,
ctfd_student_username, ctfd_student_password,
devspaces_url, keycloak_url, keycloak_realm,
openshift_console_url (or ocp_console_url),
bastion_public_hostname, bastion_ssh_port,
managed_node_web_url (optional),
aia_event_challenge_count (default 25),
aia_post_provision_status
```

By default TLS verification is disabled (`aia_validate_certs: false`) because
the Showroom runner operates inside the cluster.  Set `aia_validate_certs: true`
for external runs against a trusted CA.

## CTFd session notes

CTFd uses a hashed cookie name (derived from `SECRET_KEY`) rather than the
Flask default `session`.  Flask also rotates the session ID on login to prevent
session fixation.  The playbook handles both by:

1. Sending all GET-login cookies in the POST body
2. Extracting the new authenticated session from the POST response `Set-Cookie`

This is handled transparently; no manual cookie management is required.

## Reading the stream

```bash
curl -N 'https://showroom-showroom-<guid>.apps.<domain>/stream/qa/e2e'
```

A passing run ends with `ok=62  failed=0` and the line:

```
✓ Completed successfully!
```

A failure prints the failing assertion and the first 300 characters of the
unexpected response body to aid diagnosis.
