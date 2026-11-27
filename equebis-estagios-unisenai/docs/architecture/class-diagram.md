# Diagrama de Classes e Interfaces (Desacoplamento e Injeção de Dependência)

Alinhado aos métodos invocados no Diagrama de Sequência e às restrições de persistência (`UNIQUE(aluno_id, vaga_id)` e histórico de transições).

```mermaid
classDiagram
    class CandidaturaController {
        -ICandidaturaService candidaturaService
        +postCandidatura(vagaId: UUID, alunoId: UUID) Response
    }

    class ICandidaturaService {
        <<interface>>
        +registrarCandidatura(alunoId: UUID, vagaId: UUID) Candidatura
    }

    class CandidaturaService {
        -ICandidaturaRepository candidaturaRepo
        -IVagaRepository vagaRepo
        -IEventPublisher eventPublisher
        +registrarCandidatura(alunoId: UUID, vagaId: UUID) Candidatura
    }

    class ICandidaturaRepository {
        <<interface>>
        +existeCandidaturaAtiva(alunoId: UUID, vagaId: UUID) bool
        +salvar(candidatura: Candidatura) Candidatura
    }

    class IVagaRepository {
        <<interface>>
        +buscarParaAtualizacao(vagaId: UUID) Vaga
    }

    class IEventPublisher {
        <<interface>>
        +publicarCandidaturaEnviada(evento: CandidaturaEnviadaEvent) void
    }

    class Aluno {
        +UUID id
        +String nome
        +String email
        +Boolean ativo
        +List~String~ competencias
    }

    class Empresa {
        +UUID id
        +String cnpj
        +String razaoSocial
        +StatusEmpresa status
    }

    class Vaga {
        +UUID id
        +UUID empresaId
        +String titulo
        +String modalidade
        +StatusVaga status
        +isAberta() bool
    }

    class Candidatura {
        +UUID id
        +UUID alunoId
        +UUID vagaId
        +StatusCandidatura statusAtual
        +DateTime criadaEm
        +registrarHistorico(novoStatus: StatusCandidatura) void
    }

    class HistoricoStatusCandidatura {
        +UUID id
        +UUID candidaturaId
        +StatusCandidatura status
        +DateTime alteradoEm
    }

    CandidaturaController --> ICandidaturaService
    CandidaturaService ..|> ICandidaturaService
    CandidaturaService --> ICandidaturaRepository
    CandidaturaService --> IVagaRepository
    CandidaturaService --> IEventPublisher

    Empresa "1" --> "0..*" Vaga
    Aluno "1" --> "0..*" Candidatura
    Vaga "1" --> "0..*" Candidatura
    Candidatura "1" *-- "1..*" HistoricoStatusCandidatura
```
