1. IDENTIFICAÇÃO	
Produto	Produto bruto final do projeto EEPI — Empreendimentos Econômicos com Participação Indígena (PIBIC/UFV 2026–2027; supervisão: Prof. Dr. Leonardo Barros Soares).
Objetivo	Identificar, nos municípios das TIs da amostra TintecoV1, CNPJs com evidência de identidade ou participação indígena e classificá-los por atividade econômica (CNAE).
Fontes	Dados Abertos CNPJ da Receita Federal (base de abril/2026); API Minha Receita (dados cadastrais atualizados); TintecoV1, aba 250RAWDATA (250 TIs; 266 municípios distintos em 22 UFs). Coleta e pontuação: notebooks Colab EEPI_CNPJ_Analise (v1) e EEPI_CNPJ_Analise_v3.
Unidade de análise	Cada uma das 250 linhas da TintecoV1 conta como uma TI independente (processo demarcatório). Três terras têm dois processos: Boa Vista Sertão do Promirim, Inhacorá e Parati-Mirim.
Base EEPI	Subconjunto analisado: níveis Muito Alto, Alto e Médio (estratos confirmado e provável), apenas empresas não baixadas e de dimensão econômica. Na aba Todos, é identificada pela coluna bloco_eepi preenchida.
2. NÚMEROS-CHAVE (calculados na aba Resumo)	Descrição
Universo (aba Todos)	Todos os níveis, situações cadastrais e dimensões
Base EEPI	Muito Alto + Alto + Médio confirmado/provável.
Econômico	CNAE principal e/ou secundário com indicativo de atividade econômica.
Não econômico	Sem indicativo econômico no CNAE (inclui as Associações).
Associações	Subconjunto do Não econômico (associacao = Sim).
Fora do critério econômico	Não atenderam ao critério de CNAE do bloco Econômico.
CNPJs com alerta de município grande	São Paulo/SP e Porto Alegre/RS; apenas sinalização.
Excluídos por município homônimo	Registros fora dos municípios da Tinteco, preservados em aba própria.
TIs com ao menos 1 CNPJ	Das 250 linhas da Tinteco.
TIs sem CNPJ	Cacau do Tarauaca, Carretão II, Guaimbé, Juininha, Petim/Arasaty, Rancho Jacaré, Segu, Wedezé e Zo´é.
3. ABAS	Conteúdo
LEIA-ME / Resumo	Este guia e os totais da base, calculados por fórmula, com verificações (OK/ERRO).
Muito Alto	Escore 8 ou mais. Todos com natureza jurídica 3239 (Comunidade Indígena).
Alto	Escore 5–7. Inclui os CNPJs da base Pedro (base secundária criada pelo Pedro para fazer uma dupla filtragem; origem = base Pedro), com email e natureza_descricao vazios e, em quase todos, também mei e simples.
Medio Confirmado	Estrato confirmado do nível Médio (escore 3–4), mantido na base EEPI.
Medio Provavel	Estrato provável do nível Médio (escore 3–4), mantido na base EEPI.
Medio conf+provavel	União dos dois estratos acima.
Medio incerto	Estrato do Médio fora da base EEPI (baixa confiança na auditoria). Alto ruído; uso exploratório.
Dimensao politica	Candidaturas e partidos (natureza jurídica 4090). Não são empreendimentos; fora da base EEPI.
Dimensao religiosa	Igrejas, tendas e centros com termo indígena. Maioria de falsos positivos; fora da base EEPI.
Auditoria Alto 50 / Auditoria Medio 50	Amostras revisadas manualmente (50 casos cada) para medir a precisão do filtro.
Todos	Universo completo, com as colunas bloco_eepi, associacao e criterio_classificacao.
Resumo por TI	Uma linha por linha da TintecoV1 (250), com os CNPJs da base por bloco.
Baixadas (preservadas)	Empresas com cadastro baixado, mantidas para análise histórica; não integram a base EEPI.
EEPI_Economico	Base EEPI — bloco Econômico, com todas as colunas.
EEPI_Nao_Economico	Base EEPI — bloco Não econômico, com todas as colunas.
EEPI_Associacoes	Base EEPI — Associações (subconjunto do Não econômico).
Fora_criterio_economico	CNPJs que não atenderam ao critério de CNAE do bloco Econômico (ver seção 4).
Excluidos_municipio_homonimo	CNPJs sediados em municípios que não pertencem à Tinteco (ver seção 6).
4. BLOCOS DA BASE EEPI	
Econômico	CNAE principal e/ou secundário com indicativo de atividade econômica (criterio_classificacao = CNAE (principal ou secundário)).
Não econômico	CNAE principal e secundários sem indicativo econômico. Inclui CNPJs inicialmente alocados no nível econômico e reclassificados como não econômicos por verificação manual.
Associações	Subconjunto do Não econômico (associacao = Sim): organizações da sociedade civil indígena, com CNAE 94xx sem indicativo econômico.
Fora do critério econômico	CNPJs do grupo Revisar que não atenderam ao critério de CNAE: 186 com CNAE genérico 94xx e indicativo de atividade econômica apenas na razão social; 22 com motivo_revisao = classificacao_antiga_economica. Não integram os blocos Econômico, Não econômico e Associações.
5. NÍVEIS DE RELEVÂNCIA E AUDITORIA	
Escore	Soma de pontos de evidência de identidade indígena: natureza jurídica 3239 = +5; na razão social, termo inequívoco (INDIGENA, FUNAI etc.) = +5 ou, na ausência dele, etnônimo como palavra inteira = +3; natureza jurídica coletiva = +1. O CNAE não entra no escore; ele define os blocos. Só entram CNPJs com escore 3 ou mais. O escore é calculado sobre a razão social ou, nos estabelecimentos que entram pelo nome fantasia, sobre o nome fantasia. A busca usa 26 termos inequívocos e 139 etnônimos e termos de contexto.
Níveis	Muito Alto (escore 8 ou mais), Alto (5–7) e Médio (3–4). O Médio se divide em estratos (coluna status_medio): confirmado (ao menos um sócio com etnônimo indígena no nome), provável (sem sócio identificado, mas com CNAE típico de TI e natureza jurídica coletiva) e incerto (os demais). O incerto (16,7% de acertos na auditoria) não integra a base EEPI.
Auditoria — Alto	50 CNPJs (amostra aleatória simples, sem empresas baixadas) revisados manualmente: 45 corretos (90,0%) e 5 falsos positivos. IC 95% de Wilson: 78,6%–95,7%.
Auditoria — Médio	50 CNPJs (30 do estrato incerto e 20 do confirmado; o provável não foi amostrado): 16 corretos (32,0%), 24 falsos positivos e 10 incertos. IC 95%: 20,8%–45,8%. O resultado geral depende dessa composição; por estrato: confirmado, 11 de 20 corretos (55,0%); incerto, 5 de 30 (16,7%).
Alcance das auditorias	Medem a precisão do filtro de identidade pelo nome, e não a classificação econômica. Foram feitas antes da remoção dos municípios homônimos; 3 dos 100 casos auditados estavam entre os removidos.
6. REGRAS APLICADAS NA VERSÃO FINAL	
Exclusão por município homônimo	O cruzamento usa o nome do município, sem a UF. CNPJs sediados em municípios que não pertencem à Tinteco — homônimos de outro estado, como Campo Grande/MS no lugar de Campo Grande/AL (TI Tingui Botó) — foram removidos de todas as abas e preservados em Excluidos_municipio_homonimo (213 registros; 55 pertenciam à base EEPI: 2.705 → 2.650). A coluna tis_associadas desses registros não é válida.
Alerta de município grande	A coluna alerta_municipio traz “município grande — presença física na TI não verificada” nos CNPJs sediados em São Paulo/SP e Porto Alegre/RS: cidades grandes demais para verificar se o estabelecimento tem relação com a incidência da TI. A regra original (por nome do município) listava São Paulo, Porto Alegre, Campo Grande, Manaus, Belém e Fortaleza; na base o alerta ocorre apenas em São Paulo e Porto Alegre. É só sinalização: o CNPJ permanece na base. 
Busca corrigida	Ao corrigir o código de município (um código por nome, sem a UF), a busca de estabelecimentos foi refeita por par (município, UF). Ela recuperou CNPJs em Boa Vista/RR, Bom Jardim/MA, Humaitá/AM, Araguanã/MA, São Gonçalo do Amarante/CE, Bonfim/RR, Alto Alegre/RR, Mundo Novo/MS, São Sebastião/AL e Inajá/PE: 265 CNPJs novos no universo, dos quais 34 integram a base EEPI (origem = base principal (busca corrigida)); os demais são baixados (133), Médio incerto (98) ou candidaturas políticas (16). Esses CNPJs não passaram pela consulta à API nem por Simples/MEI: mei, simples e os campos da API ficam vazios, e a coluna socios traz apenas os sócios com etnônimo indígena. Foram classificados pela regra de CNAE; 9 firmas com sobrenome de povo e nenhum outro indício indígena foram alocadas em Não econômico por revisão manual. A busca corrigida reencontrou 100 dos 163 CNPJs da base Pedro.
Base Pedro (coluna origem)	Segunda busca independente, feita como dupla checagem e com metodologia própria. Seus CNPJs estão marcados com origem = base Pedro; os demais, com origem = base principal. Como não passaram pelo enriquecimento completo do pipeline principal, não têm os campos email e natureza_descricao e, em 162 dos 163, também mei e simples (o alerta de município grande foi preenchido na v2 pela mesma regra por município). Na base EEPI são 163 CNPJs (6,2%), todos do nível Alto. Os 165 CNPJs da base Pedro que constavam na aba Alto, mas não na Todos, foram incorporados à Todos.
Resumo por TI	Refeito: uma linha por linha da Tinteco (250). Cada CNPJ da base é contado em todas as TIs associadas ao seu município (tis_associadas); por isso a soma das linhas supera o número de CNPJs. A versão 1 não pôde ser reproduzida.
7. PRINCIPAIS COLUNAS	
score / relevancia	Escore (1–10) e nível derivado: Muito Alto, Alto ou Médio.
status_medio	Estrato do Médio: confirmado, provavel, incerto (ou descarte_provavel, na dimensão religiosa). Vazio nos demais níveis.
dimensao	economico, politico ou religioso.
situacao_label	Situação cadastral: Ativa, Baixada, Inapta, Suspensa ou Nula.
natureza_juridica / natureza_descricao	Código e descrição da natureza jurídica na Receita Federal (3239 = Comunidade Indígena; 3999 = Associação Privada).
cnae_principal / cnae_descricao	CNAE da atividade principal (7 dígitos, sem zero à esquerda em alguns campos) e sua descrição.
cnaes_secundarios_estruturados	CNAEs secundários por extenso, separados por ponto e vírgula.
uf / nome_municipio	UF e município do estabelecimento (nome conforme a tabela de municípios da Receita Federal).
tis_associadas	TIs da Tinteco que incidem no município do estabelecimento, separadas por ponto e vírgula.
alerta_municipio	Alerta de município grande (ver seção 6). Vazio quando não se aplica.
origem	base principal (pipeline do notebook EEPI_CNPJ_Analise_v3), base principal (busca corrigida) ou base Pedro (ver seção 6).
bloco_eepi / associacao / criterio_classificacao	Colunas da v2: bloco da base EEPI; Sim para Associações; critério usado na classificação.
justificativa	Justificativa textual da classificação (abas de blocos).
motivo_revisao / confianca	Presentes em Fora_criterio_economico: motivo original da revisão e nível de confiança registrado.
8. LIMITAÇÕES	
Vínculo por município	O CNPJ é associado às TIs pelo município do estabelecimento, e não pela localização dentro da TI. Um CNPJ pode estar em qualquer ponto do município.
Identificação pelo nome	O filtro capta apenas CNPJs com identificação indígena explícita na razão social ou na natureza jurídica. Nomes neutros e empreendimentos em nome de pessoa física (como MEIs) não são captados.
CNAE 94xx	Genérico: não distingue atividade econômica de associativismo puro. A ausência de indicativo econômico no CNPJ não significa ausência de atividade econômica real.
CPF dos sócios	Anonimizado pela Receita Federal, o que impede cruzamentos com cadastros de pessoas indígenas.
