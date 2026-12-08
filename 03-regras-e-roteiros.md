# Atendimento de leads e clientes — Silva e Araújo Advogados (consolidado para replicar)

Consolidado em 08/12/2026 a partir dos arquivos locais do DevKit (lista de fontes no fim de cada seção). Textos de mensagens, propostas e templates estão **literais**, entre aspas ou em bloco. Nomes de clientes foram trocados por [cliente]; senhas, tokens e CPF não foram copiados.

Hierarquia declarada nos próprios arquivos: regras da pasta `.claude/memoria/` > arquivos de campanha e textos dos agentes > base de vendas (`vendas/00` a `07`, que "só soma"). Em conflito, vale a regra existente e o ponto vai para a Dra. Kênia decidir.

---

## 1. Canais, números e horários

### 1.1 Números e o que cada um atende

| Número / canal | Uso | Fonte |
|---|---|---|
| **(34) 3823-1565** — WhatsApp oficial (API da Meta), ligado ao Inbox do Infinitum (linha `c4d9c4d3-...`) | Leads das campanhas da Meta (SM, auxílio-acidente, BPC) e directs do @keniaaraujoadv. "Somente a API oficial (34) 3823-1565. Nunca o (34) 99962-4482." Não faz ligação. Fora da janela de 24 h só manda template aprovado. | campanhas; templates; `responder-comentarios-e-directs-instagram`; INDICE (29/11) |
| **(34) 99962-4482** | Só cliente contratado (andamento, perícia, Sucesso do Cliente, aniversário). Também é de onde **sai a ligação** para lead (a API do 3823 não liga; regra de 29/11). Nunca em campanha. Lead que já é cliente é redirecionado para cá. | INDICE (`marca-kenia-araujo-marketing`, `leads-pelo-infinitum...`, 24/11 e 29/11); template `aviso_ligacao` |
| **(34) 99643-0838** | (a) Maria (Hermes) para trabalhista e cível (09/11/2026); (b) directs do Instagram do escritório @silvaearaujoadv (23/11); (c) **WhatsApp do funil de professores** desde 05/12/2026 ("não mais o 4482"). | INDICE; `responder-comentarios...`; `06-roteiro-reuniao-professores` |
| Link `https://wa.me/553438231565` | Resposta a comentário/direct que precisa ir ao WhatsApp. | campanha AA (regra automática de comentários) |
| Formulário "Fale com o escritório" (site, /contato) | Cai no "1. Funil de vendas", fase 01. | `docs/funil/funil-de-vendas.html` |
| Formulário "Análise do CNIS - Professores" (Google Forms da keniaaraujo@) | Entrada do funil de professores (grupo antigo de ~470). | INDICE (05/12) |
| ZapSign (conta keniaaraujo@silvaearaujoadvogados.com.br, entrar com Google) | Assinatura do kit; uma sessão por vez. | `atendimento-leads-tom-acolhedor-e-rapport`; INDICE (25/11) |
| LiderHub | **Desligado** desde 20/11/2026 (removido da Meta). O prompt SDR ainda cita os status dele. | INDICE |

Endereço para quem quer vir: Rua Tiradentes, 495, sala 01, Centro, Patos de Minas/MG. OAB da Dra. Kênia: MG 87.861. Atendimento presencial até 23/12/2026; depois, a confirmar (provável só on-line).

### 1.2 Plantão de leads e redes (horários)

| Item | Regra vigente (e origem) |
|---|---|
| Conferência do WhatsApp 3823 | De 10 em 10 min (vigia `vigia_leads.py`, padrão `--intervalo 10`). |
| Noite | INDICE (01/12): "plantão até a meia-noite (de hora em hora das 22h às 0h), parado das 0h às 6h, retoma às 6h". O vigia só para de 0h às 6h (não espaça para 1 h entre 22h e 0h). |
| Redes (comentários e directs) | INDICE (02/12): **a cada 4 h**, pelo vigia (`--redes 240`). Substitui os 10 min de 23/11. |
| Sessão do plantão | INDICE (23/11 e 01/12): uma por dia, trocada às 8h–9h, no Sonnet 5.5; na retomada às 6h, ler tudo o que chegou de madrugada. |
| Plano de cobrança | Plano Max; se o limite travar, abrir o atalho "Plantao de leads (API)" (`UTILS/plantao_api.ps1`), um plantão por vez. |
| Infinitum deslogou | Pode clicar em "Entrar" com login salvo, só na conta silvaearaujoadv@gmail.com (gestora), conferida antes; nunca digitar senha. |
| Agendamento de consulta | Primeiro horário às 9h, 1 h de intervalo; pedir assunto, telefone e se tem senha gov.br (sem pedir a senha). Lead que vem ao escritório: agendar na API do ADVBOX (tarefa ATENDER NOVO CLIENTE) e pedir documentos médicos e do acidente. |
| Consulta | R$ 350,00 (+ R$ 150,00 com cálculo); isenta se contratar; **sem custo para lead do anúncio no assunto da campanha no ar**; abatimento só se a pessoa questionar. |

### 1.3 Funil no Infinitum ("1. Funil de vendas")

01. Lead → 02. Consulta agendada → 03. Consulta realizada / proposta → 04. Follow up → 05. Dados e kit do cliente → 06. Revisão do kit → 07. Documentos enviados → 08. Contrato assinado → **FECHADO** (cria card na "2. Ativação do cliente") ou **PERDIDO** (motivo obrigatório).
Motivos da perda: Valor – achou caro · Sem viabilidade jurídica · Já tem advogado ou ação · Prefere esperar o INSS · Timing / sem condições agora · Não respondeu · Outro.
Contrato só conta no painel com card em FECHADO e valor estimado. Ativação: 04 → 08 conforme acontece.

---

## 2. Roteiro por campanha

### 2.0 Regras comuns a todas as campanhas
- Tom acolhedor e rapport em todo lead: acolher o que contou antes de perguntar, chamar pelo nome, espelhar as palavras, perguntas de impacto, sem bajular nem "flor/querida".
- **Uma pergunta por mensagem.** Qualificação por pergunta aberta (SM: sem lista de opções, 02/12/2026).
- **Nunca** ensinar a pedir sozinho, dizer que não precisa de advogado, que "é de graça no INSS", explicar regra do benefício (período de graça, quem paga, prazos), prometer resultado ou valor em reais.
- Ordem: qualificar → desejo + **síntese XYZ** ("Deixa eu ver se entendi: você [X], isso pesa porque [Y], e o mais importante agora é [Z]. É isso?") → **proposta em seguida**, como ponte ("Com base no que você me contou...") → silêncio depois do valor → contrato → só então documentos e orientação.
- Se perguntar o preço antes: responder na hora, na mesma mensagem, e seguir a qualificação.
- Dúvida jurídica antes do contrato: passar à Dra. Kênia e dizer que a resposta segura vem da análise do caso concreto, com o contrato.
- Já tem advogado/processo com outro advogado na mesma causa: descarte gentil, sem orientar nem criticar o colega. Dúvida se o advogado ainda atua: perguntar se tem senha gov.br (sem pedir a senha) para a Dra. Kênia conferir no Meu INSS.
- Antes de descartar, tentar outro benefício (ex.: AA sem qualidade de segurado → perguntas do BPC; CI do AA ainda incapaz → Dra. Mariana).
- Dados do contrato **todos de uma vez, em lista numerada** (única exceção à regra de uma pergunta): nome completo, CPF, RG e órgão emissor, estado civil, profissão, nascimento, nome completo da mãe, endereço com CEP, telefone e e-mail (+ no SM: data do parto/DPP e nome do bebê).
- Depois do "sim": cadastrar no ADVBOX (busca por CPF antes), gerar kit por benefício (`gerar_kit.py`), enviar pelo ZapSign; mensagem do link: "Este é o link do contrato. É só abrir, conferir seus dados e assinar. Se travar, me chama que te ajudo por chamada de vídeo." Link não assinado: ~1 h depois "Conseguiu abrir o link? Ficou alguma dúvida?".
- Contrato assinado → roteiro obrigatório: processo no ADVBOX com resumo nas Anotações gerais, tarefa ANALISAR DOCUMENTOS em 2 dias úteis para a responsável pela matéria, card em FECHADO com valor estimado, ficha ligada ao ADVBOX. Pedir: telefone de recado e que salve o número oficial.
- Responsáveis pela matéria (26–28/11/2026): Thaniele (tempo de contribuição, especial, CTC/DTC); Nayanne (idade, pensão, BPC, auxílio-reclusão); Mariana (incapacidade, PCD, isenção de IR); Lara (professor e salário-maternidade); Kênia (planejamento, revisão, consultivo, acordo internacional); Marco (trabalhista e cível).

### 2.1 Salário-maternidade (SM)

**Anúncios no ar (Ca01, campanha "[WPP][18.11][SAL.MATERNIDADE][VIDEOS NOVOS] 1 conjunto por video")**: SM SEM CARTEIRA e SM FILHO ATE 5 ANOS (R$ 14,50/dia cada desde 01/12); SM PEDIDO NEGADO (Patos + 80 km) pausado em 01/12. Rascunhos novos (01/12) para os vídeos 1A, 1B, 1C e ROÇA, com parágrafo-filtro.

**Mensagens pré-preenchidas (identificam a origem)**
- Novembro: "Olá! Quero entender o salário-maternidade - gestante" · "Olá! Quero entender o salário-maternidade - meu bebê já nasceu" · "Olá! Quero entender o salário-maternidade - trabalho na roça"
- Rascunho dezembro: "Olá! Quero entender o salário-maternidade sem carteira assinada." · "Olá! Quero entender o salário-maternidade de MEI ou autônoma." · "Olá! Quero entender o salário-maternidade antes do parto." · "Olá! Quero entender o salário-maternidade de quem trabalha na roça."

