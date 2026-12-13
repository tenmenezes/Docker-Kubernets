# Rede: Service, Ingress, Gateway API e comunicação no cluster

> **Objetivo deste arquivo:** entender **como aplicações se comunicam dentro do cluster**, como o tráfego externo chega até elas e **como o Kubernetes faz balanceamento de carga** — através de **Services**, **Ingress** e **Gateway API**.

---

## 1. O problema: Pods têm IPs instáveis

Pods morrem e renascem com **IP novo** o tempo todo. Se o frontend apontasse para o IP de um Pod do backend, quebraria a cada substituição.

**Analogia:** funcionários de uma empresa trocam de ramal toda semana. Solução? Um **número fixo da central telefônica** que sempre encaminha para quem estiver de plantão. Esse número fixo é o **Service**.

## 2. Service: nome e IP estáveis + balanceamento de carga

Um **Service** agrupa Pods (via **labels/selectors** — veja `05-organizacao-labels-namespaces.md`) e oferece:

- Um **IP virtual estável** (ClusterIP) e um **nome DNS** (`minha-api.default.svc.cluster.local`);
- **Balanceamento de carga** automático entre os Pods do grupo.

```mermaid
flowchart LR
    F["Pod: frontend"] -->|"http://minha-api"| S["Service: minha-api<br/>ClusterIP 10.96.0.15<br/>(IP fixo + DNS)"]
    S -->|distribui a carga| P1["Pod api-1<br/>10.244.1.5"]
    S --> P2["Pod api-2<br/>10.244.2.8"]
    S --> P3["Pod api-3<br/>10.244.3.2"]
    style S fill:#326ce5,color:#fff
```

### Como o balanceamento funciona por baixo dos panos?

1. O Service mantém uma lista de **endpoints** (os IPs dos Pods saudáveis que casam com o selector), guardada em objetos **EndpointSlice**. A API antiga, `Endpoints`, está obsoleta desde a v1.33;
2. O **kube-proxy** em cada nó programa regras de rede (iptables/IPVS) que redirecionam o tráfego do IP do Service para um dos Pods, distribuindo as conexões;
3. Pods que morrem saem da lista automaticamente; novos entram sozinhos.

### Tipos de Service

| Tipo | O que faz | Analogia | Quando usar |
|---|---|---|---|
| **ClusterIP** (padrão) | IP acessível **só dentro** do cluster | Ramal interno da empresa | Comunicação entre serviços |
| **NodePort** | Abre uma porta (30000–32767) em **todos os nós** | Porta dos fundos com número conhecido | Testes, clusters locais |
| **LoadBalancer** | Provisiona um balanceador **externo** da nuvem (ELB na AWS) | Recepção com endereço público | Expor serviço em produção na nuvem |
| **ExternalName** | Apelido DNS para um serviço fora do cluster | Contato salvo na agenda | Apontar para banco externo, API de terceiros |

```mermaid
flowchart TB
    INET["Internet"] --> LB["LoadBalancer<br/>(ELB da nuvem)"]
    LB --> NP["NodePort<br/>porta 3xxxx em cada nó"]
    NP --> CIP["ClusterIP<br/>IP interno estável"]
    CIP --> PODS["Pods"]
    note["Cada tipo 'embrulha' o anterior:<br/>LoadBalancer usa NodePort,<br/>que usa ClusterIP"]
```

## 3. Ingress: o roteador HTTP de entrada

Com só Services do tipo LoadBalancer, cada serviço exposto criaria **um balanceador pago** na nuvem. O **Ingress** resolve isso: **um único ponto de entrada HTTP/HTTPS** que roteia por domínio e caminho.

**Analogia:** o Ingress é a **recepcionista do prédio comercial** — o prédio tem **uma entrada só**, e ela direciona cada visitante: "Consulta médica? 3º andar. Advogado? 5º andar." Sem ela, cada escritório precisaria de porta própria para a rua (um LoadBalancer cada).

```mermaid
flowchart TB
    U["Usuários"] --> IG["Ingress Controller<br/>(nginx, traefik...)<br/>+ regras do Ingress"]
    IG -->|"loja.com/api"| S1["Service: api"]
    IG -->|"loja.com/"| S2["Service: frontend"]
    IG -->|"admin.loja.com"| S3["Service: admin"]
    S1 --> PA["Pods api"]
    S2 --> PF["Pods frontend"]
    S3 --> PD["Pods admin"]
```

**Importante:** o recurso `Ingress` é só a **regra** (o crachá com as instruções). Para funcionar, o cluster precisa de um **Ingress Controller** instalado (a recepcionista de fato) — ex.: Traefik, HAProxy, AWS Load Balancer Controller.

> **Atenção: o `ingress-nginx` foi aposentado.** O controller mais usado em tutoriais, o `ingress-nginx` (projeto da comunidade Kubernetes), teve sua aposentadoria anunciada em novembro de 2025 e deixou de receber atualizações, inclusive de segurança, em março de 2026. Ele ainda aparece em muitos cursos e no addon `ingress` do minikube, mas não deve ser usado em projetos novos. O recurso `Ingress` em si continua existindo e é estável, porém não recebe novidades: o caminho recomendado hoje é a **Gateway API** (seção 4).

### Exemplo de manifesto

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: loja
spec:
  rules:
    - host: loja.com
      http:
        paths:
          - path: /api
            pathType: Prefix
            backend:
              service:
                name: api
                port:
                  number: 8080
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend
                port:
                  number: 80
