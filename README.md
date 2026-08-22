# Kubernetes Laboratory

Laboratório prático de Kubernetes utilizando kind e Docker.

## Ambiente

- Ubuntu 26.04 LTS
- Docker 29.7.2
- kubectl 1.36.4
- kind 0.32.0

## Cluster

O laboratório utiliza um cluster Kubernetes multi-node:

- 1 control-plane
- 2 workers

Os nós Kubernetes são executados como containers Docker através do kind.

## Estrutura

```text
.
├── .gitignore
├── kind-config.yaml
└── README.md
```
