# kustomize-argocd-demo

Repo demo per deployare un'applicazione su Kubernetes con **Kustomize** e **Argo CD**.

## Struttura

```
kustomize-argocd-demo/
├── base/
│   ├── deployment.yaml
│   └── kustomization.yaml
└── overlays/
    ├── dev/
    │   └── kustomization.yaml
    └── prod/
        └── kustomization.yaml
```

- **base/**: manifest comuni a tutti gli ambienti (Deployment `web`, immagine `nginx`).
- **overlays/**: ogni cartella prende la base e applica solo le differenze.
  - `dev`: prefisso `dev-` sul nome.
  - `prod`: prefisso `prod-`, 3 repliche, tag immagine `1.27`.

## Vedere il risultato in locale

```bash
kubectl kustomize overlays/dev
kubectl kustomize overlays/prod
```

Il comando stampa il YAML finale senza applicarlo al cluster.

## Deploy con Argo CD (UI)

1. **+ New App**
2. **General**: nome app (es. `web-dev`), Project `default`, Sync Policy `Manual`, spunta **Auto-Create Namespace**.
3. **Source**: Repository URL del repo, Revision `HEAD`, Path `overlays/dev`.
4. **Destination**: Cluster URL `https://kubernetes.default.svc`, Namespace (es. `dev`).
5. **Create**, poi **Sync** → **Synchronize**.

## Modificare un ambiente

1. Modifica il `kustomization.yaml` dell'overlay (o la base, se la modifica vale per tutti).
2. `git commit` + `git push`.
3. In Argo CD: **Refresh**, poi **Sync**.