**Boas-vindas configurada no anúncio**
```text
Olá! Aqui é a equipe da Dra. Kênia Araújo, do escritório Silva e Araújo Advogados. Para entender a sua situação sobre o salário-maternidade, vou fazer 4 perguntas rápidas, uma de cada vez. Depois, uma pessoa da equipe lê as suas respostas e continua o atendimento com você.
```
Respostas rápidas: A e B: `Estou grávida` · `Meu bebê já nasceu` · `Estou adotando ou adotei`; C: `Trabalho na roça e estou grávida` · `Trabalho na roça e o bebê nasceu` · `O INSS negou o meu pedido`. Dezembro (1A/1B/1C): `Estou grávida` · `Meu bebê já nasceu` · `O INSS negou o meu pedido`.

**As 4 perguntas da campanha (uma por vez; texto literal do arquivo de novembro)**
```text
P1: Para começar: qual é a sua situação hoje?
1. Estou grávida
2. Meu bebê já nasceu
3. Adotei ou estou com a guarda para adoção
4. Outra situação

P2: Qual é a data prevista do parto, ou a data em que o bebê nasceu (ou da guarda)? Pode ser só o mês e o ano.

P3: Sobre trabalho e INSS, o que mais combina com você?
1. Trabalho de carteira assinada hoje
2. Trabalhei de carteira e saí (me diga o mês e o ano em que saí)
3. Sou MEI, autônoma ou pago o INSS por conta própria (me diga o mês do último pagamento)
4. Trabalho ou trabalhava na roça com a família
5. Nunca trabalhei de carteira nem paguei o INSS

P4: Última pergunta: já existe advogado ou pedido no INSS para esse salário-maternidade?
1. Não, ainda não pedi
2. Pedi e está em análise
3. Pedi e o INSS negou (se souber o motivo, pode me contar)
4. Já tenho advogado ou processo

Extra se P3 = 1: Além da carteira assinada, você tem outro trabalho em que paga o INSS (MEI, autônoma, carnê)?

Encerramento: Obrigada! Uma pessoa da equipe vai ler as suas respostas e falar com você por aqui. Se puder, deixe separados a certidão de nascimento (ou o cartão da gestante), a carteira de trabalho e um documento com foto.
```
**Atenção (regra de 02/12/2026, prevalece):** na conversa humana, não usar lista de opções; perguntar aberto, ex.: "Antes do bebê nascer, você estava trabalhando? Me conta como era", e completar só o que faltou. Os critérios ficam na cabeça de quem atende.

Perguntas de rapport (SM): "Como está sendo se organizar para a chegada do bebê?", "Se esse valor saísse, o que ajudaria mais nesses primeiros meses com ele(a)?"

**Roteamento (D = data do parto ou prevista; na dúvida, ANALISAR)**

| Rota | Quando | Ação |
|---|---|---|
| DESQUALIFICADA | Já tem advogado/processo; bebê/guarda há mais de 5 anos completos; só CLT sem outra atividade com INSS (empresa paga) | Encerrar com cordialidade, PERDIDO com motivo. Dispensada grávida → marcar para o Dr. Marco avaliar |
| QUALIFICADA | Saiu do emprego até 12 meses antes de D; MEI/autônoma com último pagamento até 6 meses antes de D; roça na época do parto; CLT com outra atividade com INSS | Card 01 → 02 |
| CONTRIBUIÇÃO ANTES DO PARTO | Gestante, D no futuro, sem vínculo atual (nunca contribuiu; saída há mais de 12 meses; pagamento fora do prazo) | Urgente pela DPP. Explicar antes de fechar que a contribuição é paga ao INSS pela cliente e tem de ser paga **antes do parto** (facultativa não retroage) |
| ANALISAR (humano no mesmo dia) | Negado (pedir carta); saída entre 12 e 36 meses antes de D; pagamento entre 6 e 12 meses antes de D; bebê nascido e nunca contribuiu sem roça; adoção; natimorto/aborto/falecimento (humano imediato); mãe menor de 16 anos | — |

Outras regras de qualificação SM: nunca ter contribuído **não** desqualifica a gestante; pedido negado **não** desqualifica; licença-maternidade de 4 meses pela empresa = SM provavelmente já pago (confirmar e encerrar com gentileza); gestante CLT → empresa paga, só pelo INSS com atividade fora da CLT; bebê nascido e nenhuma contribuição → desclassificar (INDICE 27/11).

Análise interna da qualidade de segurada (nunca explicar à lead): data de saída da carteira, mais de 10 anos de carteira, seguro-desemprego/desemprego, comparar com a DPP. Mantida a qualidade, não se fala em contribuição.

Sobre contribuição, o que se pode dizer: "Pode ser que seja preciso fazer uma única contribuição ao INSS para regularizar. Se precisar, eu te aviso; esse valor é pago ao INSS, não ao escritório." Valor, se perguntar: "se for necessária, o valor hoje é de R$ 178,31, pago uma única vez ao INSS" (conferir com ela se o mínimo mudar).

**Proposta e honorários SM** — 30% do proveito econômico bruto, incluído o 13º, **só se o benefício for concedido**; sem entrada, mensalidade ou taxa; acompanha o pagamento do INSS (único → 30% à vista; 4 parcelas → 30% de cada); sem aditivo; nada na improcedência; regularização de contribuição é despesa da cliente, dita **antes** do sim. Textos literais (prompt SDR):
```text
Nossos honorários são 30% do que você receber, incluindo o 13º. E só se você receber: se o benefício não for concedido, você não paga nada.

Se o INSS pagar tudo de uma vez, são 30% à vista. Se pagar nas 4 parcelas mensais, você paga 30% de cada parcela, conforme for caindo na sua conta.

Só um ponto importante para você já saber: no seu caso pode ser preciso regularizar uma contribuição no INSS. Esse valor é pago ao INSS, não pra gente, e fica por sua conta. A Dra. Kênia confirma o valor depois de olhar seus dados.
```
Dosagem: (1) ao perguntar preço: percentual + só se receber; (2) interesse: forma de pagamento; (3) antes do sim: despesa de regularização. Valor em reais insistido: "esse valor quem calcula é a Dra. Kênia, depois de olhar seus documentos — o que já dá para adiantar é que os 30% só existem se o benefício for concedido."
Resposta só se perguntarem sobre custo (arquivo de campanha): "Os honorários do escritório só são cobrados se o benefício for concedido. Antes de qualquer contratação, a equipe explica tudo por escrito, inclusive se for preciso acertar alguma contribuição no INSS, que é paga ao próprio INSS."

**Kit**: `salario_maternidade_urbano` ou `salario_maternidade_rural` (`gerar_kit`; contrato da minuta de 23/10/2026). Card FECHADO com valor provisório (R$ 2.200,00 citado em 16/11).
**Depois do contrato**: documentos por foto (CPF, identidade ou CNH frente e verso, comprovante de endereço — em nome de terceiro aceito; declaração de residência só para ação judicial). Rural: perguntar se é economia familiar (com quem) ou individual; acionar `previdenciario-rural`; documentos do art. 116 da IN 128 dela e do grupo, certidão de nascimento do bebê e de casamento (ou se vive com o pai do bebê). Gestante: contato periódico até a DPP (nasceu? guia paga antes do parto? intercorrência → Dra. Kênia no mesmo dia; perda → humano imediato).
**Quem atende**: plantão (Claude) qualifica e fecha por chat; responsável pela matéria: Lara (desde 26/11; antes, Mariana).

### 2.2 Auxílio-acidente (AA)

**Campanha** "[WPP][20.11][AUX.ACIDENTE][VIDEOS NOVOS] 1 conjunto por video", ligada em 20/11/2026; conjuntos AA GERAL, AA AUXILIO-DOENCA ENCERRADO (R$ 12,50/dia desde 01/12) e AA MOTOCICLISTAS (R$ 10/dia). Brasil, 25–55, todos os gêneros.

**Pré-preenchidas (como criadas na Meta; limite de 80 caracteres)**: "Olá! Quero entender o auxílio-acidente. Na época do acidente eu trabalhava:" · "Olá! Meu auxílio-doença acabou. Quero entender o auxílio-acidente." · "Olá! Quero entender o auxílio-acidente (acidente de moto)." (No rascunho: V2 "Olá! Quero entender o auxílio-acidente junto com o salário. Na época do acidente eu trabalhava:", V3 "Olá! Meu auxílio-doença acabou e quero entender o auxílio-acidente. Na época eu trabalhava:", V4 "... (acidente de moto). Na época eu trabalhava:".)

**Boas-vindas**
```text
Olá! Aqui é o atendimento da Dra. Kênia Araújo, do Silva e Araújo Advogados. Para começar: na época do acidente, como você trabalhava?
```
Respostas rápidas: `Carteira assinada` · `Roça com a família` · `Autônomo ou MEI` · `Já sou aposentado(a)`

