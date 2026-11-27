# Diagramas de Atividades e Máquina de Estados

## 1. Máquina de Estados — Candidatura
```mermaid
stateDiagram-v2
    [*] --> Enviada : Aluno submete candidatura
    Enviada --> EmAnalise : Empresa visualiza perfil
    EmAnalise --> Entrevista : Empresa convoca candidato
    EmAnalise --> Reprovada : Empresa recusa candidatura
    Entrevista --> Aprovada : Empresa seleciona candidato
    Entrevista --> Reprovada : Empresa recusa apos entrevista
    Enviada --> Cancelada : Aluno desiste da vaga
    Aprovada --> [*]
    Reprovada --> [*]
    Cancelada --> [*]
```

## 2. Máquina de Estados — Vaga
```mermaid
stateDiagram-v2
    [*] --> Aberta : Empresa aprovada publica vaga
    Aberta --> Encerrada : Empresa encerra inscricoes
    Aberta --> Suspensa : Coordenacao suspende vaga irregular
    Suspensa --> Aberta : Empresa corrige e coordenacao reativa
    Encerrada --> [*]
```

## 3. Máquina de Estados — Empresa Parceira
```mermaid
stateDiagram-v2
    [*] --> PendenteAprovacao : Empresa solicita cadastro
    PendenteAprovacao --> Aprovada : Coordenacao aprova cadastro
    PendenteAprovacao --> Reprovada : Coordenacao rejeita cadastro
    Aprovada --> Suspensa : Coordenacao bloqueia acesso
    Suspensa --> Aprovada : Coordenacao reabilita empresa
```
