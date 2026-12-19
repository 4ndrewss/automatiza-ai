# Design: Corretor de Provas Manuscritas Orientado a Clusters

Gerado por /office-hours em 2026-12-18
Branch: main
Repo: 4ndrewss/automatiza-ai
Status: APPROVED
Mode: Builder

## Problema

Corrigir provas em papel é exaustivo quando o professor precisa comparar respostas manuscritas com um gabarito, principalmente em turmas grandes. Um professor de Infraestrutura de Software precisou cortar duas questões abertas da primeira prova simplesmente porque a turma tinha 70 alunos, e um ex-professor de Algoritmos e Estruturas de Dados insiste em provas em papel sem uma ferramenta confiável de correção. Hoje, a gambiarra envolve alternar entre três abas: uma plataforma gratuita para criar o gabarito das objetivas, Google Lens para decifrar a letra dos alunos e um LLM (como o Gemini) para ajudar na correção.

O `automatiza-ai` transforma essa troca caótica de três ferramentas em um único fluxo simples: enviar a prova original ("Base"), adicionar instruções de correção e slides opcionais ("Prompt e Escopo"), enviar os PDFs escaneados dos alunos ("Provas") e revisar as notas sugeridas pela IA mantendo o professor no controle total.

## O que Torna Isso Legal

- **Superpoder de clusters para turmas de 70 alunos:** Alternar entre a tabela familiar **"Por Aluno"** e a visão **"Por Cluster de Questão"**, onde 70 respostas abertas se agrupam em 3 a 5 grupos de significado (mais uma pilha **"Precisa de Atenção"** para letra ilegível, rasuras ou diagramas confusos). Editar um único grupo corrige dezenas de provas de uma vez.
- **Calibração ao vivo por edições no lápis:** Em vez de exigir um prompt perfeito antes de começar ou treinar um modelo de ML pesado, toda vez que o professor clica no ícone de lápis, altera uma nota e opcionalmente explica o motivo em uma frase, essa correção pode virar uma regra salva para as próximas provas e reavaliações.
- **Correção limitada aos slides:** O envio dos slides da aula define o escopo do conteúdo já ensinado, evitando que a IA cobre conceitos que a turma ainda não viu.
- **Resumo de Equívocos da Turma:** Gera uma página imprimível com os principais modelos mentais errados da turma e recortes manuscritos anônimos para discutir na aula seguinte.

## Restrições

- O MVP aceita PDFs já escaneados (captura direta via câmera/scanner mobile e provas 100% digitais ficam para versões futuras).
- Aplicação web local, de usuário único, sem login, autenticação ou integração com LMS na v1, facilitando rodar no notebook e demonstrar ao vivo.
- Precisa lidar com provas de computação: texto corrido, pseudocódigo, notação Big-O, tabelas de teste de mesa e diagramas desenhados à mão (árvores, grafos, arquitetura).
- Nunca finaliza notas automaticamente sem visibilidade e poder de edição do professor.

## Premissas

1. **Correção cega (sem viés de nome):** Separar a leitura do nome do aluno (usada apenas para agrupar páginas e rotular a tabela final) da chamada do LLM de correção, impedindo qualquer viés acidental pelo nome.
2. **Memória de rubrica em contexto, sem fine-tuning de ML:** "A IA aprende com as edições" significa salvar justificativas do professor como regras e exemplos few-shot aplicados em tempo real (com botão para reavaliar provas ainda não revisadas), evitando infraestrutura de treinamento no MVP.
3. **Prova visual ao lado de cada nota:** Sempre exibir o recorte original da resposta manuscrita ao lado da transcrição e do raciocínio da IA, permitindo checar rapidamente rasuras, cursiva e diagramas (com opção de abrir a página inteira se a resposta vazar para a margem).
4. **Correção híbrida:** Questões fechadas (múltipla escolha / V ou F) são corrigidas de forma determinística a partir do gabarito da Base; casos ambíguos (duas alternativas marcadas ou rasura na bolha) vão para **"Precisa de Atenção"**. O LLM de visão fica focado em texto aberto, pseudocódigo e diagramas.
5. **Escopo enxuto de MVP:** Um único app web local (Base -> Prompt/Slides -> Provas -> Tabela/Clusters + Resumo de Equívocos + exportação CSV). Sem autenticação, listas de turma, LMS ou scanner embutido por enquanto.

