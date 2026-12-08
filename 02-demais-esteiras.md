# Infinitum — mapa das demais esteiras (POPs 4 a 9, Controladoria e padrões do sistema)

Leitura feita em 08/12/2026, só leitura, pelo conector MCP do Infinitum (organização f454d198-8e34-496e-b834-f24bf11b5ccd). Nenhum create/update/delete/move foi chamado. Não há dados de clientes neste arquivo (só estrutura).

Notas de método:
- Fases: `pops_get_with_phases` (e `phases_get`/`phases_list` em amostra). A API **não devolve prazo/SLA estruturado** nas fases; onde há prazo, ele está no texto da descrição ou em campos de data com `syncWithCardDueDate`.
- Campos: `fields_list` com `limit` 200 (a esteira 5 tem 131 campos; com limit 100 vinham só 100). Total conferido com o `total` da API em todas.
- Automações: `automations_list` já devolve o `workflow` completo (gatilho, condições, ações); conferido com `automations_get` em amostra (conteúdo idêntico).
- "Pos." é a posição devolvida pela API (ordem do quadro).

## Resumo

| POP | Fases | Campos | Formulários | Automações (ativas) | Tags |
|---|---|---|---|---|---|
| 4. Administrativo INSS e CRPS | 15 | 85 | 1 (inicial) | 11 (11) | 12 |
| 5. Processos judiciais | 19 | 131 | 1 (inicial) | 25 (25) | 12 |
| 6. Peticionamento | 8 | 32 | 1 (inicial) | 3 (3) | 12 |
| 7. Marketing | 15 | 41 | 1 (inicial) | 0 | 0 |
| 8. Produção de conteúdos | 8 | 18 | 1 (inicial) | 0 | 0 |
| 9. Recursos Humanos (restrito) | 10 | 37 | 1 (inicial) | 0 | 0 |
| Controladoria (Publijus) | 6 | 14 | 1 (inicial, "Nova publicação") | 1 (1) | 3 |
| CRM Comercial (padrão) | 16 | — | — | 1 (1) | — |
| Ativação do cliente (padrão) | 11 | — | — | 1 (1) | — |
| Produção jurídica inicial (padrão) | 7 | — | — | 1 (1) | — |
| Protocolo / Distribuição (padrão) | 5 | — | — | 0 | — |
| Peticionamento (padrão) | 6 | — | — | 1 (1) | — |

Ligações entre esteiras: Controladoria ("Enviar para peticionamento") cria card no 6. Peticionamento (Caixa de entrada). Os padrões do sistema têm cadeia própria de handoff, toda ativa (ver o fim do arquivo). As esteiras 4, 5 e 6 não criam card em outra esteira.

---

## 4. Administrativo INSS e CRPS

- **ID:** 34a2f7e1-169c-4938-bf76-e98d9018b6b7
- **Descrição:** Requerimentos, exigências, perícias, decisões e recursos ao CRPS até a implantação.
- **Setor:** juridico · **Tipo:** lead · **Cor:** #374151 · **Ativo:** sim · **Restrito:** não · **unique_field:** null · **settings:** null
- **Criado em:** 2026-11-01

### Fases (15, em ordem de posição)

| Pos. | Fase | ID | Descrição | Cor | Cards diretos | Fase de conclusão |
|---|---|---|---|---|---|---|
| 0 | 01. Análise e documentos | 05ec4446-c113-4bdf-98d1-ecd1fde8550a | Conferir CNIS, documentos e paradigmas antes de elaborar. | #EC4899 | sim | não |
| 1 | 02. Elaborar requerimento ou recurso | 02371d4c-1d65-4e31-8f75-8ee1b7aa80e5 | Elaboração da peça administrativa. | #8B5CF6 | não | não |
| 2 | 03. Revisão | cd356605-bd64-49ac-8000-cd7ad1d974eb | Revisão pela advogada antes do protocolo. | #1E3A8A | não | não |
| 3 | 04. Protocolar | 010429cb-a0b5-4ec1-9f41-ea9250da7664 | Protocolo feito por pessoa, nunca por automação. | #3B82F6 | não | não |
| 4 | 05. Protocolado – aguardando INSS | 5d1cd003-9f9d-4211-9e54-311083e21ca3 | Acompanhamento no Meu INSS. | #3B82F6 | não | não |
| 5 | 06. Exigência do INSS | 37ce6c47-a6d1-4b73-ba45-149b6990d52e | Cumprir a exigência dentro do prazo da carta. | #F97316 | não | não |
| 6 | 07. Perícia ou avaliação social | 5be70136-c0d7-4741-aeec-784f010eaef9 | Perícia médica, avaliação social ou justificação administrativa. | #06B6D4 | não | não |
| 7 | 08. Decisão do INSS | dc953ea1-32d2-41d8-8ebe-37cad5135689 | Registrar a decisão e definir o próximo passo. | #06B6D4 | não | não |
| 8 | 09. Recurso – Junta de Recursos | 3e4949f0-b876-481f-8160-c47400ac8468 | Recurso ordinário ao CRPS. | #8B5CF6 | não | não |
| 9 | 10. Recurso – Câmara de Julgamento | 0a94f117-281e-478f-a481-08d603a37e91 | Recurso especial ao CRPS. | #8B5CF6 | não | não |
| 10 | 11. Implantação e pagamento | 97a7ceda-c9c6-4e4a-8ced-bb56db191cf5 | Conferir DIB, DIP, RMI e atrasados. | #84CC16 | não | não |
| 11 | 12. Prestação de contas | 12eae64a-f070-403f-98e4-0e8d9f88cb81 | Honorários, termo aditivo e demonstrativo ao cliente. | #84CC16 | não | não |
| 12 | CONCEDIDO | 2a7266b8-54e5-4768-9c72-6ef4fcab7204 | Benefício concedido e contas prestadas. | #10B981 | não | **sim** |
| 13 | INDEFERIDO – VAI AO JUDICIAL | 24eaa5fe-4a7d-4ab1-b7b8-7872080aae87 | Indeferido; o caso segue para 5. Processos judiciais. | #F59E0B | não | **sim** |
| 14 | ENCERRADO / DESISTÊNCIA | 061c3b7a-d9a2-4e06-960d-c33293fd4036 | Caso encerrado sem concessão ou por desistência. | #EF4444 | não | **sim** |

Prazo/SLA: a API não devolve campo de prazo ou SLA nas fases (nem em pops_get_with_phases nem em phases_get). Todas ativas.

### Campos (85, total conferido pela API; página 2 vazia)

Legenda: Obr. = obrigatório. Todos ativos; `is_form_field` = false em todos (exceto o "Cliente", que aparece como true na listagem geral). `visibility_conditions` = null em todos.

**Fase 01. Análise e documentos (17)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções |
|---|---|---|---|---|---|---|
| 1 | Nome do cliente | nome_do_cliente | 7c657daf-1c3a-4197-a79d-93f53b6fbebd | short_text | não | — |
| 2 | Cliente | cliente | 18013ec0-e0d5-4928-a060-2ee501753a23 | database (base 282135db-4615-49cc-80bf-c765484782d7) | não | campos ligados: Nome (nome, short_text, obr.), E-mail (email), Telefone (phone), CPF/CNPJ (cpf) |
| 3 | Benefício | beneficio | ec4858c8-52bb-46ac-9dac-b0c0aa55341c | select | **sim** | Aposentadoria por idade urbana; Aposentadoria por idade rural; Aposentadoria híbrida; Aposentadoria por tempo de contribuição (regras de transição); Aposentadoria especial; Aposentadoria da pessoa com deficiência; Aposentadoria do professor; Auxílio por incapacidade temporária; Aposentadoria por incapacidade permanente; Auxílio-acidente; BPC/LOAS – pessoa idosa; BPC/LOAS – pessoa com deficiência; Salário-maternidade; Pensão por morte; Auxílio-reclusão; Revisão de benefício; Restabelecimento de benefício cessado; Planejamento previdenciário; CTC / averbação de tempo; Servidor público (RPPS); Professor – progressão na carreira; Retificação / acerto de CNIS; Abono de permanência (RPPS); Isenção de imposto de renda (doença grave); Acréscimo de 25%; Prorrogação de benefício por incapacidade; Trabalhista; Direito da saúde; Outro |
| 4 | Informações do caso | informacoes_do_caso | eeddce6d-ad2f-4424-8dff-c884687ea131 | long_text | não | — |
| 5 | Link da pasta do cliente | link_da_pasta | 9ae5849a-5761-407d-b2c7-1f3b0d20e1aa | url | não | — |
| 6 | Data do atendimento | data_do_atendimento | 87669da0-4959-4f65-8dde-a3803ae93c57 | date | não | — |
| 7 | Tipo | tipo | 189a9a5b-35c7-4238-86f7-8db8227d053b | radio_horizontal | **sim** | Requerimento inicial; Recurso ao CRPS; Revisão administrativa; Requerimento no RPPS; CTC / averbação; Cumprimento de exigência |
| 8 | CNIS | checklist_cnis | d40ba53a-be62-4814-ba0c-301c1fd48094 | checklist_vertical | não | CNIS baixado; Indicadores e pendências tratados; Tempo e carência conferidos; Linha do tempo rural (se houver tempo rural) |
| 9 | Documentos | checklist_documentos | 3a5f64be-1901-4dc5-9eca-6aa8ca42f7ff | checklist_vertical | não | Procuração e termo de representação; Documento pessoal; Comprovante de residência; CNIS; CTPS; PPP / LTCAT; Laudos, exames e receitas; CadÚnico; Documentos rurais e autodeclaração; Certidões |
| 9 | Precisa regularizar contribuição? | regularizar_contribuicao | 4f7ecb01-7902-483c-a259-29b7ca35830f | radio_horizontal | não | Sim; Não |
| 10 | Temos todos os documentos? | todos_os_documentos | b2b75ff6-22de-4dbd-b4c0-a5385883ff06 | radio_horizontal | **sim** | Sim; Não |
| 10 | Vencimento da guia de contribuição | vencimento_da_guia | 2a7cf6b3-684c-4d89-870c-ae9b874c4acb | date | não | — |
| 11 | Documentos faltantes | documentos_faltantes | ef7a15f9-38ed-4c9b-b5d9-84f67d7b682c | long_text | não | — |
| 12 | Paradigmas CRPS/TNU pesquisados? | paradigmas_pesquisados | 6ae861c5-a11c-4aa9-9f72-389a0a0c5d30 | radio_horizontal | não | Sim; Não |
| 13 | Anotações da análise | anotacoes_da_analise | 281d9577-9362-427b-9d02-c1ee2d9fdb5e | long_text | não | — |
| 14 | Regime previdenciário | regime_previdenciario | 5d7012a7-bac0-4ac6-a7f4-c4dca2705656 | select | não | RGPS (INSS); RPPS – Município de Patos de Minas (IPREM); RPPS – Estado de Minas Gerais; RPPS – Estado de São Paulo (SPPREV); RPPS – Estado do Rio de Janeiro |
| 16 | DPP ou data do parto (salário-maternidade) | dpp_data_do_parto | b9524290-a771-4138-a38a-d30cb59233ff | date | não | — (criado em 27/11/2026) |

**Fase 02. Elaborar requerimento ou recurso (3)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções |
|---|---|---|---|---|---|---|
| 1 | Prazo interno da peça | prazo_interno_peca | 9884b319-b5fe-4915-813c-530aa12ad806 | due_date | não | — |
| 2 | Pronto para revisão? | pronto_para_revisao | 80df038c-66bb-4695-b7f9-3fc85d68b13d | radio_horizontal | **sim** | Sim; Não |
| 3 | Anotações da elaboração | anotacoes_da_elaboracao | 8d955686-bc0a-46c6-9ae7-d4b284467bf2 | long_text | não | — |

**Fase 03. Revisão (5)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções |
|---|---|---|---|---|---|---|
| 1 | Aprovado para protocolo? | aprovado_para_protocolo | 03833ac7-779c-43b5-b847-2603defc1792 | radio_horizontal | **sim** | Sim; Não |
| 2 | Correções necessárias | correcoes_necessarias | 7768ff44-ddef-44df-8aa3-09ccab0e710d | long_text | não | — |
| 3 | Link do documento | link_do_documento | a7f39f6b-1aca-4f3e-828f-34f270b50231 | url | não | — |
| 4 | Checagem antes do protocolo | checagem_protocolo | e3e0907b-e6ff-411d-ba74-da5f4763575d | checklist_vertical | **sim** | Fatos, datas e valores conferidos no documento de origem; Contas refeitas; PDFs testados no Acrobat |
| 5 | Anotações da revisão | anotacoes_da_revisao | 1c269685-806c-41c4-969f-b7dcd283ec94 | long_text | não | — |

