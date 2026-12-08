# Mapa do atendimento no Infinitum (CRM)

Levantamento só de leitura feito em 08/12/2026 pelo conector MCP do Infinitum. Organização `f454d198-8e34-496e-b834-f24bf11b5ccd`. Nenhum dado pessoal de cliente foi copiado. As contagens de cards são dos cards **ativos** (a listagem não inclui arquivados nem excluídos).

## Resumo

| POP | Fases | Campos | Formulários | Automações | Tags | Cards ativos |
|---|---|---|---|---|---|---|
| 1. Funil de vendas | 10 | 83 | 2 (1 ativo) | 2 (ativas) | 12 | 254 |
| 2. Ativação do cliente | 10 | 45 | 1 | 4 (ativas) | 12 | 10 |
| 3. Suporte ao cliente | 6 | 26 | 1 | 0 | 12 | 1 |
| 10. Inventário e divórcio em cartório | 13 | 50 | 1 | 3 (ativas) | 0 | 0 |
| Cadastro Clientes | — | 31 | — | — | — | — |
| Cadastro Casos | — | 16 | — | — | — | — |

Observações gerais:
- Nenhuma fase tem SLA/prazo configurado. O único dado de prazo devolvido é `due_date_settings` (`overdue_auto_move_enabled: false`, `overdue_target_phase_id: null`), presente só em algumas fases (indicado abaixo); nas demais o campo nem vem. Prazos existem apenas como **campos** do tipo `due_date`.
- As 4 esteiras usam o tipo de campo `due_date` para datas que controlam atraso (consulta, retorno, cobrança, boas-vindas, prazo de resposta).
- `allow_direct_cards: true` só na primeira fase de cada POP (é onde o card pode nascer).

### Pontos de atenção encontrados
1. **Funil: motivo de perda com field_id divergente.** O settings comercial aponta `loss_reason_field_id: "motivo"`, mas o campo da fase PERDIDO é `motivo_da_perda` (id `3f6e63b6-…`). Se o relatório de perdas do Infinitum ler pelo settings, pode não encontrar o motivo. `deal_value_field_id: "valor_total_do_contrato"` bate com o campo da fase 03.
2. **Funil, fase 01: campos do formulário "Check-up do Professor" são obrigatórios no card.** Os campos `form_eaaa0387_1` a `_6` e `_8` (Nome, WhatsApp, Onde dá aula, Etapa, Idade, Baixou o CNIS, Autorização) ficaram com `required: true` na fase 01, enquanto no formulário estão como não obrigatórios. Pela regra `infinitum-estrutura-crm.md` (campo obrigatório trava a API), isso pode travar a criação/movimentação de card de lead pela API ou pelo Inbox. Conferir.
3. **Funil: dois formulários iniciais (form_mode=create) na fase 01**: "Check-up do Professor" (ativo, criado 08/12/2026) e "Fale com o escritório" (inativo). Coerente com a regra de um só formulário inicial ativo por quadro: o "Fale com o escritório" (que é o embutido no site /contato) está **desativado**.
4. **Suporte ao cliente** é do setor "comercial" com template `crm-comercial` e motivos de perda genéricos do modelo (Valor, Solução, Concorrência…), sem fase de perda nem de ganho configurada. Sem automações.
5. **Ativação:** campo "Encaminhar para" tem a opção "Ainda não" e 4 destinos; cada destino tem automação que move o card para CONCLUÍDO e cria o card no POP de destino (4. Administrativo `34a2f7e1-…`, 5. Processos judiciais `387dee59-…`, 10. Inventário). Os POPs 4 e 5 não foram mapeados aqui (fora do pedido).
6. **10. Inventário:** a descrição da fase "07. Andamento" fala em "Exigências do cartório, alvarás" e o campo diz "Exigências do juízo ou do cartório" (resquício de quando o POP incluía judicial). Os motivos de arquivamento e de desistência têm as mesmas opções (copiadas).
7. Os cadastros Clientes e Casos têm opções de "Área do Direito" diferentes das usadas nos POPs (POPs: "Previdenciário (RGPS)", "Servidor público (RPPS)", "Família e sucessões", "Saúde", "Militar"…; Casos: "Previdenciário", "Família e Sucessões", "Criminal", "Empresarial", "Consumidor", "Administrativo"). O campo "Origem da pessoa/lead" do cadastro Clientes tem 7 opções genéricas, diferentes do "Origem do lead" do Funil (10 opções, com "Funil de professores").

---

## 1. Funil de vendas

- **id:** `d8bb7003-bb31-4826-b7ed-4205a1642c8d` — cor `#EC4899` — setor `comercial` — tipo "" — ativo, não restrito — `unique_field` vazio.
- **Descrição:** "Leads do marketing digital: do primeiro contato até o contrato assinado."
- **Settings comerciais (template `crm-comercial`):**
  - `deal_value_field_id`: `valor_total_do_contrato`
  - `loss_reason_field_id`: `motivo` (ver ponto de atenção 1)
  - `loss_reasons`: Valor – achou caro; Sem viabilidade jurídica; Já tem advogado ou ação; Prefere esperar o INSS; Timing / sem condições agora; Não respondeu; Outro
  - `lost_phase_ids`: PERDIDO (`d130d729-a174-45e3-a2f2-49133cb54aa7`)
  - `won_phase_ids`: FECHADO (`0f921688-c79d-4e19-bbcb-cf5bec4f4318`)
  - `require_contact_on_create`: false

### 1.1 Fases (em ordem)

| Pos. | Fase | id | Cor | Conclusão? | Card direto? | Prazo/SLA | Cards ativos | Descrição |
|---|---|---|---|---|---|---|---|---|
| 0 | 01. Lead | `af1360bc-2a7a-4309-82b1-8cbf56792294` | #06B6D4 | Não | Sim | sem SLA; due_date_settings: auto-mover atrasado = não | 139 | Primeiro contato e triagem: benefício, situação no INSS e viabilidade. Só leads do marketing digital. |
| 1 | 02. Consulta agendada | `922cfdae-efe5-4403-b0d6-c7af9fa56fc5` | #8B5CF6 | Não | Não | sem SLA | 29 | Consulta marcada e documentos pedidos para a consulta. |
| 2 | 03. Consulta realizada / proposta | `2491fda5-8910-4c84-a3c2-e4f8baf42418` | #1E3A8A | Não | Não | sem SLA | 3 | Resultado da consulta, viabilidade e proposta de honorários. Proposta não promete resultado. |
| 3 | 04. Follow up | `f66f5ceb-dd5d-40ca-9603-e89a535051cc` | #F59E0B | Não | Não | sem SLA | 2 | Retornos com quem recebeu a proposta e ainda não decidiu. |
| 4 | 05. Dados e kit do cliente | `9204c0ee-b121-4b12-b7c1-2a226e4e81fd` | #3B82F6 | Não | Não | sem SLA | 1 | Dados pessoais, representante legal e kit do cliente. O CPF é obrigatório: é ele que evita ficha em dobro. |
| 5 | 06. Revisão do kit | `3d444ebc-ad16-4f7e-bd44-1b10e3dcbad7` | #3B82F6 | Não | Não | sem SLA | 0 | Conferência do kit pela advogada antes do envio ao cliente. |
| 6 | 07. Documentos enviados | `82383b84-d808-44fb-acae-4873b4bd1459` | #06B6D4 | Não | Não | sem SLA | 1 | Acompanhamento das assinaturas. |
| 7 | 08. Contrato assinado | `d9ed6d31-8d73-4f74-95de-1593b11d419a` | #84CC16 | Não | Não | sem SLA; due_date_settings: auto-mover = não | 0 | Contrato assinado. Antes de marcar "Cadastrar o cliente automaticamente?" = Sim, procure o CPF em Clientes: só marque Sim se o cliente ainda não tiver ficha (se já tiver, vincule a ficha existente no campo Cliente). Com Sim, a ficha é criada com os dados da fase 05. |
| 8 | FECHADO | `0f921688-c79d-4e19-bbcb-cf5bec4f4318` | #10B981 | **Sim** (ganho) | Não | sem SLA; due_date_settings: auto-mover = não | 7 | Contrato assinado. O card da Ativação do cliente é criado pela automação. |
| 9 | PERDIDO | `d130d729-a174-45e3-a2f2-49133cb54aa7` | #EF4444 | **Sim** (perda) | Não | sem SLA; due_date_settings: auto-mover = não | 72 | Lead que não fechou. |

Total de cards ativos no Funil: 254.

### 1.2 Campos (83, todos ativos, sem condições de visibilidade)

Coluna "Form." = `is_form_field` (campo criado pelo formulário).

#### Fase 01. Lead