## Abordagens Consideradas

### Abordagem A: Estúdio Local Enxuto (descartada)
FastAPI + SQLite + PyMuPDF + LLM de visão + Vite/React seguindo exatamente o fluxo Base -> Prompt/Slides -> Provas -> Tabela de Revisão (`S`, humano ~3-4 dias / CC ~2-3h). Descartada como destino final porque ainda exige expandir e revisar 70 linhas uma por uma nas questões abertas. Sua base técnica é reaproveitada na Abordagem C.

### Abordagem B: Plataforma Completa com Filas (descartada)
Next.js + FastAPI + Postgres + Redis/Celery + S3/MinIO + indexação RAG de slides (`L`, humano ~3-4 semanas / CC ~1-2 dias). Descartada por enquanto porque a infraestrutura pesada (Docker, bancos e filas) atrasa demais a primeira demonstração real com professores antes de validar o fluxo.

### Abordagem C: Corretor Interativo Orientado a Clusters (escolhida)
A mesma pilha leve de FastAPI + SQLite + PyMuPDF + Vite/React da Abordagem A, adicionando uma etapa de agrupamento semântico por questão, alternância **"Por Aluno" / "Por Cluster de Questão"**, edição em lote no lápis com regras de calibração e um **Resumo de Equívocos** em 1 página (`M`, humano ~1 semana / CC ~4-6h).

## Abordagem Recomendada

**Abordagem C: Corretor Interativo Orientado a Clusters.**

Wireframe: `docs/designs/sketch.html` (wireframe HTML autocontido com 4 telas; `gstack-render` indisponível no sandbox do Windows, abra direto no navegador).

### Arquitetura e Fluxo de Dados

1. **Ingestão da Base:** Envio do PDF da prova original (e gabarito opcional). O `PyMuPDF` renderiza as páginas em PNG; o LLM de visão extrai as questões em JSON estruturado (`question_id`, `type: mcq|open|diagram`, `max_points`, `rubric_hint`, `expected_answer`). Se a Base não tiver gabarito preenchido, a IA gera rascunhos de critério/resposta e o professor confirma ou edita antes de corrigir.
2. **Prompt e Escopo:** Armazena as instruções do professor e o PDF opcional de slides. Para evitar estourar o contexto com decks grandes (ex.: 150 slides), o backend extrai o texto por página e seleciona apenas os trechos de slides mais relevantes por questão (busca simples por palavras-chave/TF-IDF local em SQLite, sem infraestrutura RAG).
3. **Separação das Provas e Extração Cega:** O PDF em lote é renderizado página a página.
   - **Passo 1 (identificação):** Lê o cabeçalho do aluno (`student_name`, `student_name_confidence`, `page_range`) e salva no SQLite ligado a um `submission_id` anônimo. Nomes ilegíveis ficam marcados para revisão manual.
   - **Passo 2 (recorte e transcrição cega):** Localiza a região (bounding box) de cada resposta, salva o recorte PNG em disco e guarda `source_page` (para o botão "Ver página inteira" quando houver setas ou texto na margem). O `student_name` nunca entra nesse passo.
4. **Correção Híbrida:**
   - **Fechadas (`mcq`/`true_false`):** Extração da marcação + correção determinística contra o gabarito da Base. Marcações duplas, rasuradas ou com baixa confiança vão para `needs_eyes`.
   - **Abertas e diagramas:** LLM de visão avalia a imagem recortada do `submission_id` + rubrica da Base + Prompt + trechos relevantes dos slides + regras ativas de `calibration_rules`, retornando `transcription`, `suggested_score`, `confidence` e `reasoning`. Respostas com baixa confiança recebem `needs_eyes = true`.
