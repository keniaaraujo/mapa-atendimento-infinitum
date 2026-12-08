# Mapa do processo de atendimento no Infinitum

Levantado em 08/12/2026, só por leitura (API do Infinitum + arquivos do projeto). Nada foi alterado no Infinitum.

| Arquivo | O que tem |
|---|---|
| `01-esteiras-do-atendimento.md` | 1. Funil de vendas, 2. Ativação do cliente, 3. Suporte ao cliente, 10. Inventário e divórcio em cartório, cadastros Clientes e Casos: fases, campos (com opções e obrigatoriedade), formulários, automações, tags, cards por fase |
| `02-demais-esteiras.md` | 4. Administrativo INSS e CRPS, 5. Processos judiciais, 6. Peticionamento, 7. Marketing, 8. Produção de conteúdos, 9. RH, Controladoria e os 5 modelos padrão do sistema |
| `03-regras-e-roteiros.md` | Canais e números, horários do plantão, roteiro de cada campanha, propostas e honorários, templates da Meta, playbook de vendas e objeções, lógica dos scripts, **tabela de 23 contradições entre arquivos** |
| `04-prompts-dos-agentes.md` | Bloco comum + os 15 prompts (recepção, 8 áreas do previdenciário, 3 trabalhistas, sucesso do cliente, recepção trabalhista/cível, inventário), na íntegra |

Regras vivas que governam o plantão (não copiadas aqui, ler na fonte): `.claude/memoria/leads-pelo-infinitum-liderhub-desligado.md`, `cards-acompanham-o-atendimento.md`, `contrato-fechado-roteiro.md`, `contrato-assinado-preencher-infinitum.md`, `lead-interessada-dados-cadastro-zapsign.md`, `infinitum-estrutura-crm.md`, `sucesso-do-cliente-infinitum.md`.

## Organização

- Organização: Silva e Araújo Sociedade de Advogados (`f454d198-8e34-496e-b834-f24bf11b5ccd`), plano full.
- Usuários: Kênia (dona), Marco (admin), Mariana, Nayanne, Thaniele, Sandra (membros), Asaph Nicholas (consultor do Infinitum).
- Pastas do menu: Comercial (1, 2, 3), Jurídico (4, 5, 6, 10, Controladoria), Marketing (7, 8), RH (9, restrito a Kênia e Marco).
- Cadastros: Clientes (3.039), Casos (4.099), Processos - Centralizado (5.636), Publicações - Centralizado, Financeiro - Lançamentos ADVBOX, Parte adversa e 7 de RH.
- 12 tags de benefício iguais nos quadros 1 a 6 (APOSENTADORIA, INCAPACIDADE, BPC/LOAS, SALÁRIO-MATERNIDADE, PENSÃO POR MORTE, RURAL, PCD, REVISÃO, PLANEJAMENTO, SERVIDOR PÚBLICO, TRABALHISTA, SAÚDE).

## Canais (WhatsApp)

| Número | Uso | Quem responde hoje |
|---|---|---|
| (34) 3823-1565 — API oficial da Meta | Leads das campanhas e contato novo; captura automática cria card no 1. Funil, fase 01. Lead | Plantão do Claude pelo Inbox do Infinitum (agentes de IA desligados desde 26/11/2026) |
| (34) 99962-4482 — QR | Só cliente com contrato assinado; ligações para lead saem daqui | Equipe |
| (34) 99643-0838 — QR | Funil de professores (desde 05/12), directs do @silvaearaujoadv, trabalhista/cível | Equipe / plantão |

Fora da janela de 24 h só template aprovado na Meta (custo; decisão da Dra. Kênia).

## Fluxo de ponta a ponta