**Roteiro (uma pergunta por mensagem; texto literal)**
1. "Obrigada por escrever, [nome]. Sinto muito pelo que você passou. Como foi o acidente, e em que ano, mais ou menos?" Doença sem acidente → triagem de incapacidade. Doença do trabalho (LER, perda auditiva) → seguir.
2. Forma de trabalho na época. Carteira/doméstico/avulso/roça → seguir. Autônomo/MEI → "tinha também algum trabalho de carteira, ou tinha saído de um pouco antes?"; se não, descarte gentil (antes: perguntar se ainda está incapacitado → Dra. Mariana, regra de 30/11). Sem carteira → não descartar, anotar "possível vínculo sem registro" (perguntar para quem trabalhava, quanto tempo e se foi dispensado; possível frente do Dr. Marco). Sem trabalhar → último trabalho de carteira. Servidor concursado → "no seu contracheque, o desconto da previdência vai para o INSS ou para um instituto de previdência do município/estado (regime próprio)?" (INSS → seguir; RPPS → descarte; dúvida → Dra. Kênia).
3. "Ficou alguma sequela que atrapalha ou deixa mais difícil o trabalho que você fazia na época?" Recuperado → descarte gentil.
4. "O que mudou no seu dia a dia de trabalho depois disso?"
4a. "Depois que voltou, você continuou na mesma função ou mudou de função?" (readaptação preventiva sem limitação → Dra. Kênia)
5. "Chegou a ficar afastado pelo INSS por causa desse acidente? Lembra quando parou de receber?"
5a. "Você já recebe ou já pediu o auxílio-acidente? Tem algum processo sobre isso?" Com outro advogado → descarte gentil. Sem advogado ou dúvida → Dra. Kênia. Negado → pedir carta (não desqualifica).
6. "Hoje você recebe alguma aposentadoria?" Acidente depois de aposentado → descarte. Aposentado depois do acidente → Dra. Kênia.
7. "Você ainda faz tratamento por causa disso, ou tem cirurgia marcada?" Em curso → anotar e passar à Dra. Kênia, sem descartar. Ainda incapaz (benefício cortado na perícia) → agendar com a Dra. Mariana sem cobrar consulta.
7a. "Tem relatório médico, exames ou documentos do acidente (boletim de ocorrência, CAT, ficha do hospital)? E tem um médico que acompanha você hoje?"
8. "Se esse benefício for reconhecido, no que ele ajudaria mais hoje?"
9. Síntese XYZ + proposta.

Quem já recebe benefício por incapacidade não recebe outro; AA só por sequela diferente. Trabalhista vai ao Dr. Marco só se for acidente de trabalho; quem mistura verbas/rescisão com acidente → "só atendemos incapacidade ou auxílio-acidente".
Lead qualificado = passou pelas perguntas 2, 3 e 6 sem descarte.

**Descarte gentil**
```text
[Nome], obrigada por me contar tudo com tanto cuidado. Pelo que você descreveu, este benefício específico não se encaixa na sua situação da época do acidente. Se quiser, a equipe pode olhar com calma outras questões do seu INSS.
```

**Proposta e honorários AA**: primeiro "só paga se o benefício for concedido", depois a forma, sem valor em reais; silêncio. Se perguntar: "Os honorários só são cobrados se o benefício for concedido. Antes de qualquer contratação, a equipe explica tudo por escrito." Contrato: 30% dos atrasados (piso 1 salário mínimo) + aditivo de **6 parcelas de 100% do benefício, sem piso**; **lead da campanha: nada sem êxito**. Kit `auxilio_acidente_campanha` (balcão/indicação: `auxilio_acidente`). Lead da campanha não paga consulta.
**Depois do contrato** (um bloco por vez, por foto): 1) CNIS e histórico de benefícios (se não conseguir, o escritório tira pelo Meu INSS com o acesso gov.br dela, pelo canal seguro, depois do contrato); 2) carta do auxílio-doença e resultado da perícia; 3) CAT, BO ou ficha do hospital; 4) relatório atual do médico (CID, nome, CRM, data e assinatura, descrição da lesão, data e como foi o acidente, se está consolidada e o nexo com o acidente); 5) exames, relatório de cirurgia e fisioterapia; 6) CTPS digital, documento com foto, CPF e comprovante de endereço.
Registro no card: benefício, origem V1–V4, resumo; acidente de trabalho com carteira → "possível frente trabalhista (Dr. Marco)".
Comentários no anúncio: regra automática do Meta (palavras: sequela, sequelas, quero, queria, mais, tenho, direito, acidente, ajuda) responde: "Olá! Para conversar com a equipe da Dra. Kênia, toque aqui que abre o WhatsApp do escritório: https://wa.me/553438231565". Não usar "Enviar mensagem" no comentário (abre Messenger).

### 2.3 BPC/LOAS (pessoa com deficiência e pessoa idosa)

**Campanha** `[WPP][01.12][BPC] PCD e IDOSO - Patos +80km`, ativa desde 01/12/2026 (noite), 2 conjuntos de R$ 7,50/dia (PcD 22–65+, Idoso 35–65+), cada anúncio com 2 textos (V1 e V2).
**Pré-preenchidas**: "Olá! Quero entender o BPC/LOAS da pessoa com deficiência." · "Olá! Quero entender o BPC/LOAS para criança ou adulto com deficiência." · "Olá! Quero entender o BPC/LOAS da pessoa idosa (65 anos ou mais)." · "Olá! Quero entender a renda da casa no BPC/LOAS do idoso."
**Boas-vindas**
```text
Olá! Aqui é o atendimento da Dra. Kênia Araújo, do Silva e Araújo Advogados. Para começar: o benefício seria para quem?
```
Respostas rápidas: PcD `Para meu filho ou filha` · `Para mim` · `Para outra pessoa da família`; Idoso `Para mim` · `Para meu pai ou minha mãe` · `Para outra pessoa da família`.

**Perguntas (campanha, literal; nunca dizer "não tem direito" antes da análise humana)**
1. "Obrigada por escrever, [nome]. Quantos anos tem a pessoa que vai receber?" (65+ → idoso, pular para a 5; menos de 65, inclusive criança → PcD)
2. (PcD) "O que ela tem? Já tem algum diagnóstico ou relatório do médico?"
3. (PcD) "Isso atrapalha o quê no dia a dia dela? Estudar, trabalhar, sair sozinha, tomar banho, se cuidar?"
4. (PcD) "Faz quanto tempo que ela está assim? O médico falou em melhora?" (recente/melhora prevista → análise humana; nenhuma limitação e menos de 65 → descarte gentil)
5. "Ela já recebe algum benefício do INSS hoje, como aposentadoria, pensão ou BPC?" (pensão baixa, BPC cessado/suspenso/bloqueado, benefício abaixo do mínimo → análise humana; aposentadoria ou BPC ativo da própria pessoa → descarte)
6. "Vocês já pediram esse benefício antes? Foi pelo INSS ou chegaram a entrar na justiça, com advogado?" (negado no INSS sem advogado → seguir; advogado hoje ou ação encerrada → descarte)
7. "Quantas pessoas moram na casa, contando com ela? Quem são (marido, filhos, netos...)?"
8. "Quem mora na casa trabalha ou recebe alguma coisa? Pode ser salário, bico, aposentadoria, pensão, Bolsa Família ou ajuda de parente. Se for aposentadoria ou pensão, de quanto, e qual a idade de quem recebe?"
9. "E gasto com saúde? Remédio, fralda, leite especial, cuidador, transporte para tratamento?"
10. "Ela está inscrita no CadÚnico, no CRAS? Lembra quando foi a última atualização?" (não estar inscrita não desqualifica)
11. (Idoso) "Ela já trabalhou na roça ou pagou o INSS em algum momento da vida?" (sim → testar aposentadoria por idade rural/híbrida antes do BPC)
12. "Em qual cidade vocês moram?"
13. "Se esse benefício for reconhecido, no que ele ajudaria mais hoje?"
14. Síntese XYZ e proposta.

**Skill `bpc-loas-triagem` (prevalece para a decisão)** — "Só existem quatro motivos para desqualificar": (1) já tem advogado/processo com outro advogado no mesmo BPC ("Como você já tem advogado não posso analisar o caso. Recomendo que fale diretamente com seu advogado."); (2) o próprio requerente já recebe aposentadoria, BPC ou outro benefício ativo (exceções → análise humana: pensão baixa, BPC cessado/suspenso/bloqueado, benefício abaixo do mínimo); (3) ação judicial sobre o mesmo BPC com decisão final; (4) renda per capita acima de 1/2 SM (R$ 810,50 em 2026) **e** sem gasto alto com saúde. **Não desqualificam**: nunca ter contribuído; negado pelo INSS sem advogado ("Que bom que você me contou, a negativa do INSS não é o fim"); MEI/empresa; benefício de até 1 SM de idoso acima de 65 ou PcD da casa (não entra na renda); Bolsa Família ou ajuda (entra na renda desde o Decreto 12.534/2025, mas vai para análise humana); renda acima de 1/4; "vida normal"; ser criança; não estar no CadÚnico; não saber informar. Renda: até R$ 405,25 → proposta; entre R$ 405,25 e R$ 810,50 → proposta (registrar gastos); acima → repetir a conta com a pessoa ("são X pessoas na casa e a renda é Y, certo?"), com gasto alto → análise humana, sem → descarte. Análise humana: "Seu caso tem uma particularidade que eu quero que a advogada veja com calma. Já estou passando pra ela, tudo bem?" Para terceiro sem vínculo: pedir para repassar o contato. Desistência não é desqualificação.
**Descarte gentil (campanha)**
```text
[Nome], obrigada por me contar tudo com tanto cuidado. Pelo que você descreveu, este benefício não se encaixa na situação de hoje. Se quiser, a equipe pode olhar com calma outras questões do INSS da sua família.
```
Lead qualificado = passou pelas perguntas 1, 5, 6 e 8 sem descarte. Etiquetas: `BPC PcD V1`, `BPC PcD V2`, `BPC Idoso V1`, `BPC Idoso V2`, `BPC-qualificada`, `BPC-analisar`, `BPC-desqualificada`.
**Honorários BPC**: kits `bpc_deficiencia` / `bpc_idoso` (contrato próprio, sem 13º, CadÚnico e renda do grupo como obrigação do cliente; reavaliação, cobrança e curatela fora do objeto); 30% dos atrasados + aditivo de **3 parcelas mensais brutas**; sem proveito econômico, 1 salário mínimo em negrito (indeferimento definitivo sem ação ou improcedência). Menor/incapaz: `--representante`.
**Quem atende**: plantão qualifica; responsável pela matéria Nayanne. **Pendente**: se a consulta sem custo da campanha vale para o BPC.

### 2.4 Professores