5. **Etapa de Clustering:** Para cada questão aberta ou de diagrama, agrupa respostas anônimas em 3 a 5 clusters semânticos (`label`, `suggested_score`, `summary`, `member_submission_ids`). Casos `needs_eyes` e respostas muito fora do padrão vão para o bloco **"Precisa de Atenção"** para revisão individual.
6. **Interface de Revisão (Vite + React + Tailwind):**
   - **Aba Por Aluno:** Tabela com `Nome`, `Total`, `Detalhamento`, `Status`, seta de expansão (`v`) e ícone de lápis. A linha expandida mostra o recorte original (com link "Ver página inteira") ao lado da transcrição, nota, selo de confiança, raciocínio da IA e dois caminhos explícitos de edição: **"Salvar só este aluno"** (marca `manually_locked`, sem afetar o resto da turma) e **"Salvar e lembrar regra"** (também grava em `calibration_rules` para evitar que uma exceção isolada contamine outras 69 provas).
   - **Aba Por Cluster de Questão:** Cartões por grupo com recortes anônimos de amostra e botão de edição em lote (**"editar todos os N"**), atualizando apenas respostas com `manually_locked = false` e salvando a regra opcionalmente.
   - **Aba Resumo de Equívocos:** Visão imprimível de 1 página destacando os principais erros conceituais da turma com recortes manuscritos anônimos (sem expor nomes).
   - **Ações globais:** **"Reavaliar não revisadas"** aplica novas regras de calibração às provas ainda não travadas; **"Exportar CSV"** baixa a planilha final.

### Esquema Mínimo no SQLite

- `exams` (id, title, base_pdf_path, page_count_per_student, prompt_text, slides_path, created_at)
- `questions` (id, exam_id, number, type, max_points, prompt_text, expected_answer, rubric_json)
- `submissions` (id, exam_id, student_name, student_name_confidence, pdf_pages_json, status)
- `answers` (id, submission_id, question_id, source_page, crop_image_path, transcription, score, ai_score, confidence, reasoning, needs_eyes, manually_locked, cluster_id)
- `clusters` (id, question_id, label, suggested_score, summary)
- `calibration_rules` (id, question_id, original_ai_score, professor_score, reason_text, example_excerpt, created_at)

*Nota:* `cluster_id` é anulável (para questões fechadas e itens em `needs_eyes`). `manually_locked` protege edições manuais contra sobrescrita em edições de cluster ou reavaliações.

## Revisão do Design (Achados Incorporados)

Durante a revisão deste rascunho antes da aprovação, seis ajustes foram aplicados diretamente ao documento e ao wireframe:
1. **Separação entre exceção individual e regra global:** Evita que um ponto extra pontual dado a um aluno vire regra para as outras 69 provas (dois botões claros: "Salvar só este aluno" vs "Salvar e lembrar regra").
2. **Ambiguidade em múltipla escolha:** Duas alternativas marcadas ou rasura na bolha agora disparam `needs_eyes` em vez de chute determinístico silencioso.
3. **Base sem gabarito pronto:** Fluxo explícito de confirmação/edição dos critérios rascunhados pela IA antes de iniciar a correção.
4. **Decks grandes de slides:** Substituído o envio bruto do PDF inteiro por seleção local de trechos relevantes por questão (palavras-chave/TF-IDF em SQLite).
5. **Campos extras no esquema:** Adicionados `student_name_confidence`, `source_page` (para "Ver página inteira"), `page_count_per_student` e `cluster_id` anulável.
6. **Consistência do wireframe:** Contagem de questões alinhada entre Telas 1 e 3 (`4 objetivas | 1 aberta | 1 diagrama = 6 questões`) e adicionada a Tela 4 (Resumo de Equívocos).

## Perguntas em Aberto

