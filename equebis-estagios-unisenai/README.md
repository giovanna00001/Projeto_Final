# Sistema Web de Gestão de Aprendizagem e Estágios da UniSenai — Equipe Equebis

Repositório oficial de arquitetura (*Diagrams-as-Code*) da equipe **Equebis** (Douglas Liz, Eduardo Paes, Gabriel Henrique e Giovanna Assis) para a disciplina de **Modelagem de Software** (UniSenai PR — Prof. Sidney Leandro da Silva).

## Escopo da Versão 1 (Consolidado na Sprint 2)
* **Perfis de Acesso:** Aluno UniSenai, Representante da Empresa Parceira e Coordenação UniSenai.
* **Funcionalidades:** Cadastro de perfis e competências, aprovação cadastral de empresas pela coordenação, publicação/edição/encerramento de vagas, consulta com filtros por competência/modalidade, envio de candidaturas e acompanhamento de status.
* **Fora de Escopo (v1):** Integração com sistemas acadêmicos externos (ERP), gateways de pagamento, emissão/assinatura digital de contratos de estágio e motor de recomendação/match automático.

## Estrutura de Documentação e Arquitetura
* [C4 Nível 1 — Contexto do Sistema](docs/architecture/c4-context.md)
* [C4 Nível 2 — Contêineres](docs/architecture/c4-containers.md)
* [Casos de Uso](docs/architecture/use-cases.md)
* [Diagrama de Classes e Interfaces](docs/architecture/class-diagram.md)
* [Diagrama de Sequência Resiliente](docs/architecture/sequence-flows.md)
* [Diagramas de Atividades e Máquina de Estados](docs/architecture/activities-states.md)
* [ADR 0001 — Mensageria Assíncrona para Eventos Internos](docs/adr/0001-mensageria-assincrona-eventos.md)