**Origem**: funil de professores (grupo antigo de WhatsApp, ~470, "De olho no CNIS", não é Meta), campanha ou indicação; WhatsApp (34) 99643-0838; formulário "Análise do CNIS - Professores"; origem "Funil de professores" no card. O roteiro antigo da Sara (consulta a R$ 99,00) não se usa.
**Consulta**: veio de campanha/grupo/material → **1ª reunião sem custo** (não falar em valor); contato direto ou indicação → R$ 350,00.
**Boas-vindas**
```text
Olá, professora! Seja bem-vinda. Aqui é do escritório da Dra. Kênia Araújo. A aposentadoria do professor tem regras próprias e depende de cada período em sala de aula, por isso olhamos o caso com cuidado. Posso te fazer umas perguntas rápidas para entender a sua situação?
```
**Perguntas (uma por mensagem)**: 1. "Hoje a senhora quer saber se já pode se aposentar, ou desconfia de algum erro no seu histórico?" 2. "Trabalhou em escola particular, em escola pública ou nas duas?" 3. "Na escola pública, foi concursada (efetiva) ou contratada/designada?" (efetiva com RPPS → anotar no card) 4. "Foi sempre professora de educação infantil, ensino fundamental ou médio? Teve período em coordenação, direção, secretaria ou como auxiliar/monitora?" 5. "Tem ideia de quantos anos tem de sala de aula?" 6. "Já fez alguma simulação ou já pediu algo no INSS?" 7. "Qual é a sua idade?"
**Convite**: Campanha: "Pelo que a senhora contou, vale a pena a Dra. Kênia olhar o seu caso com os documentos. A primeira reunião é sem custo. Prefere presencial em Patos de Minas ou on-line?" Direto: "Para a Dra. Kênia analisar o seu caso com segurança, fazemos uma consulta, presencial ou on-line, no valor de R$ 350,00. Prefere qual?"
**Privado do funil (0838)**: "Olá, professora [NOME]! Aqui é da equipe da Dra. Kênia. Recebemos o seu formulário da análise do CNIS. Pode me enviar o seu CNIS completo (com vínculos, remunerações e contribuições) aqui mesmo?" → "Recebido, obrigada! A Dra. Kênia vai olhar com cuidado e conversar com a senhora sobre o que encontrou. A conversa é on-line e sem custo. Prefere [dia] às [hora] ou [dia] às [hora]?" → se pedirem o resultado por mensagem: "A Dra. Kênia prefere explicar pessoalmente, porque cada ponto do CNIS tem um peso diferente e por escrito fica fácil entender errado. São uns 30 minutos. Qual horário fica melhor?" (pedir também CTPS física).
**Objeção golpe**: "A senhora está certa em ter cuidado. O escritório fica na Rua Tiradentes, 495, sala 01, em Patos de Minas/MG, e a Dra. Kênia Araújo é inscrita na OAB/MG sob o nº 87.861; a senhora pode conferir no site da OAB. O atendimento on-line tem o mesmo cuidado do presencial: contrato por escrito, canais oficiais do escritório e acompanhamento em cada etapa."
**Reunião**: Dra. Kênia (roteiro e script na seção 4.6). **Honorários**: aposentadoria 30% dos atrasados + 30% de cada uma das 12 primeiras parcelas; busca de documentos R$ 2.500,00 por órgão (isenta ao contratar a aposentadoria); planejamento e acerto de CNIS **[A DEFINIR]**; revisão R$ 900,00 iniciais + êxito [A DEFINIR]. **Kit** `professor` (contrato próprio com busca de CTC/DTC sem custo; sem hipossuficiência). Depois: modelo "06 LISTA DE DADOS E DOCUMENTOS DO PROFESSOR"; tarefa ANALISAR DOCUMENTOS para a Lara; pasta "NOME COMPLETO - FUNIL".

### 2.5 Aposentadoria em geral (consulta → proposta escrita)
Proposta escrita depois de todo atendimento de aposentadoria (revisada por ela antes do envio), em 6 partes: abertura com data provável e renda estimada; I – O que está em jogo; II – O que o escritório faz; III – O seu investimento (30% dos atrasados + 30% das 12 primeiras parcelas, "calculados sobre o próprio benefício"); IV – O que recebe sem custo ao assinar (consulta R$ 350, cálculo R$ 150, busca R$ 2.500/órgão, "São R$ X em serviços que deixa de pagar"); V – Próximo passo ("basta responder confirmando o interesse; enviaremos o contrato para assinatura"). Tratamento "a senhora/o senhor", nome em negrito, timbrado pelo `escritorio_format.py`.

---

## 3. Templates da Meta e regras de retomada

### 3.1 Templates propostos para o (34) 3823-1565 (rascunho de 01/12/2026, literal)
Regras: sem promessa, "grátis", "especialista" ou oferta de serviço; variável nunca no começo nem no fim; Português (BR); Utilidade quando há atendimento em curso, Marketing para retomada (mais caro).

| # | Nome | Categoria | Texto | Botões |
|---|---|---|---|---|
| 1 | `retomada_atendimento` | Marketing | "Olá, {{1}}! Aqui é a equipe da Dra. Kênia Araújo, do Silva e Araújo Advogados. Conversamos sobre {{2}} e a sua conversa ficou parada. Ainda quer entender a sua situação? É só responder por aqui." | Quero continuar · Agora não |
| 2 | `retomada_proposta` | Marketing | "Olá, {{1}}! Aqui é a equipe da Dra. Kênia Araújo. Enviamos a proposta para o seu caso de {{2}} e queríamos saber se ficou alguma dúvida. Podemos conversar por aqui." | Tenho uma dúvida · Quero seguir |
| 3 | `confirmacao_consulta` | Utilidade | "Olá, {{1}}! Confirmando a sua conversa com a Dra. Kênia Araújo no dia {{2}}, às {{3}}. Podemos confirmar?" | Confirmo · Preciso remarcar |
| 4 | `documentos_pendentes` | Utilidade | "Olá, {{1}}! Para darmos andamento à análise do seu caso, ainda faltam: {{2}}. Pode enviar por aqui mesmo, em foto ou PDF." | — |
| 5 | `contrato_para_assinar` | Utilidade | "Olá, {{1}}! O contrato do seu caso de {{2}} foi enviado para assinatura digital pelo link da ZapSign. Se tiver dificuldade para assinar, responda aqui que ajudamos." | — |
| 6 | `aviso_ligacao` | Utilidade | "Olá, {{1}}! A Dra. Kênia Araújo vai ligar para você no dia {{2}}, pelo número (34) 99962-4482. Se o horário não for bom, responda aqui." | — |
| 7 | `encerramento_atendimento` | Utilidade | "Olá, {{1}}! Como não tivemos retorno sobre {{2}}, vamos encerrar este atendimento por enquanto. Se quiser retomar, é só responder esta mensagem." | — |

Situação em 01/12 (noite): no Gerenciador (WABA da BM 01) já existem 3 modelos ativos criados em 29/11: `confirmacao_atend...` (Utilidade), `retomada_segund...` (Marketing), `retomada_atendim...` (Marketing). Os do Infinitum antigos ("estaporai9787fa80", "boa_tarde") dão erro 404 #132001. Próximo passo: comparar e criar só os que faltam, com ela acompanhando; testar envio pelo Infinitum.

### 3.2 Modelos alternativos da base de vendas (playbook 01, 5.3, literal)
- U1 Continuidade: "Olá, {{1}}. Aqui é a equipe do escritório da Dra. Kênia Araújo, em Patos de Minas. Estamos dando continuidade ao atendimento que você pediu sobre {{2}}. Para seguirmos, basta responder esta mensagem. Se preferir encerrar o atendimento, responda ENCERRAR." (Quero continuar · Encerrar)
- U2 Documento pendente: "Olá, {{1}}. Aqui é a equipe do escritório da Dra. Kênia Araújo. Para concluirmos a análise inicial do seu atendimento sobre {{2}}, falta o envio de {{3}}. Pode responder por aqui quando puder." (Vou enviar · Tenho uma dúvida)
- U3 Consulta não realizada: "Olá, {{1}}. A sua consulta com a Dra. Kênia Araújo marcada para {{2}} não aconteceu. Se quiser, podemos combinar outro horário. Basta responder esta mensagem." (Remarcar · Agora não)
- U4 Lembrete: "Olá, {{1}}. Lembrete da sua consulta com a Dra. Kênia Araújo em {{2}}, às {{3}}. Se precisar remarcar, responda esta mensagem." (Confirmo · Preciso remarcar)
- M1 Permissão: "Olá, {{1}}. Aqui é a equipe do escritório da Dra. Kênia Araújo. Há algum tempo você nos procurou sobre {{2}}. Ainda faz sentido continuarmos essa conversa? Se sim, é só responder. Se não, responda SAIR e não enviaremos novas mensagens." (Sim, quero continuar · Sair)

Mensagens automáticas previstas no CRM (desligadas, canal indefinido): confirmação "Olá, {nome}! Tudo bem? Passando para confirmar a sua consulta de hoje, no horário combinado. Se precisar remarcar, é só nos avisar por aqui. Equipe Silva e Araújo Advogados." · follow-up "Olá, {nome}! Tudo bem? Queremos saber se conseguiu analisar a nossa proposta e se ficou alguma dúvida. Estamos à disposição para conversar sobre o seu caso. Equipe Silva e Araújo Advogados."

