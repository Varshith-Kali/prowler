# Minimal Installation Example

This example demonstrates a minimal installation of Prowler in a Kubernetes cluster.

## Installation

To install Prowler using this example:

1. Generate unique secrets for your installation and create the required Secret. `secrets.yaml` in this directory is only a template: every value in it is a placeholder, and applying it as-is will not give you a working (or safe) installation.

```bash
# Generate the token signing keypair
openssl genrsa -out private.pem 2048
openssl rsa -in private.pem -pubout -out public.pem

# Copy the template outside version control, replace every placeholder
# with the values generated above and the output of these commands,
# then apply it:
#   openssl rand -base64 32   (DJANGO_SECRETS_ENCRYPTION_KEY)
#   openssl rand -base64 32   (AUTH_SECRET)
# Choose a strong, unique Neo4j password for NEO4J_PASSWORD and NEO4J_AUTH.
cp secrets.yaml /path/outside/version/control/prowler-secrets.yaml
# edit /path/outside/version/control/prowler-secrets.yaml
kubectl apply -f /path/outside/version/control/prowler-secrets.yaml
```

Never reuse secret values from any example, documentation, or previous installation, and never commit a filled-in copy of the template. In particular, `DJANGO_TOKEN_SIGNING_KEY` signs authentication tokens: anyone who can read it can forge tokens for your installation.

1. Install the chart using the base values file:
```bash
# Basic installation
helm install prowler prowler/prowler-app -f values.yaml
```

## Rotating secrets from an earlier example

Earlier revisions of this example shipped literal secret values. If your installation was created from one of those revisions and you did not replace every value, treat all of them as public and rotate them:

- Generate a new token signing keypair and update `DJANGO_TOKEN_SIGNING_KEY` and `DJANGO_TOKEN_VERIFYING_KEY`. Existing tokens stop verifying, so users must sign in again.
- Generate a new `AUTH_SECRET`. Existing UI sessions are invalidated.
- Change the Neo4j password in both `NEO4J_PASSWORD` and `NEO4J_AUTH`, following the Neo4j chart procedure for changing the password of an existing database.
- `DJANGO_SECRETS_ENCRYPTION_KEY` encrypts stored provider credentials, so replacing it makes previously stored credentials undecryptable. Plan to re-enter provider credentials after rotating it, or re-encrypt them with the new key before switching.

Restart the API, worker, and UI pods after updating the Secret so every component picks up the new values.

## Configuration

The example contains the following configuration files:

### `secrets.yaml`
Template for all required secrets for the Prowler installation. **Must be created before installing the Helm chart**. Replace every placeholder value with a unique, securely generated value before applying, as described above.

### `values.yaml`
```yaml
ui:
  # Note: You should set either `authUrl` if you use prowler behind a proxy or enable `ingress`.

  # Example with authUrl:
  # authUrl: example.prowler.com

  # Example with ingress:
  ingress:
    enabled: true
    hosts:
      - host: example.prowler.com
        paths:
          - path: /
            pathType: ImplementationSpecific
```

Make sure to adjust the hostname in the values file to match your environment before installing.