```

## 4. Gateway API: o sucessor do Ingress

A **Gateway API** é a evolução oficial do Ingress. Ela faz o mesmo trabalho (rotear tráfego externo para Services), mas separa as responsabilidades em recursos diferentes e suporta mais que HTTP simples: divisão de tráfego por pesos (útil para Canary), cabeçalhos, gRPC e TCP.

**Analogia:** voltando ao prédio comercial, o Ingress é uma recepcionista que faz tudo sozinha. Na Gateway API, a **administração do prédio** escolhe o tipo de portaria (GatewayClass), o **síndico** instala a portaria e define as portas de entrada (Gateway), e **cada escritório** cadastra as próprias regras de visita (HTTPRoute).

| Recurso | Quem costuma cuidar | O que define |
|---|---|---|
| **GatewayClass** | Provedor / time de infraestrutura | Qual implementação será usada (ex.: Envoy Gateway, Istio, Cilium, NGINX Gateway Fabric, Traefik) |
| **Gateway** | Time de plataforma | O ponto de entrada: portas, protocolos, certificados TLS |
| **HTTPRoute** | Time da aplicação | As regras: domínio, caminho e para qual Service mandar |

```mermaid
flowchart TB
    U["Usuários"] --> GW["Gateway<br/>(porta 80/443)"]
    GC["GatewayClass<br/>(implementação)"] -.-> GW
    GW --> R1["HTTPRoute: loja"]
    R1 -->|"loja.com/api"| S1["Service: api"]
    R1 -->|"loja.com/"| S2["Service: frontend"]
```

O mesmo roteamento do exemplo de Ingress, agora com Gateway API:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: entrada
spec:
  gatewayClassName: minha-implementacao # nome da GatewayClass instalada no cluster
  listeners:
    - name: http
      protocol: HTTP
      port: 80
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: loja
spec:
  parentRefs:
    - name: entrada # liga a rota ao Gateway acima
  hostnames:
    - loja.com
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /api
      backendRefs:
        - name: api
          port: 8080
    - matches:
        - path:
            type: PathPrefix
            value: /
      backendRefs:
        - name: frontend
          port: 80
```

Assim como o Ingress precisa de um Ingress Controller, a Gateway API precisa de uma **implementação** instalada no cluster. Os recursos da Gateway API (CRDs) também não vêm instalados por padrão em todo cluster: o guia de instalação de cada implementação explica como instalar os dois.

| | Ingress | Gateway API |
|---|---|---|
| Situação | Estável, mas congelado (sem novidades) | Estável (`v1`) e em evolução; recomendada para projetos novos |
| Recursos | Um só (`Ingress`) | Vários, um para cada papel (`GatewayClass`, `Gateway`, `HTTPRoute`...) |
| Recursos avançados | Dependem de annotations de cada controller | Fazem parte da especificação (pesos, cabeçalhos, gRPC, TCP) |

## 5. Como aplicações se comunicam dentro do cluster? (resumo)

- Todo Pod enxerga todo Pod (modelo de rede plano do Kubernetes);
- Mas na prática, sempre via **Service + DNS**: o frontend chama `http://minha-api:8080`, não um IP;
- O DNS interno (**CoreDNS**) resolve `minha-api` para o ClusterIP do Service;
- Entre namespaces: `http://minha-api.outro-namespace`.

![Service agrupando Pods e expondo tráfego](https://kubernetes.io/docs/tutorials/kubernetes-basics/public/images/module_04_services.svg)

*Diagrama oficial do tutorial "Kubernetes Basics": Services (contornos coloridos) agrupando Pods entre os Nodes e expondo o tráfego. O fluxo com Ingress e com Gateway API está nos diagramas Mermaid das seções 3 e 4; a explicação das colunas do `kubectl get svc` está em [`../05-comandos/01-kubectl-essencial.md`](../05-comandos/01-kubectl-essencial.md).*

---

## Checklist de compreensão

- [ ] Por que não se conecta diretamente ao IP de um Pod?
- [ ] Como um Service sabe para quais Pods mandar tráfego?
- [ ] Qual a diferença entre ClusterIP, NodePort e LoadBalancer?
- [ ] Por que usar Ingress em vez de vários Services LoadBalancer?
- [ ] Qual a diferença entre o recurso Ingress e o Ingress Controller?
- [ ] Por que a Gateway API é recomendada para projetos novos? Quais são seus três recursos principais?

## Referências oficiais

- [Services (docs oficiais)](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/)
- [Ingress Controllers](https://kubernetes.io/docs/concepts/services-networking/ingress-controllers/)
- [Gateway API (docs oficiais)](https://kubernetes.io/docs/concepts/services-networking/gateway/) e [site do projeto, com a lista de implementações](https://gateway-api.sigs.k8s.io/)
- [Repositório do ingress-nginx, com o aviso de aposentadoria](https://github.com/kubernetes/ingress-nginx) (detalhes no [blog oficial do Kubernetes](https://kubernetes.io/blog/))
- [EndpointSlices](https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/)
- [DNS para Services e Pods](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/)
- [Modelo de rede do Kubernetes](https://kubernetes.io/docs/concepts/services-networking/)

## Próximo passo

Siga para [`04-configuracao-e-storage.md`](./04-configuracao-e-storage.md): como injetar configurações/segredos e persistir dados.