**Fase 04. Protocolar (6)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções |
|---|---|---|---|---|---|---|
| 1 | Data do protocolo | data_do_protocolo | 4b7d4c2c-e27e-4349-96b8-3d468c95c674 | date | **sim** | — |
| 2 | Canal | canal | 8d658497-d50b-4a4e-8d14-b2eb552b0d81 | radio_horizontal | **sim** | Meu INSS; Agência / 135; CRPS |
| 3 | Nº do protocolo ou requerimento | numero_protocolo | 91f25b8f-a18f-4515-be39-e28217050806 | short_text | **sim** | — |
| 4 | DER | der | 38c3a5e6-6599-47ae-9222-4c1cc4e4dd99 | date | não | — |
| 5 | Comprovante de protocolo | comprovante_protocolo | 81ae6f06-ca3b-4948-bcad-6d86fbce57f8 | attachment | não | .pdf, .doc, .docx, image/*; múltiplos; até 10 arquivos; 25 MB |
| 6 | Anotações do protocolo | anotacoes_do_protocolo | 6fff7681-9672-4379-b44d-5c25e0807520 | long_text | não | — |

**Fase 05. Protocolado – aguardando INSS (4)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções |
|---|---|---|---|---|---|---|
| 1 | NB | nb | 0ee08190-57f3-4dcb-b13a-f4ed3473b995 | short_text | não | — |
| 2 | Situação no Meu INSS | situacao_meu_inss | f5eb57bf-9143-4f48-be7c-9a2dfa37b1b4 | select | não | Em análise; Exigência; Concluída |
| 3 | Última consulta em | ultima_consulta | c3c1c009-877a-433e-9e17-a977a8eae730 | date | não | — |
| 4 | Anotações do acompanhamento | anotacoes_do_acompanhamento | fb1e2364-1b7b-4954-87f8-5ec4468c3ebc | long_text | não | — |

**Fase 06. Exigência do INSS (5)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções |
|---|---|---|---|---|---|---|
| 1 | Carta de exigência | carta_de_exigencia | c6d9e56c-be59-4acb-9848-de56aa181a70 | attachment | **sim** | .pdf, .doc, .docx, image/*; múltiplos; até 10; 25 MB |
| 2 | O que o INSS pediu | o_que_o_inss_pediu | ea6a3327-443e-4d73-9c35-653fe9cdff7f | long_text | **sim** | — |
| 3 | Data-limite da exigência (copiar da carta; a advogada confere) | data_limite_exigencia | 5af0c0cd-d43a-47f5-beba-2af37b3d7727 | date | **sim** | — |
| 4 | Exigência cumprida em | exigencia_cumprida_em | 85c2d70b-e3b3-4e1f-80ae-52ceeb4ce57f | date | não | — |
| 5 | Anotações da exigência | anotacoes_da_exigencia | c97d2607-7ddd-49ca-b226-fcd8e5377820 | long_text | não | — |

**Fase 07. Perícia ou avaliação social (6)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções |
|---|---|---|---|---|---|---|
| 1 | Tipo de perícia | tipo_de_pericia | 9af78670-c6ac-4538-b2bb-0b87c9dc1552 | checklist_vertical | **sim** | Perícia médica; Avaliação social; Justificação administrativa / entrevista rural |
| 2 | Data e hora | data_e_hora_pericia | 969d2573-d729-4139-8fea-b5bc780d51dc | due_date | **sim** | — |
| 3 | Local / APS | local_aps | 55748a31-0fce-41cd-a5f9-64f143235844 | short_text | não | — |
| 4 | Cliente avisado? | cliente_avisado_pericia | 18cb3f98-249c-42fa-ad5d-a6d90334d8c6 | radio_horizontal | não | Sim; Não |
| 5 | Orientações enviadas | orientacoes_enviadas | 46528938-c423-4bb5-87a8-3b14f94f2545 | checklist_vertical | não | Levar documento com foto; Levar laudos, exames e receitas originais; Chegar com antecedência |
| 6 | Anotações da perícia | anotacoes_da_pericia | b4ff9b16-5d47-4351-83ef-1d3a799c9095 | long_text | não | — |

**Fase 08. Decisão do INSS (6)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções |
|---|---|---|---|---|---|---|
| 1 | Decisão | decisao | b342e3a5-8c9b-474f-87df-07447ae68364 | radio_horizontal | **sim** | Deferido; Deferido parcialmente; Indeferido |
| 2 | Carta de decisão | carta_de_decisao | edae6854-5613-47e4-b873-96bd2a925f4c | attachment | não | .pdf, .doc, .docx, image/*; múltiplos; até 10; 25 MB |
| 3 | Motivo do indeferimento | motivo_do_indeferimento | efc13d6c-d676-4439-bfd3-17b4bfc17c05 | select | não | Falta de carência; Perda da qualidade de segurado; Incapacidade não constatada; Deficiência não constatada; Renda acima do limite; Tempo insuficiente; Atividade rural não comprovada; Atividade especial não reconhecida; Exigência não cumprida; Outro |
| 4 | Data da ciência da decisão (base do prazo de recurso, conferido pela advogada) | data_ciencia_decisao | f1138077-eb00-4e50-b763-119cd055dafa | date | não | — |
| 5 | Próximo passo | proximo_passo | b1f2ed08-4a91-4137-911c-8790739a96c1 | radio_horizontal | não | Recurso ao CRPS; Ação judicial; Novo requerimento; Encerrar |
| 6 | Anotações da decisão | anotacoes_da_decisao | 24a35eb9-f33d-47c8-bd2b-3765976a4b46 | long_text | não | — |

**Fase 09. Recurso – Junta de Recursos (11)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções |
|---|---|---|---|---|---|---|
| 1 | Nº do recurso | numero_recurso_jr | b0bf78c9-c2fb-4683-9ef8-97e98bb92d9d | short_text | não | — |
| 2 | Data do protocolo do recurso | data_protocolo_recurso_jr | 4bfbce0d-1963-400f-9ba2-5c76d0f5d04a | date | não | — |
| 3 | Órgão julgador | orgao_julgador_jr | 914bff9e-b495-4824-a2ad-83b48ec836ff | short_text | não | — |
| 4 | Relator(a) | relator_jr | 4cef1bbb-b610-40b0-a1d3-d6d64e11f59e | short_text | não | — |
| 5 | Data e hora da sessão | sessao_jr | e69f6d79-7cad-4153-9ba9-5d65978da761 | datetime | não | — |
| 6 | Forma e link da sessão | link_sessao_jr | e49a7d95-765d-4b23-abe5-f98d32ef8367 | short_text | não | — |
| 7 | Resultado | resultado_jr | 46fc86bf-0ebd-498b-a7db-3c05a6dbf4c5 | radio_horizontal | não | Provido; Parcialmente provido; Não provido; Convertido em diligência |
| 7 | Sustentação oral? | sustentacao_oral_jr | 799cfc03-605c-4187-8f72-8c548e88db2e | radio_horizontal | não | Sim – pedida; Não |
| 8 | Acórdão | acordao_jr | 5b64182b-5582-4e07-b18b-e8e464bf4c63 | attachment | não | .pdf, .doc, .docx, image/*; múltiplos; até 10; 25 MB |
| 8 | Cliente avisado da sessão? | cliente_avisado_sessao_jr | 6b0b5eb0-6824-43f2-ac48-ce116dc72ea7 | radio_horizontal | não | Sim; Não |
| 9 | Anotações da Junta | anotacoes_da_junta | 00c395c0-c7a1-4da0-ac80-e66397565eac | long_text | não | — |

**Fase 10. Recurso – Câmara de Julgamento (11)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções |
|---|---|---|---|---|---|---|
| 1 | Nº do recurso especial | numero_recurso_caj_2 | 5c0167f5-2046-4bb2-a638-60e0ffdafe02 | short_text | não | — |
| 2 | Data do protocolo do recurso especial | data_protocolo_recurso_caj_2 | 86ec9c02-a787-4921-8e1b-cf584cb15f6f | date | não | — |
| 3 | Órgão julgador na Câmara | orgao_julgador_caj_2 | ed455616-9f17-46cc-85b5-3314c738b274 | short_text | não | — |
| 4 | Relator(a) na Câmara | relator_caj_2 | daa6b08b-c124-4960-aa20-6c2a62c6aa3e | short_text | não | — |
| 5 | Data e hora da sessão na Câmara | sessao_caj_2 | 7a0c8c35-4912-4c16-af3d-0b69bbd5ea40 | datetime | não | — |
| 6 | Forma e link da sessão na Câmara | link_sessao_caj_2 | 46f5dfaf-879c-4800-a34c-38edc4f9b888 | short_text | não | — |
| 7 | Resultado na Câmara | resultado_caj_2 | 5c374e58-7389-4284-afb5-3a726c6144ae | radio_horizontal | não | Provido; Parcialmente provido; Não provido; Convertido em diligência |
| 7 | Sustentação oral na Câmara? | sustentacao_oral_caj | 290dd02e-28e6-4323-a56a-acd352b5d116 | radio_horizontal | não | Sim – pedida; Não |
| 8 | Acórdão da Câmara | acordao_caj_2 | ca4d1d59-f7ed-4419-87e4-4a539a9cedf4 | attachment | não | .pdf, .doc, .docx, image/*; múltiplos; até 10; 25 MB |
| 8 | Cliente avisado da sessão na Câmara? | cliente_avisado_sessao_caj | 409f7e7a-c0cf-4603-978f-479f5f72cc5d | radio_horizontal | não | Sim; Não |
| 9 | Anotações da Câmara | anotacoes_da_camara | 726140db-3e62-485f-ac67-2e4c3d6fccb5 | long_text | não | — |

**Fase 11. Implantação e pagamento (8)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções |
|---|---|---|---|---|---|---|
| 1 | DIB | dib | 70072bed-d48b-4bd0-976f-f41c1bd60599 | date | não | — |
| 2 | DIP | dip | 61db869c-4990-43ac-9a2c-e1390ad605f4 | date | não | — |
| 3 | RMI | rmi | bb1708d5-dbb3-414a-830d-d2014c099fee | currency | não | BRL, 2 decimais, pt-BR, mín. 0 |
| 4 | Carta de concessão | carta_de_concessao | 4c7d65b5-d55f-4fcf-8c89-9c036689496a | attachment | não | .pdf, .doc, .docx, image/*; múltiplos; até 10; 25 MB |
| 5 | Conferência da RMI | conferencia_rmi | 4e1c73b4-3cca-461a-a346-2e7b77f22cf1 | radio_horizontal | não | Correta; Divergente – avaliar revisão |
| 6 | Valor dos atrasados | valor_atrasados | 1a5d5a1e-8538-4667-81d2-c14bccd0e24b | currency | não | BRL, 2 decimais, pt-BR, mín. 0 |
| 7 | Data do pagamento | data_do_pagamento | 0950b720-c945-4a28-b8e2-2cea8ed8a164 | date | não | — |
| 8 | Cliente avisado do pagamento? | cliente_avisado_pagamento_2 | c0729c31-6431-4f6b-95c6-cea994663bc2 | radio_horizontal | não | Sim; Não |

**Fase 12. Prestação de contas (2)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções |
|---|---|---|---|---|---|---|
| 1 | Prestação de contas | prestacao_de_contas | b8b4bb14-c859-4937-873a-73ef985419fa | checklist_vertical | **sim** | Honorários sobre os atrasados calculados; Parcelas do termo aditivo programadas; Recibo emitido; Demonstrativo enviado ao cliente |
| 2 | Anotações da prestação de contas | anotacoes_da_prestacao_de_contas | 24d3af4f-6d0b-4e06-8e36-d3e1f9ff3ac1 | long_text | não | — |

**Fase ENCERRADO / DESISTÊNCIA (1)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções |
|---|---|---|---|---|---|---|
| 1 | Motivo do encerramento | motivo_do_encerramento | 750f8c43-1b21-4362-8134-c964495473e6 | select | não | Analisado e não distribuído; Desinteresse do cliente; Determinação judicial; Aguardando custas ou honorários; Concluído; Outro |

Fases sem campos: CONCEDIDO; INDEFERIDO – VAI AO JUDICIAL.

### Formulários (1)

- **Formulário inicial** — ID 684a303d-cee8-4791-a4bf-88f721a00dfb · `form_mode` = **create** (é o inicial) · fase 01. Análise e documentos · ativo · avança ao enviar: não · token 7e2efedc-e1ee-4aaf-b61a-eb9d95f4c579 · link público https://crm.infinitum.app.br/public/forms/7e2efedc-e1ee-4aaf-b61a-eb9d95f4c579 · botão "Enviar" (#3b82f6) · fundo #ffffff, texto #1f2937 · criado 02/11/2026, atualizado 02/11/2026.
  - Campos do formulário: 1 — **Cliente** (database, base 282135db-…; campos ligados Nome [obr.], E-mail, Telefone, CPF/CNPJ), não obrigatório.
  - Tags disponíveis no formulário: as 12 tags do quadro (abaixo).

### Automações (11; todas ativas)

Observação: a listagem já devolve o `workflow` completo; conferido com automations_get (amostra) e o conteúdo é idêntico.

1. **Guia de contribuição → tarefa (antes da DPP)** — ID 39179912-7468-45ec-9ebf-b1742407d9d9 · ativa · criada 27/11/2026
   - Descrição: "Precisa regularizar contribuição?" = Sim na fase 01: cria tarefa para emitir a guia, enviar à cliente e conferir o pagamento antes da DPP (filiação da facultativa só vale a partir do 1º pagamento, Decreto 3.048, art. 11, § 3º). Pedido da Dra. Kênia, 27/11/2026.
   - Gatilho: field_updated · fase 01. Análise e documentos · campo "Precisa regularizar contribuição?" (4f7ecb01-…) equals "Sim" · modo any.
   - Ação: create_task · título "Guia de contribuição: emitir, enviar à cliente e conferir o pagamento ANTES da DPP" · descrição "Ver no card a DPP ou data do parto e o vencimento da guia. A guia tem de estar PAGA antes do parto: a filiação da facultativa só vale a partir do 1º pagamento e não retroage (Decreto 3.048, art. 11, § 3º). Depois do pagamento, anotar no card e seguir para o requerimento." · responsáveis: nenhum · prazo: none.
2. **Mover: 08. Encerrar → ENCERRADO / DESISTÊNCIA** — ID da2c8f92-4c30-4b4f-9c2f-12fea3613c06 · ativa
   - Gatilho: field_updated · fase 08. Decisão do INSS · "Próximo passo" equals "Encerrar".
   - Ação: move_card → ENCERRADO / DESISTÊNCIA (061c3b7a-…).
3. **Mover: 08. Ação judicial → INDEFERIDO – VAI AO JUDICIAL** — ID 16e6fd82-9905-4094-8102-0be93a5729a0 · ativa
   - Gatilho: field_updated · fase 08 · "Próximo passo" equals "Ação judicial".
   - Ação: move_card → INDEFERIDO – VAI AO JUDICIAL (24eaa5fe-…).
4. **Mover: 08. Recurso ao CRPS → 09. Recurso – Junta de Recursos** — ID 0e5bfb52-6973-47b6-94f6-663c7a6f240a · ativa
   - Gatilho: field_updated · fase 08 · "Próximo passo" equals "Recurso ao CRPS".
   - Ação: move_card → 09. Recurso – Junta de Recursos (3e4949f0-…).
5. **Mover: 08. Deferido parcialmente → 11. Implantação e pagamento** — ID 0606b589-61a8-4759-b7c9-b00fc484db28 · ativa
   - Gatilho: field_updated · fase 08 · "Decisão" equals "Deferido parcialmente".
   - Ação: move_card → 11. Implantação e pagamento (97a7ceda-…).
6. **Mover: 08. Deferido → 11. Implantação e pagamento** — ID ea39f3b8-443d-499a-b60a-fb0fc71673b2 · ativa
   - Gatilho: field_updated · fase 08 · "Decisão" equals "Deferido".
   - Ação: move_card → 11. Implantação e pagamento.
7. **Mover: 05. Concluída → 08. Decisão do INSS** — ID a37d37e1-b788-48c5-a9a9-8f4e9e87832b · ativa
   - Gatilho: field_updated · fase 05. Protocolado – aguardando INSS · "Situação no Meu INSS" equals "Concluída".
   - Ação: move_card → 08. Decisão do INSS (dc953ea1-…).
8. **Mover: 05. Exigência → 06. Exigência do INSS** — ID 6ea5dfd2-1c59-4ee1-9442-2488ab9ca9f2 · ativa
   - Gatilho: field_updated · fase 05 · "Situação no Meu INSS" equals "Exigência".
   - Ação: move_card → 06. Exigência do INSS (37ce6c47-…).
9. **Mover: 03. Sim → 04. Protocolar** — ID 77e37626-32c9-4eb2-a572-0b89fa31c846 · ativa
   - Gatilho: field_updated · fase 03. Revisão · "Aprovado para protocolo?" equals "Sim".
   - Ação: move_card → 04. Protocolar (010429cb-…).
10. **Mover: 02. Sim → 03. Revisão** — ID b2cb7e98-0d7c-43d7-bc09-e5b370961c90 · ativa
    - Gatilho: field_updated · fase 02. Elaborar requerimento ou recurso · "Pronto para revisão?" equals "Sim".
    - Ação: move_card → 03. Revisão (cd356605-…).
11. **Indeferido → avaliar recurso ou ação** — ID 75be6a1c-fb41-4319-a642-e4debd47515b · ativa · criada 01/11/2026
    - Descrição: Decisão do INSS = Indeferido: cria a tarefa sem data "Avaliar recurso ao CRPS ou ação judicial".
    - Gatilho: field_updated · fase 08 · "Decisão" equals "Indeferido".
    - Ação: create_task · título "Avaliar recurso ao CRPS ou ação judicial" · descrição "Prazo do recurso ordinário: conferir a data da ciência da decisão (campo da fase 08). A advogada lança o prazo." · responsáveis: nenhum · prazo: none.

Lacunas observadas (só registro): "Decisão = Indeferido" não move o card (só cria tarefa); "Próximo passo = Novo requerimento" não tem automação; não há automação que leve a CONCEDIDO; 04 → 05 e 06/07 → próxima fase são manuais.

### Tags (12; todas ativas)

| Tag | ID | Cor |
|---|---|---|
| APOSENTADORIA | c472c502-d047-4edf-b1fb-34d41166515d | #3B82F6 |
| BPC/LOAS | 84772695-ede2-4cfd-8467-89b6d4189b31 | #F59E0B |
| INCAPACIDADE | 16082baa-e9ed-47d8-89be-3b850ec73e67 | #EF4444 |
| PCD | 8da41ec9-6ad3-432d-9a9d-dd3cdf24cda6 | #8B5CF6 |
| PENSÃO POR MORTE | 03cc3de3-591f-4c27-81d6-785bbbe66c5a | #6B7280 |
| PLANEJAMENTO | 05460305-111d-4f2d-9c89-b5835b20f0c3 | #10B981 |
| REVISÃO | 88b8df40-7df9-4941-8b41-dba0b8a0611e | #06B6D4 |
| RURAL | 65527973-1d50-448e-b16a-fe741ba7ac5c | #84CC16 |
| SALÁRIO-MATERNIDADE | 76b52016-ae1d-4409-8843-f6776583856e | #EC4899 |
| SAÚDE | 37e470c3-adcb-4544-814f-82f80d693e51 | #14B8A6 |
| SERVIDOR PÚBLICO | 29416a3d-2b85-4128-a9b6-41795007fbab | #1E3A8A |
| TRABALHISTA | b01f856b-4c4e-46a3-8aad-489f6bd0c674 | #F97316 |


---

## 5. Processos judiciais

- **ID:** 387dee59-8744-436a-8435-39e5327a61b7
- **Descrição:** Ações previdenciárias e demais áreas, da análise ao levantamento dos valores.
- **Setor:** juridico · **Tipo:** lead · **Cor:** #1E3A8A · **Ativo:** sim · **Restrito:** não · **unique_field:** null · **settings:** null
- **Criado em:** 2026-11-01 (fases 07 a 11 criadas em 04/11/2026)

### Fases (19, em ordem de posição)

| Pos. | Fase | ID | Descrição | Cor | Cards diretos | Fase de conclusão |
|---|---|---|---|---|---|---|
| 0 | 01. Processos novos | 00658e95-d6e0-4286-81a3-b30260e617f0 | Área, partes, competência, valor da causa e documentos. | #EC4899 | sim | não |
| 1 | 02. Elaboração da inicial | b76a3df6-206b-4427-9cc6-58f13966a306 | Meta: inicial pronta em até 10 dias corridos do atendimento. | #8B5CF6 | não | não |
| 2 | 03. Revisão | 3dfb8392-09cc-4e4a-96fb-fd3f5add635d | Revisão pela advogada antes do protocolo. | #1E3A8A | não | não |
| 3 | 04. Protocolo | 2266dce4-4aa2-4c27-bbc4-b8f5516c0f5f | Protocolo feito por pessoa, nunca por automação. | #3B82F6 | não | não |
| 4 | 05. Protocolado | 2f22e417-50ea-4db5-97e3-43a191fe3884 | Dados do processo distribuído. | #3B82F6 | não | não |
| 5 | 06. Admissão | b8aed0e4-b517-4e5f-b222-0833da7c35b6 | Recebimento da inicial: emenda, gratuidade e tutela. | #06B6D4 | não | não |
| 6 | 07. Citação | b9ffbc2f-8dfc-4696-a7c8-b70cc673f8a0 | Citação da parte contrária (ou do cliente, quando réu). | #06B6D4 | não | não |
| 7 | 08. Audiência de conciliação | a4e6b509-60d7-4067-a2c6-04bc963eeedf | Audiência de conciliação ou mediação (art. 334 e 695 do CPC) ou audiência inicial trabalhista. | #06B6D4 | não | não |
| 8 | 09. Contestação | a209fd1b-aef7-488b-bcca-74463eb74a78 | Contestação da parte contrária, ou do escritório quando o cliente é réu. | #06B6D4 | não | não |
| 9 | 10. Impugnação | 4bd4b8da-18a7-4973-a5b5-e30e6c0bc297 | Impugnação à contestação (réplica) ou manifestação sobre a defesa. | #06B6D4 | não | não |
| 10 | 11. Produção de provas | 839bff7b-fded-4e7e-bf20-c9481d90082a | Especificação de provas, saneamento, documentos e rol de testemunhas. | #06B6D4 | não | não |
| 11 | 12. Perícia | ad95af5c-0c2e-40e9-9558-2f4db55fd308 | Perícia médica, social, técnica ou contábil: data, quesitos, laudo e manifestação. | #06B6D4 | não | não |
| 12 | 13. Audiência de instrução | 2cf35a57-30eb-4306-b3ec-8ed829da801b | Audiência de instrução e julgamento (ou una): testemunhas e aviso ao cliente. | #06B6D4 | não | não |
| 13 | 14. Sentença | c337f674-76ba-4609-89b6-9f058eccd29c | Registrar a sentença; a advogada lança os prazos. | #84CC16 | não | não |
| 14 | 15. Recurso | 8944e981-bbe2-4d94-af83-bb71bcb1c524 | Recursos do escritório ou da parte contrária. | #84CC16 | não | não |
| 15 | 16. Trânsito em julgado | 2e10e91c-7f0f-486c-be75-97a2795c3b79 | Certificar o trânsito. | #84CC16 | não | não |
| 16 | 17. Cumprimento de sentença | 8e908673-0946-4689-8984-58359b011e02 | Implantação, liquidação, execução, RPV/precatório, partilha, levantamento e prestação de contas. | #84CC16 | não | não |
| 17 | 18. Arquivamento | eb8d3411-4c8f-486d-986c-df5ebe226fc9 | Processo encerrado e contas prestadas. | #10B981 | não | **sim** |
| 18 | DESISTÊNCIA / EXTINTO | ac2afd97-c6af-4554-9197-2322b1c29ff7 | Desistência ou extinção. | #EF4444 | não | **sim** |

Prazo/SLA: a API não devolve campo de prazo ou SLA nas fases. Todas ativas.

### Campos (131; total informado pela API: 131)

Legenda: Obr. = obrigatório. Inativos e condições de visibilidade indicados quando houver.

**Fase 01. Processos novos (25)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções / config |
|---|---|---|---|---|---|---|
| 1 | Nome do cliente | nome_do_cliente | a61ab827-2e7c-4d7f-820b-5d30b2ad4a6d | short_text | não | — |
| 2 | Cliente | cliente | f28c5e36-1397-46f4-9027-a06043f0673e | database | não | base 282135db-4615-49cc-80bf-c765484782d7; campos ligados: Nome [obr.], E-mail, Telefone, CPF/CNPJ |
| 2 | Área | area_do_direito | cf7c748d-e3b9-40cf-af79-97252f1f7c1b | select | **sim** | Previdenciário (RGPS); Servidor público (RPPS); Trabalhista; Cível; Família e sucessões; Saúde; Tributário; Militar |
| 3 | Benefício (previdenciário) | beneficio | f74396d0-b19e-4205-950f-353140cf0e9c | select | não | Aposentadoria por idade urbana; Aposentadoria por idade rural; Aposentadoria híbrida; Aposentadoria por tempo de contribuição (regras de transição); Aposentadoria especial; Aposentadoria da pessoa com deficiência; Aposentadoria do professor; Auxílio por incapacidade temporária; Aposentadoria por incapacidade permanente; Auxílio-acidente; BPC/LOAS – pessoa idosa; BPC/LOAS – pessoa com deficiência; Salário-maternidade; Pensão por morte; Auxílio-reclusão; Revisão de benefício; Restabelecimento de benefício cessado; Planejamento previdenciário; CTC / averbação de tempo; Servidor público (RPPS); Professor – progressão na carreira; Retificação / acerto de CNIS; Abono de permanência (RPPS); Isenção de imposto de renda (doença grave); Acréscimo de 25%; Prorrogação de benefício por incapacidade; Trabalhista; Direito da saúde; Outro |
| 4 | Informações do caso | informacoes_do_caso | a86d42fb-5ad1-4f5b-a70d-be3540515a4a | long_text | não | — |
| 5 | Link da pasta do cliente | link_da_pasta | 2a9d5657-e555-4023-b593-90bf004ce5c9 | url | não | — |
| 6 | Data do atendimento | data_do_atendimento | 7aff2eae-2da9-4a5a-b49c-c9e2899dc1c5 | date | não | — |
| 7 | Natureza da ação | natureza_da_acao | 45b348e3-824b-41eb-961a-c9e9a82b3bc4 | short_text | **sim** | — |
| 8 | Réu / órgão | reu_orgao | 5c1ccfb1-5286-47b8-b783-cfce032e2c99 | select | não | INSS; União; Estado de Minas Gerais; IPSEMG; Município; Estado do Rio de Janeiro; Município de Patos de Minas; SPPREV / Estado de São Paulo; Empregador / empresa; Plano de saúde; Pessoa física; Outro |
| 9 | Interesse de agir | interesse_de_agir | ad10c513-3193-4a10-9d28-36d7270708b0 | checklist_vertical | não | Requerimento administrativo e decisão do INSS (RE 631.240); Cópia integral do processo administrativo |
| 10 | Conferir | conferir | 522919de-f5bb-4029-9b8e-23f9b58fa503 | checklist_vertical | não | Competência (JEF, Vara, Vara do Trabalho ou Vara de Família); Valor da causa e limite do JEF; Pedidos; Prescrição; Documentos |
| 10 | Polo do cliente | polo_do_cliente | 8db9ede3-4f36-46a6-9d62-cd8303e39d7a | radio_horizontal | não | Autor / reclamante; Réu / reclamado; Terceiro interessado |
| 11 | Valor da causa | valor_da_causa | f62523c8-befa-4552-9892-6107ace2f27c | currency | não | BRL, 2 decimais, pt-BR, mín. 0 |
| 11 | Assunto trabalhista | assunto_trabalhista | b82e3fb5-f5f3-4974-999a-c9d8291ff6f3 | checklist_vertical | não | Rescisão / verbas rescisórias; Horas extras e jornada; Estabilidade (gestante, acidentária); Reversão de justa causa; Equiparação salarial; Limbo previdenciário; Defesa trabalhista; Outros |
| 11 | Parte adversa | parte_adversa | ad5d6720-85e8-4998-adb5-a9d8359b09f6 | database | não | base 0ec1dbb7-863d-4562-82ba-8109a2564214; campos ligados: Nome completo [obr.], Tipo de pessoa [obr.], CPF, CNPJ, Razão social, Telefone, E-mail, Endereço completo com CEP, Advogado(a) e contatos da parte adversa |
| 12 | Documentos | checklist_documentos | 80a5908f-166d-4d24-8d52-ca353e69bad6 | checklist_vertical | não | Procuração; Declaração de hipossuficiência; Documento pessoal; Comprovante de residência; CNIS; Processo administrativo; Laudos, exames e receitas; PPP / LTCAT; Documentos rurais; CadÚnico; CTPS, contrato de trabalho e holerites; TRCT e extrato do FGTS; Certidões (nascimento, casamento, óbito); Documentos dos bens; Contratos e comprovantes |
| 13 | Temos todos os documentos? | todos_os_documentos | 2ceadd0c-4042-4028-901f-6c7e68dd0524 | radio_horizontal | **sim** | Sim; Não |
| 13 | Tipo de demanda (família) | tipo_demanda_familia | 71c2ca1d-0fac-4eba-931f-df81952f0af6 | select | não | Divórcio; Dissolução de união estável; Guarda e convivência; Alimentos; Inventário judicial; Interdição / curatela; Outro |
| 14 | Documentos faltantes | documentos_faltantes | 601790c0-eefe-49a9-a2c4-edf8fcf11bf0 | long_text | não | — |
| 14 | Falecido(a) (inventário) | falecido | 787b5e48-cc80-49d5-922b-310bad83ef77 | short_text | não | — |
| 15 | Pasta DISTRIBUICAO JUDICIAL montada? | pasta_distribuicao_montada | 1d135b54-db17-472e-8310-e316a4dfae94 | radio_horizontal | não | Sim; Não |
| 15 | Herdeiros e meeiro(a) (inventário) | herdeiros | 6914b1e8-5892-4c1a-9706-4e11caf080ea | long_text | não | — |
| 16 | Paradigmas CRPS/TNU pesquisados? | paradigmas_pesquisados | 4876f521-1549-40a6-bccc-5671a1892520 | radio_horizontal | não | Sim; Não |
| 17 | Anotações da análise | anotacoes_da_analise | 68f6c849-ed7f-4d2d-89c1-39876c8bdbdf | long_text | não | — |
| 18 | Regime previdenciário | regime_previdenciario | 827b278c-8479-4301-8838-96735a64ddb3 | select | não | RGPS (INSS); RPPS – Município de Patos de Minas (IPREM); RPPS – Estado de Minas Gerais; RPPS – Estado de São Paulo (SPPREV); RPPS – Estado do Rio de Janeiro |

**Fase 02. Elaboração da inicial (3)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções / config |
|---|---|---|---|---|---|---|
| 1 | Prazo interno da inicial (até 10 dias do atendimento) | prazo_interno_inicial | 838666cc-2639-4478-ac69-c2f7852921ba | due_date | não | — |
| 2 | Pronta para revisão? | pronta_para_revisao | b32d67d1-a4d3-4f57-a686-d4f9b592c780 | radio_horizontal | **sim** | Sim; Não |
| 3 | Anotações da elaboração | anotacoes_da_elaboracao | b411621c-eded-45d6-93f9-89dbfd53cc63 | long_text | não | — |

**Fase 03. Revisão (5)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções / config |
|---|---|---|---|---|---|---|
| 1 | Aprovada para protocolo? | aprovada_para_protocolo | fdc9e9ee-0583-4436-9102-8a6a05ed68d6 | radio_horizontal | **sim** | Sim; Não |
| 2 | Correções necessárias | correcoes_necessarias | d9bade6d-9623-4fc3-9486-50534db51ddf | long_text | não | — |
| 3 | Link da petição | link_da_peticao | b3d2a415-8ee3-4b0b-bf92-09f77c3aefbd | url | não | — |
| 4 | Checagem antes do protocolo | checagem_protocolo | 5fec730a-c502-4c34-a682-62ad1879406e | checklist_vertical | **sim** | Fatos, datas e valores conferidos no documento de origem; Contas refeitas; Texto e PDF comparados; Anexos conferidos; PDFs testados no Acrobat |
| 5 | Anotações da revisão | anotacoes_da_revisao | f82d5ad6-29f4-4b10-9c4e-43f64f880ae2 | long_text | não | — |

**Fase 04. Protocolo (5)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções / config |
|---|---|---|---|---|---|---|
| 1 | Data do protocolo | data_do_protocolo | 1f107e5a-e75b-4fbc-bd6f-ca5d3477e0df | date | **sim** | — |
| 2 | Custas | custas | 684d2590-9ffb-40ed-9e4e-471f91e9e097 | radio_horizontal | **sim** | JEF – sem custas; Gratuidade de justiça; Pagas pelo cliente; Pagas pelo escritório |
| 3 | Pedidos feitos | pedidos_feitos | 16b08df6-e0b9-49b2-b31b-e226f6aaaf87 | checklist_vertical | não | Gratuidade de justiça; Tutela de urgência; Prioridade de tramitação; Perícia médica; Perícia social; Sigilo |
| 4 | Anotações do protocolo | anotacoes_do_protocolo | 83a7c205-9691-4d7d-a2d8-8c8cf6937cfd | long_text | não | — |
| 4 | Protocolada? | protocolada | fa1ebfee-2df5-4843-b50a-93750a75eafc | radio_horizontal | não | Sim; Não |

**Fase 05. Protocolado (7)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções / config |
|---|---|---|---|---|---|---|
| 1 | Número CNJ | numero_cnj | 40ddb6a3-f2d9-469c-8a0f-579584fcf475 | short_text | **sim** | — |
| 2 | Tribunal | tribunal | c9abdf25-0524-4692-99dd-442f0ceb83d9 | select | não | TRF6 (MG); TRF1; TRF3; TJMG; TJSP; TJRJ; TRT3; TRU / TNU; STJ; STF; Outro |
| 3 | Vara / JEF | vara_jef | 22d0b4e9-7c70-4f68-a3f2-ed7c41a4f3d4 | short_text | não | — |
| 4 | Sistema | sistema | aede6b79-513e-496b-828e-6c4dad6462f8 | radio_horizontal | não | PJe; eproc; Projudi; Outro |
| 5 | Processo | processo | 8dd45cbf-e176-4c8e-99be-56e647674637 | database | não | base f7620eec-9146-40ad-aac8-7a848811fd82; campos ligados: Número do Processo, Anotações do escritório (ADVBOX), Pasta/Código Interno, Tribunal, Órgão / Vara, Área do Direito, Tipo de Ação, Fase, Instância, Cliente, Parte Contrária, Advogado Responsável, Data de Cadastro (sistema), Data de Distribuição/Protocolo, Data de Encerramento, Status do Processo, Prognóstico, Valor da Causa, Forma de Cobrança, Honorários, Honorários % êxito, E-mail para notificação, Telefone para notificação, Observações, Anexos, Status do Processo, Benefício, DER, NB do benefício discutido |
| 6 | Anotações da distribuição | anotacoes_da_distribuicao | bedddb21-e570-4dc9-a5cc-3d9c08f3f44a | long_text | não | — |
| 6 | Saiu a decisão inicial? | decisao_publicada | 6d14dd24-ceea-4499-8db9-3ee684aacfb1 | radio_horizontal | não | Sim; Não |

**Fase 06. Admissão (4)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções / config |
|---|---|---|---|---|---|---|
| 1 | Decisão inicial | decisao_inicial | 92c82cf5-c422-4ffb-a89d-b1b128d2a958 | radio_horizontal | **sim** | Recebida; Emendar; Indeferida |
| 2 | Gratuidade | gratuidade | cc718224-1227-4711-aa2e-6a6d208489a3 | radio_horizontal | não | Deferida; Indeferida; JEF; Não julgada |
| 3 | Tutela | tutela | b27b29c4-a397-4fde-8850-a1d08839db3a | radio_horizontal | não | Deferida; Indeferida; Não julgada; Sem pedido |
| 5 | Anotações da decisão inicial | anotacoes_da_decisao_inicial | 3edffe58-357f-404d-9907-9cd3940876aa | long_text | não | — |

**Fase 07. Citação (4)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções / config |
|---|---|---|---|---|---|---|
| 1 | Data da citação | data_da_citacao | bbad79f7-d6c2-4f31-b836-b2a02212a60c | date | não | — |
| 2 | Forma da citação | forma_citacao | d2d9d6a6-0875-4f85-8c6e-c03c37ac5630 | select | não | Eletrônica; Correio; Oficial de justiça; Edital |
| 3 | Citada; próximo ato | parte_citada | 25968c27-bb49-4104-b9ae-9b2f32139878 | radio_horizontal | não | Audiência de conciliação; Contestação |
| 4 | Anotações da citação | anotacoes_da_citacao | aa383d06-6deb-43df-8649-015ee41e2273 | long_text | não | — |

**Fase 08. Audiência de conciliação (9)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções / config |
|---|---|---|---|---|---|---|
| 1 | Data e hora da audiência de conciliação | data_audiencia_conciliacao | 1fd9f06f-a29d-4997-b7a6-f696323871bc | datetime | não | — |
| 2 | Formato da audiência de conciliação | formato_conciliacao | a701d7e8-d9b5-43ff-bc1c-64a4035bc9ba | radio_horizontal | não | Virtual; Presencial |
| 3 | Cliente avisado da conciliação? | cliente_avisado_conciliacao | 882f8b1b-98cc-42c4-81f5-05dff14a2993 | radio_horizontal | não | Sim; Não |
| 4 | Resultado da conciliação | resultado_conciliacao | e4b21dcc-c56e-4903-9e34-0f73f16fa623 | radio_horizontal | não | Acordo; Sem acordo; Não realizada |
| 5 | Houve proposta de acordo? | proposta_de_acordo | fbe7ff0b-ab2a-4678-b2a0-4eee130d1000 | radio_horizontal | não | Sim; Não |
| 6 | Valor do acordo | valor_do_acordo | bd2084ca-30bc-4176-bfeb-fbbb217c7f28 | currency | não | BRL, 2 decimais, pt-BR, mín. 0 |
| 7 | Número de parcelas do acordo | parcelas_do_acordo | a4404839-916a-471c-8118-82a85a46df07 | number | não | {"precision": 0, "step": 1} |
| 8 | Acordo homologado? | acordo_homologado | 1250afc9-fbd4-4044-939d-41ecd2a9ea83 | radio_horizontal | não | Sim; Não |
| 9 | Anotações da conciliação | anotacoes_da_conciliacao | 4110bf23-db60-4f2f-8145-e70c4bebfd4b | long_text | não | — |

**Fase 09. Contestação (4)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções / config |
|---|---|---|---|---|---|---|
| 1 | Contestação apresentada? | contestacao_apresentada | fbcc6530-28c8-4899-bd75-802bea17334e | radio_horizontal | não | Sim; Não |
| 2 | Contestação | contestacao_anexo | cae76ed0-d732-4131-9e84-2dd2b08c4638 | attachment | não | .pdf, .doc, .docx, image/*; múltiplos: sim; até 10 arquivos; 25 MB |
| 3 | Pontos a rebater | pontos_a_rebater | 1da408a6-9666-4d06-af52-cfa22c95ffa9 | long_text | não | — |
| 4 | Anotações da contestação | anotacoes_da_contestacao | 84adcd6c-5a05-4831-bafd-a657be843bb9 | long_text | não | — |

**Fase 10. Impugnação (3)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções / config |
|---|---|---|---|---|---|---|
| 1 | Impugnação apresentada? | replica_apresentada | cd83daae-ca9f-463d-907d-197b2292acf7 | radio_horizontal | não | Sim; Não |
| 2 | Data da impugnação | data_impugnacao | ab97dca3-b841-4a78-a52f-d76997a550f6 | date | não | — |
| 3 | Anotações da impugnação | anotacoes_da_impugnacao | 3b35cb84-004a-4a13-b7b9-bd9f600cf713 | long_text | não | — |

**Fase 11. Produção de provas (4)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções / config |
|---|---|---|---|---|---|---|
| 1 | Provas requeridas | provas_requeridas | 325e1731-6713-41ca-8ec8-023234e22a0b | checklist_vertical | não | Documental; Testemunhal; Pericial; Depoimento pessoal; Prova emprestada; Inspeção judicial |
| 2 | Decisão de saneamento proferida? | saneamento | 632a1f96-3b93-4624-8af4-b964eb2f906a | radio_horizontal | não | Sim; Não |
| 3 | Próximo ato | provas_especificadas | a13b4f9d-1745-47ee-b196-f5bb6494bc48 | radio_horizontal | não | Perícia; Audiência de instrução; Sentença (julgamento antecipado) |
| 4 | Anotações da produção de provas | anotacoes_da_producao_de_provas | c02477bc-812a-4620-a998-db31ec531373 | long_text | não | — |

**Fase 12. Perícia (15)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções / config |
|---|---|---|---|---|---|---|
| 1 | Tipo de perícia | tipo_de_pericia | b77558fa-a078-413b-bdf2-9ecc0f7ca30c | checklist_vertical | **sim** | Médica; Social; Técnica |
| 2 | Data e hora | data_e_hora_pericia | 22ee184c-464e-4050-8df8-cc9b8293230f | due_date | **sim** | — |
| 3 | Perito(a) | perito | 829e597e-6191-46a0-a0b8-fa5c6244c3f3 | short_text | não | — |
| 4 | Local | local_pericia | 27babe64-2b7e-4706-b20c-c677b2e02d06 | short_text | não | — |
| 5 | Quesitos apresentados? | quesitos_apresentados | a2a3bee3-0287-40dd-9f46-176b745a0152 | radio_horizontal | não | Sim; Não |
| 6 | Assistente técnico? | assistente_tecnico | c3228c7f-a3e1-4929-b786-089970a01c46 | radio_horizontal | não | Sim; Não |
| 7 | Cliente avisado da perícia? | cliente_avisado_pericia_2 | 3759c681-9266-4c49-92d6-b9a57ddf9716 | radio_horizontal | não | Sim; Não |
| 8 | Anotações da perícia | anotacoes_da_pericia | c4fb5c6a-280e-4cfd-9eed-41f9874b10f9 | long_text | não | — |
| 9 | Atividade apontada no laudo conferida com CNIS e DUT? | atividade_conferida | 81ae5908-0b7b-4bf8-8a6e-f3e78091a9b6 | radio_horizontal | não | Sim; Não; Não se aplica |
| 10 | Laudo | laudo | dbccd672-1c2d-4831-8f70-12952c56f9c6 | attachment | não | .pdf, .doc, .docx, image/*; múltiplos: sim; até 10 arquivos; 25 MB |
| 11 | Pontos a impugnar | pontos_a_impugnar | ee67be0d-6626-4658-aa35-4bb4b8c74424 | long_text | não | — |
| 12 | Manifestação apresentada? | manifestacao_apresentada | 28e20d34-2d95-4715-80f3-016a927eeccb | radio_horizontal | não | Sim; Não |
| 13 | Resultado do laudo | resultado_do_laudo | 929ffa15-19a3-45c7-b563-9ec287654f44 | radio_horizontal | não | Favorável; Parcialmente favorável; Desfavorável |
| 14 | Anotações do laudo | anotacoes_do_laudo | c2853062-17c4-484a-bda6-55e781d9c987 | long_text | não | — |
| 14 | Próximo ato após a perícia | proximo_ato_pericia | f76191a8-19fe-464e-be28-7d3afd4756d9 | radio_horizontal | não | Audiência de instrução; Sentença |

**Fase 13. Audiência de instrução (7)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções / config |
|---|---|---|---|---|---|---|
| 3 | Audiência | audiencia | 06a4f4fb-1ffa-47dc-98f0-d4432f446e18 | datetime | não | — |
| 4 | Formato | formato_audiencia | 43402864-2fb8-4cc8-8dad-2e487459d122 | radio_horizontal | não | Virtual; Presencial |
| 5 | Testemunhas | testemunhas | 836bb565-d984-4edc-8b94-d69e4d844cb5 | long_text | não | — |
| 5 | Tipo de audiência | tipo_de_audiencia | 97c20bb7-3b76-4f9c-89d6-09056c5e2722 | radio_horizontal | não | Inicial; Una; Conciliação; Instrução e julgamento |
| 6 | Cliente avisado da audiência? | cliente_avisado_audiencia_2 | b69b36b9-5452-47d6-a458-2ab4d79d1333 | radio_horizontal | não | Sim; Não |
| 6 | Audiência realizada? | audiencia_realizada | c38e864b-ec86-46c9-9a51-0319f284de1b | radio_horizontal | não | Sim; Não |
| 7 | Anotações da instrução | anotacoes_da_instrucao | ebb4f750-7492-4430-b0ea-481f99757873 | long_text | não | — |

**Fase 14. Sentença (6)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções / config |
|---|---|---|---|---|---|---|
| 1 | Sentença | sentenca | 2834c085-a02f-45d6-9419-2f44aa2f6411 | radio_horizontal | **sim** | Procedente; Parcialmente procedente; Improcedente; Acordo homologado; Extinto sem mérito |
| 2 | Sentença anexada | sentenca_anexada | 4d185e28-6688-4416-a2cb-c054f30aae57 | attachment | não | .pdf, .doc, .docx, image/*; múltiplos: sim; até 10 arquivos; 25 MB |
| 3 | Embargos de declaração | embargos | 3bb76101-9b3d-4848-be70-5af4deef1320 | radio_horizontal | não | A analisar; Opostos; Não cabíveis |
| 4 | Cliente avisado? | cliente_avisado_sentenca | dad726a2-a0bc-4ecd-a930-56b1f8ef4738 | radio_horizontal | não | Sim; Não |
| 5 | Anotações da sentença | anotacoes_da_sentenca | 489dfbc5-7757-4ded-b8f7-52102ace3798 | long_text | não | — |
| 5 | Próximo ato após a sentença | proximo_ato_sentenca | 7d9bf5e7-17ac-4381-9a16-f05227a821df | radio_horizontal | não | Recurso; Trânsito em julgado |

**Fase 15. Recurso (9)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções / config |
|---|---|---|---|---|---|---|
| 1 | Quem recorreu | quem_recorreu | 3e792fb1-6a45-4fd1-9133-6a71c9d2616a | checklist_vertical | **sim** | Escritório; Parte contrária (INSS, empresa, réu); MPF |
| 2 | Recurso | recurso | 01910ac0-fc59-4d96-b7fd-d084245c246f | checklist_vertical | não | Embargos de declaração; Recurso inominado; Apelação; Contrarrazões; Recurso ordinário (trabalhista); Agravo de instrumento; Agravo interno; Pedido de uniformização; Recurso especial; Recurso de revista; Recurso extraordinário |
| 3 | Acórdãos | acordaos | 252b3983-6d2b-4697-a133-e0b486d10f80 | attachment | não | .pdf, .doc, .docx, image/*; múltiplos: sim; até 10 arquivos; 25 MB |
| 4 | Cliente avisado do recurso? | cliente_avisado_recurso_2 | adb49bf6-3554-4126-b35b-f90d5357458b | radio_horizontal | não | Sim; Não |
| 5 | Sustentação oral? | sustentacao_oral | 6d1af3c3-0cdf-4f9c-8593-92e77e1e128a | radio_horizontal | não | Sim – pedida; Não |
| 6 | Data e hora da sessão | data_da_sessao | c0718866-31cf-4b44-aff5-fb1134c08789 | datetime | não | — |
| 7 | Forma e link da sessão | link_da_sessao | b06dd488-ffab-41e7-9349-eea8270561ab | short_text | não | — |
| 8 | Cliente avisado da sessão? | cliente_avisado_sessao | daf3aa22-e453-44b4-8356-b8e70c0ac4cd | radio_horizontal | não | Sim; Não |
| 9 | Resultado do recurso | resultado_recurso | 7adad787-69b0-4338-be72-dedd12f7ce94 | radio_horizontal | não | Aguardando julgamento; Julgado – houve novo recurso; Julgado – sem novo recurso |

**Fase 16. Trânsito em julgado (2)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções / config |
|---|---|---|---|---|---|---|
| 1 | Transitou em julgado? | transitou | f5e74500-2cd6-4bbd-b89d-4b5b7b7aab8a | radio_horizontal | **sim** | Ainda não; Sim |
| 2 | Data do trânsito | data_do_transito | c11fad79-816a-4ed1-b2c3-e59b5510baa2 | date | não | — |

**Fase 17. Cumprimento de sentença (17)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções / config |
|---|---|---|---|---|---|---|
| 1 | Ofício de implantação expedido? | oficio_implantacao | 39341372-87a1-4559-8e6a-b9a9233cd20b | radio_horizontal | não | Sim; Não |
| 1 | Tipo de cumprimento | tipo_cumprimento | a343edb9-d127-49f1-bd3a-dfa2d06a8922 | checklist_vertical | não | Implantação de benefício; Liquidação; Execução / penhora; Pagamento de acordo em parcelas; Obrigação de fazer; Formal de partilha e registro dos bens |
| 2 | DIB | dib | 25f97e80-06ba-4cd4-bcfe-8fd2ef1daf38 | date | não | — |
| 3 | DIP | dip | 393c5e64-2d0c-467b-b4df-b64c4bc525d0 | date | não | — |
| 4 | RMI | rmi | e7f292a3-fc73-4455-a5c6-a630a55a6416 | currency | não | BRL, 2 decimais, pt-BR, mín. 0 |
| 5 | Benefício implantado? | beneficio_implantado | 84f9de23-4510-4d20-b7c4-65793001f0a1 | radio_horizontal | não | Sim; Não |
| 6 | Cliente avisado da implantação? | cliente_avisado_implantacao_2 | 43605792-bd1e-4734-a231-e142a7358e82 | radio_horizontal | não | Sim; Não |
| 10 | Destaque de honorários contratuais pedido? | destaque_honorarios | 7fc7751f-595f-41dd-b31f-c8fbb126cc89 | radio_horizontal | não | Sim; Não |
| 11 | Requisição | requisicao | 0514ea1f-96f1-467d-a519-7e3c387e2fba | radio_horizontal | não | RPV; Precatório |
| 12 | Data da expedição | data_da_expedicao | 12e728ca-ad4e-4824-81e1-beb1af46c7cf | date | não | — |
| 13 | Valor dos atrasados | valor_atrasados | 798a03ad-49ec-4fc0-94ad-4b9084148b05 | currency | não | BRL, 2 decimais, pt-BR, mín. 0 |
| 13 | Formal de partilha ou carta de sentença expedida? | formal_partilha | 82c7676d-5a86-4a3e-bad6-20a6623eda1f | radio_horizontal | não | Sim; Não |
| 14 | Cálculos | calculos | 08880c22-3e4f-43a6-962f-3813a2fd620c | radio_horizontal | não | Do INSS; Do escritório; Da contadoria |
| 14 | Registro e transferência dos bens | transferencias | 107a417d-2848-42d4-a5d1-dfa9231f4a2f | checklist_vertical | não | Cartório de registro de imóveis; Detran; Bancos e aplicações; Outros |
| 15 | Prestação de contas | prestacao_de_contas | 36833f52-8843-4bae-938c-4cb4dd2f09f8 | checklist_vertical | não | Alvará ou levantamento feito; Valor depositado conferido; Honorários e parcelas do termo aditivo calculados; Demonstrativo enviado ao cliente; Repasse ao cliente feito |
| 16 | Anotações do levantamento | anotacoes_do_levantamento | fdb980c9-6f27-44ba-98dd-a72376255d67 | long_text | não | — |
| 16 | Cumprimento concluído? | cumprimento_concluido | 771c3e0e-5847-434a-90e7-52712270ac41 | radio_horizontal | não | Sim; Não |

**Fase 18. Arquivamento (1)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções / config |
|---|---|---|---|---|---|---|
| 1 | Motivo do arquivamento | motivo_do_encerramento | c3f81a7c-4369-4df2-9a4b-430f9b861c21 | select | não | Analisado e não distribuído; Desinteresse do cliente; Determinação judicial; Aguardando custas ou honorários; Concluído; Outro |

**Fase DESISTÊNCIA / EXTINTO (1)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções / config |
|---|---|---|---|---|---|---|
| 1 | Motivo da desistência ou extinção | motivo_da_extincao | 72edcc2b-3d52-498b-a0f5-8d18bef22606 | select | não | Analisado e não distribuído; Desinteresse do cliente; Determinação judicial; Aguardando custas ou honorários; Concluído; Outro |

Fases sem campos: nenhuma.

Observação: o campo "Cliente" (database) tem `is_form_field` = true; os demais, false. Nenhum campo inativo e nenhum com condição de visibilidade. O campo "Processo" (fase 05) liga à base de Processos f7620eec-9146-40ad-aac8-7a848811fd82; "Parte adversa" (fase 01) liga à base 0ec1dbb7-863d-4562-82ba-8109a2564214.

### Formulários (1)

- **Formulário inicial** — ID f3a1953c-5386-4313-bef5-6ecca6387d29 · `form_mode` = **create** (é o inicial) · fase 01. Processos novos · ativo · avança ao enviar: não · token 8e8f86de-11d7-416a-a113-8a57e63938ff · link público https://crm.infinitum.app.br/public/forms/8e8f86de-11d7-416a-a113-8a57e63938ff · botão "Enviar" (#3b82f6) · fundo #ffffff, texto #1f2937 · criado e atualizado em 02/11/2026.
  - Campos do formulário: 1 — **Cliente** (database, base 282135db-4615-49cc-80bf-c765484782d7; ligados Nome [obr.], E-mail, Telefone, CPF/CNPJ), não obrigatório.
  - Tags disponíveis no formulário: as 12 tags do quadro.

### Automações (25; todas ativas)

Todas as de "Mover" têm gatilho `field_updated` com condição única (operador equals, modo any) e ação única `move_card`.

| # | Nome | ID | Fase do gatilho | Condição | Ação |
|---|---|---|---|---|---|
| 1 | Mover: 01. Sim → 02. Elaboração da inicial | cd4cc29b-389f-41eb-8bb9-c296158b8d6c | 01. Processos novos | "Temos todos os documentos?" = Sim | move_card → 02. Elaboração da inicial |
| 2 | Mover: 02. Sim → 03. Revisão | 18c3859a-6bb7-4a6c-9674-70699b574c7a | 02. Elaboração da inicial | "Pronta para revisão?" = Sim | move_card → 03. Revisão |
| 3 | Mover: 03. Sim → 04. Protocolo | 7ee827e3-c9be-4182-b460-8f4ab0196646 | 03. Revisão | "Aprovada para protocolo?" = Sim | move_card → 04. Protocolo |
| 4 | Mover: 04. Sim → 05. Protocolado | e32c2211-2b1e-4dd0-afd2-6f5e14a9db6e | 04. Protocolo | "Protocolada?" = Sim | move_card → 05. Protocolado |
| 5 | Mover: 05. Sim → 06. Admissão | 87d19d40-e9ec-450e-8c1d-6fb3e97eb1a0 | 05. Protocolado | "Saiu a decisão inicial?" = Sim | move_card → 06. Admissão |
| 6 | Mover: 06. Recebida → 07. Citação | 036e78e1-cd7e-4d9d-8ca9-ea284864e8c5 | 06. Admissão | "Decisão inicial" = Recebida | move_card → 07. Citação |
| 7 | Mover: 07. Audiência de conciliação → 08. Audiência de conciliação | 78e7b56e-b301-4137-9059-1a3fe88f5eb5 | 07. Citação | "Citada; próximo ato" = Audiência de conciliação | move_card → 08. Audiência de conciliação |
| 8 | Mover: 07. Contestação → 09. Contestação | 760973f2-b1c9-447d-99c0-4155c322dd23 | 07. Citação | "Citada; próximo ato" = Contestação | move_card → 09. Contestação |
| 9 | Mover: 08. Sem acordo → 09. Contestação | c4770d4f-15b1-45fb-b9f0-45b4ca531b53 | 08. Audiência de conciliação | "Resultado da conciliação" = Sem acordo | move_card → 09. Contestação |
| 10 | Mover: 08. Não realizada → 09. Contestação | cd1864ef-43af-4b90-a52a-ca69019c629d | 08. Audiência de conciliação | "Resultado da conciliação" = Não realizada | move_card → 09. Contestação |
| 11 | Mover: 08. Sim → 17. Cumprimento de sentença | 3b0268d4-e6f4-4ee7-ae60-f4648a270005 | 08. Audiência de conciliação | "Acordo homologado?" = Sim | move_card → 17. Cumprimento de sentença |
| 12 | Mover: 09. Sim → 10. Impugnação | db321a68-8a96-43ce-b9a1-0d3cbf8f984c | 09. Contestação | "Contestação apresentada?" = Sim | move_card → 10. Impugnação |
| 13 | Mover: 10. Sim → 11. Produção de provas | ba1a6585-7b64-48d8-a791-dc2508d49d44 | 10. Impugnação | "Impugnação apresentada?" = Sim | move_card → 11. Produção de provas |
| 14 | Mover: 11. Perícia → 12. Perícia | b09f1525-e754-404c-a2e7-faa6a4c29b44 | 11. Produção de provas | "Próximo ato" = Perícia | move_card → 12. Perícia |
| 15 | Mover: 11. Audiência de instrução → 13. Audiência de instrução | fd3dc5e9-5254-4f06-924b-78edfc28f348 | 11. Produção de provas | "Próximo ato" = Audiência de instrução | move_card → 13. Audiência de instrução |
| 16 | Mover: 11. Sentença (julgamento antecipado) → 14. Sentença | abc44531-6485-4f54-b704-8b281bb91f61 | 11. Produção de provas | "Próximo ato" = Sentença (julgamento antecipado) | move_card → 14. Sentença |
| 17 | Mover: 12. Audiência de instrução → 13. Audiência de instrução | 8545850d-25f5-4223-a0dc-1b26a8fa099a | 12. Perícia | "Próximo ato após a perícia" = Audiência de instrução | move_card → 13. Audiência de instrução |
| 18 | Mover: 12. Sentença → 14. Sentença | ec4fdae1-e1fb-4436-94c4-5a05a72ca3cc | 12. Perícia | "Próximo ato após a perícia" = Sentença | move_card → 14. Sentença |
| 19 | Mover: 13. Sim → 14. Sentença | 06d3aaf5-b3c1-43c2-a3e0-a027d875d536 | 13. Audiência de instrução | "Audiência realizada?" = Sim | move_card → 14. Sentença |
| 20 | Mover: 14. Recurso → 15. Recurso | bb6a6b8b-3514-4bf7-9b47-8dbda655def6 | 14. Sentença | "Próximo ato após a sentença" = Recurso | move_card → 15. Recurso |
| 21 | Mover: 14. Trânsito em julgado → 16. Trânsito em julgado | 809fd428-66ef-4bc9-bffb-dfc19056e4f8 | 14. Sentença | "Próximo ato após a sentença" = Trânsito em julgado | move_card → 16. Trânsito em julgado |
| 22 | Mover: 15. Julgado – sem novo recurso → 16. Trânsito em julgado | 4ff79f9a-89c2-4a17-b3e9-60bb873a5310 | 15. Recurso | "Resultado do recurso" = Julgado – sem novo recurso | move_card → 16. Trânsito em julgado |
| 23 | Mover: 16. Sim → 17. Cumprimento de sentença | 5cf65f64-1f5a-4abe-b1b0-00548b438138 | 16. Trânsito em julgado | "Transitou em julgado?" = Sim | move_card → 17. Cumprimento de sentença |
| 24 | Mover: 17. Sim → 18. Arquivamento | 24709fb9-2155-476b-85d5-0ce3e3c060af | 17. Cumprimento de sentença | "Cumprimento concluído?" = Sim | move_card → 18. Arquivamento |
| 25 | Sentença → tarefas de embargos e recurso | 3bf20621-6626-4145-9a0b-bfe997097d58 | 14. Sentença | gatilho `phase_changed`, direção **entered** (card entra na fase) | 2 ações em sequência (ver abaixo) |

Detalhe da automação 25 (criada em 01/11/2026). Descrição: "Card entra em 10. Sentença: cria duas tarefas sem data. A advogada lança o prazo; nenhuma automação calcula prazo." (a descrição cita "10. Sentença", nome antigo; a fase hoje é "14. Sentença", c337f674-…).
- Ação 1: create_task · título "Analisar embargos de declaração (5 dias úteis)" · descrição "Verificar omissão, contradição, obscuridade ou erro material (DIB, DIP, RMI). A advogada confere o prazo no sistema do tribunal e lança a data." · responsáveis: nenhum · prazo: none.
- Ação 2: create_task · título "Analisar recurso" · descrição "Decidir se recorre ou registrar que não há interesse recursal. A advogada confere o prazo no sistema do tribunal e lança a data." · responsáveis: nenhum · prazo: none.

As descrições das automações 1 a 24 repetem o padrão "Na fase \"X\", quando o campo \"<field_id>\" = \"<valor>\", o card vai para \"Y\"." (a nº 2 cita a fase pelo nome antigo "02. Elaborar inicial"). Criadas em 04/11/2026, exceto a nº 2 (02/11/2026).

Lacunas observadas (só registro): não há automação para "Decisão inicial" = Emendar/Indeferida, "Resultado da conciliação" = Acordo, "Julgado – houve novo recurso", nem para DESISTÊNCIA / EXTINTO; nenhuma cria tarefa de perícia ou audiência.

### Tags (12; todas ativas)

| Tag | ID | Cor |
|---|---|---|
| APOSENTADORIA | 33c04a2a-1155-4ea8-87cd-694b43f7d0e2 | #3B82F6 |
| BPC/LOAS | cff362e0-129e-4478-a867-7201ff60052f | #F59E0B |
| INCAPACIDADE | b75374e7-3db9-4072-b45a-2abf5c8a5d86 | #EF4444 |
| PCD | 7bcef444-acbb-475b-8ff8-e92f7cc45ed1 | #8B5CF6 |
| PENSÃO POR MORTE | 23cc32d5-c499-4d50-8af3-0b086f6f9b56 | #6B7280 |
| PLANEJAMENTO | b398b815-d9ef-421a-add8-492d93da8610 | #10B981 |
| REVISÃO | 2fdd1db0-e252-42a9-88c2-afa8ec8451dd | #06B6D4 |
| RURAL | 53cd7e41-4e4d-450a-80a6-e13d6a8e7de2 | #84CC16 |
| SALÁRIO-MATERNIDADE | c137f71d-c6cc-4d11-9254-354d3bc0ef00 | #EC4899 |
| SAÚDE | 9a59177f-57ac-495a-a272-73e209abe4ee | #14B8A6 |
| SERVIDOR PÚBLICO | ef7daac2-8adf-4683-8f53-b4811daf83db | #1E3A8A |
| TRABALHISTA | 85677112-cc89-46b9-aaf8-2b59e9735bc2 | #F97316 |

---

## 6. Peticionamento

- **ID:** 859972e4-a595-4203-8728-b6e8425afef3
- **Descrição:** Prazos e petições intermediárias, judiciais e administrativas (INSS e CRPS), da publicação ao protocolo.
- **Setor:** juridico · **Tipo:** lead · **Cor:** #7C3AED · **Ativo:** sim · **Restrito:** não · **unique_field:** null · **settings:** null
- **Criado em:** 2026-11-01

### Fases (8, em ordem de posição)

| Pos. | Fase | ID | Descrição | Cor | Cards diretos | Fase de conclusão |
|---|---|---|---|---|---|---|
| 0 | 01. Caixa de entrada | 8d9b58c8-d1e9-4596-ac02-a9dbea2c70f9 | Publicação enviada pela Controladoria ou demanda administrativa aberta à mão (carta, exigência, decisão do INSS ou do CRPS). | #EC4899 | sim | não |
| 1 | 02. Análise e estratégia | 9f9705b4-6196-4930-b718-044a979d55c6 | Conferir o ato nos autos ou no Meu INSS e decidir a providência. A advogada confere o prazo. | #8B5CF6 | não | não |
| 2 | 03. Elaboração | c0202c29-1c0b-4e08-821e-9f18f1f9b679 | Elaboração da petição ou da resposta administrativa. | #3B82F6 | não | não |
| 3 | 04. Revisão | 9d001d8f-a2f4-4112-8845-362c45372007 | Revisão pela advogada antes do protocolo. | #1E3A8A | não | não |
| 4 | 05. Protocolar | 36e494dd-d78d-4269-bcab-cda2b89c597a | Protocolo feito por pessoa, nunca por automação. | #06B6D4 | não | não |
| 5 | CONCLUÍDO – PROTOCOLADO | ebd7c841-4b94-4bca-8a8f-a8796b8fef22 | Peça protocolada dentro do prazo. | #10B981 | não | **sim** |
| 6 | SEM PROVIDÊNCIA | 4f9cbe88-a389-488c-a97d-2e77fd84778c | Mero expediente ou ciência, sem petição. | #6B7280 | não | **sim** |
| 7 | NÃO CONCLUÍDO | 6b8f6939-c8be-42d3-bd33-0d4e8bda5519 | Providência não cumprida (registrar o motivo nas anotações). | #EF4444 | não | **sim** |

Prazo/SLA: a API não devolve campo de prazo ou SLA nas fases. O prazo do card fica nos campos de data com `syncWithCardDueDate: true` (abaixo). Todas ativas.

### Campos (32; total informado pela API: 32)

Nenhum inativo; nenhum com condição de visibilidade. Só o "Cliente" tem `is_form_field` = true.

**Fase 01. Caixa de entrada (14)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções / config |
|---|---|---|---|---|---|---|
| 1 | Âmbito | ambito | 7a7bad84-d3ca-4f4b-a4e6-7c3c98913866 | radio_horizontal | **sim** | Judicial; Administrativo – INSS; Administrativo – CRPS |
| 2 | Cliente | cliente | 4349c441-bdf4-4262-b95d-c2c61519e390 | database | não | base 282135db-4615-49cc-80bf-c765484782d7; campos ligados: Nome [obr.], E-mail, Telefone, CPF/CNPJ |
| 3 | Número do processo ou do requerimento | numero_processo | 5a409e7f-0676-419a-a17b-937de5c61573 | short_text | não | — |
| 4 | Processo | processo | 151f0d4e-0a5b-49de-9a4a-49b138763bcf | database | não | base f7620eec-9146-40ad-aac8-7a848811fd82; allow_multiple: false; title_from_field: numero_do_processo; campos ligados: Número do Processo, Anotações do escritório (ADVBOX), Pasta/Código Interno, Tribunal, Órgão / Vara, Área do Direito, Tipo de Ação, Fase, Instância, Cliente, Parte Contrária, Advogado Responsável, Data de Cadastro (sistema), Data de Distribuição/Protocolo, Data de Encerramento, Status do Processo (select), Prognóstico, Valor da Causa, Forma de Cobrança, Honorários, Honorários % êxito, E-mail para notificação, Telefone para notificação, Observações, Anexos, Status do Processo (label_select, field_25), Benefício, DER, NB do benefício discutido |
| 5 | Tipo de comunicação | tipo_de_comunicacao | cf88653f-afda-4180-b3e7-556a6e02f07b | short_text | não | — |
| 6 | Tribunal / órgão | tribunal_orgao | 2f1f209a-482e-4b02-af1e-6bf845d40fc3 | short_text | não | — |
| 7 | Data da publicação ou da carta | data_publicacao | 964bf23c-e41b-4fdb-bc62-0e34be4b623a | date | não | — |
| 8 | Resumo da publicação ou da carta | resumo | e789c4fe-86e4-4860-bdfd-ceba2b69daec | long_text | não | — |
| 9 | Link da publicação | link_publicacao | 0563bb55-c6e0-4bd2-9434-4ef170e01995 | url | não | — |
| 10 | Prazo estimado pela IA (conferir; não é o prazo fatal) | prazo_estimado_ia | 3e4e3b65-dabb-4991-9431-6fb473de1343 | date | não | syncWithCardDueDate: true |
| 11 | Análise da IA | analise_ia | 01decf95-637f-46d5-8de0-38ed1b248d49 | long_text | não | — |
| 12 | Carta ou documento do INSS / CRPS | documento_administrativo | 0a3f7dd1-f1fe-4d54-a5cb-b0723d354110 | attachment | não | .pdf, .doc, .docx, image/*; múltiplos: sim; até 10 arquivos; 25 MB |
| 13 | Anotações da entrada | anotacoes_da_entrada | d0502142-3769-4f6d-93fa-bdcaa89fdbad | long_text | não | — |
| 14 | Regime previdenciário | regime_previdenciario | 0c98f2bb-857e-436a-b5fd-230401923aed | select | não | RGPS (INSS); RPPS – Município de Patos de Minas (IPREM); RPPS – Estado de Minas Gerais; RPPS – Estado de São Paulo (SPPREV); RPPS – Estado do Rio de Janeiro |

**Fase 02. Análise e estratégia (6)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções / config |
|---|---|---|---|---|---|---|
| 1 | Providência | providencia | 0541e681-fe81-48c7-a2c4-31c741257344 | select | **sim** | Manifestação simples; Réplica; Especificação de provas; Manifestação sobre laudo; Quesitos; Embargos de declaração; Recurso; Contrarrazões; Cumprimento de sentença / cálculos; Cumprimento de exigência do INSS; Recurso ao CRPS; Contrarrazões ao recurso do INSS; Mandado de segurança; Ciência / sem petição; Outro |
| 2 | Prazo fatal conferido pela advogada | prazo_fatal_conferido | c3407319-c532-49b3-81ed-6041908c0797 | date | não | syncWithCardDueDate: true |
| 3 | Prazo interno | prazo_interno | 21a75bc5-b876-4ef2-b469-759f73f58342 | due_date | não | — |
| 4 | Responsável pela peça | responsavel_peca | 49cb94e7-dcbf-4b7b-a0e0-e9c3d4e99850 | assignee_select | não | — |
| 5 | Análise | checklist_analise | aae205a3-8b61-4c37-9fb3-9426e65e8588 | checklist_vertical | **sim** | Ato conferido nos autos ou no Meu INSS; Prazo conferido pela advogada (dias úteis ou corridos, conforme a regra); Prazo lançado na agenda; Cliente precisa ser avisado |
| 6 | Anotações da análise | anotacoes_da_analise | 79be8c76-d1c6-4f7b-bdeb-ee48568910e6 | long_text | não | — |

**Fase 03. Elaboração (3)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções / config |
|---|---|---|---|---|---|---|
| 1 | Link da peça | link_da_peca | a84d7371-8eb5-4552-8ae5-28d9fec7024a | url | não | — |
| 2 | Peça pronta para revisão? | peca_pronta | 5bdf2173-04c3-4c76-8a8f-95df11f86afa | radio_horizontal | **sim** | Sim; Não |
| 3 | Anotações da elaboração | anotacoes_da_elaboracao | cc28f3f9-709e-4ed5-b39d-9a21d9c1f21b | long_text | não | — |

**Fase 04. Revisão (5)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções / config |
|---|---|---|---|---|---|---|
| 1 | Aprovada para protocolo? | aprovada_para_protocolo | a5bee8dd-b7eb-423e-8bc7-056af6048b7b | radio_horizontal | **sim** | Sim; Não |
| 2 | Correções necessárias | correcoes_necessarias | 894dc38d-5e10-4675-a282-7d34ba1171da | long_text | não | — |
| 3 | Checagem antes do protocolo | checagem_protocolo | 8e8843f6-1401-497f-801f-eeb71d9044ea | checklist_vertical | **sim** | Fatos, datas e valores conferidos no documento de origem; Contas refeitas; PDFs testados no Acrobat |
| 4 | Peça revisada | peca_revisada | 8ecb7735-fe1e-40d4-8a20-21442b904d05 | attachment | não | .pdf, .doc, .docx, image/*; múltiplos: sim; até 10 arquivos; 25 MB |
| 5 | Anotações da revisão | anotacoes_da_revisao | b1b7d6e1-b33a-472b-9132-36d1aed9b5a1 | long_text | não | — |

**Fase 05. Protocolar (4)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções / config |
|---|---|---|---|---|---|---|
| 1 | Data do protocolo | data_do_protocolo | 8ade77fd-f0a0-46cb-b9df-6390e52010af | date | **sim** | — |
| 2 | Comprovante de protocolo | comprovante_protocolo | a0df1173-337c-4b33-a895-7803c2b5e504 | attachment | não | .pdf, .doc, .docx, image/*; múltiplos: sim; até 10 arquivos; 25 MB |
| 3 | Cliente avisado? | cliente_avisado | b6b314dd-9ffa-4ea1-ae8f-a46c92c01be7 | radio_horizontal | não | Sim; Não |
| 4 | Anotações do protocolo | anotacoes_do_protocolo | 4a5da753-8786-47c3-9366-4b2a47dc156b | long_text | não | — |

Fases sem campos: CONCLUÍDO – PROTOCOLADO; SEM PROVIDÊNCIA; NÃO CONCLUÍDO.

### Formulários (1)

- **Formulário inicial** — ID 0bbfc798-f4e3-4a52-832e-a9eee80fd587 · `form_mode` = **create** (é o inicial) · fase 01. Caixa de entrada · ativo · avança ao enviar: não · token 48480467-2073-4eb4-a6c9-ec3305977982 · link público https://crm.infinitum.app.br/public/forms/48480467-2073-4eb4-a6c9-ec3305977982 · botão "Enviar" (#3b82f6) · fundo #ffffff, texto #1f2937 · criado 02/11/2026.
  - Campos do formulário: 1 — **Cliente** (database, base 282135db-…; ligados Nome [obr.], E-mail, Telefone, CPF/CNPJ), não obrigatório. (O campo obrigatório "Âmbito" da fase 01 não está no formulário.)
  - Tags disponíveis no formulário: as 12 tags do quadro.

### Automações (3; todas ativas; criadas em 02/11/2026)

| # | Nome | ID | Gatilho | Condição | Ação |
|---|---|---|---|---|---|
| 1 | Mover: 02. Ciência / sem petição → SEM PROVIDÊNCIA | b78d5d01-b66c-409c-bbf8-909165ac9c7f | field_updated, fase 02. Análise e estratégia | "Providência" = Ciência / sem petição | move_card → SEM PROVIDÊNCIA (4f9cbe88-…) |
| 2 | Mover: 03. Sim → 04. Revisão | 466a199c-3aa0-4111-9e97-d21d108a8c4b | field_updated, fase 03. Elaboração | "Peça pronta para revisão?" = Sim | move_card → 04. Revisão (9d001d8f-…) |
| 3 | Mover: 04. Sim → 05. Protocolar | d7e664e3-353e-407f-9d4d-60f1259ff2b3 | field_updated, fase 04. Revisão | "Aprovada para protocolo?" = Sim | move_card → 05. Protocolar (36e494dd-…) |

Descrições: padrão "Na fase \"X\", quando o campo \"<field_id>\" = \"<valor>\", o card vai para \"Y\"." Operador equals, modo any, uma ação cada.

Lacunas observadas (só registro): 01 → 02 e 02 → 03 (com providência ≠ ciência) são manuais; 05 → CONCLUÍDO – PROTOCOLADO é manual; nenhuma automação cria tarefa de prazo (D-2 / fatal).

### Tags (12; todas ativas)

| Tag | ID | Cor |
|---|---|---|
| APOSENTADORIA | fdd60265-48d1-4c00-9f0b-efa5dddb353c | #3B82F6 |
| BPC/LOAS | 7969f086-c28c-49ca-ab44-409b3d00c071 | #F59E0B |
| INCAPACIDADE | c6c61e17-79f1-4c1b-89ce-004164cbaf22 | #EF4444 |
| PCD | 35739fc1-844e-4554-9e2e-0a427b55ca88 | #8B5CF6 |
| PENSÃO POR MORTE | 7a7c24ec-8a29-4f35-a0a9-9549520fac2e | #6B7280 |
| PLANEJAMENTO | d433a2a7-4119-48b2-a214-0a0147fa29a1 | #10B981 |
| REVISÃO | df363f52-50ec-47db-8344-188481261677 | #06B6D4 |
| RURAL | 3e90e2de-4942-44f2-8ecc-00f04157b547 | #84CC16 |
| SALÁRIO-MATERNIDADE | e2a94ebf-28e0-415e-8fb6-c11de81f9579 | #EC4899 |
| SAÚDE | ed34058f-4365-4d92-92fd-e9ff3264a8ca | #14B8A6 |
| SERVIDOR PÚBLICO | e933384f-99d9-4ae1-93f7-5aef10aac202 | #1E3A8A |
| TRABALHISTA | e379e662-c5ab-4156-81ef-3baff946287b | #F97316 |


---

## 7. Marketing

- **ID:** 8564d8fe-7b80-4746-82bb-acf70ff8ac3a
- **Descrição:** Produção e publicação de conteúdo.
- **Setor:** marketing · **Tipo:** "" (vazio) · **Cor:** #EC4899 · **Ativo:** sim · **Restrito:** não · **unique_field:** "" · **settings:** null
- **Criado em:** 2026-11-01 (atualizado 01/11/2026 21:55)

### Fases (15, em ordem de posição)

| Pos. | Fase | ID | Descrição | Cor | Cards diretos | Fase de conclusão |
|---|---|---|---|---|---|---|
| 0 | 01. Triagem | 7798019a-2a77-41fe-90ae-9443067be9fb | Entrada das demandas de marketing. | #EC4899 | sim | não |
| 1 | 02. Copy | 5151da53-602a-475b-aabe-be6426f7b24e | Texto do conteúdo. | #8B5CF6 | não | não |
| 2 | 03. Gravação | 61c60f26-0769-4bf8-bd2e-6d800d14f467 | Gravação do vídeo. | #3B82F6 | não | não |
| 3 | 04. Edição de vídeo | 0093d8d3-6390-4a43-988f-99722e8df79c | Edição do vídeo. | #3B82F6 | não | não |
| 4 | 05. Web Designer | 146071ce-2e04-4570-b2e3-ecba1305a0a6 | Site e páginas. | #3B82F6 | não | não |
| 5 | 06. Designer | 69802274-3f17-487c-881a-f39646d62451 | Peças gráficas. | #3B82F6 | não | não |
| 6 | Pausado | ac4c07f8-c4ef-4c9d-b8d7-1cefbb7a2c33 | Demanda parada, com motivo e novo prazo. | #6B7280 | não | não |
| 7 | 07. Revisão | a1843ee8-9681-4454-b340-e3d75f089188 | Revisão antes de publicar (sem promessa de resultado, Código de Ética da OAB). | #06B6D4 | não | não |
| 8 | 08. Postar / Programar | 0a6b5c96-a6ff-4f21-ae34-6965e080b6b4 | Publicação ou agendamento. | #06B6D4 | não | não |
| 9 | 09. Tráfego | c89f6673-a8a5-4892-9d1e-b7a6c65c900e | Impulsionamento e campanhas. | #10B981 | não | não |
| 10 | 10. Análise | 3e313135-67cc-4c0b-9532-20d5128b4d50 | Resultado do conteúdo e das campanhas. | #10B981 | não | não |
| 11 | Financeiro Google Ads | c0f77a35-c46b-44f5-bd46-cd4e16e25bdd | Pagamentos do Google Ads. | #6B7280 | não | não |
| 12 | MultiChat | dda805ca-5655-4f0b-858a-1dd852c882f0 | Demandas do MultiChat. | #6B7280 | não | não |
| 13 | FEITO | 58c6aa48-99e8-4449-b781-24f75223ff17 | Demanda concluída. | #84CC16 | não | **sim** |
| 14 | NÃO FEITO | 50d59d4a-1743-48a6-8ce2-80af66df9e55 | Demanda cancelada. | #EF4444 | não | **sim** |

Prazo/SLA: a API não devolve campo de prazo ou SLA nas fases. Todas ativas.

### Campos (41; total informado pela API: 41)

Nenhum inativo; nenhum com condição de visibilidade. Só "Título da demanda" tem `is_form_field` = true (criado pelo formulário inicial, posição 1001).

**Fase 01. Triagem (10)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções / config |
|---|---|---|---|---|---|---|
| 1 | Demanda | demanda | 744b7fde-0784-4b45-b9be-fb5b52a9d85e | long_text | **sim** | — |
| 2 | Tipo de peça | tipo_de_peca | a39fe856-409d-4847-b26b-11aa33b4644d | select | não | Post feed; Reels / vídeo; Stories; Carrossel; Artigo / blog; Página do site; Anúncio; E-mail / WhatsApp; Evento / palestra; Outro |
| 3 | Tema | tema | 7b72ef0d-bf95-42c2-b5c3-259b0c4536b2 | select | não | Aposentadoria por idade urbana; Aposentadoria por idade rural; Aposentadoria híbrida; Aposentadoria por tempo de contribuição (regras de transição); Aposentadoria especial; Aposentadoria da pessoa com deficiência; Aposentadoria do professor; Auxílio por incapacidade temporária; Aposentadoria por incapacidade permanente; Auxílio-acidente; BPC/LOAS – pessoa idosa; BPC/LOAS – pessoa com deficiência; Salário-maternidade; Pensão por morte; Auxílio-reclusão; Revisão de benefício; Restabelecimento de benefício cessado; Planejamento previdenciário; CTC / averbação de tempo; Servidor público (RPPS); Professor – progressão na carreira; Trabalhista; Direito da saúde; Institucional; Outro |
| 4 | Público | publico | f72ed9fc-b05e-4e8e-bc93-fb45c8f6c8d5 | select | não | Segurado do INSS; Professor(a); Servidor público; Pessoa com deficiência; Trabalhador rural; Geral |
| 5 | Canais | canais | dff3aa90-a6ce-4eb1-a19a-900049fadda8 | checklist_vertical | não | Instagram; Facebook; YouTube; TikTok; Google Meu Negócio; Site; WhatsApp |
| 6 | Responsável | responsavel | ef1f0858-752f-49ae-9a1f-656d30f8eec0 | assignee_select | não | — |
| 7 | Data desejada de publicação | data_desejada | 96b03f58-2e69-4b56-b781-a3366988eb00 | due_date | não | — |
| 8 | Referências | referencias | 0d902b09-c44a-42a1-834e-24598804f3db | attachment | não | .pdf, .doc, .docx, image/*; múltiplos: sim; até 10 arquivos; 25 MB |
| 9 | Anotações da triagem | anotacoes_da_triagem | 7072ba76-0d44-4250-a4db-a49462876bf9 | long_text | não | — |
| 1001 | Título da demanda | form_e47bf58f_1 | 83ea1732-91ad-455e-a40e-f4e45051c697 | text | **sim** | — (campo do formulário) |

**Fase 02. Copy (2)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções / config |
|---|---|---|---|---|---|---|
| 1 | Texto ou roteiro | texto_roteiro | c9d1d3b2-48e4-4b82-a4e8-2a0904586048 | long_text | não | — |
| 2 | Link do roteiro | link_roteiro | 80e65e3b-28e9-4188-b223-6ba5bd243d65 | url | não | — |

**Fase 03. Gravação (3)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções / config |
|---|---|---|---|---|---|---|
| 1 | Data e hora da gravação | data_gravacao | f289a13a-d2ca-4df5-a150-a4e8b2d04f1a | datetime | não | — |
| 2 | Quem grava | quem_grava | e15711d6-0242-453e-bb74-e3ac618c5ae0 | assignee_select | não | — |
| 3 | Local da gravação | local_gravacao | 01783056-0522-4ef6-a3dd-0a0de3ba966d | short_text | não | — |

**Fase 04. Edição de vídeo (1)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções / config |
|---|---|---|---|---|---|---|
| 1 | Link do vídeo editado | link_video_editado | 3cc91b4c-ad65-4ab1-bcbb-79e62f836622 | url | não | — |

**Fase 05. Web Designer (1)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções / config |
|---|---|---|---|---|---|---|
| 1 | Link da página | link_pagina | 71253066-0804-46c2-b21e-d98e787fe6de | url | não | — |

**Fase 06. Designer (2)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções / config |
|---|---|---|---|---|---|---|
| 1 | Arte final | arte_final | d0f8f34b-412e-4917-8307-acf6876a672f | attachment | não | .pdf, .doc, .docx, image/*; múltiplos: sim; até 10 arquivos; 25 MB |
| 2 | Link do arquivo da arte | link_arte | b294ec5b-b6a4-4ce3-af09-224fb849542b | url | não | — |

**Fase Pausado (2)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções / config |
|---|---|---|---|---|---|---|
| 1 | Motivo da pausa | motivo_pausa | 880e0819-cc9b-489b-87d7-e32c211d6d96 | short_text | **sim** | — |
| 2 | Novo prazo | novo_prazo | 6ae71ad5-e8a6-4d14-b66e-717c08175241 | due_date | **sim** | — |

**Fase 07. Revisão (3)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções / config |
|---|---|---|---|---|---|---|
| 1 | Aprovado para publicar? | aprovado_publicar | 0a08f5ec-0180-446f-8dd5-cc6e820fac6d | radio_horizontal | **sim** | Sim; Não |
| 2 | Ajustes necessários | ajustes | 5a8f8d90-57b7-4ed8-a632-52b844af3c37 | long_text | não | — |
| 3 | Revisão ética da publicidade (Provimento 205/2021 da OAB) | revisao_etica | 53404ae3-9ca2-4b96-b51e-3340d502fa92 | checklist_vertical | **sim** | Sem promessa de resultado ou de ganho; Sem captação indevida ou mercantilização; Sem divulgação de valores de honorários; Conteúdo informativo e verídico; Dado ou imagem de cliente só com autorização |

**Fase 08. Postar / Programar (2)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções / config |
|---|---|---|---|---|---|---|
| 1 | Data e hora da publicação | data_publicacao | f893556a-a0ca-4491-8223-54b7a3c68cf1 | datetime | **sim** | — |
| 2 | Link da publicação | link_publicacao | 6bb857d3-3719-4ec1-bd5e-3e768c98e2c5 | url | não | — |

**Fase 09. Tráfego (5)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções / config |
|---|---|---|---|---|---|---|
| 1 | Plataforma | plataforma | a49d933f-8eb0-4815-9158-22db86384ab9 | select | não | Meta Ads; Google Ads; TikTok Ads; Outro |
| 2 | Investimento | investimento | 055e9735-3f63-446b-a570-484bcb109a11 | currency | não | BRL, 2 decimais, pt-BR, mín. 0 |
| 3 | Início da campanha | inicio_campanha | ae84f529-cbb5-4857-9204-0fc41834e4c9 | date | não | — |
| 4 | Fim da campanha | fim_campanha | 24edc78f-d6b4-4124-9f62-25770f026605 | date | não | — |
| 5 | Público-alvo da campanha | publico_alvo | bc14e2a6-0ee6-4aec-8097-1b8b5d020824 | long_text | não | — |

**Fase 10. Análise (5)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções / config |
|---|---|---|---|---|---|---|
| 1 | Alcance | alcance | 4f7b850a-60b9-4d9c-bf20-2f440ce7e0f9 | number | não | precision 0, step 1 |
| 2 | Engajamento | engajamento | d84ae7b0-50ea-49b1-858a-8ef4475dae03 | number | não | precision 0, step 1 |
| 3 | Leads gerados | leads_gerados | 1937b12d-f770-406c-9ff3-1c1cb7bdda63 | number | não | precision 0, step 1 |
| 4 | Custo por lead | custo_por_lead | 5066b3d7-0a1f-42c7-aa2b-d918ea437ee9 | currency | não | BRL, 2 decimais, pt-BR, mín. 0 |
| 5 | Conclusões | conclusoes | cb5a6672-2d9d-4414-b9bc-83fed72eac80 | long_text | não | — |

**Fase Financeiro Google Ads (3)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções / config |
|---|---|---|---|---|---|---|
| 1 | Valor pago | valor_pago | 0ec31d2c-0302-4454-8164-bcde2f9e9a39 | currency | não | BRL, 2 decimais, pt-BR, mín. 0 |
| 2 | Data do pagamento | data_pagamento | 4b508682-8ebd-42d5-8188-bc8103332b38 | date | não | — |
| 3 | Comprovante | comprovante | dd032433-a76d-4b26-ab91-edd21633173e | attachment | não | .pdf, .doc, .docx, image/*; múltiplos: sim; até 10 arquivos; 25 MB |

**Fase MultiChat (1)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções / config |
|---|---|---|---|---|---|---|
| 1 | Descrição da demanda do MultiChat | demanda_multichat | aa330f7e-079b-474a-9c25-3a38be908fbf | long_text | não | — |

**Fase NÃO FEITO (1)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções / config |
|---|---|---|---|---|---|---|
| 1 | Motivo de não ter sido feito | motivo_nao_feito | e63113e3-decf-449f-8253-aaf2a643b7d9 | short_text | não | — |

Fases sem campos: FEITO.

### Formulários (1)

- **Formulário inicial** — ID e47bf58f-5ef7-45ba-b9fc-0eb911ef6da9 · `form_mode` = **create** (é o inicial) · fase 01. Triagem · ativo · avança ao enviar: não · token 889653fe-be42-403f-b279-d744f87e2908 · link público https://crm.infinitum.app.br/public/forms/889653fe-be42-403f-b279-d744f87e2908 · botão "Enviar" (#3b82f6) · texto #1f2937 · criado 02/11/2026.
  - Campos do formulário: 1 — **Título da demanda** (text, obrigatório, placeholder "Digite aqui..."). Sem tags no formulário. (O campo obrigatório "Demanda" da fase 01 não está no formulário.)

### Automações

Nenhuma (total 0).

### Tags

Nenhuma (lista vazia).


---

## 8. Produção de conteúdos

- **ID:** 2ee65f94-e428-4d09-9cd1-113c7f9aaa26
- **Descrição:** Calendário e produção dos conteúdos das redes do escritório.
- **Setor:** marketing · **Tipo:** "" (vazio) · **Cor:** #8B5CF6 · **Ativo:** sim · **Restrito:** não · **unique_field:** "" · **settings:** null
- **Criado em:** 2026-11-01

### Fases (8, em ordem de posição)

| Pos. | Fase | ID | Descrição | Cor | Cards diretos | Fase de conclusão |
|---|---|---|---|---|---|---|
| 0 | Ideias de conteúdo / Demanda | 044aa904-1df3-4826-b41d-da64309dce73 | Banco de ideias e pedidos de conteúdo. | #3B82F6 | sim | não |
| 1 | Calendário de posts | 51794d10-e9a2-4a81-bd2f-ce24076162bb | Conteúdos com data definida. | #06B6D4 | não | não |
| 2 | Stories | 0ddc69cc-8203-482f-85df-021578a27c0d | Roteiros de stories. | #6B7280 | não | não |
| 3 | Copy | 3cb37e82-d386-41c2-ba70-7a82f2f49c32 | Texto do conteúdo. | #F97316 | não | não |
| 4 | Gravação | e439ea94-13cf-4bfb-954d-227ac15d795a | Gravação. | #6B7280 | não | não |
| 5 | Edição | b4befbf7-78d6-4199-b95b-d38e6e645ae7 | Edição. | #8B5CF6 | não | não |
| 6 | Agendado | 1deab28b-ba8c-4979-b8c1-19b231b59023 | Conteúdo pronto e agendado. | #6B7280 | não | não |
| 7 | Anúncios | 99cf96de-a7a1-433b-becb-07e33d7fdd98 | Conteúdos usados em anúncios. | #8B5CF6 | não | não |

Nenhuma fase está marcada como fase de conclusão. Prazo/SLA: a API não devolve campo de prazo ou SLA nas fases. Todas ativas.

### Campos (18; total informado pela API: 18)

Nenhum inativo; nenhum com condição de visibilidade. Só "Título do conteúdo" tem `is_form_field` = true (criado pelo formulário inicial, posição 1001).

**Fase Ideias de conteúdo / Demanda (6)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções / config |
|---|---|---|---|---|---|---|
| 1 | Ideia | ideia | e8f5a489-ec97-4950-bc74-2b06e9651305 | long_text | **sim** | — |
| 2 | Tema | tema | aae2c0a0-b971-48ce-954c-5ede5ae6fe0b | select | não | Aposentadoria por idade urbana; Aposentadoria por idade rural; Aposentadoria híbrida; Aposentadoria por tempo de contribuição (regras de transição); Aposentadoria especial; Aposentadoria da pessoa com deficiência; Aposentadoria do professor; Auxílio por incapacidade temporária; Aposentadoria por incapacidade permanente; Auxílio-acidente; BPC/LOAS – pessoa idosa; BPC/LOAS – pessoa com deficiência; Salário-maternidade; Pensão por morte; Auxílio-reclusão; Revisão de benefício; Restabelecimento de benefício cessado; Planejamento previdenciário; CTC / averbação de tempo; Servidor público (RPPS); Professor – progressão na carreira; Trabalhista; Direito da saúde; Institucional; Outro |
| 3 | Formato | formato | c80a1b3a-5670-48d1-a225-c5496d0c5322 | select | não | Post feed; Reels / vídeo; Stories; Carrossel; Artigo / blog; Página do site; Anúncio; E-mail / WhatsApp; Evento / palestra; Outro |
| 4 | Gancho | gancho | 6945ec85-8440-4428-8712-e86eaaf145d1 | select | não | Dúvida de cliente; Lei ou norma nova; Decisão judicial; Data comemorativa; Caso do escritório (sem identificar o cliente); Outro |
| 5 | Referência | referencia | fcad18b4-d16a-4c7a-b7c7-e0f8393e5ee5 | url | não | — |
| 1001 | Título do conteúdo | form_edf89b67_1 | 5e8295ff-da6b-4c5b-ac25-ca98df83d44a | text | **sim** | — (campo do formulário) |

**Fase Calendário de posts (2)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções / config |
|---|---|---|---|---|---|---|
| 1 | Data prevista | data_prevista | 9cc8b54b-55ae-459c-81b8-5a323cb66ac1 | due_date | **sim** | — |
| 2 | Canais | canais | 42baf425-2868-4a86-9451-30d01a0378ec | checklist_vertical | não | Instagram; Facebook; YouTube; TikTok; Google Meu Negócio; Site; WhatsApp |

**Fase Stories (1)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções / config |
|---|---|---|---|---|---|---|
| 1 | Roteiro dos stories | roteiro_stories | 0fbefded-5a26-46ad-8309-0ed7824130f5 | long_text | não | — |

**Fase Copy (2)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções / config |
|---|---|---|---|---|---|---|
| 1 | Legenda ou roteiro | legenda | f062be6a-7dcb-496f-8506-2bbaade0f946 | long_text | não | — |
| 2 | Hashtags | hashtags | ef95f2eb-e72a-4073-8427-b9f14a585e4a | short_text | não | — |

**Fase Gravação (2)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções / config |
|---|---|---|---|---|---|---|
| 1 | Data da gravação | data_gravacao | c95477d8-9a20-4c2c-ad00-09e7c5509b0c | datetime | não | — |
| 2 | Quem grava | quem_grava | c157b978-8b4e-4fa8-86d2-4b2193b5b2cf | assignee_select | não | — |

**Fase Edição (1)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções / config |
|---|---|---|---|---|---|---|
| 1 | Link do material editado | link_material | 46ac8ea3-a7e9-43b3-aca6-baba18dabb67 | url | não | — |

**Fase Agendado (2)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções / config |
|---|---|---|---|---|---|---|
| 1 | Data e hora agendada | data_agendada | a14b2150-2bcf-4497-955d-aa690cc59b7e | datetime | não | — |
| 2 | Link do post | link_post | 56a89a75-cfe0-4355-9471-e331f5d9a5ee | url | não | — |

**Fase Anúncios (2)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções / config |
|---|---|---|---|---|---|---|
| 1 | Vai virar anúncio? | vai_virar_anuncio | b310351f-8d71-4f15-9f23-f87cd2af5186 | radio_horizontal | não | Sim; Não |
| 2 | Investimento previsto | investimento_previsto | 17478e59-5e9c-4c83-abb3-71c02c6596eb | currency | não | BRL, 2 decimais, pt-BR, mín. 0 |

Soma: 6 + 2 + 1 + 2 + 2 + 1 + 2 + 2 = 18. Fases sem campos: nenhuma.

### Formulários (1)

- **Formulário inicial** — ID edf89b67-95b5-4be2-a211-8a869ce9da4c · `form_mode` = **create** (é o inicial) · fase Ideias de conteúdo / Demanda · ativo · avança ao enviar: não · token cd12e514-8b49-447b-a28d-e8e1bde55df5 · link público https://crm.infinitum.app.br/public/forms/cd12e514-8b49-447b-a28d-e8e1bde55df5 · botão "Enviar" (#3b82f6) · texto #1f2937 · criado 02/11/2026.
  - Campos do formulário: 1 — **Título do conteúdo** (text, obrigatório, placeholder "Digite aqui..."). Sem tags. (O campo obrigatório "Ideia" não está no formulário.)

### Automações

Nenhuma (total 0).

### Tags

Nenhuma (lista vazia).


---

## 9. Recursos Humanos (restrito)

- **ID:** 04f40795-486b-460b-94e6-ef25f0455c49
- **Descrição:** Admissão, acompanhamento e desligamento dos colaboradores.
- **Setor:** rh · **Tipo:** "" (vazio) · **Cor:** #EF4444 · **Ativo:** sim · **Restrito:** **sim** · **unique_field:** "" · **settings:** null
- **Usuários com acesso (allowed_user_ids):** f65b80a0-ec26-4b32-b857-f4328eb55b63; 72b1c2dd-6bc7-458f-8c97-a427884bb694 (IDs de usuário; nomes não consultados)
- **Criado em:** 2026-11-01

### Fases (10, em ordem de posição)

| Pos. | Fase | ID | Descrição | Cor | Cards diretos | Fase de conclusão |
|---|---|---|---|---|---|---|
| 0 | 1. Cadastro administrativo | 36e534ee-8fe3-4378-adf5-2a189ee20f1d | Dados e documentos de admissão do colaborador. | #EC4899 | sim | não |
| 1 | 2. Onboarding | 8f237547-1c5b-4370-9fc6-35f3239a16c0 | Apresentação do escritório, acessos e rotinas. | #8B5CF6 | não | não |
| 2 | 3. Treinamento | 21c66163-61ec-47b6-8f7c-d28eb992aa2a | Treinamentos iniciais. | #1E3A8A | não | não |
| 3 | 4. Contrato ativo | 59f6d5e0-4c9e-469c-99fc-52cb7c431029 | Colaborador em atividade. | #3B82F6 | não | não |
| 4 | Feedbacks | e33754ac-541c-4fe3-9e69-c85cb113f62a | Registro de feedbacks. | #F59E0B | não | não |
| 5 | Faltas e atestados | 271c840b-ba3f-41f7-a76a-5fbf317dfffa | Faltas, atrasos, ausências e atestados. | #F59E0B | não | não |
| 6 | Avaliações | 1d5f71b9-017a-4bd2-9986-1e35d581a480 | Avaliação e autoavaliação. | #F59E0B | não | não |
| 7 | 5. Renovação contratual | ba298efa-010c-4f8a-9a91-45eeae739565 | Renovação de contrato ou de estágio. | #06B6D4 | não | não |
| 8 | 6. Desligamento | fa28ce97-02a1-437e-bd70-3c22a5395694 | Desligamento: acessos, documentos e transferência das tarefas. | #84CC16 | não | não |
| 9 | ENCERRADO | 71f6dd35-d96e-4e3d-9403-b193643b4b60 | Ciclo do colaborador encerrado. | #10B981 | não | **sim** |

Prazo/SLA: a API não devolve campo de prazo ou SLA nas fases. Todas ativas.

### Campos (37; total informado pela API: 37)

Nenhum inativo; nenhum com condição de visibilidade. Só "Colaborador" tem `is_form_field` = true (criado pelo formulário inicial, posição 1001).

**Fase 1. Cadastro administrativo (5)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções / config |
|---|---|---|---|---|---|---|
| 5 | Áreas de atuação | areas | 1d8ec2ca-85dd-4693-a08c-bd8de9fc3e34 | checklist_vertical | não | Previdenciário administrativo; Previdenciário judicial; Rural; Aposentadoria especial; RPPS; Cível; Trabalhista; Atendimento; Financeiro |
| 6 | Documentos de admissão | documentos_admissao | 0ca51c03-0cbb-43ed-9d2d-a15efa3d5400 | checklist_vertical | não | Documento pessoal e CPF; Comprovante de residência; Carteira da OAB (advogados); Termo de compromisso de estágio (estagiários); Contrato assinado; Dados bancários; Termo de sigilo e LGPD |
| 7 | Documentos do colaborador | documentos_colaborador | 13f52cd8-62ac-4115-968b-59954fe031ba | attachment | não | .pdf, .doc, .docx, image/*; múltiplos: sim; até 10 arquivos; 25 MB |
| 8 | Anotações da admissão | anotacoes_da_admissao | c10aa355-4f5b-405a-96db-fe8fe85b7241 | long_text | não | — |
| 1001 | Colaborador | form_3a9562ae_1 | 90b24c59-46cd-4081-91f9-9125c34e0c5d | database | **sim** | base 399de629-0a10-4a37-95d4-63dbacb37fc0 (Colaboradores); allow_multiple: false; campos ligados: Nome [obr.] (short_text), Cargo / função (select), Vínculo (select), Data de início (date), Data de término (date), Situação (select), Nº da OAB (short_text) |

**Fase 2. Onboarding (3)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções / config |
|---|---|---|---|---|---|---|
| 1 | Acessos liberados | acessos_liberados | 29eead17-4473-42e6-be54-a50c7c466b01 | checklist_vertical | não | E-mail do escritório; ADVBOX; Infinitum; Google Drive; WhatsApp do escritório |
| 2 | Rotinas apresentadas | rotinas | 6f3398e8-daab-4697-8308-affa0a3061a3 | checklist_vertical | não | Manual do colaborador; Padrão de peças do escritório; Prazos e agenda; LGPD e sigilo |
| 3 | Anotações do onboarding | anotacoes_do_onboarding | 7b4bcfff-ac8e-416b-a39a-c52442fb7efa | long_text | não | — |

**Fase 3. Treinamento (3)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções / config |
|---|---|---|---|---|---|---|
| 1 | Treinamentos feitos | treinamentos_feitos | 63a76381-ecc2-4a6b-ade2-f7ffc83f8f96 | long_text | não | — |
| 2 | Concluído em | treinamento_concluido | 4fc8b06b-87e6-4fec-8e8e-e90c891fc433 | date | não | — |
| 3 | Certificado | certificado | 1c2ec0b4-855f-4e75-807b-4b71136aa05e | attachment | não | .pdf, .doc, .docx, image/*; múltiplos: sim; até 10 arquivos; 25 MB |

**Fase 4. Contrato ativo (4)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções / config |
|---|---|---|---|---|---|---|
| 1 | Término do contrato ou do estágio | termino_contrato | 4d94c9b1-5348-4950-b090-c2368a61a189 | date | não | — |
| 2 | Jornada | jornada | a2943753-2ed3-4c18-ab7b-487f11089df7 | short_text | não | — |
| 3 | Remuneração ou bolsa | remuneracao | f8831abb-ab3f-4eef-8c3f-0c818b828f64 | currency | não | BRL, 2 decimais, pt-BR, mín. 0 |
| 4 | Anotações do contrato | anotacoes_do_contrato | 2fd07d14-dfa6-4bac-bab9-2683cdb657ba | long_text | não | — |

**Fase Feedbacks (5)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções / config |
|---|---|---|---|---|---|---|
| 1 | Data do feedback | data_feedback | d30eef0f-5857-428f-a128-90480edae9f8 | date | não | — |
| 2 | Quem deu o feedback | quem_deu | 28a1d79a-9b41-4b85-b3d4-ff88bc1259f7 | assignee_select | não | — |
| 3 | Pontos fortes | pontos_fortes | 7611a20b-8bfb-48fc-ad3b-e52f6b2e82c4 | long_text | não | — |
| 4 | Pontos a melhorar | pontos_a_melhorar | acba3746-d7c7-4c0a-81de-6eb6595e8e53 | long_text | não | — |
| 5 | Combinados | combinados | 996600d3-1d20-41f3-ba5b-31f86d8b80f9 | long_text | não | — |

**Fase Faltas e atestados (5)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções / config |
|---|---|---|---|---|---|---|
| 1 | Tipo de ocorrência | tipo_ocorrencia | 1cc59645-5fb8-465f-af44-a3712040a687 | radio_horizontal | **sim** | Falta; Atraso; Saída antecipada; Atestado médico; Outro |
| 2 | Data da ocorrência | data_ocorrencia | 95fdc779-ff50-4b38-b4c1-ebb09589ac4b | date | **sim** | — |
| 3 | Justificada? | justificada | 2e3800df-a953-4aa2-9dd0-122dacaf9efb | radio_horizontal | não | Sim; Não |
| 4 | Atestado | atestado | 24005794-037b-447b-a123-c45981916fed | attachment | não | .pdf, .doc, .docx, image/*; múltiplos: sim; até 10 arquivos; 25 MB |
| 5 | Anotações da ocorrência | anotacoes_da_ocorrencia | 18c8d998-4e4d-4fa4-9978-b0808d1f5e1a | long_text | não | — |

**Fase Avaliações (5)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções / config |
|---|---|---|---|---|---|---|
| 1 | Período avaliado | periodo_avaliado | f05e3ad4-e727-4470-9d1d-20086d9badba | short_text | não | — |
| 2 | Nota geral | nota_geral | 292388a0-fa10-4bc1-8c27-aa995d436796 | select | não | 1; 2; 3; 4; 5 |
| 3 | Autoavaliação recebida? | autoavaliacao_recebida | c6200f2a-71f7-4958-b3a5-c385de2672bd | radio_horizontal | não | Sim; Não |
| 4 | Avaliação | avaliacao | 95cbf186-3615-474a-91a3-b750db328f37 | long_text | não | — |
| 5 | Plano de desenvolvimento | plano_desenvolvimento | af3eb3b9-5311-48e4-9a0a-a85e4b31dcc9 | long_text | não | — |

**Fase 5. Renovação contratual (3)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções / config |
|---|---|---|---|---|---|---|
| 1 | Renovar? | renovar | 3f7489d9-55b0-43b0-a474-bca84e42776c | radio_horizontal | **sim** | Sim; Não |
| 2 | Nova data de término | nova_data_termino | 4ad59f80-d5a5-47ab-b215-47f63af64be5 | date | não | — |
| 3 | Anotações da renovação | anotacoes_da_renovacao | e9c9b1b7-e7f1-47b1-b536-6ad6b8a13d23 | long_text | não | — |

**Fase 6. Desligamento (4)**

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções / config |
|---|---|---|---|---|---|---|
| 1 | Data do desligamento | data_desligamento | b7eca4b9-cc23-441f-b438-0879e92d8e1a | date | **sim** | — |
| 2 | Motivo do desligamento | motivo_desligamento | 921782eb-4f6b-4083-b74a-577dcc298a6c | select | não | Pedido do colaborador; Fim do contrato ou do estágio; Desligamento pelo escritório; Outro |
| 3 | Checklist do desligamento | checklist_desligamento | 4d67800c-81d4-477c-ab1a-b99094b7ed72 | checklist_vertical | **sim** | Acessos bloqueados (e-mail, ADVBOX, Infinitum, Drive, WhatsApp); Tarefas pendentes transferidas; Equipamentos e documentos devolvidos; Usuário inativado no ADVBOX e removido do Infinitum; Rescisão ou termo de realização do estágio |
| 4 | Anotações do desligamento | anotacoes_do_desligamento | f2d58fda-9511-461c-bfdf-89882a04edf1 | long_text | não | — |

Fases sem campos: ENCERRADO.

### Formulários (1)

- **Formulário inicial** — ID 3a9562ae-aa0e-463e-b2b3-87534368dc29 · `form_mode` = **create** (é o inicial) · fase 1. Cadastro administrativo · ativo · avança ao enviar: não · token 36fff2f2-566b-4159-85c6-5a94d8c57935 · link público https://crm.infinitum.app.br/public/forms/36fff2f2-566b-4159-85c6-5a94d8c57935 · botão "Enviar" (#3b82f6) · texto #1f2937 · criado 02/11/2026.
  - Campos do formulário: 1 — **Colaborador** (database, base 399de629-0a10-4a37-95d4-63dbacb37fc0; ligados Nome [obr.], Cargo / função, Vínculo, Data de início, Data de término, Situação, Nº da OAB), **obrigatório**. Sem tags.

### Automações

Nenhuma (total 0).

### Tags

Nenhuma (lista vazia).


---

## Controladoria (Publijus, padrão do sistema)

- **ID:** ee41ffd3-8370-41b2-8961-5ffb0b2f1c31
- **Descrição:** Controladoria: recebe publicações de todas as OABs via Publijus. Cada OAB é identificada por uma tag.
- **Setor:** publijus · **Tipo:** task · **Cor:** #3B82F6 · **Ativo:** sim · **Restrito:** não · **unique_field:** null
- **settings:** integration = publijus; is_system_default = true; sidebar_module = juridico; sidebar_position = 5; template_category = juridico; template_key = controladoria
- **Criado em:** 2026-10-30

### Fases (6, em ordem de posição)

| Pos. | Fase | ID | Descrição | Cor | Cards diretos | Fase de conclusão |
|---|---|---|---|---|---|---|
| 0 | Caixa de entrada | 4fce0a9f-ec2f-4418-a0db-3567d06d3a55 | (sem descrição) | #10B981 | não | não |
| 1 | Para análise humana | ff8d42f7-b6ca-4f36-ac2a-08d07f353b29 | (sem descrição) | #3B82F6 | não | não |
| 2 | Enviar para peticionamento | 9af79375-1e6b-4303-8ad0-cfdc0087f9d0 | (sem descrição) | #F59E0B | não | não |
| 3 | Aguardando audiência | b812b593-fbef-4e32-9817-8124f5065573 | (sem descrição) | #EC4899 | não | não |
| 4 | Petições sem prazo | 39844f84-64cc-41c2-841c-cc16500ad982 | (sem descrição) | #8B5CF6 | não | não |
| 5 | Concluídas | 2233775a-fd95-455d-8569-b46b875d3ec4 | (sem descrição) | #6B7280 | não | não |

Nenhuma fase aceita card direto e nenhuma está marcada como fase de conclusão (nem "Concluídas"). Prazo/SLA: a API não devolve campo de prazo ou SLA nas fases. Todas ativas.

### Campos (14; total informado pela API: 14) — todos na fase Caixa de entrada

Nenhum obrigatório, nenhum inativo, nenhum com condição de visibilidade. Os 9 primeiros (`form_d25b5995_*`) vêm do formulário "Nova publicação" (`is_form_field` = true); os 5 últimos são da integração Publijus.

| Pos. | Rótulo | field_id | ID | Tipo | Obr. | Opções / config |
|---|---|---|---|---|---|---|
| 1000 | Título | form_d25b5995_0 | cdb98c65-ea16-48c0-bbf8-6fd23383d0a5 | text | não | — |
| 1001 | Data | form_d25b5995_1 | 9738550e-bf65-4c0d-96f8-c099cf55b997 | date | não | — |
| 1002 | Número do Processo | form_d25b5995_2 | 7ef4e544-2dd6-4063-8775-912b07793690 | text | não | — |
| 1003 | Tipo de Comunicação | form_d25b5995_3 | 3e500da2-fbbc-4e17-b0b6-abd24156919b | text | não | — |
| 1004 | Tribunal | form_d25b5995_4 | f91e0c40-07a7-4c4c-819d-3c8eb0beef2f | text | não | — |
| 1005 | Órgão | form_d25b5995_5 | 34b1dedc-b10f-4484-927f-5fbc565a5228 | text | não | — |
| 1006 | Partes / Envolvidos | form_d25b5995_6 | c5918064-e8af-4bdb-a91c-3931e174da39 | textarea | não | — |
| 1007 | Resumo do texto | form_d25b5995_7 | 6eb200cd-f77b-4d26-b7e8-70deed38c7be | textarea | não | — |
| 1008 | Link da Publicação | form_d25b5995_8 | 376b355e-78f1-4bf2-9284-a42d358e24d6 | text | não | — |
| 2000 | Processo | field_publijus_processo_f7620eec | d5002a40-3a98-43fa-808a-e69da71790b8 | database | não | base f7620eec-9146-40ad-aac8-7a848811fd82 (Processos); campos ligados: Número do Processo, Anotações do escritório (ADVBOX), Pasta/Código Interno, Tribunal, Órgão / Vara, Área do Direito, Tipo de Ação, Fase, Instância, Cliente, Parte Contrária, Advogado Responsável, Data de Cadastro (sistema), Data de Distribuição/Protocolo, Data de Encerramento, Status do Processo (select), Prognóstico, Valor da Causa, Forma de Cobrança, Honorários, Honorários % êxito, E-mail para notificação, Telefone para notificação, Observações, Anexos, Status do Processo (label_select, field_25), Benefício, DER, NB do benefício discutido |
| 2001 | Publicação | field_publijus_publica_7f737ca8 | d5a10330-6116-4bfb-8980-ea98fa268b89 | database | não | base 7f737ca8-0226-472d-8e33-ddcca786712a (Publicações); campos ligados: Processo (database), Número do Processo, Data da Publicação, Tipo de Comunicação, Texto da Publicação, Link da Publicação, Tribunal, Órgão, Responsável (assignee_select), Cliente (database) |
| 2002 | Prazo automático | field_publijus_prazo_automatico | 8df8b81c-2cde-4cce-b55d-f3e363cb93f3 | dynamic_content (só exibição, markdown) | não | conteúdo: "**Atenção:** o prazo sugerido pela Inteligência Artificial deve ser conferido por análise técnica especializada antes de qualquer providência." · publijus_prazo_analysis: true |
| 2003 | Data do prazo (Estipulado pela IA) | field_publijus_data_do_prazo | 3035af8b-12be-44ac-a178-6d53455fd0d8 | date | não | publijus_prazo_analysis: true; syncWithCardDueDate: true |
| 2004 | Análise IA | field_publijus_analise_ia | ebe54501-4cc9-456f-bd93-1c5dd289f0e9 | textarea | não | publijus_prazo_analysis: true |

Fases sem campos: Para análise humana; Enviar para peticionamento; Aguardando audiência; Petições sem prazo; Concluídas.

### Formulários (1)

- **Nova publicação** — ID d25b5995-19ac-4873-aa11-2d6ae50a58cd · `form_mode` = **create** (é o inicial) · fase Caixa de entrada · ativo · avança ao enviar: não · descrição "Preencha o básico. Os dados completos ficam no registro Publicação vinculado." · token 17136a08-5855-4b2a-a516-6b573bcf9946 · link público https://crm.infinitum.app.br/public/forms/17136a08-5855-4b2a-a516-6b573bcf9946 · botão "Enviar" (#3b82f6) · texto #1f2937 · criado 30/10/2026.
  - Campos (9, nenhum obrigatório, sem placeholder): 0 Título (text); 1 Data (date); 2 Número do Processo (text); 3 Tipo de Comunicação (text); 4 Tribunal (text); 5 Órgão (text); 6 Partes / Envolvidos (textarea); 7 Resumo do texto (textarea); 8 Link da Publicação (text).
  - Tags do formulário: Encerrado; Kenia - OAB 87861/MG; Marco - OAB 64685/MG.

### Automações (1; ativa)

1. **Controladoria → 6. Peticionamento** — ID 7e924984-5eb2-4079-bb9f-2f010bd70c3f · ativa · criada 30/10/2026, atualizada 01/11/2026
   - Descrição: Publicação entra em "Enviar para peticionamento": cria o card na Caixa de entrada do 6. Peticionamento (âmbito Judicial), com os dados da publicação. O prazo estimado pela IA vai para campo próprio, a conferir pela advogada.
   - Gatilho: `phase_changed`, direção **entered**, fase Enviar para peticionamento (9af79375-…).
   - Ação: `create_card` no POP 6. Peticionamento (859972e4-…), fase 01. Caixa de entrada (8d9b58c8-…), com o mapeamento:
     - @title ← {{card.title}}
     - ambito ← "Judicial" (fixo)
     - analise_ia ← {{card.fields.field_publijus_analise_ia}}
     - data_publicacao ← {{card.fields.form_d25b5995_1}}
     - link_publicacao ← {{card.fields.form_d25b5995_8}}
     - numero_processo ← {{card.fields.form_d25b5995_2}}
     - prazo_estimado_ia ← {{card.fields.field_publijus_data_do_prazo}}
     - processo ← {{card.fields.field_publijus_processo_f7620eec}}
     - resumo ← {{card.fields.form_d25b5995_7}}
     - tipo_de_comunicacao ← {{card.fields.form_d25b5995_3}}
     - tribunal_orgao ← {{card.fields.form_d25b5995_4}}
   - Não mapeados: Cliente (database) do POP 6, Órgão (form_d25b5995_5), Partes / Envolvidos (form_d25b5995_6), Publicação (database).

### Tags (3; todas ativas)

| Tag | ID | Cor | Criada por |
|---|---|---|---|
| Encerrado | 9f6ed5cf-2f4f-4e41-a9f2-e8b99299fccd | (sem cor) | system (31/10/2026) |
| Kenia - OAB 87861/MG | 547f3149-f886-4ede-91ed-a3ce2ed8649f | #10B981 | usuário f65b80a0-… (30/10/2026) |
| Marco - OAB 64685/MG | 5d93b3fb-5107-45dc-ae36-1ae8059c5045 | #10B981 | usuário f65b80a0-… (30/10/2026) |

Não há tag para a OAB/MG 231.895.


---

## Padrões do sistema (modelos originais) — só fases e automações

Os cinco foram criados em 11/09/2026 pelo modelo do sistema (`settings.is_system_default` = true). Campos, formulários e tags não foram mapeados (fora do escopo pedido).

### CRM Comercial

- **ID:** 67f721de-91aa-4758-97ad-4864b573e78c · setor comercial · tipo lead · cor #3B82F6 · ativo · não restrito
- **Descrição:** Funil comercial para qualificação, reuniões, propostas e fechamento de contratos.
- **settings:** is_system_default true; sidebar_module comercial; sidebar_position 1; template_category comercial; template_key crm-comercial

| Pos. | Fase | ID | Descrição | Cor | Conclusão |
|---|---|---|---|---|---|
| 0 | NOVO LEAD | 163e9494-9754-4035-8be7-3cbb2e560415 | Todos os leads devem ser direcionados para essa fase, independente do funil, aqui o gestor observa diariamente e faz a distribuição igualitária para o time de pré venda. | #EC4899 | não |
| 1 | PRIMEIRO DIA | 69909b16-f8c7-4cc8-baea-96ccb0436a19 | Nessa fase o time de pré venda deve iniciar o contato com o lead, priorizar ligação, confirmar todas as informações. | #374151 | não |
| 2 | SEGUNDO DIA | 66b0e9d1-2107-480f-b144-c4ad58d34b88 | Esse é o segundo dia de contato, se você chegou aqui é por que não foi possível agendar no primeiro, vamos desistir? NÃO, vamos perseverar nos contatos de maneira estratégica. | #374151 | não |
| 3 | TERCEIRO DIA | 56f8b52b-86e7-4afd-993c-25ca057a598e | Esse é o último dia de tentativa de agendamento antes de mandar o lead para repescagem, então vamos manter a energia alta e continuar buscando o agendamento, ATÉ O FINAL!!!! | #374151 | não |
| 4 | REPESCAGEM | 8c0b7e3e-1f42-4f48-bed8-a3dd5590926a | Toda Quarta feira chamamos 20 contatos por SDR para recuperar agendamento, depois de enviar 10 vezes para o mesmo contato devemos mover para perdido. | #F97316 | não |
| 5 | REUNIÃO AGENDADA: | 138ef9be-f541-40af-9e23-123fd77f204b | Aqui nessa fase vamos deixar todas as reuniões agendadas. | #10B981 | não |
| 6 | NOSHOW | 0819b0b3-276b-40a3-923a-828cd17a8733 | Se o lead não compareceu na Reunião, devemos, imediatamente remarcar, vamos fazer 10 tentativas, se não conseguir podemos mover para perdido. | #EF4444 | não |
| 7 | REUNIÃO REALIZADA | 3de5bb6a-2e68-4702-840e-bb8204021393 | Aqui ficam todas as informações a respeito da reunião, a partir dessa fase a responsabilidade é do closer, manter todas as informações atualizadas é prioridade! | #84CC16 | não |
| 8 | FOLLOW UP REUNIÃO | 14c82303-8672-4136-bfba-b284883d2c39 | Aqui devemos fazer follow up com reuniões onde não foi enviado o link do contrato. | #374151 | não |
| 9 | LINK ENVIADO | 2e0dcdf5-5f3e-46fb-9b0a-4defad4b2c16 | Nessa fase devem ser direcionados apenas os cards que tiveram links enviados para preenchimento e assinatura | #10B981 | não |
| 10 | FOLLOW UP ASSINATURA | 040afbfa-9296-4684-a77c-0e195920c346 | Aqui vamos fazer a cadencia para assinatura e sinal, todo contrato deve ter sinal para ser validado, exceto os que o pagamento se inicia no mês subsequente. | #374151 | não |
| 11 | VENDA GANHA | c3e0654a-69b6-4612-8d05-886fea9f38a1 | Aqui vamos mover todos os cards que contrataram, anexar todos os documentos necessários para o financeiro | #84CC16 | não |
| 12 | ENVIAR PARA COBRANÇA/OPERACIONAL | 8d8572d4-fba7-4744-a2d9-ba33bbf9c043 | Aqui vamos mover os cards que queremos mandar para cobrança e operacional, mover para cá só quando todos os campos estiverem preenchidos. | #8B5CF6 | não |
| 13 | ATIVAR CLIENTE | 661f6199-be91-4b9b-9d29-f103bbf32cc1 | (sem descrição) | #06B6D4 | não |
| 14 | DESQUALIFICADO | f6adbdfb-7599-4ec8-9088-7070cc49d298 | Leads desqualificados | #EF4444 | **sim** |
| 15 | PERDIDO | 5ddd0cd6-61c4-4a71-8c19-cfecea51e013 | Leads que não fecharam por algum motivo, depois de receber a proposta | #1F2937 | **sim** |

Nenhuma fase aceita card direto. Todas ativas.

Automações (1, ativa):
- **Handoff → Ativação do cliente** — ID 0843e5a6-1b78-427c-ad05-9d5433250228 · descrição "Cria card em ativacao-do-cliente ao entrar em ATIVAR CLIENTE" · gatilho `phase_changed` entered na fase ATIVAR CLIENTE (661f6199-…) · ação `create_card` no POP Ativação do cliente (3dbc8d58-…), fase 1. Recebimento do Comercial (fddc1be9-…), mapeamento: @title ← {{card.title}}; cadastro_interno_do_cliente ← {{card.fields.form_ae6bf9b1_1}}.

### Ativação do cliente

- **ID:** 3dbc8d58-3b20-4b48-aa77-37cc038314c9 · setor operacional · tipo lead · cor #19b305 · ativo · não restrito
- **Descrição:** Esteira pós-venda: cadastro, pastas, cobrança, documentos e onboarding do cliente.
- **settings:** is_system_default true; sidebar_module cs; sidebar_position 2; template_category cs; template_key ativacao-do-cliente

| Pos. | Fase | ID | Descrição (como a API devolve; já vem cortada com "....") | Cor | Cards diretos | Conclusão |
|---|---|---|---|---|---|---|
| 1 | 1. Recebimento do Comercial (Contrato Fechado) | fddc1be9-b100-493c-be7b-dc7f23d280e4 | GATILHO: o Comercial cria o card nesta fase imediatamente apos a assinatura do contrato.... | #3B82F6 | não | não |
| 2 | 2. Cadastro do Cliente e Contrato | 20c227eb-0402-47c1-a505-7cd7e5110261 | Responsavel: Controladoria (controller). Prazo interno: ate 2h uteis apos a entrada.... | #1F2937 | não | não |
| 3 | 3. Criacao de Pasta Fisica e Digital | f1598e19-2d9c-4d8e-8f4c-71a02b228c46 | Responsavel: Controladoria / Suporte. Prazo interno: ate 2h uteis.... | #06B6D4 | não | não |
| 4 | 4. Geracao da Cobranca (Financeiro) | d77728be-5d4c-4d74-b949-9a68a9324c02 | Responsavel: Setor Financeiro (Administrativo). Prazo interno: ate 4h uteis.... | #10B981 | não | não |
| 5 | 5. Solicitacao de Documentos ao Cliente | a35fcf35-5bd5-4f0d-ac49-dbb32b09d77c | Responsavel: Suporte operacional / CS. Prazo interno: ate 2h uteis (envio no mesmo dia).... | #F97316 | não | não |
| 6 | 6. Cobranca de Documentos (Automacao) | 0b491edf-da80-44b7-847b-a51b70f548dc | Responsavel: CS + Automacao. ATIVE aqui 'Mover automaticamente cards vencidos'.... | #EF4444 | não | não |
| 7 | 7. Colheita e Organizacao dos Documentos | 8bc3fa59-108d-4948-ae61-1f95a3f90fed | Responsavel: Estagiario/Paralegal com conferencia da Controladoria. Prazo interno: ate 4h uteis apos o recebimento.... | #8B5CF6 | não | não |
| 8 | 8. Envio do Manual do Cliente + Boas-vindas | 55a82f1a-fe96-41d9-b4f4-25c7e8a07db1 | Responsavel: Customer Success. Prazo interno: ate 2h uteis.... | #84CC16 | não | não |
| 9 | 9. Reuniao de Ativacao / Onboarding | 287086b3-2777-4f11-8339-b1620296c12a | Responsavel: Operacional / CS. Prazo interno: realizar dentro das 48h da ativacao.... | #EC4899 | não | não |
| 10 | 10. Handoff para Producao Juridica | a172c345-fddf-4d20-9b8c-8477b8848f10 | FASE DE FINALIZACAO. Responsavel: Controladoria (entrega) -> Producao Juridica (recebe).... | #374151 | não | não |
| 11 | Encerrados (histórico ADVBOX) | 88e132ef-7b25-4f6c-9007-2996dc6bf385 | Clientes cujos processos estão todos encerrados no ADVBOX. Histórico preservado (31/10/2026) - os cards guardam os dados originais. Não é etapa de trabalho. | #6B7280 | **sim** | **sim** |

Prazos internos só aparecem no texto das descrições (2h, 4h, 48h); não há SLA estruturado na API. A fase "Encerrados (histórico ADVBOX)" foi acrescentada em 31/10/2026. (Observado de passagem em phases_list: a fase 1 tem 17 campos do modelo — dados do responsável, empresa, CPF/CNPJ, faturamento, regime tributário, valor do contrato etc. — e as fases 2 a 10 têm checklists do modelo; não detalhados aqui.)

Automações (1, ativa):
- **Handoff → Produção jurídica inicial** — ID fa1c6add-a467-4426-8493-fd7685477e63 · descrição "Cria card em producao-juridica-inicial ao entrar em 10. Handoff para Producao Juridica" · gatilho `phase_changed` entered na fase 10. Handoff para Producao Juridica (a172c345-…) · ação `create_card` no POP Produção jurídica inicial (8e23f5fc-…), fase 1. Recepção da Ativação (35a6e4d8-…), mapeamento: @title ← {{card.title}}; form_43e80996_1 ← {{card.fields.cadastro_interno_do_cliente}}.

### Produção jurídica inicial

- **ID:** 8e23f5fc-35ff-4c51-8430-8af202a1548a · setor juridico · tipo lead · cor #05a32d · ativo · não restrito
- **Descrição:** Elaboração da petição inicial a partir da ativação do cliente.
- **settings:** is_system_default true; sidebar_module juridico; sidebar_position 3; template_category juridico; template_key producao-juridica-inicial

| Pos. | Fase | ID | Descrição | Cor | Cards diretos | Conclusão |
|---|---|---|---|---|---|---|
| 1 | 1. Recepção da Ativação | 35a6e4d8-9d1c-4a91-921c-2bde8c7d5084 | Entrada vinda da Ativacao. Recepciona os elementos do cliente/processo (cadastro, pasta fisica, pasta digital e contrato), confere prescricao/complexidade e define o caminho: COM ou SEM modelo. Responsavel: Advogado. | #3B82F6 | não | não |
| 2 | 2. Petição conforme o Modelo | 361f1952-6b14-47b9-8ee6-cb4cd9e5ffe0 | Caminho COM modelo. Adapta o modelo/template ao caso concreto (partes, fatos, pedidos e documentos). Ao concluir, segue para Revisao e Fechamento. Responsavel: Advogado. | #10B981 | não | não |
| 3 | 3. Análise do Caso e Esqueleto | 07066916-b717-4aa5-b56b-7f662fd6ee95 | Caminho SEM modelo (POP 05). Define pedidos, onus da prova e documentos; monta o esqueleto (enderecamento/competencia, qualificacao das partes, topicos com dispositivo legal, tutela). Responsavel: Advogado. | #1F2937 | não | não |
| 4 | 4. Confecção da Petição | 45102975-3c3e-4605-895f-0c4285bd9cde | Caminho SEM modelo (POP 05). Redige a narrativa dos fatos e o merito; cita documentos (DOC01, DOC02) em negrito/sublinhado com hiperlinks, ementas dos acordaos paradigmas e tutela, se for o caso. Responsavel: Advogado. | #8B5CF6 | não | não |
| 5 | 5. Revisão e Fechamento | 2b61e054-4f72-4f84-8f0e-bc6260f65d4b | Convergencia dos dois caminhos (com e sem modelo). Confere os pedidos obrigatorios e o valor da causa, indica testemunhas e faz a revisao geral antes do protocolo. Responsavel: Advogado/Socio. | #F59E0B | não | não |
| 6 | 6. Distribuição / Protocolo | efd9a804-6a5c-4bb7-a0a8-9c2ed15dc431 | Finalizacao (POP 05, passo 13). Confirma a peticao revisada e cria a tarefa/entrada para o setor de Protocolo. Prazo: 24h uteis. Responsavel: Controladoria/Protocolo. | #374151 | não | não |
| 7 | Encerrados (histórico ADVBOX) | 6e2477ac-b418-4925-9d5b-b7a16c86689a | Processos encerrados no ADVBOX (status de encerramento preenchido). Histórico preservado (31/10/2026) - os cards guardam os dados originais. Não é etapa de trabalho. | #6B7280 | **sim** | **sim** |

Automações (1, ativa):
- **Handoff → Protocolo / Distribuição** — ID 34ba93a7-a702-49da-9fe0-0761205672de · descrição "Cria card em protocolo-distribuicao ao entrar em 6. Distribuição / Protocolo" · gatilho `phase_changed` entered na fase 6. Distribuição / Protocolo (efd9a804-…) · ação `create_card` no POP Protocolo / Distribuição (1bb1dbba-…), fase Caixa de entrada (2a25eda6-…), mapeamento: @title ← {{card.title}}; form_503481f2_1 ← {{card.fields.form_43e80996_1}}.

### Protocolo / Distribuição

- **ID:** 1bb1dbba-38f0-42a5-9067-2fd290ef43b1 · setor juridico · tipo lead · cor #079405 · ativo · não restrito
- **Descrição:** Protocolo de petições e acompanhamento de distribuição.
- **settings:** is_system_default true; sidebar_module juridico; sidebar_position 4; template_category juridico; template_key protocolo-distribuicao

| Pos. | Fase | ID | Descrição | Cor | Conclusão |
|---|---|---|---|---|---|
| 1 | Caixa de entrada | 2a25eda6-2851-443b-bafc-69c1030a676e | (sem descrição) | #3B82F6 | não |
| 2 | Em protocolo | df71df37-30e9-4947-8f8a-b4cc299f1293 | (sem descrição) | #06B6D4 | não |
| 2 | Protocolado pronto para revisão | 914a19bb-9258-4572-a49c-c94ff0f520f0 | (sem descrição) | #8B5CF6 | não |
| 3 | Protocolo concluído | 19c861a0-1803-4d84-a88e-61b2215e1666 | (sem descrição) | #84CC16 | não |
| 4 | Protocolo não concluído | b4efeed5-61cc-493b-857d-84632b9707ed | (sem descrição) | #EF4444 | não |

Duas fases com a mesma posição (2). Nenhuma aceita card direto; nenhuma marcada como conclusão.

Automações: nenhuma (total 0).

### Peticionamento (padrão do sistema)

- **ID:** d3d23923-b3b9-456d-9217-a9b0103ea3c6 · setor juridico · tipo lead · cor #02973b · ativo · não restrito
- **Descrição:** Produção e revisão de petições intermediárias e manifestações.
- **settings:** is_system_default true; sidebar_module juridico; sidebar_position 6; template_category juridico; template_key peticionamento

| Pos. | Fase | ID | Descrição | Cor | Conclusão |
|---|---|---|---|---|---|
| 1 | Caixa de entrada | e403b7cc-5d6d-4e1a-b6fc-58e0535471ce | (sem descrição) | #EF4444 | não |
| 2 | Em análise | f3c53f2c-1391-4181-80a2-9e054084bc5e | (sem descrição) | #06B6D4 | não |
| 3 | Em produção | eefc383c-aa8f-4485-894a-421ff9d3d771 | (sem descrição) | #3B82F6 | não |
| 3 | Revisão da gerência | 3a0cc745-e3ec-4378-bc3c-1b2c9a745ffc | (sem descrição) | #6B7280 | não |
| 4 | Concluído | 02b31bce-0360-4656-b66d-89e582f6b20f | (sem descrição) | #84CC16 | não |
| 5 | Não concluído | 02d144f6-0cc3-4b4f-93f6-54459f4f753f | (sem descrição) | #EF4444 | não |

Duas fases com a mesma posição (3). Nenhuma aceita card direto; nenhuma marcada como conclusão.

Automações (1, ativa):
- **Peticionamento → Protocolo / Distribuição** — ID b84e80fe-bc69-4dcf-a36a-d129fab6f27e · descrição "Cria card em protocolo-distribuicao ao entrar em Concluído" · gatilho `phase_changed` entered na fase Concluído (02b31bce-…) · ação `create_card` no POP Protocolo / Distribuição (1bb1dbba-…), fase Caixa de entrada (2a25eda6-…), mapeamento: @title ← {{card.title}}; form_503481f2_1 ← {{card.fields.form_843a03a2_1}}.

Cadeia dos padrões (todas ativas): CRM Comercial (ATIVAR CLIENTE) → Ativação do cliente (fase 1) → (fase 10) → Produção jurídica inicial (fase 1) → (fase 6) → Protocolo / Distribuição (Caixa de entrada); e Peticionamento padrão (Concluído) → Protocolo / Distribuição. Se alguém mover card nessas fases, os cards nascem nos modelos.


---

