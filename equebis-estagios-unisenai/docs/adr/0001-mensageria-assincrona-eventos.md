# ADR 0001: Adoção de Mensageria Assíncrona para Notificações e Eventos Internos

## Status
Aceito

## Contexto
O sistema atende três perfis de usuários (Alunos, Representantes de Empresas Parceiras e Coordenação UniSenai) em fluxos críticos como envio de candidaturas, publicação de vagas e aprovação cadastral de empresas. Executar a persistência principal e, na mesma requisição HTTP síncrona, gerar notificações internas e indexar competências para filtros gera acoplamento temporal e risco de timeout na interface web (`WebApp`).

## Decisão
Adotar uma camada de `Mensageria` assíncrona acompanhada de um Worker consumidor (`WorkerNotificacao`) entre a `APIBackend` e os processamentos secundários. Após o commit da transação principal no `BancoDados`, a `APIBackend` publica um evento de domínio na fila e retorna imediatamente a confirmação HTTP ao cliente.

## Consequências Positivas
* **Resiliência e isolamento de falhas:** Oscilações temporárias no módulo de notificações ou indexação não interrompem candidaturas nem publicações de vagas.
* **Menor latência percebida:** O tempo de resposta da `APIBackend` restringe-se à validação e gravação transacional no banco relacional.
* **Suporte nativo a retentativas:** Eventos não processados podem ser reenviados automaticamente ou isolados em *Dead Letter Queue* (DLQ) para auditoria.

## Consequências Negativas (Trade-offs)
* **Complexidade operacional adicional:** Exige configurar, manter e monitorar um serviço de broker de mensageria e o processo do `WorkerNotificacao`.
* **Consistência eventual:** Notificações internas e índices de busca passam a ser atualizados instantes após o retorno HTTP.
* **Exigência de idempotência:** O `WorkerNotificacao` precisa tratar entregas duplicadas de eventos para não gravar alertas repetidos.