| Pos. | Rótulo | field_id | id | Tipo | Obrig. | Form. | Opções / configuração |
|---|---|---|---|---|---|---|---|
| 1 | Qual seu nome completo? | nome_completo | cc2e4565-0b55-4336-9895-09830a5c4632 | short_text | Sim | Não |  |
| 3 | Origem do lead | origem_do_lead | f01a2be3-cd0f-41b6-b39f-6b937de78fbd | select | Sim | Não | Já sou cliente; Indicação; WhatsApp / LiderHub; Instagram / Meta; Google; Site do escritório; Parceiro; Palestra ou evento; Outros; Funil de professores |
| 4 | E-mail | email | 9f7b137d-f575-4244-a33b-7942b96a0b5d | email | Não | Não |  |
| 4 | Quem indicou / parceiro | quem_indicou | 0330edf3-502e-4adf-8e2e-219ba4dc2e76 | short_text | Não | Não |  |
| 5 | Benefício ou assunto | beneficio | 83cce6a7-8a5f-47cf-8277-743bcdd5cd2d | select | Sim | Não | Aposentadoria por idade urbana; Aposentadoria por idade rural; Aposentadoria híbrida; Aposentadoria por tempo de contribuição (regras de transição); Aposentadoria especial; Aposentadoria da pessoa com deficiência; Aposentadoria do professor; Auxílio por incapacidade temporária; Aposentadoria por incapacidade permanente; Auxílio-acidente; BPC/LOAS – pessoa idosa; BPC/LOAS – pessoa com deficiência; Salário-maternidade; Pensão por morte; Auxílio-reclusão; Revisão de benefício; Restabelecimento de benefício cessado; Planejamento previdenciário; CTC / averbação de tempo; Servidor público (RPPS); Professor – progressão na carreira; Retificação / acerto de CNIS; Abono de permanência (RPPS); Isenção de imposto de renda (doença grave); Acréscimo de 25%; Prorrogação de benefício por incapacidade; Trabalhista; Direito da saúde; Outro |
| 6 | Situação no INSS | situacao_no_inss | 538c582f-5876-4cbb-b364-035212fff399 | radio_horizontal | Sim | Não | Ainda não pediu; Pedido em análise; Indeferido; Benefício cessado; Concedido – quer revisar; Não se aplica |
| 7 | NB ou protocolo do INSS | nb_ou_protocolo | c6054db1-6a24-4bc2-9a04-e015dbd58886 | short_text | Não | Não |  |
| 8 | Data da decisão do INSS (o prazo de recurso é conferido pela advogada) | data_decisao_inss | 76b90a77-c015-48d3-bc75-20375f5da373 | date | Não | Não |  |
| 8 | Área | area_do_direito | e8050bb7-ae36-401c-b366-f3d963905c8e | select | Não | Não | Previdenciário (RGPS); Servidor público (RPPS); Trabalhista; Cível; Família e sucessões; Saúde; Tributário; Militar |
| 9 | Data de nascimento | data_nascimento_lead | cf073060-dab6-4cd8-8598-f811f90d6fda | date | Não | Não |  |
| 10 | Cidade / UF | cidade_uf | c66c6bf9-51c4-4a84-bc52-6b47dd0f3d8f | short_text | Não | Não |  |
| 11 | Tem tempo de trabalho rural? | tempo_rural | 6b969251-4afb-46cd-b808-ab6ac659cab6 | radio_horizontal | Não | Não | Sim; Não; Não sabe |
| 12 | Tem doença ou deficiência que limita o trabalho? | doenca_deficiencia | 6e93cb23-cfd9-4374-af57-d17c213dcbaa | radio_horizontal | Não | Não | Sim; Não |
| 13 | Descrição do caso | descricao_do_caso | 65fc4d6b-cd21-4d2d-9b50-7327dade8e1e | long_text | Não | Não |  |
| 14 | Temperatura | temperatura | 31af60a5-b80f-434a-8384-79486f179ef7 | radio_horizontal | Sim | Não | 🥶 FRIO; 🙃 MORNO; 🥵 QUENTE |
| 15 | Qualificação do lead | qualificacao_do_lead | c99fc04e-df7a-4727-a733-f3d01b59e40b | select | Sim | Não | Lead muito bom; Lead qualificado; Lead morno; Lead frio; Apenas dúvida; Lead não qualificado |
| 16 | O caso é viável para o escritório? | caso_viavel | 063c3036-37cd-4c1b-88db-1c8073b745e1 | radio_horizontal | Não | Não | Sim; Não; Precisa de consulta |
| 17 | Arquivos do cliente (CNIS, carta do INSS, laudos) | arquivos_do_cliente | 17addcd4-eea1-4187-9fbb-b6363c3ef841 | attachment | Não | Não | {"accepted_types": [".pdf", ".doc", ".docx", "image/*"], "allow_multiple": true, "max_files": 10, "max_size_mb": 25} |
| 1001 | Nome | form_eaaa0387_1 | 7d34b360-b311-4332-afe0-17cede7e71df | short_text | Sim | Sim |  |
| 1002 | Regime previdenciário | regime_previdenciario | 7ca8cefa-f747-4832-9866-5d5f37518edf | select | Não | Não | RGPS (INSS); RPPS – Município de Patos de Minas (IPREM); RPPS – Estado de Minas Gerais; RPPS – Estado de São Paulo (SPPREV); RPPS – Estado do Rio de Janeiro |
| 1002 | WhatsApp com DDD | form_eaaa0387_2 | dac31baf-c9d2-4e72-b5fe-fff484f79537 | phone | Sim | Sim |  |
| 1003 | Onde você dá ou deu aula? | form_eaaa0387_3 | 06721513-fe8a-4bac-8f63-a0ea60fad5e2 | radio | Sim | Sim | Rede particular; Rede pública (concursado); As duas; Contrato temporário; Já me aposentei |
| 1004 | Em qual etapa? | form_eaaa0387_4 | f8f5b5bb-0f0c-4fed-a999-43f971638aae | radio | Sim | Sim | Educação infantil; Ensino fundamental; Ensino médio; Ensino superior; Mais de uma |
| 1005 | Idade | form_eaaa0387_5 | 6d21017b-80eb-4129-9c93-68298de4d576 | radio | Sim | Sim | Até 45 anos; 46 a 50; 51 a 55; 56 a 60; Mais de 60 |
| 1006 | Você já baixou o seu CNIS? | form_eaaa0387_6 | 1a2db6d1-ee9f-4e28-aa62-4c04fa0e1a1a | radio | Sim | Sim | Sim; Não, preciso de ajuda |
| 1007 | O que você quer saber primeiro? | form_eaaa0387_7 | 365a44e2-d78d-4d96-9b3e-8e91a788e092 | long_text | Não | Sim |  |
| 1008 | Autorização | form_eaaa0387_8 | f8097488-808e-4db8-b743-48291dc6d0fc | checkbox | Sim | Sim | Autorizo o uso destas informações e do meu CNIS para a análise e o contato da equipe pelo WhatsApp. |

#### Fase 02. Consulta agendada

| Pos. | Rótulo | field_id | id | Tipo | Obrig. | Form. | Opções / configuração |
|---|---|---|---|---|---|---|---|
| 1 | Data e hora da consulta | data_da_consulta | e980b967-3602-4a6b-ac85-798b192a7902 | due_date | Sim | Não |  |
| 2 | Formato da consulta | formato_da_consulta | 20913e42-caae-4983-beb4-e40cc424fbe0 | radio_horizontal | Sim | Não | Presencial; Online – Meet |
| 3 | Link da reunião | link_da_reuniao | c314ff24-5708-45a0-aa91-0ad2782b140e | url | Não | Não |  |
| 4 | Advogada(o) da consulta | advogado_da_consulta | cdb8edd5-12ee-439a-9d1c-4401817838c1 | assignee_select | Não | Não |  |
| 5 | Documentos pedidos para a consulta | documentos_para_consulta | ab27d398-cf02-47df-b130-e7bc0d8c818f | checklist_vertical | Não | Não | CNIS; Carta de indeferimento ou decisão do INSS; Cópia do processo administrativo; CTPS; PPP / LTCAT; Laudos, exames e receitas; CadÚnico atualizado; Documentos rurais; Certidões de nascimento, casamento ou óbito; Documento com foto e comprovante de residência |
| 6 | Confirmação da consulta enviada em | confirmacao_enviada_em | 271ac779-c52f-422a-a9e2-9e0a49d4a440 | date | Não | Não |  |
| 7 | Anotações do agendamento | anotacoes_agendamento | 8d2d6dcd-3f4c-4db7-bfbe-6bd4b53bf3f1 | long_text | Não | Não |  |

#### Fase 03. Consulta realizada / proposta

| Pos. | Rótulo | field_id | id | Tipo | Obrig. | Form. | Opções / configuração |
|---|---|---|---|---|---|---|---|
| 1 | Síntese do atendimento | sintese_do_atendimento | 92d7aef3-c405-43db-8512-fcd7dadf77b1 | long_text | Não | Não |  |
| 2 | Link da gravação ou do cálculo | link_gravacao_calculo | 981292bc-e7d0-4115-aa9d-83c94a577a86 | url | Não | Não |  |
| 3 | Viabilidade | viabilidade | 8c420447-8682-4386-88f1-637c969eb93e | radio_horizontal | Sim | Não | Viável; Viável com ressalvas; Inviável |
| 4 | Via indicada | via_indicada | 0362b3b3-e31e-45fb-8d0e-227caa0e57a6 | radio_horizontal | Sim | Não | Requerimento administrativo no INSS; Recurso ao CRPS; Ação judicial; Administrativo e depois judicial |
| 5 | Proposta enviada em | proposta_enviada_em | a174718c-0323-4f48-ab3e-b4b0e2f27341 | date | Não | Não |  |
| 6 | Resultado da proposta | resultado_da_proposta | dbd683d1-ef41-4732-b08d-0fb49d43eb14 | radio_horizontal | Sim | Não | Fechou; Não fechou; Aguardando resposta |
| 7 | Modelo de honorários | modelo_de_honorarios | f111dbaf-baaa-4da1-9005-13e81d7390b4 | select | Não | Não | Aposentadoria – 30% dos atrasados + 30% das 12 primeiras parcelas; Incapacidade / BPC / pensão – 30% dos atrasados no contrato, parcelas em termo aditivo; Salário-maternidade – 30% do proveito com 13º, só no êxito; Revisão – R$ 900,00 iniciais + êxito; Valor fixo – consulta, planejamento, CTC, busca de documentos; Trabalhista – conforme contrato; Outro |
| 8 | Termo aditivo de parcelas? | termo_aditivo | b4ba61f2-a7b7-45fe-8929-f5522e6922ab | radio_horizontal | Não | Não | Sim; Não |
| 9 | Honorários iniciais | honorarios_iniciais | 0e63a188-6dcc-4c83-94a3-125eb4e3b2b6 | currency | Não | Não | {"currency": "BRL", "decimals": 2, "locale": "pt-BR", "min": 0} |
| 10 | Honorários de êxito (%) | honorarios_exito | d990a7ac-b01c-4db9-a89c-c7c1ac2d3485 | number | Não | Não | {"precision": 0, "step": 1} |
| 11 | Nº de parcelas mensais do benefício | parcelas_do_beneficio | a1acd78e-5936-4c9b-8a85-eb5726787ed6 | number | Não | Não | {"precision": 0, "step": 1} |
| 11 | Valor estimado do contrato (exigido para registrar o ganho) | valor_total_do_contrato | cc0430a2-1e5a-41d2-a7bc-d66f9d26f1ea | currency | Não | Não | {"currency": "BRL", "decimals": 2, "locale": "pt-BR", "min": 0} |
| 12 | Consulta e cálculo | consulta_e_calculo | 56eea9ef-a141-4e1e-bef4-200b872df38a | select | Não | Não | Isenta – contratou; Cobrada R$ 350,00; Cobrada R$ 500,00 com cálculos; Retorno sem custo |
| 13 | Objeções | objecoes | b0e5bcfa-54a7-4dc7-baee-fab1b6d007b8 | select | Não | Não | Não compareceu à consulta; Já possui ação ou advogado; Caso sem viabilidade jurídica; Vai pensar; Vai falar com a família; Achou caro; Prefere tentar sozinho no INSS; Não respondeu mais; Outros |
| 14 | Anotações da consulta | anotacoes_consulta | ba80d93b-40b3-458f-b255-69469e69bcbc | long_text | Não | Não |  |

#### Fase 04. Follow up

| Pos. | Rótulo | field_id | id | Tipo | Obrig. | Form. | Opções / configuração |
|---|---|---|---|---|---|---|---|
| 1 | Data do retorno com o lead | data_do_retorno | c2c32d7f-b890-4d82-9e58-60106ba87f95 | due_date | Sim | Não |  |
| 2 | Checklist do follow up | checklist_follow_up | 0783ffae-f4b5-4f1b-bdbf-0118eb4b43a0 | checklist_vertical | Sim | Não | Tirar dúvidas da proposta; Tratar as objeções; Rever forma de pagamento |
| 3 | Quantos follow-ups já foram feitos? | quantos_follow_ups | 2a6433a0-4f45-45dc-a164-957f1820f4a2 | select | Sim | Não | 1; 2; 3; 4; 5; 6; 7; 8; 9; 10 |
| 4 | Follow-up enviado em | follow_up_enviado_em | 8e35c39c-1a30-4819-99bf-23d13219e7da | date | Não | Não |  |
| 5 | Anotações do follow up | anotacoes_follow_up | c4d6e40e-7fd0-4ed6-95c9-3e8c08f47b65 | long_text | Não | Não |  |

#### Fase 05. Dados e kit do cliente

| Pos. | Rótulo | field_id | id | Tipo | Obrig. | Form. | Opções / configuração |
|---|---|---|---|---|---|---|---|
| 1 | Confirme o nome completo | confirme_nome_completo | ebd66222-91b9-4ef2-9df2-f7e487158030 | short_text | Sim | Não |  |
| 2 | CPF | cpf | 0ee97df7-725a-4ca9-b1c0-2a55f38aff34 | cpf | Sim | Não |  |
| 3 | RG | rg | 81ceea47-14f9-494d-a2ac-111f15cc8fb5 | short_text | Não | Não |  |
| 4 | NIT / PIS | nit_pis | 12c5ee89-4f0a-4452-9083-eed239c2e952 | short_text | Não | Não |  |
| 5 | Confirme a data de nascimento | data_nascimento | b547bf68-663d-4466-82b5-8ecaaba31909 | date | Não | Não |  |
| 6 | Estado civil | estado_civil | 73a42e87-b9c8-44c8-bd54-37570fd23759 | select | Não | Não | Solteiro(a); Casado(a); União estável; Viúvo(a); Separado(a); Divorciado(a) |
| 7 | Profissão | profissao | 883ffcfd-509f-44cd-8524-4605e4002f25 | short_text | Não | Não |  |
| 8 | Nacionalidade | nacionalidade | 766307d0-a2cf-416b-90f2-fe9d38aaa22d | select | Não | Não | Brasileira; Estrangeira |
| 9 | Endereço completo com CEP | endereco_completo | ac44b1b1-7d6b-404e-87cd-c7fb607fffaf | long_text | Sim | Não |  |
| 10 | Representante legal | representante_legal | ad04a35e-4e2e-45cc-bd16-d355a5997176 | radio_horizontal | Sim | Não | Não há; Genitor(a) de menor; Curador(a); Tutor(a); Procurador(a) |
| 11 | Nome do representante | nome_do_representante | e1228be9-8ebf-449e-8220-b36e6351ea53 | short_text | Não | Não |  |
| 12 | CPF do representante | cpf_do_representante | 2d016ed3-8879-440b-83d6-70445d896a40 | cpf | Não | Não |  |
| 13 | Documento da representação (curatela, certidão de nascimento, procuração) | documento_da_representacao | 53068e97-40aa-4911-9c8c-02637e7a7dd9 | attachment | Não | Não | {"accepted_types": [".pdf", ".doc", ".docx", "image/*"], "allow_multiple": true, "max_files": 10, "max_size_mb": 25} |
| 14 | Kit do cliente | kit_do_cliente | a8ad758e-98e1-406d-87b3-a8d3a481bf58 | checklist_vertical | Sim | Não | Kit gerado: procuração, contrato, termo aditivo (se houver), declaração de hipossuficiência e termo de representação do INSS; Nome do cliente em caixa alta e negrito, inclusive nas assinaturas; Dados conferidos com o RG ou a declaração do INSS; Procuração eletrônica pedida no Meu INSS (o cliente precisa aprovar) |
| 15 | Anotações dos dados | anotacoes_dados | b3d514eb-76c4-43a0-9fc0-accd5c66cba8 | long_text | Não | Não |  |

