# Diagrama de Casos de Uso (Escopo Sprint 2)

```mermaid
flowchart LR
    Aluno([Aluno UniSenai])
    Empresa([Empresa Parceira])
    Coord([Coordenacao UniSenai])

    subgraph Sistema["Sistema de Estagios UniSenai"]
        UC1[Gerenciar Perfil e Competencias]
        UC2[Consultar Vagas com Filtros]
        UC3[Enviar Candidatura]
        UC4[Acompanhar Status da Candidatura]
        UC5[Solicitar Cadastro da Empresa]
        UC6[Publicar, Editar e Encerrar Vaga]
        UC7[Avaliar Candidatos e Atualizar Status]
        UC8[Aprovar ou Reprovar Empresa Parceira]
        UC9[Fiscalizar e Suspender Vagas]
    end

    Aluno --- UC1
    Aluno --- UC2
    Aluno --- UC3
    Aluno --- UC4

    Empresa --- UC5
    Empresa --- UC6
    Empresa --- UC7

    Coord --- UC8
    Coord --- UC9
```