- Qual provedor de LLM de visão será o padrão na v1? (A API do Gemini é a escolha natural por já fazer parte do seu fluxo atual, atrás de uma interface fina para permitir plugar Ollama/Qwen-VL local ou outros modelos depois.)
- Em PDFs grandes com 70 alunos, como lidar quando o aluno esquece de escrever o nome nas páginas seguintes? (Premissa v1: agrupar páginas consecutivas usando `page_count_per_student` da Base, com reatribuição manual em caso de exceção.)
- Qual é a margem de erro dos recortes (bounding box) em provas reais com texto na margem ou setas ligando blocos? Validar primeiro em 5 a 10 páginas reais.

## Critérios de Sucesso

- Enviar um PDF Base, slides opcionais e um PDF escaneado com vários alunos (começando por 5 respostas manuscritas de computação) e obter as visões **Por Aluno**, **Por Cluster** e **Resumo de Equívocos** funcionando de ponta a ponta.
- Zero nomes de alunos presentes no payload enviado ao LLM de correção (validado por teste unitário no montador de prompt).
- Salvar uma edição com motivo grava uma linha em `calibration_rules` e altera de forma verificável a próxima reavaliação das provas não revisadas; salvar só um aluno marca `manually_locked` e não cria regra global.
- Exportação de um CSV limpo pronto para abrir em planilha.

## Plano de Distribuição

Ferramenta local executada a partir do código-fonte (backend `uvicorn` + frontend `vite`, script único de setup e `.env.example` para a chave do LLM de visão). Deploy em nuvem e instaladores ficam adiados até depois dos testes com provas reais das disciplinas de Algoritmos e Infraestrutura de Software.

## Próximos Passos

1. **Estruturar a base enxuta:** Criar backend FastAPI + SQLite + `PyMuPDF` e frontend Vite + React + Tailwind com `.env.example` e um adaptador simples de VLM (Gemini como padrão).
2. **Construir a fatia vertical (Base + Provas):** Upload da Base -> extração e confirmação de questões -> upload de 5 páginas escaneadas -> extração separada de nomes -> recorte + `source_page` -> correção híbrida cega -> tabela **"Por Aluno"** com recorte, expansão e dois botões de edição.
3. **Adicionar memória de calibração:** Persistir regras em `calibration_rules`, injetá-las no prompt de correção e implementar **"Reavaliar não revisadas"** respeitando `manually_locked`.
4. **Adicionar clusters e resumo:** Implementar agrupamento semântico por questão, pilha **"Precisa de Atenção"**, edição em lote na aba **"Por Cluster de Questão"**, aba **"Resumo de Equívocos"** e exportação CSV.
5. **Teste com prova real:** Rodar de 5 a 10 respostas manuscritas reais (com pseudocódigo e um diagrama), comparar as notas sugeridas contra uma correção manual do professor, ajustar margem de recorte e limiar de `needs_eyes`, e fazer a demo para um dos professores.

## O que Notei Sobre Como Você Pensa

- Você ancorou o problema em pessoas reais e dor concreta, não em edtech genérica: seu professor de Infraestrutura de Software *"teve que cortar duas questões abertas da nossa primeira prova simplesmente porque a turma era muito grande (70 alunos)"* e seu ex-professor de Algoritmos *"insiste em aplicar provas em papel"*.
- Você descreveu o fluxo atual improvisado com clareza cirúrgica: *"uma plataforma online gratuita para criar o gabarito das questões fechadas, Google Lens para decifrar a letra dos alunos e um LLM (provavelmente Gemini) para auxiliar na correção"*.
- Você pensou no limite do conteúdo antes de mexer em prompt, propondo *"enviar slides das aulas para definir o escopo do conteúdo ensinado, garantindo que a IA não corrija com base no que ainda não foi dado"*.
- Você priorizou confiança e controle humano acima de automação cega: *"a simplicidade e organização da ferramenta, somadas ao fato de o professor manter controle total e poder corrigir a IA a qualquer momento para ajudá-la a melhorar"*.