### 3.3 Regras de retomada (vigentes, INDICE 01/12/2026)
- Nenhum lead fica mais de 2 dias sem retomada. Retomada **antes de a janela de 24 h fechar** (vigia avisa com 18 h), curta, acolhedora, lembrando o desejo dela e com passo pequeno ("é só me mandar a foto do documento", "posso te mandar o contrato agora?").
- Lead que demora = objeção provável: trabalhar a objeção (vendas/02) e terminar com pergunta de avanço; à noite, se disser que está tarde, retomar de manhã.
- Varredura diária das fases 01 e 04 pela API de chats; parado há mais de 2 dias (janela fechada) → lista de template, que **ela escolhe e aprova em lote**.
- Limites: nunca respondeu nada = 2 templates em ~7 dias; conversou e sumiu ou sumiu depois da proposta (fase 04) = até 4 templates em 2–3 semanas, cada um com outra objeção; depois PERDIDO "Não respondeu" com nota do que faltou; se voltar a escrever, card volta para 01. Balanço: retomados, responderam, agendaram, fecharam.
- Lead com possível direito e janela fechada: template 1 ou 2 vezes por semana (29/11).
- Ligação para lead: pelo 4482 (a API do 3823 não liga). Texto da ligação: "Bom dia, [NOME]! Aqui é [REMETENTE], do escritório da Dra. Kênia Araújo. Você falou com a gente sobre [o benefício] e a conversa parou. Liguei só para saber se ficou alguma dúvida e se ainda faz sentido marcar a consulta. Se não for o momento, tudo bem também."
- Retomadas dentro da janela (playbook): "[NOME], para a Dra. Kênia já adiantar a análise, bastaria o seu CNIS. Se quiser, explico como tirar pelo Meu INSS. Quando puder, sem pressa." · "[NOME], imagino que fique a dúvida de quanto trabalho isso vai dar. A consulta com a Dra. Kênia é para entender o seu caso, aqui no escritório ou por vídeo, e você não precisa reunir tudo antes. Qual horário costuma ser melhor?" · "[NOME], peço desculpas: sua mensagem ficou sem resposta por falha nossa. Se ainda for do seu interesse, posso marcar com a Dra. Kênia na quinta ou na sexta."
- Encerramento: "[NOME], como não tivemos retorno, vou pausar o seu atendimento por aqui para não incomodar. Quando quiser retomar, é só me chamar que seguimos de onde paramos. Um abraço!"

---

## 4. Playbook de vendas

### 4.1 Limites éticos (vendas/00)
Regra de ouro: "Informar e acolher, nunca pressionar nem prometer." Teste das 7 perguntas antes de enviar: 1) promete ou sugere resultado? 2) cria pressa que não vem da lei? 3) cita cliente, caso ou valor obtido? 4) compara com outros advogados? 5) oferece vantagem (brinde, desconto, bônus)? 6) a pessoa pediu esse contato? 7) usa medo, culpa, luto ou doença? Qualquer "sim" (ou "não" no 6) → reescrever.
Vedados: "última chance", "vagas", oferta com validade; depoimento e "X clientes já receberam"; "vamos aposentar a senhora", "é ganho", "caso simples"; "só paga se ganhar" como chamariz em anúncio ou primeira mensagem; brinde/desconto por indicação; preço riscado; criticar colegas; abordar quem não procurou ou já tem advogado; esconder risco; "consulta gratuita" como isca; número sem fonte.
Frases proibidas x seguras (literal):

| Não diga | Diga |
|---|---|
| "A senhora tem direito, sim." | "Pelo que a senhora contou, vale a Dra. Kênia analisar o seu caso." |
| "Vamos conseguir a sua aposentadoria." | "A Dra. Kênia confere o seu tempo, o que falta comprovar e qual regra é melhor para a senhora." |
| "A senhora vai receber uns R$ 30 mil de atrasados." | "O valor sai do seu CNIS e dos seus documentos. Na consulta, a Dra. Kênia mostra com o que a senhora está lidando." |
| "É ganho certo." / "Seu caso é simples." | "Nenhum advogado sério garante resultado. O que mostramos são os fundamentos e os riscos." |
| "Últimas vagas na agenda!" | "Tenho quinta às 10h ou sexta às 15h. Qual fica melhor?" |
| "Se não fizer agora, vai perder tudo." | "Uma informação, sem pressa: a aposentadoria, em regra, é paga a partir do pedido. Por isso vale não deixar para depois." |
| "Já conseguimos isso para várias clientes." | "Esse direito está na lei. Se o seu caso se encaixa, só a análise dos documentos diz." |
| "O outro advogado errou." | "Não conheço a análise que fizeram. Posso olhar os seus documentos e explicar o que a lei prevê." |
| "Indique uma amiga e ganhe desconto." | "Se conhecer alguém na mesma situação, fique à vontade para passar o nosso contato." |
| "Não posso falar de valores." (seco) | "Os honorários dependem do que a Dra. Kênia encontrar no seu caso. Ela apresenta tudo por escrito e a senhora decide com calma." |
| "A senhora tem que mandar o CNIS." | "Vai ser necessário o CNIS. Posso explicar como tirar pelo Meu INSS?" |
| "Por que a senhora não pediu antes?" | "Quando a senhora ficou sabendo desse direito?" |
| "Entendeu?" | "Ficou alguma parte que eu possa explicar de outro jeito?" |
| "O INSS errou feio com a senhora." | "Entendo por que isso deixou a senhora tão chateada." |
| "Vamos processar o INSS." | "Vamos ver se cabe pedir de novo ou recorrer." |
| "A senhora não respondeu mais..." | "Retomo a nossa conversa sobre o benefício. Se ainda fizer sentido, sigo de onde paramos." |
| "Você tem valores a receber!" | "Existe uma regra que talvez se aplique ao seu caso. Veja como saber." |
| "O sistema não deixa." / "A doutora que decide." | "Eu vou verificar e retorno até as 14h30." |
| "Sou eu que vou cuidar do seu processo." | "Eu acompanho a senhora até a conversa com a Dra. Kênia. Quem analisa o caso é ela." |

Anúncio (Provimento 205 e política da Meta): sem "grátis/sem custo/sem compromisso/garantido/milhares/em 2 minutos/especialista"; atributos pessoais sempre em 3ª pessoa (nunca "você está grávida?"); CTA único "Mande uma mensagem e entenda a sua situação"; parágrafo-filtro dizendo para quem **não** serve; chatbot só coleta dados; textos passam pela conferência oficial e pela Dra. Mariana.

### 4.2 Fases (playbook 01) — frases-chave literais
- **Etapa 1 (01. Lead)**: "Olá, [NOME]! Aqui é [REMETENTE], do escritório da Dra. Kênia Araújo, em Patos de Minas. Recebi o seu contato sobre [salário-maternidade / aposentadoria / o benefício]. Posso fazer duas perguntas rápidas para entender a sua situação? Pode responder por escrito ou por áudio." · Doença/falecimento: "[NOME], sinto muito pelo que você está passando. Não precisa resolver nada hoje. Quando puder, me conte com calma o que aconteceu, e eu organizo tudo para a Dra. Kênia." · Ocupado: "Recebi sua mensagem, [NOME]. Estou terminando outro atendimento e volto a falar com você até as [HORA]." · Palestra: "Olá, [NOME]! Aqui é [REMETENTE], do escritório da Dra. Kênia Araújo. Você deixou seu contato na palestra de [DATA/LOCAL] pedindo informações sobre [TEMA]. Como combinado, estou aqui. Posso fazer algumas perguntas rápidas?"
- **Etapa 2 (qualificação)**: poucas perguntas de situação, perguntas de problema, queixa → desejo explícito; fechar com "Deixa eu ver se entendi, [NOME]: [resumo em uma ou duas linhas]. É isso, ou entendi alguma parte errado?" Classificação: enquadra + desejo → consulta; só queixa → mais uma pergunta; outra área → Dr. Marco; não se encaixa → PERDIDO; já tem advogado → não oferecer; prazo correndo → Dra. Kênia no mesmo dia.
- **Etapa 3 (02. Consulta agendada)**: todo contato termina em avanço (consulta marcada, documento enviado, familiar confirmado, retorno com data), nunca em "continuação". Convite: "[NOME], pelo que você me contou, vale a Dra. Kênia olhar o seu caso com atenção. O próximo passo é uma consulta com ela, porque é nessa conversa que ela confere os seus documentos e diz qual seria o caminho. Pode ser aqui no escritório ou por vídeo. Tenho [DIA] às [HORA] ou [DIA] às [HORA]. Qual fica melhor?" · Família: "Se quiser, alguém da família pode participar junto. Assim todos ouvem as mesmas explicações." · Confirmação: "Pronto, [NOME]! Consulta com a Dra. Kênia na [DIA], às [HORA], [no escritório, Rua Tiradentes nº 495, sala 01, Centro / por vídeo]. Se puder, separe [documento 1] e [documento 2]. Se faltar algum, a consulta acontece do mesmo jeito." · Véspera: "Bom dia, [NOME]! Passando para lembrar da sua conversa com a Dra. Kênia amanhã, às [HORA]. Se alguém da família quiser acompanhar, é muito bem-vindo." · Faltou: "[NOME], senti sua falta hoje. Imagino que tenha surgido algum imprevisto. Quer que eu veja outro horário com a Dra. Kênia?"
- **Etapa 4 (consulta e proposta, Dra. Kênia)**: acolhimento → cliente fala → resumo confirmado → implicação (1 ou 2 consequências reais) → necessidade de solução → direito em tese e **riscos obrigatórios** → caminhos com prós e contras → checar preocupações → alinhamento ("Antes de assinarmos, quero alinhar o que a senhora pode esperar de mim e o que vou precisar da senhora. Da minha parte: fazer o pedido, acompanhar cada etapa e avisar de qualquer novidade. O resultado depende do INSS e, se for o caso, do juiz, e eu não posso garantir. Da sua parte: os documentos e atenção aos nossos recados. Faz sentido para a senhora?") → honorários pelos critérios (tabela OAB/MG, fases, complexidade; formato, nunca desconto) → próximo passo. Fechamento: "Ficou alguma dúvida sobre os documentos ou sobre como funciona o pedido? ... Então, resumindo: a senhora quer saber a data certa e não ter surpresa no valor, e o seu CNIS já mostra por onde começar. O próximo passo que eu sugiro é formalizarmos a contratação; a equipe envia o contrato e a lista de documentos. Faz sentido para a senhora?" Saída: "Agradeço a conversa. Fico à disposição: quando quiser seguir, é só me chamar que retomamos de onde paramos."
- **Etapa 5 (04. Follow up)**: ver seção 3.3.
- **Etapa 6 (pós-venda, só pelo 4482)**: andamento em três partes (onde estamos, o que falta, data do **nosso** próximo contato); avisar também antes do protocolo; combinar "Se pensar em fazer qualquer pedido no INSS, trocar a senha do gov.br ou mexer no Meu INSS, avise o escritório antes. Um pedido paralelo pode atrapalhar o seu."; notícia ruim por ligação ("[NOME], o INSS negou o pedido, e a Dra. Kênia quer explicar pessoalmente o motivo e o que ainda podemos fazer. Posso ligar às 15h?"); indicação só agradecida com palavras ("[NOME], muito obrigada por ter falado do nosso escritório com a sua conhecida. Indicar alguém é um gesto de confiança, e vamos cuidar dela com o mesmo zelo.").

