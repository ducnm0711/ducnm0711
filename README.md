# Hi, I'm Duc Nguyen (Duke)

**Principal Platform Engineer** based in Hanoi, Vietnam.  
I've spent 11+ years building reliable infrastructure, databases, and cloud-native platforms. Outside of work, my homelab is where I test ideas, break things, and learn from first principles.

[GitHub](https://github.com/ducnm0711)

## Who I am

I focus on Kubernetes, platform reliability, and self-hosted systems—mostly guided by the KISS principle. Whether it's a production banking platform or a home media server, I prefer simple, resilient designs over unnecessary complexity.

I document my homelab in public to share what works (and what breaks) and connect with others in the self-hosting and SRE communities.

## What I explore

- **Kubernetes & GitOps**: Amazon EKS, OpenShift, k3d, ArgoCD, Helm, Helmfile, and Kyverno.
- **Observability**: Grafana LGTM stack and OpenTelemetry.
- **Data platforms**: PostgreSQL (`PerconaPGCluster`), Apache Cassandra (`k8ssandra`), Kafka, and Redis.
- **Security & Secrets**: OpenBao, HashiCorp Vault, SOPS, age, Authelia SSO, and Istio mTLS.
- **Self-hosting & Networking**: TrueNAS SCALE, OpenWrt, Raspberry Pi, Tailscale, Traefik, and Pi-hole.

## Selected work

| Project | What it shows |
| :--- | :--- |
| [homelab](https://github.com/ducnm0711/homelab) | Multi-node home infrastructure running TrueNAS SCALE, OpenWrt, Raspberry Pi, Tailscale, Traefik, Authelia, and local k3d labs. |

## Tools I use

`Kubernetes` `Terraform` `Docker` `Grafana` `PostgreSQL` `Cassandra` `Tailscale` `Go` `Python` `Bash`

## Homelab

My homelab is a 24/7, low-maintenance setup built for real daily use and local experimentation:

- **Storage & Compute**: TrueNAS SCALE with ZFS pools running containerized services and a Jellyfin/`*arr` media stack.
- **Edge & DNS**: OpenWrt gateway router and a Raspberry Pi running Pi-hole and `dnscrypt-proxy`.
- **Access & Routing**: Zero-trust remote access via Tailscale, reverse proxying with Traefik, and SSO/2FA via Authelia.
- **Local Labs**: Ephemeral k3d clusters managed with Helmfile, SOPS, and age for testing operators and observability pipelines.

## Connect

Always happy to chat about homelabs, Kubernetes, self-hosting, or specialty coffee. Open an issue or reach out on GitHub.

- GitHub: [@ducnm0711](https://github.com/ducnm0711)