#### Fase 06. Revisão do kit

| Pos. | Rótulo | field_id | id | Tipo | Obrig. | Form. | Opções / configuração |
|---|---|---|---|---|---|---|---|
| 1 | Kit revisado pela advogada? | kit_revisado | 0fee0f67-aff9-4de4-863a-16b429bd8fcd | radio_horizontal | Sim | Não | Sim; Não |
| 2 | O que corrigir | o_que_corrigir | 300dc80e-075d-4a99-8e7f-87204985400d | long_text | Não | Não |  |
| 3 | Link da pasta do cliente | link_da_pasta | 00ed326d-bc5f-4220-8220-574ff83f128e | url | Não | Não |  |
| 4 | Anotações da revisão | anotacoes_revisao | 51b7cfd0-24ef-4caa-a31c-bf4502a0f903 | long_text | Não | Não |  |

#### Fase 07. Documentos enviados

| Pos. | Rótulo | field_id | id | Tipo | Obrig. | Form. | Opções / configuração |
|---|---|---|---|---|---|---|---|
| 1 | Forma de assinatura | forma_de_assinatura | 40549f67-7644-42d5-a881-6e3cb69fd2ae | radio_horizontal | Não | Não | Presencial; Digital – ZapSign |
| 2 | Link de assinatura | link_de_assinatura | 96f56815-a6cd-4666-8c4b-5c625fabe442 | url | Não | Não |  |
| 3 | Assinou os documentos? | assinou | 388b50c8-d808-4dd3-ab8c-32af28cde270 | radio_horizontal | Não | Não | Sim; Não |
| 4 | Anotações das assinaturas | anotacoes_assinaturas | 08dafa72-77e2-4669-88c1-70954970b7df | long_text | Não | Não |  |

#### Fase 08. Contrato assinado

| Pos. | Rótulo | field_id | id | Tipo | Obrig. | Form. | Opções / configuração |
|---|---|---|---|---|---|---|---|
| 0 | Cliente (cadastro) | cliente_cadastro | cbc9d7eb-1edd-44e8-b2d4-b17dc716a77a | database | Não | Não | Cadastro 282135db-4615-49cc-80bf-c765484782d7; campos ligados: Nome, Situação, Data de encerramento, E-mail, Telefone, Documento, CPF/CNPJ, Empresa, Cargo, Origem da pessoa/lead, Status, Anotações Gerais, Data de nascimento, Data do primeiro contato, Senha GOV, NIT, Filiação, Estado civil, Profissão, Nacionalidade, NB, Rua/Avenida, Pessoa física, Pessoa Jurídica, Sexo, Celular, CEP, Estado, Cidade, País, Bairro |
| 1 | Contrato, procuração, termo aditivo e declarações assinados | documentos_assinados | 531544ff-62c9-4514-9fbd-9ab738ee342a | attachment | Sim | Não | {"accepted_types": [".pdf", ".doc", ".docx", "image/*"], "allow_multiple": true, "max_files": 10, "max_size_mb": 25} |
| 2 | Cadastrar o cliente automaticamente? | cadastrar_cliente_auto | 99828d34-ad84-4da1-8fd5-a1c0fe729999 | radio_horizontal | Não | Não | Sim; Não |
| 3 | Data do atendimento (base da distribuição em até 10 dias) | data_do_atendimento | f15738b1-3122-4642-a111-60680dc8e775 | date | Sim | Não |  |
| 4 | Anotações do contrato | anotacoes_contrato | a2594f38-dc59-49ef-af37-edf109bd7b67 | long_text | Não | Não |  |

#### Fase PERDIDO

| Pos. | Rótulo | field_id | id | Tipo | Obrig. | Form. | Opções / configuração |
|---|---|---|---|---|---|---|---|
| 1 | Motivo da perda | motivo_da_perda | 3f6e63b6-b729-4ad2-815b-30eeb14cb47c | select | Sim | Não | Valor – achou caro; Sem viabilidade jurídica; Já tem advogado ou ação; Prefere esperar o INSS; Timing / sem condições agora; Não respondeu; Outro |

Fases FECHADO: sem campos. Contagem por fase: 01=27, 02=7, 03=15, 04=5, 05=15, 06=4, 07=4, 08=5, PERDIDO=1.

### 1.3 Formulários

**a) "Check-up do Professor"** — id `eaaa0387-c099-494a-bd2e-107a11e68781` — **ATIVO** — `form_mode: create` na fase 01 (é o **formulário inicial** em uso) — criado e alterado em 08/12/2026 — link público `https://crm.infinitum.app.br/public/forms/21ba0842-955c-41f6-bdb8-aaecf2d67723` — botão "Enviar" (#3b82f6) — `advance_on_submit: false`.

Descrição do formulário: "Porque cada ano de magistério conta. / O INSS calcula a sua aposentadoria pelo CNIS, por isso conferir esse documento é o primeiro passo. São 7 perguntas curtas (cerca de 2 minutos) e as respostas ficam só com o escritório. / O CNIS não é enviado por aqui: depois de responder, a equipe do Silva e Araújo chama você no WhatsApp (34) 99643-0838 para receber o documento."

| Pos. | Pergunta | Tipo | Obrig. no form | Opções / placeholder |
|---|---|---|---|---|
| 1 | Nome | short_text | Não | "Seu nome completo" |
| 2 | WhatsApp com DDD | phone | Não | "(34) 99999-9999" |
| 3 | Onde você dá ou deu aula? | radio | Não | Rede particular; Rede pública (concursado); As duas; Contrato temporário; Já me aposentei |
| 4 | Em qual etapa? | radio | Não | Educação infantil; Ensino fundamental; Ensino médio; Ensino superior; Mais de uma |
| 5 | Idade | radio | Não | Até 45 anos; 46 a 50; 51 a 55; 56 a 60; Mais de 60 |
| 6 | Você já baixou o seu CNIS? | radio | Não | Sim; Não, preciso de ajuda |
| 7 | O que você quer saber primeiro? | long_text | Não | "Sua resposta" |
| 8 | Autorização | checkbox | Não | Autorizo o uso destas informações e do meu CNIS para a análise e o contato da equipe pelo WhatsApp. |

Tags aplicadas pelo formulário: as 12 tags do POP (lista em 1.5).

**b) "Fale com o escritório"** — id `8f8d1b85-fcc8-4645-b697-a05f97658e27` — **INATIVO** — `form_mode: create` na fase 01 — criado 01/11/2026, alterado 08/12/2026 — link `https://crm.infinitum.app.br/public/forms/071078fd-a716-453e-9c2f-9d14c3ef00ad` — botão "Enviar minha mensagem" (#002657).

Descrição: "Deixe seus dados e um resumo da sua situação. A equipe do Silva e Araújo Advogados retorna pelo WhatsApp em horário comercial."

| Pos. | Pergunta | Tipo | Obrig. | Opções / placeholder |
|---|---|---|---|---|
| 1 | Seu nome completo | text | Sim | "Como está no seu documento" |
| 2 | Seu WhatsApp | phone | Não | "(34) 99999-9999" |
| 3 | Cidade onde mora | text | Não | "Ex.: Patos de Minas/MG" |
| 4 | Sobre qual assunto você quer falar? | select | Não | Aposentadoria; Aposentadoria do professor; Auxílio-doença ou incapacidade; BPC/LOAS; Salário-maternidade; Trabalho rural; Pensão por morte; Servidor público; Revisão de benefício; Planejamento previdenciário; Isenção de IR por doença grave; Trabalhista; Família e sucessões; Plano de saúde e saúde; Outro assunto |
| 5 | Conte em poucas palavras a sua situação | textarea | Não | "Ex.: tive o benefício negado pelo INSS em setembro" |
| 6 | Autorização de contato | checkbox | Não | Autorizo o escritório Silva e Araújo Advogados a usar estes dados para responder ao meu contato (LGPD). |

Tags aplicadas: as 12 tags do POP.

### 1.4 Automações (2, ambas ativas)

**a) "Cadastrar cliente automaticamente"** — id `d0296d25-8ad0-4647-afe6-86eac7b370ff` — ATIVA — criada 01/11/2026, alterada 01/11/2026.
- Descrição: "\"Cadastrar o cliente automaticamente?\" = Sim na fase 08: cria a ficha em Clientes com os dados da fase 05."
- **Gatilho:** `field_updated` na fase 08. Contrato assinado (`d9ed6d31-…`), campo "Cadastrar o cliente automaticamente?" (`99828d34-ad84-4da1-8fd5-a1c0fe729999`) `equals` "Sim" (modo de correspondência: any).
- **Ação:** `create_database_record` no cadastro **Clientes** (`282135db-…`), título `{{card.fields.confirme_nome_completo}}`, com os mapeamentos:

| Campo do cadastro Clientes | Origem |
|---|---|
| Nome (`a7b93e8e-…`) | `{{card.fields.confirme_nome_completo}}` |
| CPF/CNPJ (`7871eb4c-…`) | `{{card.fields.cpf}}` |
| Telefone (`bbb7aabf-…`) | `{{card.fields.whatsapp}}` |
| E-mail (`09780e3d-…`) | `{{card.fields.email}}` |
| Documento (`314ff0a3-…`) | `{{card.fields.rg}}` |
| NIT (`24cf99cd-…`) | `{{card.fields.nit_pis}}` |
| Data de nascimento (`503907cb-…`) | `{{card.fields.data_nascimento}}` |
| Estado civil (`7e3d46a4-…`) | `{{card.fields.estado_civil}}` |
| Profissão (`b2bf0e93-…`) | `{{card.fields.profissao}}` |
| Nacionalidade (`735b14c2-…`) | `{{card.fields.nacionalidade}}` |
| Situação (`c1f5d904-…`) | fixo "Ativo" |
| Status (`a635a7be-…`) | fixo "Cliente" |
| Anotações Gerais (`877e9c22-…`) | `{{card.fields.endereco_completo}}` |

Observação: a origem `{{card.fields.whatsapp}}` não corresponde a nenhum field_id dos 83 campos do Funil (o telefone do lead está no campo do formulário `form_eaaa0387_2` ou não existe como `whatsapp`). O telefone provavelmente não é levado à ficha (coerente com a regra "telefone não vai").