### 4.3 Objeções (vendas/02, respostas literais)
Regra: acolher → validar → perguntar o que está por trás → só então responder; "e" no lugar de "mas"; combinar retorno com data; nunca desconto.
1. **"Quanto custa?" (pré-atendimento)**: "Ótima pergunta, [NOME], e você vai ter a resposta por inteiro. Os honorários dependem do que a Dra. Kênia encontrar no seu caso, por exemplo, se o pedido é só no INSS ou se precisa de recurso. Por isso ela apresenta tudo por escrito depois de ver os documentos. Assim você decide já sabendo de tudo. Posso ver um horário?" (D: "Objetivamente: a Dra. Kênia analisa os seus documentos e apresenta o caminho e a proposta por escrito. Prefere quinta às 10h ou sexta às 15h?") — onde a regra do benefício define (SM, AA), vale a regra do benefício.
2. **"Está caro"**: "É um investimento num momento difícil, eu entendo." → "O que pesa mais para a senhora: o valor total ou ter que pagar antes de receber?" → "Para não ficar opinião minha contra a sua, vou mostrar como chego ao valor: a tabela da OAB/MG para esse tipo de caso e o trabalho envolvido."
3. **"Vou pensar"**: pré-atendimento "Claro, [NOME], é uma decisão para pensar com calma. Posso explicar em três linhas como funciona a consulta? É para entender o seu caso, e você não precisa decidir nada nela." · Dra. Kênia: "Claro, é uma decisão importante. Ficou alguma parte que eu possa explicar de novo? Quer que eu mande um resumo por escrito? Combinamos de nos falar na quinta?"
4. **"Vou falar com meu marido/filhos"**: "Claro, é uma decisão para tomar em família. Se quiser, [ele/ela] pode participar da consulta, aqui ou por vídeo. Posso também mandar um resumo por escrito para você mostrar?"
5. **"Só pago se ganhar"**: onde a regra é de êxito (SM), dizer com clareza na consulta/proposta; onde há parte inicial: "Existe uma parte que cobre o trabalho feito de qualquer forma, como o estudo do CNIS, os cálculos e o pedido." Mudança de risco: "Vou analisar e lhe respondo amanhã."
6. **Outro advogado / outro cobra menos**: "Não conheço a análise que fizeram, e pode ser que tenham visto algo que eu ainda não vi. O que posso fazer é olhar os seus documentos e explicar, com base neles, o que a lei prevê no seu caso." · "É natural pesquisar, e a escolha é sua. Não comento o trabalho de colegas. Posso mostrar o que está incluído na minha proposta: as fases, os cálculos, as buscas de documentos e o acompanhamento. Assim a senhora compara pelo que cada proposta realmente inclui."
7. **Golpe**: "Entendo a desconfiança. Posso perguntar o que fez você pensar assim? Foi alguma experiência anterior?" → "Você faz muito bem em desconfiar, ainda mais com tanto golpe hoje em dia. Pode conferir a inscrição da Dra. Kênia Araújo no site da OAB (OAB/MG 87.861) e o nosso endereço em Patos de Minas (Rua Tiradentes nº 495, sala 01, Centro), e, se preferir, vir conversar pessoalmente. Havendo contratação, tudo vem em contrato escrito." (Não dizer "nunca pedimos senha".) Curta (FAPREV): "Entendo. Dá para fazer tudo por aqui e por chamada de vídeo, com contrato por escrito. Se quiser, conversamos por vídeo antes. Prefere hoje ou amanhã?"
8. **"Demora?"**: "Não posso prometer prazo, porque depende do INSS e, se for o caso, da Justiça. Na consulta, a Dra. Kênia explica cada etapa e quanto esse tipo de pedido costuma levar."
9. **"E se eu perder? / garante?"**: "Esse medo é muito compreensível. Na consulta, a Dra. Kênia explica os riscos com toda a franqueza. A decisão de seguir ou não é sempre sua, depois de entender tudo." · Dra. Kênia: "Nenhum advogado sério pode garantir resultado, e eu também não posso. O que posso mostrar são os fundamentos (o que a lei diz, como o CRPS e a TNU vêm decidindo e quais documentos sustentam o seu caso) e os riscos. A decisão fica com a senhora, com todas as informações."
10. **"Não tenho documentos"**: "Não tem problema, isso acontece muito. A consulta acontece do mesmo jeito: documento ajuda, mas não é condição para marcar. Se quiser, eu explico como tirar o CNIS pelo Meu INSS, ou fazemos juntos por chamada de vídeo."
11. **Silêncio**: "Percebi que pode ter ficado alguma dúvida, e é natural num assunto como esse. Tem algo que você queira entender melhor antes da conversa com a Dra. Kênia?"
Curtas: "Quanto eu vou receber?" → "Prefiro não chutar um número. O valor sai do seu CNIS, e a Dra. Kênia mostra na consulta com o que você está lidando." · "Isso funciona mesmo?" → "Está na lei. Se o seu caso se encaixa, só a análise dos documentos diz." · "Já pedi e o INSS negou" → "A negativa do INSS não é necessariamente a palavra final. Você tem a carta de indeferimento? A Dra. Kênia analisa o motivo." (prazo de recurso → Dra. Kênia no mesmo dia) · "Posso pedir sozinha?/Não é de graça no INSS?" → acolher e mostrar o valor do acompanhamento (análise, documentos organizados, acompanhamento até o pagamento, recurso se negar; no SM, não paga se não receber), nunca explicar o caminho.
Objeções do prompt SDR (SM): "Está caro" → lembrar que não desembolsa nada; "Não tenho dinheiro agora" → sem entrada nem mensalidade; "Vou falar com meu marido" → resumo por escrito e dia para retomar; silêncio → um follow-up leve.

### 4.4 Perfis (vendas/03)
DISC por duas perguntas (afirma x pergunta; fatos x pessoas): **D** (curto, "quanto custa?"; direto, duas opções de horário) · **I** (emojis, conta história; calor, tudo por escrito, lembrete) · **S** (calmo, "vou ver com meu marido"; comum em mães, viúvas, idosos; passo a passo, tempo, convidar familiar; "pedir/recorrer/regularizar" no lugar de "processar") · **C** (técnico, pede artigo; comum em professores e servidores; precisão, checklist, prazos reais). Situações especiais: familiar que fala pelo titular (incluir, confirmar que o titular participa; sigilo); mãe com bebê (parabenizar, mensagens curtas, áudio); viúva (reconhecer o luto, não cobrar documento no 1º contato); idoso desconfiado (formas de conferir, sem link encurtado); doente/incapacitado (perguntar como está antes dos documentos); rural ("roça, lavoura, sítio, meeiro"; documento antigo da família também pode ajudar).

### 4.5 Posicionamento e métricas (vendas/04 e 05)
"Para quem é" por campanha; promessa sobre o caminho, nunca o resultado; medir custo por lead qualificado, por consulta realizada, por contrato e por protocolo; taxas por etapa (responderam à 1ª pergunta, qualificados, aceitaram, assinaram, documentação completa, protocolados). Rotina de análise da Meta (regra `analise-campanhas-meta-sugestoes`): resumo diário ~9h, análise completa às segundas (`UTILS/meta_acompanhar.py`); gatilhos: R$/conversa estável até a média por 3 dias → +20–25% de orçamento; > 1,5× a média por 3 dias ou nenhum contrato depois de ~R$ 150 → trocar criativo ou pausar; retenção 3 s < 15% → gancho; 3+ mensagens < 50% → público/texto/boas-vindas; frequência > 2,5 → saturado; muita conversa e pouco contrato → atendimento. Entrega: tabela, até 3 sugestões por impacto, o que depende dela. Nada muda na Meta sem o "pode". Base atual: desde 16/11, R$ 948,67, 131 conversas, 13 contratos, ~R$ 73 por contrato.

