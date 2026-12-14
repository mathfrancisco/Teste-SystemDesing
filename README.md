# Ticket Sales System Design

> Arquitetura para venda de ingressos de um megaevento com demanda muito superior à oferta, admissão justa e consistência forte de estoque.

![Diagrama de arquitetura](arquitetura-ingressos.png)

[Versão vetorial da arquitetura (SVG)](arquitetura-ingressos.svg)

**Em uma frase:** a fila determina quem tem direito à próxima oportunidade de compra; o banco garante que essa oportunidade corresponde a estoque real; o pagamento e a emissão respeitam estados duráveis.

### Guia visual

| Visão | Pergunta respondida |
|---|---|
| Arquitetura geral (acima) | Quais componentes existem e como se conectam? |
| [Fluxo de admissão](#fluxo-visual-de-admissão) | Quem recebe a próxima oportunidade de compra? |
| [Máquina de estados](#máquina-de-estados) | Em que momento a unidade pode retornar ao estoque? |
| [Sequência de pagamento](#sequência-visual-de-pagamento) | Como autorização, captura e emissão resistem a falhas? |

As figuras estáticas complementares têm fontes Mermaid equivalentes, também disponíveis para edição e renderização nativa no GitHub.

## 1. Contexto e objetivos

O desafio não é apenas atender muitos acessos: é transformar uma disputa simultânea por recursos escassos em um fluxo controlado, sem vender ingressos inexistentes nem privilegiar sistematicamente conexões mais rápidas. A proposta considera ingressos por categoria (sem assentos numerados), checkout web/mobile e um provedor externo de pagamentos. Trata-se de um desenho conceitual, não de um sistema implementado ou benchmark executado.

| Requisito | Mecanismo | Garantia / limite |
|---|---|---|
| Não vender além da capacidade | Reserva atômica no PostgreSQL | Estoque nunca negativo, inclusive sob concorrência |
| Acesso justo | Pré-fila sorteada + FIFO após abertura | Igualdade de chance na janela inicial; sem promessa de igualdade perfeita de latência |
| Suportar picos | CDN, fila virtual e admissão adaptativa | Sobrecarga vira espera controlada, não avalanche no checkout |
| Não cobrar ou emitir duas vezes | Idempotência, estados persistentes e reconciliação | Efeitos de negócio únicos, mesmo com reentregas, sob as garantias do provedor |
| Recuperar de falhas | Outbox, broker durável, retry e DLQ | Processamento eventual e recuperável; sem perder eventos de transações confirmadas |

## 2. Arquitetura e responsabilidades

A arquitetura separa o plano de admissão (tráfego volumoso e barato) do plano transacional (operações caras e críticas). A seta da sala de espera para o gateway representa o cliente apresentando o token após a reserva, não uma chamada direta que possa contornar a validação. Serviços de aplicação são stateless e podem escalar horizontalmente. Não é necessário implantar todos como microsserviços independentes no primeiro momento: pedidos, estoque e reservas podem começar como módulos de uma mesma aplicação transacional.

| Componente | Responsabilidade |
|---|---|
| CDN / WAF / rate limiter | Conteúdo estático, mitigação de bots, limites por identidade, proteção de origem |
| Waiting Room | Pré-fila, ordenação durável, reconexão e emissão de permissões de admissão |
| Admission Controller | Regula liberações conforme capacidade, saturação e estoque; reserva cotas de admissão |
| Load Balancer / API Gateway | Distribuição de carga, autenticação, validação de token, prevenção de bypass |
| Catálogo / Redis | Cache de leitura com disponibilidade indicativa; nunca autoriza venda |
| Checkout / Pedidos | Criação idempotente de reserva e execução da máquina de estados |
| PostgreSQL HA | Fonte de verdade para inventário, reservas, pedidos, pagamentos, ingressos e outbox |
| Pagamentos / PSP | Autorização e captura separadas, webhooks autenticados, reconciliação |
| Outbox Relay / Broker | Publicação recuperável de eventos, entrega pelo menos uma vez, retentativas e DLQ |
| Workers | Expiração segura, reconciliação de pagamentos, emissão única e notificações |
| Observabilidade | Métricas, logs, tracing, alertas e sinais de capacidade para admissão |

## 3. Equidade: não transformar checkout em corrida de rede

1. Antes da abertura, uma janela de pré-fila é disponibilizada. Cada identidade elegível recebe uma única entrada durável. A lista é congelada no horário anunciado pelo servidor e ordenada por sorteio uniforme auditável (seed registrada com acesso controlado, algoritmo versionado e trilha de auditoria). Chegar cinco segundos antes de outro usuário na mesma janela não melhora a posição.
2. Após a abertura, novas entradas recebem uma sequência monotônica por evento, atrás da pré-fila. A ordem é definida pelo servidor, não pelo relógio do cliente. A admissão segue essa ordem, ressalvados cancelamentos, abandono e expiração.
3. Reconexões e refresh recuperam a mesma entrada; não criam posições extras. Identidade verificada quando necessário, limites por conta e detecção de abuso ajudam a impedir múltiplas sessões. IP isolado não é identidade: redes compartilhadas não devem ser punidas indiscriminadamente.
4. O controlador libera somente a quantidade de usuários que o sistema consegue processar. Cada permissão assinada tem `event_id`, `entry_id`, identidade, nonce e validade, com resgate durável idempotente. APIs de checkout rejeitam acesso direto sem autorização. A origem não fica exposta.
5. Para evitar que usuários liberados no mesmo lote disputem a última unidade por velocidade de internet, a admissão concede **uma oportunidade de reserva protegida**: na ordem da fila, compromete uma cota real de ingresso no banco (por categoria selecionada na fila, quando aplicável). O checkout começa somente depois do compromisso, e o relógio do servidor inicia quando a reserva é disponibilizada. Usuários podem confirmar a compra ou liberar a cota; limites de quantidade e TTL impedem retenção indefinida. Se a seleção de quantidade ocorrer no checkout, unidades adicionais não são garantidas; a cota protegida é de uma unidade por entrada neste desenho.
6. Se todas as unidades estão comprometidas em reservas, a fila aguarda devoluções; apenas quando todas estiverem definitivamente vendidas anuncia esgotamento. A política de reserva prévia exige categoria e elegibilidade conhecidas antes da admissão. A janela de pré-fila reduz diferenças de latência, mas não elimina dificuldades de acesso à internet ou o efeito da latência na fila posterior.

**Trade-off:** reservar antes do checkout protege melhor a ordem, mas aumenta reservas ociosas. O controlador ajusta o ritmo, o tempo de reserva e a política de reentrada de forma transparente; uma entrada expirada não volta automaticamente ao topo.

### Fluxo visual de admissão

![Fluxo de admissão justa](diagrams/01-admissao.png)

*A concessão de uma cota real acontece antes da liberação do checkout. Uma fila esgotada provisoriamente aguarda devoluções; uma categoria definitivamente vendida é encerrada.*

[Versão SVG](diagrams/01-admissao.svg) · [Fonte Mermaid](diagrams/01-admissao.mmd)

<details>
<summary>Visualizar diagrama Mermaid nativo</summary>

```mermaid
flowchart TD
    A([Comprador entra na sala de espera]) --> B{Já possui entrada?}
    B -->|Sim| C[Recuperar posição original]
    B -->|Não| D{Venda aberta?}
    D -->|Não| E[Pré-fila: sorteio na abertura]
    D -->|Sim| F[FIFO: entrar no final]
    E --> G[Ordem durável por evento e categoria]
    F --> G
    C --> G
    G --> H{Próxima entrada e<br/>capacidade de checkout?}
    H -->|Não| W[Aguardar e consultar novamente]
    H -->|Sim| I[Reserva atômica de uma cota<br/>PostgreSQL · na ordem da fila]
    I --> J{Reserva confirmada?}
    J -->|Sim| K[Emitir token vinculado à reserva]
    K --> L([Checkout com cota protegida e TTL])
    J -->|Não| M{Estoque definitivamente vendido?}
    M -->|Não| W
    M -->|Sim| N([Encerrar fila da categoria])
    W -.-> H
    classDef blue fill:#eaf2fc,stroke:#3973b7,color:#16334e;
    classDef green fill:#e5f4ee,stroke:#27836e,color:#163c34;
    classDef amber fill:#fff4df,stroke:#b38632,color:#614712;
    classDef neutral fill:#f4f6f9,stroke:#869ab0,color:#26384b;
    class A,B,C,D,E,F,G,H,K blue;
    class I,J,L green;
    class W,M,N amber;
```

</details>

### Exemplo: a última unidade

Dois compradores elegíveis (A e B) disputam a última unidade da mesma categoria. A tem posição 101 e B, 102. A conexão de B é mais rápida.

| Momento | Comprador A | Comprador B | Inventário (disponível / comprometido / vendido)* |
|---|---|---|---|
| Antes da admissão | Posição 101 | Posição 102 | 1 / 0 / 0 |
| Concessão em ordem | Cota protegida, recebe token | Aguarda | 0 / 1 / 0 |
| B envia requisição primeiro | Reserva preservada | Sem token válido para comprar | 0 / 1 / 0 |
| Captura de A confirmada | Compra concluída | Categoria esgotada | 0 / 0 / 1 |

\* Contadores relativos à última unidade. Se A abandonar a reserva e não houver captura pendente, a unidade volta a disponível e B poderá ser admitido. Se a conexão de A cair, a sessão e a reserva podem ser recuperadas dentro do TTL; não há extensão ilimitada. A janela deve ser suficiente para o checkout real e divulgada ao comprador.

## 4. Consistência de estoque: a garantia central

Para cada evento/categoria:

```text
capacidade = disponível + comprometido + vendido
 disponível >= 0; comprometido >= 0; vendido >= 0
```

`comprometido` inclui cotas admitidas, reservas ativas e capturas pendentes/incertas. Todas as alterações de estoque e pedido são feitas na mesma transação local. Redis e réplicas de leitura podem exibir números atrasados; nunca decidem se a venda é possível.

### Reserva atômica (SQL ilustrativo)

```sql
BEGIN;

-- A chave de idempotência e a entrada da fila são únicas.
-- Em retry, recuperar a reserva anterior em vez de debitar de novo.
UPDATE inventory
SET available = available - :quantity,
    held = held + :quantity
WHERE event_id = :event_id
  AND category_id = :category_id
  AND available >= :quantity;

-- A aplicação verifica exatamente uma linha alterada.
-- Se nenhuma: ROLLBACK e nenhuma reserva é criada.
INSERT INTO reservations
    (id, event_id, category_id, entry_id, quantity, status, expires_at)
VALUES
    (:id, :event_id, :category_id, :entry_id, :quantity,
     'RESERVED', :expires_at);

COMMIT;
```

O trecho presume quantidade positiva validada, chave primária composta no inventário e restrição única em `entry_id` na reserva. Em caso de conflito de idempotência, a transação inteira é revertida e o registro existente é recuperado; o identificador está vinculado ao usuário e ao evento. A criação de reservas pelo controlador é ordenada por evento/categoria, com um coordenador lógico e fencing/lock de liderança para evitar dois líderes. Uma queda entre o commit e o envio do token é recuperada a partir do registro persistido, sem nova reserva. Tokens não são a fonte de verdade da cota.

O banco aplica `CHECK` para contadores não negativos e igualdade com a capacidade, e chaves únicas para identidade/entrada e emissão. Expiração e confirmação disputam o mesmo estado persistido via atualização condicional ou lock de linha. Não se executam chamadas de rede dentro da transação de estoque.

### Máquina de estados

![Máquina de estados da reserva](diagrams/03-estados.png)

*O TTL só devolve uma reserva ainda em RESERVED. CAPTURE_PENDING não expira automaticamente; exige resultado financeiro definitivo.*

[Versão SVG](diagrams/03-estados.svg) · [Fonte Mermaid](diagrams/03-estados.mmd)

<details>
<summary>Visualizar diagrama Mermaid nativo</summary>

```mermaid
stateDiagram-v2
    direction TB
    state "RESERVED · cota comprometida" as RESERVED
    state "CAPTURE_PENDING · cota protegida" as CAPTURE_PENDING
    state "PAID · unidade vendida" as PAID
    state "ISSUED · ingresso único" as ISSUED
    state "EXPIRED · cota devolvida" as EXPIRED
    state "CANCELLED · cota devolvida" as CANCELLED
    [*] --> RESERVED: Admissão em ordem
    RESERVED --> EXPIRED: TTL vencido
    RESERVED --> CANCELLED: Cancelamento antes da captura
    RESERVED --> CAPTURE_PENDING: Autorização válida + commit
    CAPTURE_PENDING --> CAPTURE_PENDING: Timeout / reconciliar
    CAPTURE_PENDING --> PAID: Captura confirmada
    CAPTURE_PENDING --> CANCELLED: Falha definitiva sem captura
    PAID --> ISSUED: Emissão idempotente
    EXPIRED --> [*]
    CANCELLED --> [*]
    ISSUED --> [*]
```

</details>


- `RESERVED → EXPIRED/CANCELLED`: retorna a cota ao estoque exatamente uma vez.
- `RESERVED → CAPTURE_PENDING`: só ocorre se a reserva ainda estiver ativa; mantém a cota comprometida e grava comando de captura no outbox.
- `CAPTURE_PENDING → PAID`: move de comprometido para vendido e registra `OrderPaid` no outbox na mesma transação.
- `PAID → ISSUED`: registra um ingresso único por item do pedido; não altera estoque.

## 5. Pagamento, falhas e entrega

1. O cliente inicia o pagamento utilizando uma chave de idempotência estável por operação. O checkout registra o comando de autorização no outbox enquanto a reserva está ativa; o serviço de pagamentos o consome e solicita ao PSP autorização sem captura. A aplicação valida a autorização e transiciona condicionalmente para `CAPTURE_PENDING` antes de enviar o comando de captura. O cliente acompanha o estado do pedido, sem precisar manter a requisição aberta.
2. Se a autorização chegar após a expiração, a aplicação solicita seu cancelamento, nunca sua captura. Se o cliente repetir a operação, reutiliza a chave de idempotência e consulta o estado persistido.
3. O relay publica o comando de captura do outbox. O serviço chama o PSP com chave de captura estável. A confirmação pode vir por resposta, webhook autenticado ou consulta de reconciliação. Eventos duplicados ou fora de ordem são deduplicados e processados por transições válidas.
4. Um timeout não significa falha. Enquanto o resultado for incerto, o estoque permanece comprometido e um worker consulta o PSP. Só se devolve estoque após uma falha definitiva ou cancelamento confirmado, quando não há captura possível. Casos prolongados geram alerta e tratamento operacional, em vez de liberar a unidade por TTL.
5. Uma vez confirmado o pagamento, `OrderPaid` é gravado atomicamente com o pedido. O relay publica no broker; se falhar, retenta. A entrega pode ocorrer mais de uma vez; o worker utiliza chave única `(order_id, item_number)` para emissão. A notificação só é disparada após registro do ingresso, com deduplicação quando suportada.

**Não existe transação distribuída ACID com o PSP.** A consistência entre serviços é obtida por máquina de estados, outbox, chaves idempotentes e reconciliação. O contrato de idempotência do PSP deve ser verificado, inclusive prazo de retenção das chaves. Retentativas tardias exigem consulta antes de nova captura. Se a notificação falhar, o ingresso continua disponível na área do cliente.

### Sequência visual de pagamento

![Diagrama de sequência de pagamento e emissão](diagrams/02-pagamento.png)

*O commit antecede cada comando de captura e o evento de pagamento confirmado. O ingresso nasce de um registro único, não da simples recepção de um webhook.*

[Versão SVG](diagrams/02-pagamento.svg) · [Fonte Mermaid](diagrams/02-pagamento.mmd)

<details>
<summary>Visualizar diagrama Mermaid nativo</summary>

```mermaid
sequenceDiagram
    autonumber
    actor U as Comprador
    participant C as Checkout
    participant D as PostgreSQL
    participant B as Outbox / Broker
    participant P as Pagamentos
    participant X as PSP
    participant T as Emissão
    U->>C: Iniciar pagamento (chave idempotente)
    C->>D: Validar reserva ativa + gravar comando de autorização
    D-->>C: Commit
    C-->>U: Pedido em processamento
    D-->>B: Relay publica autorização
    B-->>P: Entrega comando
    P->>X: Autorizar, sem capturar
    X-->>P: Autorização
    P->>D: Transição condicional para CAPTURE_PENDING + outbox
    alt Reserva expirada ou cancelada
        D-->>P: Transição rejeitada
        P->>X: Anular autorização
    else Reserva válida
        D-->>B: Relay publica captura após commit
        B-->>P: Entrega comando de captura
        P->>X: Capturar com chave idempotente
        alt Timeout ou resultado incerto
            Note over D,X: Cota permanece comprometida
            P->>X: Reconciliar até resultado definitivo
            X-->>P: Resultado confirmado
        else Resultado conhecido
            X-->>P: Resultado definitivo
        end
        alt Captura confirmada
            P->>D: PAID + estoque vendido + OrderPaid (mesma transação)
            D-->>B: Relay publica OrderPaid
            B-->>T: Entrega evento (pode repetir)
            T->>D: Registrar ingresso único por item
            U->>C: Consultar pedido
            C->>D: Ler ingresso confirmado
            C-->>U: Ingresso disponível
        else Falha definitiva, sem captura possível
            P->>D: CANCELLED + devolver cota uma vez
        end
    end
```

</details>

## 6. Escala, capacidade e disponibilidade

Exemplo hipotético (não é medição): 1 milhão de interessados, 100 mil ingressos, janela de checkout de até 5 minutos. Se testes validarem capacidade de 3.000 checkouts simultâneos e o tempo médio de permanência for 120 s, a taxa inicial aproximada é `3.000 / 120 = 25 admissões/s` em regime estável. Com margem operacional de 20%, iniciar em 20/s, medir e ajustar. Isso não implica vender todos em um prazo fixo: conversão, TTL, capacidade por categoria e PSP alteram o ritmo.

- **Controle adaptativo:** reduzir ou pausar admissões quando p95 de checkout, conexões ao banco, contenção, erros do PSP ou atraso dos workers excederem limites; aumentar gradualmente na recuperação. Contabilizar permissões/cotas já comprometidas, não apenas requisições HTTP.
- **Plano de admissão:** conteúdo cacheável na CDN, status leve com polling espaçado e jitter ou canal de push dimensionado. Estado durável da fila por evento; leitura de posição pode ser aproximada, ordenação de concessão não. Separar pools e limites para que consultas da fila não esgotem recursos de checkout.
- **Plano transacional:** pool de conexões limitado, transações curtas, índices e PostgreSQL HA com failover que preserve commits reconhecidos (replicação síncrona adequada e fencing do primário). Na ausência de autoridade de escrita, suspender novas reservas. Réplicas assíncronas atendem apenas leituras não críticas.
- **Hotspot:** um único evento/categoria popular concentra locks. Primeiro limitar a admissão; depois, se necessário, pré-alocar lotes disjuntos de inventário, cuja soma não exceda a capacidade, coordenando concessões na ordem. Não dividir arbitrariamente o mesmo saldo entre réplicas graváveis. Adotar particionamento por evento conforme volume.
- **Assíncrono:** broker durável, consumidores escaláveis, retry exponencial com jitter, DLQ, replay idempotente e monitoramento de idade do outbox. Notificações não bloqueiam o checkout.

## 7. Falhas e comportamento esperado

| Cenário | Resposta do sistema |
|---|---|
| Mil usuários disputam a última unidade | Somente uma transação compromete a unidade; os demais aguardam ou recebem indisponibilidade |
| Refresh ou queda de conexão | Recupera entrada e reserva pela identidade, sem alterar posição ou consumir outra cota |
| Duplo clique ou retry de checkout | Retorna o mesmo pedido/reserva pela chave idempotente |
| Expiração concorre com autorização | Apenas uma transição vence; autorização tardia é anulada |
| Timeout após solicitar captura | Mantém cota comprometida; consulta PSP antes de concluir ou cancelar |
| Webhook repetido / fora de ordem | Deduplicação e transições condicionais; não há segunda venda |
| Banco ou PSP indisponível | Pausa admissões conforme saúde; fila preservada; reconciliação após retorno |
| Commit seguido de falha do broker | Outbox persistido é republicado após recuperação |
| Worker falha após emitir | Reprocessamento encontra ingresso existente pela chave única |

## 8. Observabilidade, segurança e validação

**Sinais:** tamanho e idade da fila, taxa de admissão, usuários em checkout, tempo de reserva, p95/p99, taxa de erros, pool e locks de banco, idade de `CAPTURE_PENDING`, atraso de outbox/broker, DLQ, violações do invariante (alerta crítico), tentativas de bypass e distribuição de oportunidades na pré-fila. Correlacionar `entry_id`, `reservation_id` e `order_id` em logs/traces, sem dados sensíveis.

**Segurança:** TLS, tokens curtos assinados e vinculados à identidade, verificação de webhooks, segredos gerenciados, menor privilégio e auditoria. Usar checkout tokenizado do PSP, sem armazenar dados brutos de cartão; minimizar PII e definir retenção. Limitar quantidades por conta/identidade conforme política do evento.

**Metas propostas para validação, não SLOs comprovados:** zero overselling, zero ingressos duplicados, p95 da API de reserva inferior a 500 ms em carga admitida, e recuperação de eventos pendentes sem perda de commits reconhecidos. Disponibilidade e RTO/RPO devem ser acordados e medidos.

| Teste | Critério de sucesso |
|---|---|
| Concorrência: 1.000 tentativas / 10 unidades | No máximo 10 unidades comprometidas/vendidas; contadores consistentes |
| Repetição de requisições e webhooks | Mesmo pedido e emissão única por item |
| Race entre TTL e captura | Nunca liberar cota de uma captura pendente/confirmada |
| Crash entre commit e publicação | Evento recuperado pelo relay, sem perda de pedido |
| Carga crescente (k6/Gatling) | Fila absorve pico, admissão reduz antes da saturação; checkout mantém meta |
| Equidade com latência artificial | Pré-fila sem vantagem pela ordem de chegada dentro da janela; cota protegida após admissão |
| Failover e perda de conectividade | Nenhum commit reconhecido perdido no cenário de HA definido; sem split-brain |

## 9. Decisões e trade-offs (ADR resumidos)

| Decisão | Alternativa não escolhida | Motivo / custo |
|---|---|---|
| Fila com sorteio + FIFO | First-come-first-served puro na abertura | Reduz vantagem de rede; exige pré-cadastro e ordenação durável |
| Cota protegida por admissão | Lote de tokens sem estoque reservado | Protege a prioridade real; aumenta reservas ociosas |
| PostgreSQL como autoridade | Lock Redis como garantia exclusiva | Invariante transacional durável; contenção exige controle de admissão |
| Outbox + entrega pelo menos uma vez | Publicação direta após commit / promessa de exactly-once global | Recuperação confiável; consumidores devem ser idempotentes |
| Autorização antes de captura | Cobrança imediata sem estado persistido | Menor risco de cobrança sem cota; exige PSP compatível e reconciliação |
| Consistência antes de disponibilidade de escrita | Escritas independentes durante partição | Evita overselling; checkout pode ficar temporariamente indisponível |

## 10. Implementação incremental

- **Fase 1:** fila durável, pré-fila, controlador, checkout modular, PostgreSQL, integração PSP e workers/outbox; testes concorrentes em ambiente de desenvolvimento.
- **Fase 2:** CDN/WAF, Redis para leitura, broker dedicado, observabilidade, HA e testes de recuperação/carga realistas.
- **Fase 3:** separar serviços conforme gargalos medidos, particionar eventos, introduzir lotes de inventário e evoluir o controlador adaptativo.

As fases representam evolução de engenharia, não autorização para vender em produção sem proteção, HA e validação adequadas ao evento.

## Conclusão

A proposta não presume capacidade infinita. Ela protege o recurso escasso antes de expor o checkout, controla a demanda pela fila e preserva a consistência de estoque em todos os caminhos críticos. A experiência do comprador melhora porque sua oportunidade de compra é definida pela política de admissão e por uma cota protegida, e não por quem consegue disparar a requisição de pagamento primeiro.