**b) "Funil → Ativação do cliente"** — id `533b6bc3-2cbc-44ee-8a5a-7352cc90e16c` — ATIVA — criada 01/11/2026, alterada 02/11/2026.
- Descrição: "Card entra em FECHADO: cria o card na fase 01 da 2. Ativação do cliente com os dados do Funil."
- **Gatilho:** `phase_changed`, direção `entered`, fase FECHADO (`0f921688-…`).
- **Ação:** `create_card` no POP 2. Ativação do cliente (`aa494f3e-…`), fase 01. Recebimento do comercial (`304684fa-…`), com os mapeamentos (campo da Ativação ← origem no Funil):

| Campo na Ativação | Origem no Funil |
|---|---|
| @title | `{{card.title}}` |
| area_do_direito | `{{card.fields.area_do_direito}}` |
| beneficio | `{{card.fields.beneficio}}` |
| cliente | `{{card.fields.cliente_cadastro}}` |
| consulta_e_calculo | `{{card.fields.consulta_e_calculo}}` |
| cpf | `{{card.fields.cpf}}` |
| data_do_atendimento | `{{card.fields.data_do_atendimento}}` |
| documentos_pedidos | `{{card.fields.documentos_para_consulta}}` |
| email | `{{card.fields.email}}` |
| honorarios_contratados | `{{card.fields.modelo_de_honorarios}}` |
| honorarios_exito | `{{card.fields.honorarios_exito}}` |
| honorarios_iniciais | `{{card.fields.honorarios_iniciais}}` |
| link_da_pasta | `{{card.fields.link_da_pasta}}` |
| nome_do_cliente | `{{card.fields.confirme_nome_completo}}` |
| parcelas_do_beneficio | `{{card.fields.parcelas_do_beneficio}}` |
| quem_indicou | `{{card.fields.quem_indicou}}` |
| regime_previdenciario | `{{card.fields.regime_previdenciario}}` |
| resumo_do_caso | `{{card.fields.sintese_do_atendimento}}` |
| telefone | `{{card.fields.whatsapp}}` (não existe campo `whatsapp` no Funil) |
| termo_aditivo | `{{card.fields.termo_aditivo}}` |
| valor_estimado | `{{card.fields.valor_total_do_contrato}}` |
| via_indicada | `{{card.fields.via_indicada}}` |

Não há automação de movimentação entre as fases 01 a 08 do Funil, nem automação ligada à fase PERDIDO.

### 1.5 Tags (12, todas ativas, criadas em 02/11/2026)

| Tag | id | Cor |
|---|---|---|
| APOSENTADORIA | `2b5c07e3-de47-4d7d-8f00-3154c8b9d441` | #3B82F6 |
| BPC/LOAS | `45fa790d-76e9-43c7-89a0-9430116c6f57` | #F59E0B |
| INCAPACIDADE | `eb3d2d62-413d-47ad-9cb3-2139f7079d7c` | #EF4444 |
| PCD | `5f6ef5d6-57c3-4821-a27f-0846d07aa8ce` | #8B5CF6 |
| PENSÃO POR MORTE | `e29a10d9-0c46-43a4-9d3b-70c62f87207a` | #6B7280 |
| PLANEJAMENTO | `b8b507dd-3dee-4366-b029-d24638aba508` | #10B981 |
| REVISÃO | `13b8699c-4a1a-4119-bdd5-7d214c77f007` | #06B6D4 |
| RURAL | `9a059fb3-d258-4491-a398-c3baefa5a4dd` | #84CC16 |
| SALÁRIO-MATERNIDADE | `2b21ed06-d46e-4c60-aac2-4b075e7ab827` | #EC4899 |
| SAÚDE | `71d43ac5-6cec-4580-9ebc-774b82ab3ed7` | #14B8A6 |
| SERVIDOR PÚBLICO | `683fcd6a-7499-4c2d-8f9a-c6b0153f425f` | #1E3A8A |
| TRABALHISTA | `53a0019c-df59-40e8-b847-385cee932ec3` | #F97316 |

Não há tag de professor, auxílio-acidente, família/inventário nem tag de origem por vídeo.

---

## 2. Ativação do cliente

- **id:** `aa494f3e-a456-4b1a-9a8f-05d71cc2ba14` — cor `#19b305` — setor `operacional` — tipo `lead` — ativo, não restrito — settings: nenhum.
- **Descrição:** "Pós-venda do cliente do marketing digital: cadastro, pasta, honorários, documentos e boas-vindas até o jurídico."

### 2.1 Fases (em ordem)

| Pos. | Fase | id | Cor | Conclusão? | Card direto? | Prazo/SLA | Cards ativos | Descrição |
|---|---|---|---|---|---|---|---|---|
| 0 | 01. Recebimento do comercial | `304684fa-8fc7-4c8c-8592-f6f7ba9eaa25` | #EC4899 | Não | Sim | sem SLA | 7 | Card criado pelo Funil quando o contrato é assinado. |
| 1 | 02. Cadastro e pasta | `99d5e376-d033-473d-9a89-1605959d792f` | #8B5CF6 | Não | Não | sem SLA | 0 | Conferir a ficha do cliente e organizar a pasta no Drive. |
| 2 | 03. Honorários | `8e7967e1-2894-4970-bc31-24be7982c018` | #3B82F6 | Não | Não | sem SLA | 0 | Registrar os honorários do contrato e do termo aditivo. |
| 3 | 04. Solicitação de documentos | `301714a2-96e1-4658-959f-0b4665829e53` | #3B82F6 | Não | Não | sem SLA | 1 | Pedir ao cliente os documentos levantados na consulta. |
| 4 | 05. Cobrança de documentos | `e20d8215-44ec-44ee-9d74-137704d0396d` | #06B6D4 | Não | Não | sem SLA | 0 | Até 3 cobranças, com a data da próxima. |
| 5 | 06. Organização dos documentos | `aa0c2eaf-92b6-4257-a440-e8d697d181cf` | #06B6D4 | Não | Não | sem SLA | 2 | Renomear pelo tipo e montar a pasta de distribuição. |
| 6 | 07. Boas-vindas | `fc78d042-0b53-4d41-8af4-82a7a85169c7` | #84CC16 | Não | Não | sem SLA | 0 | Manual do cliente, canais e orientações sobre o INSS. |
| 7 | 08. Encaminhamento ao jurídico | `b8173dd3-1a14-4e67-8275-8a04d49d3828` | #84CC16 | Não | Não | sem SLA (meta de 10 dias só na descrição e em campo de data) | 0 | Abrir o card no procedimento administrativo ou judicial. Meta: até 10 dias corridos do atendimento. |
| 8 | CONCLUÍDO | `3009eb14-ded2-45c0-a2cf-78aa66920c10` | #10B981 | **Sim** | Não | sem SLA | 0 | Ativação concluída e caso encaminhado ao jurídico. |
| 9 | CANCELADO | `85508c69-3ba8-45e9-a9f0-af77475a543b` | #EF4444 | **Sim** | Não | sem SLA | 0 | Ativação interrompida (desistência, troca de advogado). |

Total de cards ativos: 10. Nenhuma fase devolveu `due_date_settings`.

### 2.2 Campos (45, todos ativos, sem condições de visibilidade)

#### Fase 01. Recebimento do comercial (24 campos)

| Pos. | Rótulo | field_id | id | Tipo | Obrig. | Form. | Opções / configuração |
|---|---|---|---|---|---|---|---|
| 0 | Cliente | cliente | 6f260d0f-b775-4b84-bed2-4271985022b0 | database | Não | Sim | Cadastro Clientes 282135db-…; campos ligados: Nome, E-mail, Telefone, CPF/CNPJ (alterado em 08/12/2026) |
| 1 | Nome do cliente | nome_do_cliente | 7556ced7-7ffe-4a0c-abbe-23abfdfdbca7 | short_text | Não | Não | |
| 2 | Telefone / WhatsApp | telefone | 2c9e9377-f373-4f9f-a6e8-c9937cdacfa1 | phone | Não | Não | |
| 3 | E-mail | email | 06e17870-8025-4a59-9819-9d2edf729df9 | email | Não | Não | |
| 4 | CPF | cpf | c9c06493-b22a-411a-8cc4-ec19e176a113 | cpf | Não | Não | |
| 5 | Benefício | beneficio | 8af4d8b2-1495-40f5-a698-26ddde6452d5 | short_text | Não | Não | (texto livre; no Funil é select) |
| 6 | Via indicada | via_indicada | 6b7a32aa-dada-4cf1-ad22-8652eb349c9b | short_text | Não | Não | |
| 7 | Honorários contratados | honorarios_contratados | 217cb763-d952-45ed-8653-21001f8c7a4b | long_text | Não | Não | |
| 7 | Área | area_do_direito | 65743e6f-2f02-4958-99c1-2c3cd43ae35f | select | Não | Não | Previdenciário (RGPS); Servidor público (RPPS); Trabalhista; Cível; Família e sucessões; Saúde; Tributário; Militar |
| 8 | Resumo do caso | resumo_do_caso | 86a2a757-2fe2-48cc-9788-d0b16d55566c | long_text | Não | Não | |
| 8 | Quem indicou / parceiro | quem_indicou | 4245a1db-31b7-4520-aefc-e77f2be766c0 | short_text | Não | Não | |
| 9 | Documentos pedidos na consulta | documentos_pedidos | e6c50449-6057-41a7-babb-381ad84742de | long_text | Não | Não | |
| 10 | Link da pasta do cliente | link_da_pasta | c68353ab-c440-4f17-a54f-c863090d5b7f | url | Não | Não | |
| 11 | Data do atendimento | data_do_atendimento | 02ab08bc-230f-4b7d-857b-70166060850d | date | Não | Não | |
| 12 | Anotações do recebimento | anotacoes_recebimento | 0e6142f1-5888-42ce-a329-d3b46d9b0027 | long_text | Não | Não | |
| 20 | Termo aditivo de parcelas? | termo_aditivo | 029cfea1-bed8-4370-b3b3-402a372084a3 | short_text | Não | Não | |
| 21 | Honorários iniciais | honorarios_iniciais | 61a86321-315f-42c2-9706-869541ec1936 | currency | Não | Não | {"currency":"BRL","decimals":2,"locale":"pt-BR","min":0} |
| 22 | Honorários de êxito (%) | honorarios_exito | 55566020-9bb2-4cab-8416-933ef8a2f69b | number | Não | Não | {"precision":0,"step":1} |
| 22 | DPP ou data do parto (salário-maternidade) | dpp_data_do_parto | 1d48a28c-7917-4a33-a6bc-852d24bdad79 | date | Não | Não | (criado 27/11/2026) |
| 23 | Nº de parcelas mensais do benefício | parcelas_do_beneficio | 9e6332a9-4958-4552-a193-f1a54145a2e7 | number | Não | Não | {"precision":0,"step":1} |
| 24 | Valor estimado do contrato | valor_estimado | 9b27a31b-e55c-4a13-9b5d-6dbc3f78a57f | currency | Não | Não | {"currency":"BRL","decimals":2,"locale":"pt-BR","min":0} |
| 25 | Consulta e cálculo | consulta_e_calculo | 13218cdc-5795-44e9-9bb6-9ed630a4a1f7 | short_text | Não | Não | |
| 26 | Regime previdenciário | regime_previdenciario | e33b7e70-387c-4d47-a6f8-50b08d1a6316 | select | Não | Não | RGPS (INSS); RPPS – Município de Patos de Minas (IPREM); RPPS – Estado de Minas Gerais; RPPS – Estado de São Paulo (SPPREV); RPPS – Estado do Rio de Janeiro |

#### Fase 02. Cadastro e pasta

| Pos. | Rótulo | field_id | id | Tipo | Obrig. | Opções |
|---|---|---|---|---|---|---|
| 1 | Cadastro e pasta | checklist_cadastro_pasta | fb74b9b4-ac4e-446a-aba1-045387324368 | checklist_vertical | Não | Conferir a ficha do cliente em Clientes (criada pelo Funil); Completar com o cliente os dados que faltam (NIT, e-mail, endereço); Senha gov.br registrada somente no cadastro do cliente, nunca no card; Pasta do cliente criada no Drive; Cada arquivo da pasta renomeado pelo tipo |
| 2 | Anotações do cadastro e da pasta | anotacoes_cadastro | fbab9c86-b2dc-4080-ac36-4f1b9f70b81e | long_text | Não | |