1. **Entrada.** Lead escreve no 3823-1565 (mensagem pronta do anúncio = lead de campanha; texto próprio = contato direto). A captura cria o card em **1. Funil › 01. Lead** e a ficha em Clientes (nome do perfil + telefone, sem CPF).
2. **1ª resposta** (plantão): acolhe, pergunta aberta, uma por vez; grava etiqueta do benefício, origem (vídeo da mensagem pronta), qualificação, temperatura e situação no INSS. Roteiro e critérios de descarte da campanha: `03-regras-e-roteiros.md`, seção 2.
3. **Qualificado:** proposta da campanha (sem consulta, honorários só com êxito) ou agendamento (consulta R$ 350 para contato direto; isenção só diante de objeção). Agendou → **02. Consulta agendada** (tarefa ATENDER NOVO CLIENTE no ADVBOX até 15/12). Proposta → **03**. Silêncio → **04. Follow up** (retomada trabalhando a objeção; até 4 templates). Descarte → **PERDIDO** com motivo.
4. **Aceitou:** dados um por mensagem → cadastro no ADVBOX e na ficha do Infinitum (com CPF, antes do espelho) → kit do benefício (`gerar_kit`) → link do ZapSign → fases **05 Dados e kit → 06 Revisão do kit → 07 Documentos enviados → 08 Contrato assinado**.
5. **Assinou:** processo no ADVBOX com resumo, tarefa ANALISAR DOCUMENTOS (2 dias úteis, responsável pela matéria), card em **FECHADO** com valor estimado (obrigatório, > 0). Automação cria o card em **2. Ativação › 01. Recebimento do comercial**; outra cria a ficha em Clientes se "Cadastrar automaticamente?" = Sim.
6. **Ativação:** 04 Solicitação de documentos → 05 Cobrança → 06 Organização → 07 Boas-vindas → 08 Encaminhamento ao jurídico. O campo "Encaminhar para" cria o card no **4** (INSS ou CRPS), no **5** (judicial) ou no **10** (cartório) e leva a Ativação a CONCLUÍDO.
7. **Jurídico:** o 4 e o 5 andam por perguntas de saída (automações "Mover: …"); a Controladoria (Publijus) cria cards no 6. Peticionamento. A conversa com o cliente passa ao 4482.

## Pendências e defeitos encontrados no levantamento

**Urgentes (afetam o plantão hoje):**
1. Formulário "Check-up do Professor" (criado em 08/12) deixou **7 campos obrigatórios na fase 01 do Funil** (nome, WhatsApp, onde dá aula, etapa, idade, já baixou o CNIS, autorização). Campo obrigatório trava `cards_create`/movimentação pela API.
2. O formulário do site ("Fale com o escritório", página /contato) ficou **desativado** quando o do professor foi criado; só o painel reativa.

**Estrutura:**
3. As automações do Funil (cadastrar cliente e Funil → Ativação) buscam o telefone em `{{card.fields.whatsapp}}`, campo que não existe: o telefone nunca chega.
4. Configuração comercial do Funil aponta o motivo de perda para `motivo`, mas o campo é `motivo_da_perda`: motivo pode não aparecer nos relatórios.
5. "Origem do lead" sem opções por vídeo e sem BPC deficiência/idoso; opções de origem e de área diferentes entre o Funil e os cadastros Clientes e Casos. Falta tag de professor, auxílio-acidente e família.
6. 3. Suporte com restos do modelo padrão (formulário "Novo negócio", motivos genéricos, 12 de 26 campos obrigatórios).
7. Card criado no 10 pela Ativação nasce sem "Tipo de escritura" e "Temos todos os documentos?" (obrigatórios).
8. Quadros 6, 7 e 8: o formulário inicial não traz o campo obrigatório da fase 01 (Âmbito, Demanda, Ideia).
9. Os 4 modelos padrão do sistema (CRM Comercial → Ativação antiga → Produção jurídica inicial → Protocolo) têm automações **ativas** em cadeia: mover um card neles cria cards nos outros.
10. Caminhos sem automação: no 4, "Indeferido" não move e nada leva a CONCEDIDO; no 5, "Emendar" e "Acordo"; no 6, nenhuma tarefa de prazo. Controladoria e Produção de conteúdos sem fase de conclusão. Sem tag da OAB 231.895 na Controladoria.

**Agentes de IA:**
11. Os 13 agentes estão desligados (26/11). A versão do prompt **dentro** do Infinitum não foi lida: o Chrome estava deslogado e o login salvo é o da Nayanne, não o da conta gestora. O prompt da "Triagem - Atendimento Inicial (Tráfego Pago)" não existe no projeto. Para completar: entrar no Infinitum com silvaearaujoadv@gmail.com e rodar a leitura de `/settings/ai/agents`, Integrações > WhatsApp, respostas rápidas e templates.

**Regras em conflito:** 23 contradições listadas em `03-regras-e-roteiros.md`, seção 6 (número de retomadas, perguntas fechadas no roteiro de SM, prompt SDR antigo, responsável pela tarefa pós-contrato, aditivo do professor, horários do plantão, usos do 0838 e do 4482, templates divergentes).