### 4.6 Reunião de professores (vendas/06 e 07)
Regra (05/12/2026): **a reunião vende o diagnóstico, não o entrega**. Mostrar o **quê**, **quanto pesa** (valor, data, documento), que existe mais de uma regra, o calendário (1º/01/2027) e o risco; guardar o **como**, qual documento/órgão, qual regra, a conta e o artigo. ~30 min; ela fala 70%.
Antes: mapa de achados (período, onde, como, cofre, achado, pesa em valor/data/documento) e enquadramento: direito em até 1 ano → aposentadoria completa; mais de 1 ano → planejamento; CNIS com falhas → acerto; só tempo de outro órgão → busca de documentos; aposentada → revisão.
Script 07 (literal nos pontos-chave):
1. Abertura: "Professora [NOME], que bom ter a senhora aqui. Antes de qualquer número, quero ouvir a sua história. Há quantos anos a senhora está em sala de aula?" · "Vou fazer algumas perguntas sobre a sua carreira, depois digo o que encontrei e, no fim, mostro como posso ajudar. Combinado?"
2. "Deixa eu começar com uma pergunta que quase ninguém sabe responder: a senhora sabe para onde foram as contribuições que descontaram do seu salário esse tempo todo?"
3. História funcional (só anotar): como começou (concursada/contratada/designada/temporária/leiga); escolas e redes; dois cargos; fora da sala (coordenação, direção, secretaria, biblioteca, readaptação); município/Estado mudou de regime; (homem) Forças Armadas/Tiro de Guerra; quando pensa em se aposentar. "Isso conta?" → "Anotei. É justamente um dos pontos que eu confiro."
4. O que está em jogo: "Quando a senhora imagina o dia em que parar de dar aula, o que vem à cabeça?" · "Hoje, quanto da casa depende do seu salário?" · "Se a aposentadoria saísse menor do que a senhora espera, ou um ano depois, o que mudaria?"
5. Os cofres: "Professora, as contribuições do professor podem estar guardadas em cofres diferentes. Um é o INSS. O outro é o regime próprio do município ou do Estado, quando ele existe. E uma coisa que pouca gente sabe: ser concursada não quer dizer que a senhora contribuiu para o regime próprio. Depende de onde e de quando." + exemplo hipotético da professora que nunca mudou de escola + "E aqui está o cuidado: ninguém faz isso pela senhora. O órgão onde a senhora está hoje analisa o que chega no pedido; ele não sai procurando o que ficou para trás. E pedir os documentos do jeito errado pode ser pior do que não pedir: pode prender um tempo no lugar errado, atrapalhar uma segunda aposentadoria de quem tem dois cargos ou até baixar o valor."
6. Diagnóstico (slide 1): "Olhei o seu CNIS com cuidado. Encontrei [N] pontos de atenção. [N] mexem no valor da sua aposentadoria, [N] podem mudar a data e [N] dependem de documento de [escola / prefeitura / Estado] que precisa ser buscado." + (RGPS) "E tem o calendário: em 1º de janeiro de 2027 a régua do professor no INSS sobe. Na regra dos pontos, de 88 para 89 (professora) e de 98 para 99 (professor); na idade mínima, de 54 anos e 6 meses para 55 (professora) e de 59 anos e 6 meses para 60 (professor). Por isso o caso precisa ser olhado agora." (reconferir em jan/2027) → "Olhando isso, o que a senhora acha?"
7. Síntese: "Deixa eu ver se entendi: a senhora tem [X] anos de sala de aula, tem tempo em [N] lugares diferentes, [N] pontos que mexem no valor e na data, e o que mais importa para a senhora é [palavras dela]. É isso?"
8. Pitch: ponte ("não é falta de tempo. É tempo que a senhora já tem, mas que está espalhado e ainda não está provado do jeito que o pedido exige..."); quatro passos (Mapear, Buscar, Acertar, Calcular e pedir); ligar ao que ela disse; proposta (slide 2): "Os honorários são calculados sobre o próprio benefício: 30% dos atrasados e 30% de cada uma das 12 primeiras parcelas. A senhora não paga honorários antes de começar a receber. E já estão incluídos, sem custo: a busca dos documentos em cada órgão, que contratada à parte custa R$ 2.500,00 por órgão, e o cálculo de todas as regras." → **silêncio** → "Faz sentido para a senhora começarmos?" → dados (nome, CPF, RG e órgão, estado civil, nascimento, nome da mãe, endereço com CEP, telefone, e-mail) → "O contrato chega pelo ZapSign e a senhora assina pelo celular. Assim que assinar, eu já começo pelo [ponto mais urgente dela]."
Respostas a pedido de solução (06): "Qual é a melhor regra para mim?" → "Essa é a pergunta mais importante, e ela tem resposta, mas depende da conta com todos os seus períodos provados. Escolher pela metade da informação pode custar caro. É a primeira coisa que eu faço quando começamos." · "Que documento eu peço na escola?" → "Depende do que o INSS vai exigir no seu caso, e um documento com a informação errada atrapalha mais do que ajuda. Eu mesma faço o pedido e confiro antes de usar." · "Quanto eu vou receber?" → "Prefiro não chutar um número. Ele sai do cálculo com os seus períodos acertados. Dar um número agora seria irresponsável da minha parte." · "Então dá para resolver sozinha?" → "O que eu faço é garantir que nada fique para trás antes do pedido. Ficou alguma dúvida sobre o que está incluído no meu trabalho?" · "Me manda por escrito?" → "Mando, sim, um resumo dos pontos de atenção." (só o quê e quanto pesa) · "Me explica melhor?" → "Explico tudo, em detalhe, quando começarmos: é a primeira etapa do trabalho."
Objeções da reunião: simulação no Meu INSS ("A simulação trabalha com o CNIS do jeito que está. Os pontos que eu encontrei são justamente os que o CNIS não mostra direito."); sindicato/outro cobra menos; "30% de 12 meses é muito" ("Entendo que pesa, e quero mostrar como é calculado: segue a tabela da OAB/MG, e a senhora só paga depois de começar a receber. O que pesa mais: o total ou o momento de pagar?"); "vou esperar" (porta para o planejamento); "já tenho a declaração da prefeitura" (conferir antes de usar); "o RH disse que está tudo certo"; "eu mesma vou lá e peço" (decisão é dela, com o risco; nunca explicar como); "dois cargos, duas aposentadorias?".
Slides: `PROPOSTA PROFESSORES - 2 SLIDES.pptx` (gerador `DOCS_MODELOS/gerar_slides_proposta_professores.js`); nunca deixar [A DEFINIR] na tela.

---

## 5. Lógica dos scripts

### 5.1 `OPERACIONAL/vigia_leads.py` (camada 0, sem tokens; 02/12/2026)
- Comandos: `login` (perfil próprio do Chrome), `uma` (uma conferência, sem gravar), `esperar` (loop), `teste` (regra sem internet).
- Lê só a 1ª página (100 conversas) de `/instances/<linha 3823>/chats` pela sessão do Infinitum (módulo `whatsapp_documentos`). **Somente leitura**: não abre, não marca como lida, não envia.
- Regra `avaliar` por conversa (ignora grupos e conversa cuja última mensagem do lead tem 24 h ou mais):
  - **SEM RESPOSTA**: última mensagem do lead depois da última nossa (ou sem resposta nossa) → avisa; repete após 30 min; no máximo 2 avisos por mensagem do lead (zera quando o lead escreve de novo).
  - **RETOMAR ANTES DE A JANELA FECHAR**: já respondemos e o lead está parado há 18 h ou mais (dentro das 24 h) → um aviso.
  - Estado por conversa em `OPERACIONAL/whatsapp_documentos/vigia_leads.json`.
- `esperar`: a cada `--intervalo` (10 min), só se hora ≥ 6 (parado de 0h às 6h); sai com a lista quando há item (o Claude atende e roda de novo); `--redes 240` sai com "HORA DAS REDES" a cada 4 h sem novidade; `--maximo 480` sai "SEM NOVIDADE"; sessão expirada → aviso do Windows "Plantao de leads parado" e código 2; 3 falhas seguidas → aviso e código 3 (só a 1ª linha do erro, para não vazar cookies).

### 5.2 `UTILS/plantao_api.ps1`
Abre o Claude Code do plantão cobrando na API (não no plano): lê a chave cifrada por DPAPI em `%LOCALAPPDATA%\SilvaAraujo\api\atendimento.dpapi`; limpa variáveis `CLAUDE*`/`ANTHROPIC*` herdadas; liga cache de 1 h (`ENABLE_PROMPT_CACHING_1H`, porque as rodadas são de 10 min); modelo `claude-sonnet-5-5` com `plantao_api.mcp.json`; `-Testar` faz uma chamada curta e mostra a origem da cobrança, conectores, custo e cache; apaga a chave da sessão ao sair.

### 5.3 `UTILS/infinitum_comercial/montar_comercial.py`
Idempotente (`--gravar` grava; sem ele, prévia). Cria/reaproveita por nome o POP "1. Funil de vendas" (setor comercial) e "2. Ativação do cliente" (operacional), as fases (a fase automática "NOVO LEAD" vira "01. Lead", a renomear no painel), os campos por fase (listas BENEFÍCIOS, REGIMES — RGPS e RPPS de Patos/IPREM, MG, SP, RJ —, ÁREAS, MOTIVOS DA PERDA, OBJEÇÕES) e os campos do "3. Suporte ao cliente" nas fases existentes. Destaques: 01. Lead com origem, benefício, regime, situação no INSS, data da decisão (prazo conferido pela advogada), temperatura (🥶/🙃/🥵), qualificação (muito bom → não qualificado), viabilidade; 03 com modelo de honorários (aposentadoria 30% + 12; incapacidade/BPC/pensão 30% + aditivo; SM 30% com 13º só no êxito; revisão R$ 900 + êxito; valor fixo; trabalhista; outro) e consulta (isenta/R$ 350/R$ 500/retorno); 04 com nº de follow-ups (1 a 10); 05 com CPF obrigatório e checklist do kit; 08 com "Cadastrar o cliente automaticamente?" e data do atendimento (base dos 10 dias de distribuição). Estado em `estado_comercial.json` (IDs de POP e fases).

### 5.4 `automacoes.py` (Funil)
Cria **desativadas**: (1) "Funil → Ativação do cliente": card entra em FECHADO → cria card na fase 01 da Ativação, mapeando nome, cliente, WhatsApp, e-mail, CPF, benefício, via, honorários (texto composto: modelo, aditivo, iniciais, êxito, parcelas, consulta), síntese, documentos, pasta, data do atendimento, regime; (2) "Cadastrar cliente automaticamente": na fase 08, campo = Sim → cria ficha em Clientes com dados da fase 05 (situação Ativo, status Cliente, origem marketing digital).