#### Fase 03. Honorários

| Pos. | Rótulo | field_id | id | Tipo | Obrig. | Opções |
|---|---|---|---|---|---|---|
| 1 | Honorários | checklist_honorarios | e978c55c-ffaf-4374-a8a2-e6ed2814d618 | checklist_vertical | Não | Honorários do contrato lançados no financeiro; Parcelas do termo aditivo lançadas (se houver); Consulta isenta ou cobrada registrada; Contato do cliente salvo no WhatsApp do escritório |
| 2 | Anotações dos honorários | anotacoes_honorarios | cb8e002e-11a8-4d11-8771-083d27a7d4e3 | long_text | Não | |

#### Fase 04. Solicitação de documentos

| Pos. | Rótulo | field_id | id | Tipo | Obrig. | Opções |
|---|---|---|---|---|---|---|
| 1 | Documentos solicitados | documentos_solicitados | 7a40da53-f082-4138-892c-32c0840d6da5 | long_text | Não | |
| 2 | Solicitação | checklist_solicitacao | b9bc7d45-90bc-4d28-a3cd-89892284f7ef | checklist_vertical | Não | Lista de documentos enviada ao cliente; Pedido de aprovação da procuração eletrônica no Meu INSS |
| 3 | Anotações da solicitação | anotacoes_solicitacao | cc772ffe-b29c-40b8-af5c-cb947720225c | long_text | Não | |

#### Fase 05. Cobrança de documentos

| Pos. | Rótulo | field_id | id | Tipo | Obrig. | Opções |
|---|---|---|---|---|---|---|
| 1 | Cobranças feitas | cobrancas_feitas | 195896ec-fb68-40c9-8185-17ab01c2e213 | checklist_vertical | Não | 1ª cobrança; 2ª cobrança; 3ª cobrança |
| 2 | Próxima cobrança | proxima_cobranca | c521010b-3401-43cb-85f2-64e5dde93e7d | due_date | Não | |
| 3 | Anotações da cobrança | anotacoes_cobranca | 3c0f051b-8f78-4b41-b6c2-58dfb01338de | long_text | Não | |

#### Fase 06. Organização dos documentos

| Pos. | Rótulo | field_id | id | Tipo | Obrig. | Opções |
|---|---|---|---|---|---|---|
| 1 | Organização | checklist_organizacao | 89d0dbfc-e9f2-4255-afbe-ed4755bdc91e | checklist_vertical | Não | Arquivos renomeados pelo tipo; Pasta de distribuição administrativa montada (PDF até 5.000 KB); Pasta DISTRIBUICAO JUDICIAL montada (PDF até 11.000 KB); PDFs testados no Acrobat; Faltou documento: comercial avisado |
| 2 | CNIS auditado? | cnis_auditado | 692b7cbe-196b-4657-9a2e-e6fa9af1383f | radio_horizontal | Não | Sim; Não |
| 3 | Linha do tempo rural feita? | linha_do_tempo_rural | 083d8bed-9fbc-44f0-bc93-c765ccad0b1e | radio_horizontal | Não | Sim; Não; Não há tempo rural |
| 4 | Anotações da organização | anotacoes_organizacao | 455fe943-d3af-4106-9c2c-846d102f9925 | long_text | Não | |

#### Fase 07. Boas-vindas

| Pos. | Rótulo | field_id | id | Tipo | Obrig. | Opções |
|---|---|---|---|---|---|---|
| 1 | Data do contato de boas-vindas | data_boas_vindas | 80db330c-67c3-4848-b99f-33ab37dace26 | due_date | Não | |
| 2 | Boas-vindas | checklist_boas_vindas | 3cc1650b-c70f-43e8-85a4-acf2c9277608 | checklist_vertical | Não | Manual do Cliente enviado; Canais de atendimento e horário informados; Orientado a avisar o escritório de qualquer carta, SMS ou ligação do INSS; Orientado sobre perícia e avaliação social; Procuração eletrônica aprovada pelo cliente; Prazos médios explicados sem prometer resultado |
| 3 | Percepção inicial do cliente | percepcao_inicial | 8f1a5805-e27d-4239-ac82-38369e18ed2e | long_text | Não | |
| 4 | Anotações das boas-vindas | anotacoes_boas_vindas | 6387fd1c-cd7c-4b58-8b3b-933081276a41 | long_text | Não | |

#### Fase 08. Encaminhamento ao jurídico

| Pos. | Rótulo | field_id | id | Tipo | Obrig. | Opções |
|---|---|---|---|---|---|---|
| 1 | Encaminhar para (cria o card no jurídico) | encaminhar_para | 4c532f07-741f-4075-9d07-14b14fbf84fe | radio_horizontal | Não | Ainda não; 4. Administrativo – requerimento no INSS; 4. Administrativo – recurso ao CRPS; 5. Processos judiciais; 10. Inventário e divórcio em cartório |
| 2 | Informações do caso | informacoes_do_caso | 3ff8f37e-316a-40d9-a018-1b637278e562 | long_text | Não | |
| 3 | Data-limite interna de distribuição (meta, não é prazo processual) | data_limite_distribuicao | bdaf3fb1-acee-46bb-a23b-cc5913989815 | date | Não | |
| 5 | Anotações do encaminhamento | anotacoes_encaminhamento | 43185142-12ea-4c73-836a-12208f3cfed7 | long_text | Não | |

CONCLUÍDO e CANCELADO: sem campos. Nenhum campo obrigatório em toda a Ativação.

### 2.3 Formulários

**"Formulário inicial"** — id `eaef2283-0636-4e1a-a89f-d82dbd26f649` — ATIVO — `form_mode: create` na fase 01 — criado 02/11/2026 — link `https://crm.infinitum.app.br/public/forms/996d395b-8da5-461c-af06-ff18ff472d1a` — botão "Enviar" — `advance_on_submit: false` — sem descrição.

| Pos. | Pergunta | Tipo | Obrig. | Configuração |
|---|---|---|---|---|
| 1 | Cliente | database | Não | Cadastro Clientes; campos ligados Nome, E-mail, Telefone, CPF/CNPJ |

Tags aplicadas: as 12 tags do POP.

### 2.4 Automações (4, todas ativas)

Todas têm o mesmo desenho: gatilho `field_updated` na fase 08. Encaminhamento ao jurídico (`b8173dd3-…`), campo "Encaminhar para (cria o card no jurídico)" (`4c532f07-741f-4075-9d07-14b14fbf84fe`) `equals` <valor> (modo any) → **ação 1:** `move_card` para CONCLUÍDO (`3009eb14-…`) → **ação 2:** `create_card` no POP de destino.

| Automação | id | Valor do gatilho | POP / fase de destino | Mapeamentos (campo destino ← origem) | Alterada em |
|---|---|---|---|---|---|
| Ativação → 4. Administrativo (INSS) | `75fb5631-9646-4883-bef2-ef40a0fe714f` | "4. Administrativo – requerimento no INSS" | POP `34a2f7e1-169c-4938-bf76-e98d9018b6b7`, fase `05ec4446-c113-4bdf-98d1-ecd1fde8550a` | @title ← card.title; beneficio ← beneficio; cliente ← cliente; data_do_atendimento ← data_do_atendimento; dpp_data_do_parto ← dpp_data_do_parto; informacoes_do_caso ← informacoes_do_caso; link_da_pasta ← link_da_pasta; nome_do_cliente ← nome_do_cliente; regime_previdenciario ← regime_previdenciario; tipo = fixo "Requerimento inicial" | 27/11/2026 |
| Ativação → 4. Administrativo (CRPS) | `d03fa435-f516-422e-9536-53bf92226fea` | "4. Administrativo – recurso ao CRPS" | POP `34a2f7e1-…`, fase `05ec4446-…` | @title ← card.title; beneficio; cliente; data_do_atendimento; informacoes_do_caso; link_da_pasta; nome_do_cliente; regime_previdenciario; tipo = fixo "Recurso ao CRPS" (sem DPP) | 02/11/2026 |
| Ativação → 5. Processos judiciais | `27e48f55-0ae4-470a-a6b9-dda9b867d960` | "5. Processos judiciais" | POP `387dee59-8744-436a-8435-39e5327a61b7`, fase `00658e95-d6e0-4286-81a3-b30260e617f0` | @title ← card.title; area_do_direito; beneficio; cliente; data_do_atendimento; informacoes_do_caso; link_da_pasta; nome_do_cliente; regime_previdenciario | 02/11/2026 |
| Ativação → 10. Inventário e divórcio em cartório | `3c364273-e85b-4ee4-97ff-6d189476560b` | "10. Inventário e divórcio em cartório" | POP `6d0c4a5a-…` (10), fase 01. Análise e documentos `2cf34b1b-…` | @title ← card.title; cliente; data_do_atendimento; informacoes_do_caso; link_da_pasta; nome_do_cliente | 04/11/2026 |

Descrições: INSS — "\"Encaminhar para\" = 4. Administrativo – requerimento no INSS: cria o card na fase 01 do 4. Administrativo INSS e CRPS."; CRPS — "… = 4. Administrativo – recurso ao CRPS: cria o card na fase 01 do 4. Administrativo INSS e CRPS."; Judicial — "… = 5. Processos judiciais: cria o card na fase 01 do 5. Processos judiciais."; Inventário — "… = 10. Inventário e divórcio em cartório: cria o card na fase 01 do 10 (Dr. Marco)."

Não há automação que mova o card entre as fases 01 a 07 da Ativação.

### 2.5 Tags (12, ativas)

Mesmos nomes e cores do Funil, com ids próprios: APOSENTADORIA `3cd89d42-bde1-4f77-b4b9-63718d7774da`; BPC/LOAS `2c13ec3f-57b1-4d33-b417-5e4ca6bdea3c`; INCAPACIDADE `102ca07c-9e2b-4a94-9522-3405e62a63ee`; PCD `3f1e3db1-d611-45f9-9758-f39a9149a592`; PENSÃO POR MORTE `34fa46e5-10ea-43fb-bbeb-1e98c64d9964`; PLANEJAMENTO `e99a332c-9a1e-440c-abf1-844118a67b7a`; REVISÃO `db4d12aa-60ea-4358-b579-ce034cebfdf0`; RURAL `f84b72ed-552e-4e82-b256-b910c3065bbe`; SALÁRIO-MATERNIDADE `da3c1fe6-1c4e-4d88-bf75-be26ebdf12be`; SAÚDE `0f27ac3d-3064-4fd8-8406-0d7200d00780`; SERVIDOR PÚBLICO `4b92a25a-5a73-44c1-9f7e-de5672fee13f`; TRABALHISTA `1b6c1c89-eec9-4890-af3d-cd57079cd4cf`.

---

## 3. Suporte ao cliente

- **id:** `f81481b5-78a1-4baa-a0f4-24ecac7dcb0f` — cor `#F59E0B` — setor `comercial` — tipo `lead` — ativo, não restrito.
- **Descrição:** "Atendimento ao cliente já ativo: dúvidas, pedidos de andamento, envio de documentos, reclamações e solicitações em geral."
- **Settings comerciais (template `crm-comercial`, resquício do modelo):** `deal_value_field_id: valor_total_do_contrato` (não existe neste POP); `loss_reason_field_id: motivo` (não existe); `loss_reasons`: Valor - achou caro; Solução - não acredita na solução; Concorrência; Timing / sem orçamento agora; Não respondeu; Outro; `lost_phase_ids` e `won_phase_ids` vazios; `require_contact_on_create: true`.

### 3.1 Fases (em ordem)

