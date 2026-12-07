# Módulo de Relatórios Gerenciais DSV — diagnóstico técnico inicial

**Status:** diagnóstico estático do código; não homologado. Referência: `main` no commit `bac1d3b326e7bed48bb56feed1bc10e01b775953`. Data: 06/12/2026 (São Paulo).

## Escopo

Evoluir o painel existente para Relatório Executivo DSV (PDF/DOCX), Relatório SGGD–AEGE (PDF/DOCX) e Apresentação Ações da DSV (PPTX/PDF). Sem cadastros operacionais duplicados. A fonte primária é o Firestore já utilizado pelo painel. A especificação documental depende dos modelos institucionais.

## Arquitetura constatada

- Aplicação estática em `index.html` (12.078 linhas), JavaScript ES modules, Tailwind CDN, CSS próprio, Open Sans, Font Awesome, Material Icons.
- Firebase SDK 11.6.1, Auth email/senha, Firestore com listeners em tempo real e escrita direta pelo cliente. Sem backend próprio ou regras Firestore versionadas identificados na árvore.
- `dataStore` (L6803), `initListeners` (L7123), `switchTab` (L9422), `renderOverview` (região L9284), `exportSelectedMeetingPdf` (L11147). Reusar componentes e padrões existentes; não substituir stack.
- `html2pdf.js` já utilizado para pautas; exportadores DOCX/PPTX não identificados. Avaliar fidelidade, edição, segurança e licenciamento antes de escolher novas dependências.
- Sem package manager, build ou suíte automatizada identificados. Configuração Vercel presente. Não alterar publicação ou adicionar build nesta fase.
- Documentação CLAUDE.md apresenta contagem de linhas e navegação antigas; código é referência técnica atual.

## Mapa de fontes e relações

| Coleção Firestore | Chave no dataStore | Relações |
|---|---|---|
| projects | projects | parentProjectId → projects.id; tasks e roadmap internos; docLinks |
| contracts | contracts | programa/componente; links documentais |
| operational | operational | projRelation → projects.id (quando informado); originType |
| indicators | indicators | produto, responsável e fonte; vínculo individual com entrega não confirmado |
| calendar_events | calendarEvents | data, prazo, área; vínculo documental específico a verificar |
| dispatch_meetings | dispatchMeetings | itens com collection/itemId; decisões e encaminhamentos |
| dispatch_custom_items | dispatchCustomItems | itens de despacho complementares |

Todas as coleções usam namespace comum em Firestore. ID do documento prevalece no listener. Contagem global deve distinguir coleção e ID; não somar pai e filho como entregas únicas sem regra aprovada.

## Dicionário preliminar para relatórios

| Informação | Campo/estrutura | Disponibilidade estrutural | Restrição |
|---|---|---|---|
| Identificação de projeto | id, name, desc, sei | A verificar na base | IDs técnicos preservados |
| Coordenação e serviços | coord, services[], service | Existe | service recebe o primeiro item; não prova responsabilidade principal formal |
| Classificação P/M/G | complexity (Baixa/Média/Alta) | Existe | Não afirmar equivalência à classificação oficial do Power BI sem validação |
| Status | status, normalizeStatus | Existe | Backlog, Em Execução, Em Execução (com risco), Cancelado, Concluído; status corrente não reconstrói histórico |
| Datas | startDate, endDate, prazo, concludedAt | Existe em estruturas pertinentes | Data prevista não prova conclusão; concludedAt é registrada na confirmação, não necessariamente data real da entrega |
| Entregas/tarefas | tasks[].id/title/done/subtasks | Parcial | Sem data individual de conclusão ou evidência individual na função de salvamento |
| Marcos | roadmap[].data/etapa/noDate | Parcial | Data do marco não comprova realização |
| Riscos e decisões | risks, riskAlert, decisionNeeded, decisionLevel, decisionDesc, decisionReturn, decisionReturnDate | Existe | Informação declarada, respeitar contexto e período |
| Evidências | docLinks | Parcial | Link não implica comprovação; tipologia, vínculo individual e acesso dependem de validação |
| Indicadores | name, code, product, owner, source, formula, type, meta, unit, rule, periodicity, direction | Existe | Completude e comparabilidade não verificadas |
| Série de indicadores | monthly, monthly_2025, ppa, ppaRealized | Existe | Confirmar exercício, cobertura, ausência/zero e regra de agregação; não extrapolar |
| Auditoria | createdAt, updatedAt, createdBy, updatedBy, UIDs/e-mails | Existe | Não equivale a trilha de alterações; evitar dados pessoais em exportação |
| Histórico de relatórios | não encontrado | Indisponível no código analisado | Exige definição de persistência e permissões |

