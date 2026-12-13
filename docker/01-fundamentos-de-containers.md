# Fundamentos de Containers

## Ideia principal

Containers são ambientes isolados que executam aplicações como processos no sistema operacional hospedeiro. Eles são criados a partir de imagens, que carregam o software, suas dependências e as configurações necessárias para rodar.

```mermaid
flowchart LR
    I[Imagem] --> C[Container]
    C --> P[Processo isolado]
    P --> K[Kernel do host]
```

> Container não é uma máquina virtual completa. Ele parece um ambiente próprio, mas roda como processo isolado usando o kernel da máquina hospedeira.

## Virtualização vs conteinerização

| Ponto | Máquina virtual | Container |
| --- | --- | --- |
| Isolamento | Feito pelo hypervisor | Feito principalmente por namespaces e cgroups |
| Sistema operacional | Cada VM costuma ter um SO completo | Compartilha o kernel do host |
| Consumo de recursos | Maior | Menor |
| Inicialização | Mais pesada | Mais rápida |
| Uso comum | Rodar sistemas operacionais completos | Rodar aplicações e serviços isolados |

## Virtual Machine

Em uma máquina virtual existe uma camada de isolamento chamada hypervisor. Ela administra e isola as VMs, distribuindo recursos como CPU, memória, armazenamento e dispositivos.

<img src="./images-example/vm-example.jpg" alt="Camadas de uma máquina virtual" width="720">

Existem dois tipos de hypervisor:

| Tipo | Onde roda | Fluxo | Exemplos |
| --- | --- | --- | --- |
| Tipo 1 (bare metal) | Direto sobre o hardware, sem sistema operacional por baixo | `Hardware -> Hypervisor -> Máquinas virtuais` | VMware ESXi, Microsoft Hyper-V, Xen, KVM |
| Tipo 2 (hospedado) | Como um programa dentro de um sistema operacional comum | `Hardware -> Sistema Operacional -> Hypervisor -> Máquinas virtuais` | VirtualBox, VMware Workstation, Parallels |

Servidores de nuvem e data centers usam hypervisors do Tipo 1. O Tipo 2 é mais comum em computadores pessoais, para estudo e testes.

O hypervisor isola as máquinas virtuais entre si e controla o acesso delas aos recursos físicos da máquina hospedeira.

## Docker e conteinerização

No Docker, o container é executado como um conjunto de processos isolados pelo container runtime. Ele não carrega um sistema operacional completo separado, mas compartilha o kernel do sistema operacional hospedeiro.

<img src="./images-example/docker_images_containers_example.png" alt="Camadas de containers Docker" width="720">

Fluxo simplificado:

```text
Kernel compartilhado -> Container 1 | Container 2 | Container 3
```

Existe uma camada de execução e gerenciamento formada pelo Docker Engine e pelo container runtime.

## Namespaces

Namespaces isolam a visão que cada container tem de determinados recursos do sistema.

| Namespace | O que isola |
| --- | --- |
| PID | Processos em execução dentro do container |
| NET | Interfaces de rede, endereços IP e rotas |
| IPC | Comunicação entre processos, filas de mensagens e memória compartilhada |
| MNT | Pontos de montagem e árvore de arquivos |
| UTS | Hostname e identificação do sistema |
| USER | Usuários e grupos: o `root` dentro do container pode ser mapeado para um usuário sem privilégios no host |

## Cgroups

Cgroups, ou grupos de controle, permitem limitar e gerenciar recursos usados por processos. Eles ajudam a controlar quanto um container pode consumir de CPU, memória e outros recursos.

Enquanto os namespaces controlam **o que** o container enxerga, os cgroups controlam **quanto** ele pode usar.

```mermaid
flowchart TB
    subgraph HOST["Máquina hospedeira"]
        K["Kernel do Linux<br/>aplica os limites dos cgroups"]

        subgraph C1["Container 1 — cgroup: até 1 CPU e 512 MB"]
            A1["Processo: API Node.js"]
        end

        subgraph C2["Container 2 — cgroup: até 2 CPUs e 2 GB"]
            A2["Processo: PostgreSQL"]
        end

        subgraph C3["Container 3 — cgroup: até 0,5 CPU e 128 MB"]
            A3["Processo: Nginx"]
        end

        K -->|limita CPU e memória| C1
        K -->|limita CPU e memória| C2
        K -->|limita CPU e memória| C3
    end
```

No Docker, esses limites são definidos ao criar o container:

```bash
docker run -d --name api --cpus=1 --memory=512m minha-api
```

Se o processo tentar usar mais memória que o limite, o kernel o encerra (OOM kill). Se tentar usar mais CPU, ele é desacelerado, mas continua rodando. É a mesma ideia dos `requests` e `limits` do Kubernetes.

## Por que containers ajudam no desenvolvimento

A ideia dos containers resolve um problema comum: a diferença entre ambientes de desenvolvimento, teste, homologação e produção.

Com Docker, o software viaja junto com suas dependências e configurações. Isso reduz erros do tipo "funciona na minha máquina", porque o ambiente fica descrito e reproduzível.

## Frases para memorizar

```text
VM = máquina completa virtualizada.
Container = processo isolado com ambiente próprio.
Imagem = base parada usada para criar containers.
```

```text
Um container compartilha o kernel do host, mas enxerga o sistema de forma isolada.
```