| Pos. | Fase | id | Cor | Conclusão? | Card direto? | Prazo/SLA | Cards ativos | Descrição |
|---|---|---|---|---|---|---|---|---|
| 0 | 1. Nova solicitação | `8eeb6dd9-f6a4-4445-9bef-d0c76d6e8f0b` | #8B5CF6 | Não | Sim | sem SLA; due_date_settings: auto-mover = não | 1 | Chegada da solicitação do cliente (formulário, WhatsApp ou telefone). |
| 1 | 2. Em triagem | `7ba69fb1-8f54-410f-8404-ce8d916d5bf4` | #3B82F6 | Não | Não | sem SLA; auto-mover = não | 0 | Identificar o cliente, o processo e o tipo de pedido (dúvida, andamento, documento, reclamação) e definir o responsável. |
| 2 | 3. Em atendimento | `2f12774d-059d-409f-82b9-51ee8fe44b20` | #8B5CF6 | Não | Não | sem SLA; auto-mover = não | 0 | Responsável trabalhando no pedido. Registrar no card cada contato feito com o cliente. |
| 3 | Aguardando cliente | `dcb28983-8da9-4708-be1c-0fb1b5b0623e` | #F97316 | Não | Não | sem SLA; auto-mover = não | 0 | Pedido depende de resposta ou documento do cliente. Cobrar o retorno e voltar o card para Em atendimento quando ele responder. |
| 4 | RESOLVIDO | `f89c9215-2692-479f-b0a8-847b825ae61a` | #10B981 | **Sim** | Não | sem SLA | 0 | Pedido atendido e cliente informado da resposta. |
| 5 | CANCELADO | `446a43a0-de8a-4a8d-ab79-374d27b216b1` | #EF4444 | **Sim** | Não | sem SLA | 0 | Pedido duplicado, desistência do cliente ou aberto por engano. |

Total de cards ativos: 1 (na fase 1. Nova solicitação).

### 3.2 Campos (26, todos ativos, sem condições de visibilidade)

#### Fase 1. Nova solicitação