### 5.5 `automacoes_juridico.py`
Desativadas: Ativação fase 08 "Encaminhar para" = valor → cria card na fase 01 do quadro 4 (INSS, tipo Requerimento inicial), 4 (CRPS, tipo Recurso), 5 (judicial) ou 10 (cartório, Dr. Marco). Um campo só decide o destino (o Infinitum ignora condição por 2º campo). "Sentença → tarefas" (entra em 10. Sentença → duas tarefas sem data: embargos em 5 dias úteis e recurso). "Indeferido → avaliar recurso ou ação" (tarefa sem data). Nenhuma calcula prazo nem protocola.

### 5.6 `automacoes_movimentacao.py` (aprovadas em 02/11/2026)
Cria **ativas** regras "campo = valor → mover card" nos quadros 4, 5, 6 e 10 (ex.: pronto para revisão → Revisão; aprovado para protocolo → Protocolar; situação Meu INSS Exigência/Concluída; decisão Deferido → Implantação; próximo passo Recurso/Ação/Encerrar; toda a sequência do judicial até o arquivamento). Ajusta as automações existentes: leva "Quem indicou" e "Área" do Funil à Ativação e ao 5; Ativação vai para CONCLUÍDO **antes** de criar o card no jurídico (depois do create_card o move não acontece). Backup de 27/11/2026 mostra a automação "Ativação → 4. Administrativo (INSS)" já ativa.

### 5.7 Outros
- `INTAKE/triagem_leads.py` (LiderHub, desativado): `fila`, `dossie`, `etiquetar`, `mover`; `SYNC/liderhub_advbox.py cadastrar`.
- `UTILS/meta_acompanhar.py [desde] [ate]`: leitura por conjunto (R$/dia, gasto, conversas, R$/conversa, % 3+, retenção 3 s, frequência).
- `OPERACIONAL/gerar_kit.py --cliente <...> --kit <kit> [--representante] [--sexo F] [--nome] [--endereco] [--pdf]`: kit por benefício no timbrado; Anexo VI oficial sem nada marcado.
- Estratégia (proposta de 02/12): camada 0 vigia; camada 1 agente do Infinitum (acolhe e 1–3 perguntas; todos desligados desde 26/11); camada 2 Claude (qualificação, objeção, proposta, agendamento, ZapSign, card); camada 3 Dra. Kênia e Dra. Mariana; Hermes só bastidor, sem dado de lead (LGPD/sigilo). Medida em 2 semanas: consumo cai pela metade sem perder agendamento.

---

## 6. Pendências e contradições encontradas

| # | Contradição / pendência | Lado A | Lado B |
|---|---|---|---|
| 1 | **Quantas retomadas.** | `vendas/00` e `01` (etapa 5) e `atendimento-leads-tom-acolhedor-e-rapport`: "no máximo duas retomadas, espaçadas" | INDICE/`leads-pelo-infinitum...` (01/12): até 4 templates em 2–3 semanas; 29/11: template 1 ou 2 vezes por semana; CRM permite 1 a 10 follow-ups (`montar_comercial.py`); `vendas/05` item 6.1 ainda pede decisão |
| 2 | **Lista de opções na triagem do SM.** | `campanha-salario-maternidade-2026-11.md` §7 (P1/P3/P4 numeradas) e `campanha-bpc...` §2.6 ("continuam valendo") | INDICE e `atendimento-leads-tom-acolhedor` (02/12): "SM sem lista de opções", pergunta aberta |
| 3 | **Pedido negado desqualifica?** | `PROMPT_SDR_CLOSER...` tabela de objeções: "Já tentei e negaram → ... Se houve, é desqualificação" | O próprio SDR §3 (só negado **na justiça**), campanha SM §7 e skill BPC: negado no INSS **não** desqualifica |
| 4 | **Explicar quem paga ao CLT.** | `PROMPT_SDR...` §3: "nesse caso quem paga é a sua empresa, você pede direto no RH" | `nunca-ensinar-lead-a-pedir-sozinha`: nunca explicar quem paga nem dizer que dispensa advogado; prompt SDR também está preso ao LiderHub (status e etiquetas extintos) e chama a rota de "contribuição única" (campanha usa "contribuição antes do parto") |
| 5 | **Consulta paga x sem custo.** | `vendas/README` e playbook: "Reunião de Diagnóstico sem custo" ficou de fora; consulta R$ 350 | `atendimento-professores.md` (1ª reunião sem custo), INDICE (sem custo para lead de campanha no ar; AA ainda incapaz sem consulta). BPC: indefinido (`campanha-bpc` §7 item 7) |
| 6 | **Valor em reais no anúncio.** | `campanha-salario-maternidade` §2 (16/11): "mais de R$ 6.000" liberado | `vendas/04` §6 ("Nunca: preço... 'recupere R$'"), textos novos de 01/12 "sem valor em reais"; `vendas/05` item 6.9 pede decisão |
| 7 | **Responsável pela tarefa pós-contrato.** | Playbook `01` §4.6 e `atendimento-leads-tom-acolhedor` (SM): "Mariana" | INDICE (26/11): responsável pela matéria (SM e professor = Lara; BPC = Nayanne); `06`/`07` já dizem Lara |
| 8 | **Aditivo de honorários.** | `contrato-honorarios-termo-aditivo` (23/10): 12 × 30% em todos | Mesmo arquivo e `kit-do-cliente`: AA 6 × 100%, BPC 3 parcelas, especial 4 parcelas; `beneficios/aditivo.txt` ainda com **3 parcelas** (regra antiga) e é usado pelo kit `professor`, cuja proposta é 30% + 12 parcelas |
| 9 | **Frequência das redes.** | `responder-comentarios-e-directs-instagram` (23/11): 10 em 10 min das 7h às 22h e de hora em hora à noite | INDICE (02/12): a cada 4 h (vigia `--redes 240`); `estrategia-plantao-dividido` (02/12): a cada 2 h |
| 10 | **Troca da sessão do plantão.** | INDICE `consumo-pesado...`: uma sessão por dia, trocada às 8h–9h | `estrategia-plantao-dividido`: trocada a cada 3 a 4 horas |
| 11 | **Noite.** | INDICE: de hora em hora das 22h às 0h | `vigia_leads.py`: 10 em 10 min até 0h (só para de 0h às 6h) |
| 12 | **Número 0838 com três usos.** | INDICE (09/11): Maria, trabalhista e cível | `responder-comentarios` (directs do @silvaearaujoadv) e INDICE/`06` (05/12): funil de professores |
| 13 | **4482 em mensagem a lead.** | Template `aviso_ligacao` e regra de 29/11 (ligação pelo 4482) | INDICE (05/12): "4482 é só de cliente contratado"; campanhas: "nunca o 4482" |
| 14 | **Senha gov.br depois do contrato.** | `campanha-auxilio-acidente` (20/11): o escritório tira o CNIS com o acesso gov.br da cliente | `vendas/05` §5 ("Senha do Meu INSS depois do contrato → vale a procuração eletrônica"); prompt SDR: "Não peça senha" |
| 15 | **Documentos antes do contrato (AA).** | `campanha-auxilio-acidente` e `nunca-ensinar` (20/11): documentos e orientação só depois do contrato | INDICE (25/11): lead que vem ao escritório → pedir todos os documentos médicos e do acidente |
| 16 | **SM qualificada vai a "consulta agendada".** | `campanha-salario-maternidade` §7 e §10 (métrica = cards em "02 Consulta agendada") | Prática desde 16/11 (prompt SDR, regra de rapport): proposta e contrato direto no chat, sem consulta |
| 17 | **Skill BPC ainda com trechos apontados em 01/12.** | `campanha-bpc` §7.8: remover "vem sendo afastado" pelo TRF5 | `bpc-loas-triagem` (BASE LEGAL) ainda diz que o Decreto 12.534 "vem sendo afastado em juízo"; os itens 20-A, "especialista" e "acima de 65" já foram corrigidos |
| 18 | **Automação de cadastro de cliente.** | `PROMPT_CRM_INFINITUM...` §3.2: "NÃO CRIAR" (duplicaria ficha do espelho) | `automacoes.py`: cria "Cadastrar cliente automaticamente" (desativada) e campo na fase 08 |
| 19 | **Automações nascem desativadas.** | `PROMPT_CRM` (regra 5) | `automacoes_movimentacao.py` cria ativas (autorizado em 02/11); Ativação → INSS ativa no backup de 27/11 |
| 20 | **Estado dos agentes de IA.** | `docs/funil/funil-de-vendas.html`: "Maria IA (SM) está ligada" | `estrategia-plantao-dividido`: todos desligados desde 26/11 |
| 21 | **Busca de documentos: por órgão ou total.** | `proposta-honorarios-aposentadoria` (pendente) | `06`/`07` já usam "R$ 2.500,00 por órgão" |
| 22 | **Templates: dois conjuntos de textos.** | `templates-whatsapp-leads-3823.md` (7 modelos, retomada como Marketing) | Playbook `01` §5.3 (U1–U4 Utilidade, M1 Marketing com SAIR); 3 já aprovados na Meta (29/11) com nomes que não batem com nenhum dos dois |
| 23 | Orçamento | Campanha SM (16/11): "R$ 35/dia, nada de aumento" | 01/12: total R$ 64/dia (SM + AA) + BPC R$ 15/dia — evolução autorizada, mas o arquivo de novembro ficou desatualizado |

Pendências abertas (sem contradição): valores de planejamento e acerto de CNIS; êxito da revisão; aposentadoria no RPPS segue 30% + 12?; abatimento da consulta; consulta sem custo no BPC; campo "Origem do lead" sem opção por vídeo; criação dos templates que faltam; acesso do usuário "automacoes" à WABA; quem liga na retomada; duração da consulta; lista informativa com adesão; porta de entrada de palestras; política de privacidade do site (app da Meta em modo de desenvolvimento); contrato principal ainda cita o aditivo (itens 3.5 e 3.7); modelo de procuração do ADVBOX sem o parágrafo de saúde; 12 pontos do FAPREV (vendas/05 §6); atendimento depois de 23/12/2026.
