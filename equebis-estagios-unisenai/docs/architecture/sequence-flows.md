# Diagrama de Sequência Resiliente (Fluxo de Candidatura)

Mapeamento com engenharia do caos: valida unicidade e estado da vaga (`HTTP 409`), trata timeout > 3s no `BancoDados` (`HTTP 503`) e garante entrega assíncrona via `Mensageria` e `WorkerNotificacao` (`ACK`/`NACK`).

```mermaid
sequenceDiagram
    autonumber
    actor Aluno
    participant WebApp
    participant APIBackend
    participant BancoDados
    participant Mensageria
    participant WorkerNotificacao

    Aluno->>WebApp: Seleciona vaga e clica em Candidatar-se
    WebApp->>APIBackend: POST /api/vagas/{id}/candidaturas
    APIBackend->>BancoDados: BEGIN + Valida vaga Aberta (timeout 3s)

    alt Banco <= 3s e vaga Aberta sem duplicidade
        BancoDados-->>APIBackend: Candidatura gravada (Enviada) + COMMIT
        APIBackend-)Mensageria: Publica CandidaturaEnviada (async)
        APIBackend-->>WebApp: HTTP 201 Created
        WebApp-->>Aluno: Exibe confirmacao de envio
        Mensageria->>WorkerNotificacao: Entrega evento de notificacao
        alt WorkerNotificacao disponivel
            WorkerNotificacao->>BancoDados: Grava notificacao interna
            WorkerNotificacao-->>Mensageria: ACK (processado)
        else WorkerNotificacao indisponivel
            WorkerNotificacao-->>Mensageria: NACK (retentativa / DLQ)
        end
    else Vaga Encerrada ou Candidatura Duplicada
        BancoDados-->>APIBackend: Erro de regra/unicidade + ROLLBACK
        APIBackend-->>WebApp: HTTP 409 Conflict
        WebApp-->>Aluno: Exibe aviso de indisponibilidade
    else Timeout > 3s no BancoDados
        BancoDados--xAPIBackend: TimeoutException (> 3000ms)
        APIBackend-->>WebApp: HTTP 503 Service Unavailable
        WebApp-->>Aluno: Orienta nova tentativa segura
    end
```
