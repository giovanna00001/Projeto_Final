# Diagrama C4 Nível 1 — Contexto do Sistema

Atualizado conforme o escopo consolidado da Sprint 2 (sem integrações externas, match automático ou contratos).

```mermaid
C4Context
    title C4 Nivel 1 - Contexto do Sistema de Estagios UniSenai (Equebis)

    Person(aluno, "Aluno UniSenai", "Cadastra perfil e competências, filtra vagas e acompanha candidaturas")
    Person(empresa, "Empresa Parceira", "Publica e gerencia vagas de estágio e avalia candidatos")
    Person(coord, "Coordenacao UniSenai", "Valida empresas parceiras e fiscaliza vagas publicadas")

    System(sistema, "Sistema de Estagios UniSenai", "Plataforma web para gestão de vagas, candidaturas e aprovação de empresas parceiras")

    Rel(aluno, sistema, "Busca vagas e envia candidaturas", "HTTPS")
    Rel(empresa, sistema, "Publica vagas e atualiza status", "HTTPS")
    Rel(coord, sistema, "Aprova empresas e audita vagas", "HTTPS")
```
