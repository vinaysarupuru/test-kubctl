This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

### GitHub Codespaces (Node.js setup)

This repository includes a ready-to-use Codespaces setup at `.devcontainer/devcontainer.json` using Node.js 22.

1. Open the repository in a GitHub Codespace.
2. Wait for `postCreateCommand` to install dependencies (`npm install`).
3. Start the app:

```bash
npm run dev
```

### Local Node.js setup (outside Codespaces)

This project uses Node.js 22.

```bash
nvm use
npm install
npm run dev
```

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Docker setup

Build the image:

```bash
docker build -t test-kubctl:local .
```

Run the container:

```bash
docker run --rm -p 3000:3000 test-kubctl:local
```

Then open http://localhost:3000.

## Kubernetes setup

Apply manifests:

```bash
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
kubectl apply -f k8s/ingress.yaml
```

Check rollout:

```bash
kubectl -n test-kubctl rollout status deployment/test-kubctl
```

> Update `k8s/deployment.yaml` image and `k8s/ingress.yaml` host for your environment before production use.

## Cloud deployment setup (GitHub Actions)

This repo includes `.github/workflows/deploy-k8s.yml` to:
- Build and push the Docker image to GHCR
- Apply Kubernetes manifests
- Roll out the new image using the commit SHA tag

Required repository secret:
- `KUBE_CONFIG`: full kubeconfig content for your cluster

Workflow triggers:
- Push to `main`
- Manual trigger (`workflow_dispatch`)

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