Referências no index.html: L6507, L6740, L7123, L7673, L8021–8066, L9977–10001, L10123–10144, L10197–10223, L11312–11325.

## Riscos e decisões de desenho

1. Indicadores: listener usa INITIAL_INDICATORS quando coleção vazia; funções de visualização convertem vazios/inválidos em zero e regra não-Soma ignora zeros. Camada de relatórios deve distinguir origem Firestore, fallback, ausência, zero e dados ainda carregando; valores historicamente normalizados para zero não são recuperáveis por inferência.
2. AEGE: tarefas done não comprovam conclusão no exercício, nem evidência de impacto. Não transferir concludedAt do projeto para tarefas; não emitir oficial sem critérios e evidências validados.
3. Temporalidade: status e datas atuais não permitem recompor automaticamente uma posição histórica. Preservar data de corte e snapshots documentais apenas após aprovação da estratégia de segurança.
4. Permissões: login não equivale a autorização por perfil. Regras efetivas do Firestore, Storage e papéis de aprovação precisam ser verificadas em ambiente autorizado. Não criar acesso público adicional.
5. A sincronização atual possui migração automática de status legado para projetos/contratos; testes conectados ao ambiente de produção podem escrever dados. Usar ambiente separado ou fixtures autorizadas.
6. Repositório público: não armazenar extratos de produção, evidências restritas, nomes pessoais, credenciais nem documentos institucionais sem confirmação de que podem ser publicados.

## Plano incremental

P0: mapear modelos e regras de negócio; confirmar classificação e autoridade de fontes; separar disponibilidade da consulta; montar camada de leitura/normalização compartilhada; filtros e prévia com lacunas sinalizadas; exportadores conforme modelos; testes de reconciliação e permissões.
P1: central de pendências e qualidade, rastreabilidade navegável, governança/histórico conforme regras de segurança.
P2: recursos opcionais de síntese narrativa assistida, administração de modelos e automações, sujeitos à autorização.

Integração proposta: listeners existentes → camada compartilhada de dados autorizados e regras → três renderizadores → prévia/exportação → histórico autorizado. Novo item no roteador existente, sem alteração de registros operacionais. Não declarar uma minuta como relatório aprovado.

## Bloqueios e evidência necessária

- Três modelos institucionais em formatos originais, de preferência exemplares sem informações restritas.
- Critérios oficiais SGGD–AEGE e correspondência entre classificação P/M/G e Power BI, quando não contidos nos modelos.
- Leitura autorizada de amostra anonimizada das coleções, com cobertura suficiente para verificar preenchimento, duplicidade e qualidade. Não solicitar senha ou chave privada.
- Regras de segurança e perfis institucionais; ambiente de homologação.
- Validação da matriz de rastreabilidade antes dos geradores.

## Testes e estado

Inspeção estática executada sobre arquivos do GitHub. Não foram executados login, consulta à base real, testes de navegador, validação de permissões efetivas, exportação ou testes de regressão. Nenhuma mudança no código operacional ou banco nesta etapa. A classificação de disponibilidade acima se refere à existência de estruturas no código, não a completude dos registros reais.
