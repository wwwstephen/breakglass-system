# Breakglass System: GKE Fleet + PAM + Google Groups

The "slick trick" large platforms use in Google Cloud environments is to separate access control into three layers and make only one of them dynamic. This lets them manage hundreds of Google Kubernetes Engine clusters with almost zero per-cluster RBAC changes.

The trick combines:

- Google Cloud Privileged Access Manager (PAM)
- Google Groups
- Google Kubernetes Engine Fleet

...with one RBAC binding template applied everywhere.

## Core Idea

Instead of granting users access directly, you grant access to a Google Group. PAM then temporarily adds the user to that group. Clusters never change — only group membership changes.

## Architecture Overview

```
Engineer
   │
   ▼
Privileged Access Manager (request + approval)
   │
   │ temporary membership
   ▼
Google Group: gke-breakglass-admins@company.com
   │
   ▼
Fleet RBAC binding (applied once, centrally)
   │
   ▼
All GKE clusters (hub + spokes)
```

**Key insight:** Clusters trust a group, not individuals.

## Step 1 — Create the Breakglass Group

Create a group in Google Workspace:

```
gke-breakglass-admins@company.com
```

No one is normally a member. Membership is granted only during an incident.

## Step 2 — Create a Custom Emergency Role

Before binding anything, create a scoped `ClusterRole`. Avoid using `cluster-admin` — it's too broad for breakglass use.

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: emergency-admin
rules:
- apiGroups: ["apps"]
  resources: ["deployments", "statefulsets", "daemonsets"]
  verbs: ["get", "list", "watch", "update", "patch"]
- apiGroups: [""]
  resources: ["pods", "services", "configmaps", "events"]
  verbs: ["get", "list", "watch", "update", "patch", "delete"]
```

**Excluded intentionally:**

- `rbac.authorization.k8s.io` — prevents privilege escalation
- `customresourcedefinitions` — prevents schema changes
- Admission controllers — prevents security policy tampering

## Step 3 — Bind That Group Once via Fleet RBAC

Using Fleet RBAC, apply a `ClusterRoleBinding` across all clusters. This is applied once, centrally.

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: breakglass-admin
subjects:
- kind: Group
  name: gke-breakglass-admins@company.com
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: emergency-admin
  apiGroup: rbac.authorization.k8s.io
```

This binding propagates to every cluster in the Fleet automatically. All clusters now trust the group.

## Step 4 — PAM Controls Group Membership

Configure Google Cloud Privileged Access Manager to grant temporary group membership.

Flow:

```
User requests breakglass
      ↓
Manager approves in PAM
      ↓
PAM adds user to gke-breakglass-admins@company.com
      ↓
Membership auto-expires (TTL: 30 minutes)
```

## Step 5 — Access Works Immediately Everywhere

Once the user is in the group, they run:

```bash
gcloud container clusters get-credentials CLUSTER_NAME --region REGION
```

They instantly gain access to every cluster in the Fleet — because every cluster already trusts the group. No per-cluster RBAC changes required.

## Why This Scales

Without this pattern:

```
100 clusters × 5 roles × 3 environments = 1,500 RBAC bindings
```

With the Fleet + Groups pattern:

```
1 RBAC template + 1 group + dynamic membership
```

Massive reduction in operational complexity — and zero cluster-level changes during an incident.

## Real Incident Flow

1. Production incident occurs
2. Engineer requests breakglass in PAM
3. Manager approves
4. PAM adds engineer to group
5. Engineer gets credentials and accesses all clusters
6. Incident resolved
7. Membership auto-expires; access revoked

All events are logged in Cloud Audit Logs for compliance.