| Pos. | Rótulo | field_id | id | Tipo | Obrig. | Form. | Opções |
|---|---|---|---|---|---|---|---|
| 1 | Nome completo | nome_completo | 40782b03-e69d-4bde-a2a6-a3147b5a192b | short_text | Sim | Não | |
| 2 | Telefone / WhatsApp | telefone | 67dadd99-b936-4a02-a9ea-a2e5a882e079 | phone | Sim | Não | |
| 3 | E-mail de resposta | email_de_resposta | 44b8ff07-4595-4a41-b93a-5b57017c6939 | email | Não | Não | |
| 4 | Tipo da solicitação | tipo_da_solicitacao | 461062f1-e9c4-4f1d-b800-0d5e98099b35 | radio_horizontal | Sim | Não | Andamento do processo ou do pedido no INSS; Carta / exigência / SMS do INSS; Perícia ou avaliação social marcada; Pagamento / implantação / RPV; Envio de documentos; Dúvida; Reclamação; Elogio ou sugestão; Outro |
| 5 | Detalhes | detalhes | ae805b94-0f33-4666-9935-e8ecf2e68692 | long_text | Sim | Não | |
| 6 | Anexos | anexos | 380bc741-fb9a-41d3-b38c-bec95f66996a | attachment | Não | Não | .pdf, .doc, .docx, image/*; múltiplos; até 10 arquivos de 25 MB |
| 1001 | Cliente | cliente | 816aff16-68da-40d4-b9c8-f0eba5796afe | database | Sim | Sim | Cadastro Clientes; campos ligados Nome, E-mail, Telefone, CPF/CNPJ; allow_multiple = não |

#### Fase 2. Em triagem

| Pos. | Rótulo | field_id | id | Tipo | Obrig. | Opções |
|---|---|---|---|---|---|---|
| 0 | Cliente (cadastro) | cliente_cadastro | 179047a8-6efe-4d71-a2e7-b8b61d0e9b8b | database | Sim | Cadastro Clientes, título pelo campo "nome", allow_multiple = não; liga os 31 campos do cadastro |
| 1 | Prioridade (Alta se houver carta do INSS com prazo ou perícia marcada) | prioridade | 775339e9-451f-41fa-b852-f1bcf1f7134f | radio_horizontal | Sim | Baixa; Média; Alta |
| 2 | Prazo de resposta ao cliente | prazo_de_resposta | b4098203-ecd7-4a46-831f-1f254e3f54e0 | due_date | Não | |
| 3 | Encaminhar para | encaminhar_para | 9e5c7572-d0aa-4b95-8eb1-e00964373d18 | assignee_select | Não | (usuário da organização) |
| 4 | Anotações da triagem | anotacoes_triagem | 5a454190-7967-4cfd-93e9-572d033cafc8 | long_text | Não | |

#### Fase 3. Em atendimento

| Pos. | Rótulo | field_id | id | Tipo | Obrig. | Opções |
|---|---|---|---|---|---|---|
| 1 | 🟢 O que foi feito? | o_que_foi_feito | ee8adf2a-3457-4a37-9f10-4597df323df6 | long_text | Sim | |
| 2 | 🔴 O que falta fazer? | o_que_falta_fazer | fae964c7-6481-42b0-b24c-8330021974b8 | long_text | Não | |
| 3 | Há prazo legal envolvido? (se Sim, a advogada lança o prazo no processo) | prazo_legal_envolvido | 67bf4be6-fa66-4bfd-b014-6d31eadef00e | radio_horizontal | Não | Sim; Não |

#### Fase Aguardando cliente

| Pos. | Rótulo | field_id | id | Tipo | Obrig. | Opções |
|---|---|---|---|---|---|---|
| 1 | Motivo da pausa | motivo_da_pausa | 9c856a21-cddf-4dbd-8144-72bd37d376ff | short_text | Sim | |
| 2 | Novo prazo | novo_prazo | dba4be12-5fed-45ae-8219-30476dba6c64 | due_date | Sim | |

#### Fase RESOLVIDO

| Pos. | Rótulo | field_id | id | Tipo | Obrig. | Opções |
|---|---|---|---|---|---|---|
| 1 | Data da resolução | data_da_resolucao | 58429f1f-d497-4821-82bf-ea476bf2b453 | date | Sim | |
| 2 | Nota do atendimento | nota_do_atendimento | 353748ec-b0b3-4152-adb6-d645012d6e29 | select | Sim | ⭐⭐⭐⭐⭐; ⭐⭐⭐⭐; ⭐⭐⭐; ⭐⭐; ⭐ |
| 3 | Principal feedback sobre o atendimento | principal_feedback | c36e5910-f0c6-4994-ab78-cf6febba27bb | long_text | Não | |
| 4 | Avaliação no Google | avaliacao_google | c46c0e82-233e-446b-96ff-118558b228a6 | radio_horizontal | Não | Solicitada; Avaliou |
| 5 | Pedir indicação? | pedir_indicacao | 66e6b9ac-9723-4fe1-83bd-9756a2787512 | radio_horizontal | Não | Sim; Não |
| 6 | Nome do indicado | nome_do_indicado | c8fefdfb-0762-4c89-a58a-27ea4e6d26e0 | short_text | Não | |
| 7 | WhatsApp do indicado | whatsapp_do_indicado | d0b955d9-4edd-42a6-bd66-e208c68c569f | phone | Não | |
| 8 | Anotações da resolução | anotacoes_resolucao | f1dc38b1-193a-43e8-8350-54cc6f8d8ccb | long_text | Não | |

#### Fase CANCELADO

| Pos. | Rótulo | field_id | id | Tipo | Obrig. | Opções |
|---|---|---|---|---|---|---|
| 1 | Motivo do cancelamento | motivo_do_cancelamento | 23f284c5-2c34-4bdb-b551-2347f4df3924 | short_text | Sim | |

Atenção: há muitos campos obrigatórios neste POP (12 de 26), o que pode travar a movimentação de card pela API.

### 3.3 Formulários

**"Novo negócio"** (nome do modelo, não adaptado) — id `cfe9233b-e049-4008-bc1b-6cf3b7f75734` — ATIVO — `form_mode: create` na fase 1. Nova solicitação — criado 01/11/2026 — link `https://crm.infinitum.app.br/public/forms/a4d8f3bb-84b1-47a5-93dc-a52011620653` — descrição "Cadastre um novo lead ou oportunidade." (texto do modelo).

| Pos. | Pergunta | Tipo | Obrig. | Configuração |
|---|---|---|---|---|
| 1 | Cliente | database | Sim | Cadastro Clientes; campos ligados Nome, E-mail, Telefone, CPF/CNPJ |

Tags aplicadas: as 12 tags do POP.

### 3.4 Automações

Nenhuma (total 0).

### 3.5 Tags (12, ativas — lidas pelo formulário do POP)

APOSENTADORIA `686868f7-e416-4ff0-ae13-55708a245c49`; BPC/LOAS `71f7f0be-7f3c-452e-bcf6-d803d5328fe1`; INCAPACIDADE `ee301f6c-fb0c-4f8a-b998-c939a7792798`; PCD `3060e4eb-f5d6-48dc-91f2-e7e355a5faf0`; PENSÃO POR MORTE `48e95f00-fd3b-46a5-bc89-6a310007b869`; PLANEJAMENTO `00c2904f-4061-49a3-b27c-1b1132017931`; REVISÃO `fe7fd81a-7f57-4e25-897b-d9b1f6a5147b`; RURAL `dfabf112-a5a5-4b0e-bb95-fedf2cfa3616`; SALÁRIO-MATERNIDADE `5af91105-a050-4f07-864e-ff12f49eb3c6`; SAÚDE `9bd37665-db7c-4280-9af9-8ea327713aa1`; SERVIDOR PÚBLICO `e7b45c2c-a73d-413c-9530-419fdc776b39`; TRABALHISTA `72c1130a-2753-4a9d-81b5-6740f28ad5ca`. Cores iguais às do Funil.

---

## 10. Inventário e divórcio em cartório

- **id:** `6d0c4a5a-8cc3-4ded-91f8-dbba797bebe9` — cor `#8B572A` — setor `juridico` — tipo `lead` — ativo, não restrito — settings: nenhum.
- **Descrição:** "Inventário, partilha, divórcio e dissolução de união estável por escritura pública (extrajudicial). Os casos judiciais de família vão para o 5. Processos judiciais. Responsável: Dr. Marco."

### 10.1 Fases (em ordem)

| Pos. | Fase | id | Cor | Conclusão? | Card direto? | Prazo/SLA | Descrição |
|---|---|---|---|---|---|---|---|
| 0 | 01. Análise e documentos | `2cf34b1b-8a9c-4e5e-8153-190fc60c9494` | #EC4899 | Não | Sim | sem SLA | Tipo de escritura, partes, herdeiros, bens e documentos. |
| 1 | 02. Bens, dívidas e certidões | `622d03af-4ae4-4022-ae8e-f2d3e4e97f2e` | #8B5CF6 | Não | Não | sem SLA | Levantamento do patrimônio e das dívidas do espólio. |
| 2 | 03. ITCD | `d881c8d7-8102-4c19-bed0-530a09a7baec` | #1E3A8A | Não | Não | sem SLA | Declaração na Fazenda (DIT), exigências e guia do ITCD. |
| 3 | 04. Esboço de partilha | `f3dd09f7-d389-49f9-ac25-cddfac42971b` | #3B82F6 | Não | Não | sem SLA | Esboço de partilha, minuta da escritura ou da petição. |
| 4 | 05. Revisão | `cd242516-354b-45e1-8354-73fd76484830` | #3B82F6 | Não | Não | sem SLA | Revisão pelo Dr. Marco. |
| 5 | 06. Protocolo | `bc7c27f3-8086-447a-b23b-ee841840ee20` | #06B6D4 | Não | Não | sem SLA | Minuta enviada ao cartório de notas e agendamento da escritura. |
| 6 | 07. Andamento | `ef6b2159-fa0a-4a41-ab0e-01e41ab3c00e` | #06B6D4 | Não | Não | sem SLA | Exigências do cartório, alvarás e assinatura. |
| 7 | 08. Partilha concluída | `651def9a-8300-4dcb-a81d-51b8b3f9b1b6` | #84CC16 | Não | Não | sem SLA | Escritura lavrada. |
| 8 | 09. Registro e transferência dos bens | `5a9d84eb-df45-4383-a49b-816164705f9c` | #84CC16 | Não | Não | sem SLA | Imóveis, veículos, bancos e aplicações. |
| 9 | 10. Prestação de contas | `21d4e8d6-06a2-4c38-894f-9c26ae886314` | #84CC16 | Não | Não | sem SLA | Acerto de valores e honorários com o cliente. |
| 10 | CONCLUÍDO | `de275ba5-289c-4d37-80d0-128080022f38` | #10B981 | **Sim** | Não | sem SLA | Caso concluído. |
| 11 | ARQUIVADO | `359d7266-d30b-444c-87a6-09e8dace99b4` | #6B7280 | **Sim** | Não | sem SLA | Caso arquivado. |
| 12 | DESISTÊNCIA | `9b622019-c8e2-4909-a115-608511df1324` | #EF4444 | **Sim** | Não | sem SLA | Desistência do cliente. |

Cards ativos: **0** em todo o POP (a contagem por fase não foi necessária).

### 10.2 Campos (50, todos ativos, sem condições de visibilidade)

#### Fase 01. Análise e documentos (14)

| Pos. | Rótulo | field_id | id | Tipo | Obrig. | Form. | Opções |
|---|---|---|---|---|---|---|---|
| 1 | Nome do cliente | nome_do_cliente | 83f61401-d54d-42fe-bf15-3bceb284d195 | short_text | Não | Não | |
| 2 | Cliente | cliente | 2819cad2-2b58-4492-9513-d8fec6822698 | database | Não | Sim | Cadastro Clientes; ligados Nome, E-mail, Telefone, CPF/CNPJ |
| 3 | Tipo de escritura | tipo_de_demanda | 3ffd4d7a-4ed5-4fc0-83de-59646397a0b7 | radio_horizontal | **Sim** | Não | Inventário e partilha; Divórcio; Dissolução de união estável; Outro |
| 3 | Parte adversa | parte_adversa | a4fe73d1-565f-41a3-a809-93e3fa03c318 | database | Não | Não | Cadastro `0ec1dbb7-863d-4562-82ba-8109a2564214` (partes adversas), título pelo "nome"; ligados: Nome completo, Tipo de pessoa, CPF, CNPJ, Razão social, Telefone, E-mail, Endereço completo com CEP, Advogado(a) e contatos da parte adversa |
| 5 | Informações do caso | informacoes_do_caso | 680ffaf0-9d99-4d97-9cbb-1da3e9556dc1 | long_text | Não | Não | |
| 6 | Falecido(a) | falecido | fc0caf72-ad9b-47cf-9a9c-f8fb6cff2c87 | short_text | Não | Não | |
| 7 | Data do óbito | data_do_obito | 4a1309ea-99c0-4d25-94f6-54aa29124e63 | date | Não | Não | |
| 8 | Herdeiros e meeiro(a) | herdeiros | ab84c106-bc47-4e1d-abc4-dd64991d9608 | long_text | Não | Não | |
| 9 | Documentos | documentos_familia | dc99a9b8-6e4e-44a5-bbac-d0ed5a89f024 | checklist_vertical | Não | Não | Certidão de óbito; Documentos dos herdeiros e do cônjuge; Certidão de casamento ou de união estável; Busca de testamento; Documentos dos bens (matrículas, CRLV, extratos); Certidões negativas |
| 10 | Temos todos os documentos? | todos_os_documentos | 95b86e49-8bd2-4069-aa4e-0b39adc07956 | radio_horizontal | **Sim** | Não | Sim; Não |
| 11 | Documentos faltantes | documentos_faltantes | fb94fb82-19e7-4f2c-91d7-274f13cd83f9 | long_text | Não | Não | |
| 12 | Link da pasta do cliente | link_da_pasta | cae12b06-bd8f-48aa-960b-b9236e822ed3 | url | Não | Não | |
| 13 | Data do atendimento | data_do_atendimento | f2dfd7e7-605f-4c12-85ab-1f565c0964c4 | date | Não | Não | |
| 14 | Anotações da análise | anotacoes_da_analise | 25233ada-f4c3-47a7-8831-588d7b5c797e | long_text | Não | Não | |

Observação: a automação da Ativação cria o card aqui, mas não preenche "Tipo de escritura" nem "Temos todos os documentos?", que são obrigatórios na fase 01.

#### Fase 02. Bens, dívidas e certidões

| Pos. | Rótulo | field_id | id | Tipo | Obrig. | Opções |
|---|---|---|---|---|---|---|
| 1 | Bens a inventariar | bens | b283db96-2594-4aca-8a64-c5722d1532a9 | long_text | Não | |
| 2 | Valor estimado dos bens | valor_dos_bens | a314fa10-8023-4f33-b4ba-f5ebc5286ba9 | currency | Não | BRL, 2 casas, pt-BR, mín. 0 |
| 3 | Dívidas do espólio | dividas | 9a0a9a24-7588-4e73-b145-d188fb2cc757 | long_text | Não | |
| 4 | Certidões negativas obtidas? | certidoes_negativas | 859ff3a0-6423-4bd9-928f-8e4f10cbada2 | radio_horizontal | Não | Sim; Não |
| 5 | Anotações dos bens | anotacoes_dos_bens | a127273c-c965-4c6e-b4ac-0e5a1ff44525 | long_text | Não | |

#### Fase 03. ITCD

| Pos. | Rótulo | field_id | id | Tipo | Obrig. | Opções |
|---|---|---|---|---|---|---|
| 1 | DIT aberta na Fazenda? | dit_aberta | 48751c3d-3dca-4ac6-9d6e-7beca2c46a6a | radio_horizontal | Não | Sim; Não |
| 2 | Número ou protocolo da DIT | numero_dit | 78178854-5ece-44b4-a0da-af5e2fd72c3f | short_text | Não | |
| 3 | Exigências da Fazenda | exigencias_fazenda | f5be1e34-6d13-4d61-8fd0-1a824b941bb8 | long_text | Não | |
| 4 | Valor do ITCD | valor_itcd | ef762024-94b9-4e8c-adc3-70bc385ddaa3 | currency | Não | BRL, 2 casas, pt-BR, mín. 0 |
| 5 | Vencimento da guia do ITCD | vencimento_itcd | 25684399-8df9-43c5-af68-fc92d033f272 | date | Não | |
| 6 | Guia entregue ao inventariante? | guia_entregue | 1b8df2b5-6323-4469-9972-8280e9c5bb02 | radio_horizontal | Não | Sim; Não |
| 7 | ITCD pago? | itcd_pago | 6a8ec5a7-81c6-423a-945a-aa4ab95077d9 | radio_horizontal | Não | Sim; Não |
| 8 | Comprovantes do ITCD | comprovantes_itcd | 97a0230e-ccf7-47e9-b68a-3c3eae4316ef | attachment | Não | .pdf, .doc, .docx, image/*; múltiplos; até 10 de 25 MB |

#### Fase 04. Esboço de partilha

| Pos. | Rótulo | field_id | id | Tipo | Obrig. | Opções |
|---|---|---|---|---|---|---|
| 1 | Pronto para revisão? | pronto_para_revisao | c2a394e3-51d4-4f5c-938f-394aa6ea6172 | radio_horizontal | **Sim** | Sim; Não |
| 2 | Link da minuta | link_da_minuta | 89127e84-d0c2-4a90-8629-879313acec70 | url | Não | |
| 3 | Anotações da minuta | anotacoes_da_minuta | 1e8b43f8-235e-4863-aef3-d159b995f585 | long_text | Não | |

#### Fase 05. Revisão

| Pos. | Rótulo | field_id | id | Tipo | Obrig. | Opções |
|---|---|---|---|---|---|---|
| 1 | Aprovado para protocolo? | aprovado_para_protocolo | 25ab86d9-adda-4c68-8aa6-c80a9e5c8f55 | radio_horizontal | **Sim** | Sim; Não |
| 2 | O que corrigir | o_que_corrigir | a6741dc1-e4e2-4a87-a6d6-9c809e470806 | long_text | Não | |

#### Fase 06. Protocolo

| Pos. | Rótulo | field_id | id | Tipo | Obrig. | Opções |
|---|---|---|---|---|---|---|
| 2 | Protocolo do cartório | numero_processo | bcbffae1-b9d7-4a49-9298-41b144b48f6b | short_text | Não | |
| 3 | Data do protocolo | data_do_protocolo | 52e84e87-c508-449d-a4cf-483b89e2e917 | date | Não | |
| 4 | Cartório de notas | cartorio_ou_vara | e5c2295a-36c7-4f5d-a018-2ca92db21c23 | short_text | Não | |
| 5 | Inventariante | inventariante | d7f9df94-efec-4dce-8a45-cc4c3ba2e393 | short_text | Não | |

#### Fase 07. Andamento

| Pos. | Rótulo | field_id | id | Tipo | Obrig. | Opções |
|---|---|---|---|---|---|---|
| 2 | Alvarás | alvaras | da0f884b-97e0-4b63-ae0a-7efb3b2315e2 | long_text | Não | |
| 3 | Exigências do juízo ou do cartório | exigencias | d5da1da5-e53f-467a-be47-8ffd31b8e7f5 | long_text | Não | |
| 4 | Cliente avisado? | cliente_avisado_andamento | 7aa309a7-37c9-4e87-a5ef-810ffc5f0433 | radio_horizontal | Não | Sim; Não |
| 5 | Anotações do andamento | anotacoes_do_andamento | d7e06b6d-5fda-41d0-b496-f7f7cfec5322 | long_text | Não | |

#### Fase 08. Partilha concluída

| Pos. | Rótulo | field_id | id | Tipo | Obrig. | Opções |
|---|---|---|---|---|---|---|
| 1 | Partilha concluída? | partilha_concluida | 5df2f5dd-ab1e-4f7b-b09e-90472acdc19d | radio_horizontal | **Sim** | Ainda não; Sim |
| 2 | Escritura lavrada | documento_final | ebb7fa5b-cba8-44da-88d8-fe1c68c44ac9 | radio_horizontal | Não | Escritura de inventário e partilha; Escritura de divórcio; Escritura de dissolução de união estável; Outro |
| 3 | Data | data_da_partilha | 986a1ba9-85e9-43fc-aab6-37c9e47f3c82 | date | Não | |
| 4 | Arquivo do documento final | arquivo_partilha | c1cc0b7c-eae3-40af-a6a9-fe59955d0f68 | attachment | Não | .pdf, .doc, .docx, image/*; múltiplos; até 10 de 25 MB |

#### Fase 09. Registro e transferência dos bens

| Pos. | Rótulo | field_id | id | Tipo | Obrig. | Opções |
|---|---|---|---|---|---|---|
| 1 | Transferências | transferencias | 571e97fd-f7ab-431b-82c2-ce2f2a955e67 | checklist_vertical | Não | Cartório de registro de imóveis; Detran; Bancos e aplicações; Outros |
| 2 | Tudo registrado? | tudo_registrado | 53b69ae3-2e1d-488b-801d-ff4773a1f90b | radio_horizontal | Não | Sim; Não |

#### Fase 10. Prestação de contas

| Pos. | Rótulo | field_id | id | Tipo | Obrig. | Opções |
|---|---|---|---|---|---|---|
| 1 | Prestação de contas | prestacao_de_contas | f74eac4f-5cbd-473f-ace1-fbff39eae836 | checklist_vertical | Não | Reunião com o cliente; Valores recebidos e repassados; Honorários conferidos |
| 2 | Anotações da prestação de contas | anotacoes_da_prestacao_de_contas | 1c522255-c581-45e3-9843-fa54b231e76b | long_text | Não | |

#### Fase ARQUIVADO

| Pos. | Rótulo | field_id | id | Tipo | Obrig. | Opções |
|---|---|---|---|---|---|---|
| 1 | Motivo do arquivamento | motivo_do_encerramento | 13167b5b-b53d-404f-ba4f-dce2625f507d | select | Não | Analisado e não distribuído; Desinteresse do cliente; Determinação judicial; Aguardando custas ou honorários; Concluído; Outro |

#### Fase DESISTÊNCIA

| Pos. | Rótulo | field_id | id | Tipo | Obrig. | Opções |
|---|---|---|---|---|---|---|
| 1 | Motivo da desistência | motivo_da_desistencia | b68f59da-5413-4c04-aec9-cdc6554ed89b | select | Não | Analisado e não distribuído; Desinteresse do cliente; Determinação judicial; Aguardando custas ou honorários; Concluído; Outro |

CONCLUÍDO: sem campos.

### 10.3 Formulários

**"Formulário inicial"** — id `4cc0e252-eb9c-4812-be4e-240f651949dd` — ATIVO — `form_mode: create` na fase 01 — criado 02/11/2026 — link `https://crm.infinitum.app.br/public/forms/5d6cbc55-33d1-4ccc-8cd3-be27d443c0b7` — botão "Enviar" — sem descrição — sem tags.

| Pos. | Pergunta | Tipo | Obrig. | Configuração |
|---|---|---|---|---|
| 1 | Cliente | database | Não | Cadastro Clientes; ligados Nome, E-mail, Telefone, CPF/CNPJ |

### 10.4 Automações (3, todas ativas, criadas em 02/11/2026)

| Automação | id | Gatilho | Ação |
|---|---|---|---|
| Mover: 04. Sim → 05. Revisão | `30152487-9bdf-4e64-9490-d3fd0d0007f5` | `field_updated` na fase 04. Esboço de partilha: "Pronto para revisão?" (`c2a394e3-…`) equals "Sim" | `move_card` → 05. Revisão (`cd242516-…`) |
| Mover: 05. Sim → 06. Protocolo | `8af8ad8f-6d0a-4716-a6dd-5fcd07675024` | `field_updated` na fase 05. Revisão: "Aprovado para protocolo?" (`25ab86d9-…`) equals "Sim" | `move_card` → 06. Protocolo (`bc7c27f3-…`) |
| Mover: 08. Sim → 09. Registro e transferência dos bens | `7b3a6087-52b0-48e7-8cb7-757bd32ca317` | `field_updated` na fase 08. Partilha concluída: "Partilha concluída?" (`5df2f5dd-…`) equals "Sim" | `move_card` → 09. Registro e transferência dos bens (`5a9d84eb-…`) |

### 10.5 Tags

Nenhuma (lista vazia). Não há etiqueta de família/inventário nem neste POP nem nos demais.

---

## Cadastro Clientes (`282135db-4615-49cc-80bf-c765484782d7`) — 31 campos, todos ativos

| Pos. | Rótulo | field_id | id | Tipo | Obrig. | Opções |
|---|---|---|---|---|---|---|
| 0 | Nome | nome | a7b93e8e-b2be-4976-976f-17f4d2ece9d4 | short_text | **Sim** | |
| 0 | Situação | situacao | c1f5d904-bc79-413e-8567-3b18739228f3 | select | Não | Ativo; Encerrado; Sem processo |
| 0 | Data de encerramento | data_encerramento | 3adb0be4-e715-4ccd-93ec-01ae0aba2306 | date | Não | |
| 1 | E-mail | email | 09780e3d-a162-4150-a50d-e590dbb42d20 | email | Não | |
| 2 | Telefone | telefone | bbb7aabf-6c09-4915-973d-88920af79921 | phone | Não | |
| 3 | Documento | documento | 314ff0a3-0804-41fb-8baf-883f445bcdd0 | short_text | Não | |
| 4 | CPF/CNPJ | cpf | 7871eb4c-cd39-4214-83e3-eefcd6311a1d | cpf | Não | |
| 6 | Empresa | empresa | 281baff4-a8c9-42e8-a74e-aad07068b672 | short_text | Não | |
| 7 | Cargo | cargo | 3e414de6-27c0-4ac9-8682-c46cc92183ff | short_text | Não | |
| 8 | Origem da pessoa/lead | origem | 68a3cb5f-03ac-4a51-8a0a-f6c573f6771f | select | Não | Site; Indicação; Redes sociais; WhatsApp; Telefone; Evento; Outro |
| 9 | Status | status | a635a7be-af47-4772-b94c-8ac5c0ba433d | select | Não | Novo lead; Em contato; Qualificado; Cliente; Perdido |
| 10 | Anotações Gerais | observacoes | 877e9c22-bb09-4a69-8190-9a4eade8d26c | long_text | Não | |
| 11 | Data de nascimento | data_nascimento | 503907cb-7eb9-481e-a749-8cdf2c70e3a4 | date | Não | |
| 12 | Data do primeiro contato | data_primeiro_contato | 023ebe9e-e11c-488f-ad9f-d324d972c67e | date | Não | |
| 13 | Senha GOV | field_14 | 9aac81f0-4052-4655-ae76-67dc12850597 | short_text | Não | (dado sensível; não lido) |
| 14 | NIT | field_15 | 24cf99cd-88cf-4ec9-9c47-96d5cfe92089 | short_text | Não | |
| 15 | Filiação | field_16 | 434ac589-e18c-49ab-a671-65218dfebaac | short_text | Não | |
| 17 | Estado civil | field_18 | 7e3d46a4-ca18-4b27-b065-56924c04b3c9 | short_text | Não | |
| 18 | Profissão | field_19 | b2bf0e93-a650-4c7c-be95-92ba53516ce8 | short_text | Não | |
| 19 | Nacionalidade | field_20 | 735b14c2-38ef-415d-b0ee-6bffb03c1884 | short_text | Não | |
| 20 | NB | field_21 | 40875a79-2ffc-44fc-a966-b98f50680c24 | short_text | Não | |
| 20 | Rua/Avenida | field_22 | 951db4f9-dbf1-48e8-a6b9-2f32e2ccc134 | short_text | Não | |
| 21 | Pessoa física | field_23 | 4fc885b3-ece9-4c43-b5ac-f9a98fdd9f6e | short_text | Não | |
| 22 | Pessoa Jurídica | field_24 | 8fd1238b-472f-463f-a2ba-88d4ddfc88ce | short_text | Não | |
| 22 | Sexo | field_25 | 73baf313-7e89-4e3c-8171-e1bd4b94582c | short_text | Não | |
| 23 | Celular | field_26 | a10cb43d-902a-4daa-abd8-38af5ddabcc8 | short_text | Não | |
| 24 | CEP | field_27 | 16374d77-ac00-4186-af4d-ab39179bd1c4 | short_text | Não | |
| 25 | Estado | field_28 | 02338b68-4953-410a-bdcd-0d44cd6026b5 | short_text | Não | |
| 26 | Cidade | field_29 | 3c4ccc50-cb1a-4b78-8b3a-e0bf9bcc3821 | short_text | Não | |
| 27 | País | field_30 | 1040718d-4103-4a31-a699-f2166ff31bba | short_text | Não | |
| 28 | Bairro | field_31 | affc9a12-8337-40b4-acae-fb0f07de0072 | short_text | Não | |

Observação: não existe campo "Anotações do escritório (ADVBOX)" no cadastro Clientes lido aqui (a regra do Plaud cita esse campo); também não há campo próprio de endereço completo — a automação do Funil grava o endereço em "Anotações Gerais".

## Cadastro Casos (`65726402-9974-47b2-b3ab-b804ea66be6a`) — 16 campos, todos ativos

| Pos. | Rótulo | field_id | id | Tipo | Obrig. | Opções / configuração |
|---|---|---|---|---|---|---|
| 0 | Título | titulo | fc260cd9-647b-4d8f-bc0f-69180f0dfebc | short_text | **Sim** | |
| 1 | Pasta/Código interno | pasta_codigo_interno | 1e193831-b995-4822-92c0-cd632622a92c | short_text | Não | |
| 2 | Cliente | cliente | 3b1aeab5-48cf-4f24-85be-3a8bbb3154e9 | database | Não | liga ao cadastro Clientes (`282135db-…`), allow_multiple = não |
| 3 | Tipo | tipo_do_caso | d1de4deb-2c83-40b1-865c-3275fa023719 | select | **Sim** | Administrativo; Consulta; Atendimento; Caso interno |
| 4 | Benefício | beneficio | d12219d8-7ee0-45b3-992d-ee2659de299b | select | Não | Aposentadoria por idade urbana; Aposentadoria por idade rural; Aposentadoria híbrida; Aposentadoria por tempo de contribuição (regras de transição); Aposentadoria especial; Aposentadoria da pessoa com deficiência; Aposentadoria do professor; Auxílio por incapacidade temporária; Aposentadoria por incapacidade permanente; Auxílio-acidente; BPC/LOAS – pessoa idosa; BPC/LOAS – pessoa com deficiência; Salário-maternidade; Pensão por morte; Auxílio-reclusão; Revisão de benefício; Restabelecimento de benefício cessado; Planejamento previdenciário; CTC / averbação de tempo; Servidor público (RPPS); Professor – progressão na carreira; Retificação / acerto de CNIS; Abono de permanência (RPPS); Isenção de imposto de renda (doença grave); Acréscimo de 25%; Prorrogação de benefício por incapacidade; Trabalhista; Direito da saúde; Outro |
| 5 | Área do Direito | area_do_direito | 1d2b8c21-235d-4c99-ba3a-1523fabf005a | select | Não | Cível; Trabalhista; Tributário; Previdenciário; Criminal; Família e Sucessões; Empresarial; Consumidor; Administrativo |
| 6 | Fase | fase_do_caso | 5ba75464-8e67-4b20-b9bb-4ad2c4c999c0 | select | Não | Negociação; Administrativo; Consultoria; Arquivamento; Judicial |
| 7 | Status | status_do_caso | f95e7501-e9ae-4289-87c3-b01f15824ed5 | select | **Sim** | Ativo; Encerrado |
| 8 | Responsável | responsavel | 38934a2a-3054-444e-850f-77deda6324aa | assignee_select | Não | |
| 9 | Processo | processo | bbf845ec-c015-45f4-9699-e998c1734c56 | database | Não | liga ao cadastro `f7620eec-9146-40ad-aac8-7a848811fd82` (Processos), allow_multiple = não |
| 10 | Parte contrária | parte_contraria | ab44d885-3a1e-4aa9-8935-7ecab67c95ce | short_text | Não | |
| 11 | Data de cadastro | data_de_cadastro | e790c783-4bd9-4b1d-aaa4-32b734fae4da | date | Não | |
| 12 | Data de encerramento | data_de_encerramento | 14064f0b-5d8f-450d-998e-b3b213781ed1 | date | Não | |
| 13 | E-mail para notificação | email_notificacao | 9aab9aab-c9d3-41c7-a8af-7eaee1285cce | email | Não | |
| 14 | Telefone para notificação | telefone_notificacao | eff7909e-80a5-4785-bfa3-cb122cbd1e0b | phone | Não | |
| 15 | Observações | observacoes | a3d71b29-9328-4156-a0d0-d9294cab4036 | long_text | Não | |

---

## O que não foi lido ou ficou limitado

- **SLA/prazo por fase:** a API não devolve SLA; só `due_date_settings` (auto-mover atrasado desligado onde aparece).
- **Contagem de cards:** só cards ativos; arquivados e excluídos não entram. O POP 10 tem 0 cards no total, por isso não foi contado fase a fase.
- **Automações:** lidas pela listagem, que já traz o workflow completo (gatilho, condições, ações e mapeamentos); `automations_get` não foi chamado por ser redundante.
- **Tags do Suporte:** lidas pelo formulário do POP (que lista as tags do POP), não por `tags_list`.
- **POPs de destino** das automações da Ativação (4. Administrativo `34a2f7e1-…` e 5. Processos judiciais `387dee59-…`) e os cadastros Partes adversas (`0ec1dbb7-…`) e Processos (`f7620eec-…`) não foram mapeados (fora do pedido).
