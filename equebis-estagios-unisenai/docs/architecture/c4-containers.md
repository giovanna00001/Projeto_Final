# Diagrama C4 Nível 2 — Contêineres

Topologia refatorada após auditoria agêntica (Sprint 4) para eliminação de SPOFs e desacoplamento temporal via mensageria assíncrona.

```mermaid
C4Container
    title C4 Nivel 2 - Gestao de Aprendizagem e Estagios UniSenai (Equebis)

    Person(aluno, "Aluno UniSenai", "Gerencia perfil, filtra e candidata-se")
    Person(empresa, "Empresa Parceira", "Publica vagas e avalia candidatos")
    Person(coord, "Coordenacao UniSenai", "Aprova empresas e fiscaliza vagas")

    System_Boundary(sys, "Sistema de Estagios UniSenai") {
        Container(web, "WebApp", "SPA Web", "Interface por perfil de acesso")
        Container(api, "APIBackend", "API REST", "RBAC e regras de negocio")
        Container(mq, "Mensageria", "Fila", "Eventos de vaga e candidatura")
        Container(wk, "WorkerNotificacao", "Worker", "Notificacoes e indexacao")
        ContainerDb(db, "BancoDados", "SGBD Relacional", "Perfis, vagas e status")
    }

    Rel(aluno, web, "Acessa plataforma", "HTTPS")
    Rel(empresa, web, "Acessa plataforma", "HTTPS")
    Rel(coord, web, "Acessa plataforma", "HTTPS")
    Rel(web, api, "Consome endpoints REST", "JSON/HTTPS")
    Rel(api, db, "Le e grava entidades com timeout", "SQL/TLS")
    Rel(api, mq, "Publica eventos de dominio", "Async")
    Rel(wk, mq, "Consome eventos com retentativa", "Async")
    Rel(wk, db, "Persiste notificacoes e indices", "SQL/TLS")
    UpdateLayoutConfig($c4ShapeInRow="2", $c4BoundaryInRow="1")
```
