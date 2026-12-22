<!--
SUYANA: Esperança
INTI: Sol
-->

<!-- Revista: https://www.sciencedirect.com/journal/ecological-economics -->

# Tese de Doutorado

> Programa de Pós-Graduação em Economia — FEARP/USP
>
> **Doutorando:** Fernando Souza de Vieira
>
> **Orientador:** Prof. Dr. Alexandre Chibebe Nicolella
>
> **Período:** 2025–2028
>
> **Repositórios Complementares**:
>
> * [Zotero (Referências Bibliográficas)](https://www.zotero.org/groups/5553057/tese_fernando_usp/library)
> * [Google Drive (Dados)](https://drive.google.com/file/d/14oCsC7kDxiJ8ngkx2Pg-qjpFlwsCw9Cu/view?usp=sharing)

## Apresentação

Este repositório reúne os textos, dados, códigos e demais materiais de trabalho da tese de doutorado em Economia na FEARP/USP.

Na etapa INTI, dois artigos empíricos constituem a base da qualificação. O **Artigo 1** investiga como a conversão de vegetação nativa para lavouras e pastagens se associa aos preços agropecuários, à aptidão da terra e à fiscalização ambiental (H1). O **Artigo 2** examina a relação entre vegetação previamente existente, choques climáticos e produtividade agrícola (H2).

O **Artigo 3 será definido em etapa posterior**, a partir dos mecanismos e questões que emergirem dessas investigações.

## Eixo geral da pesquisa

A tese investiga a interdependência entre economia e meio ambiente. Sua ideia central é que o estado ambiental não constitui apenas uma consequência da atividade econômica: ele também pode modificar as condições produtivas, os retornos econômicos e, por essa via, decisões posteriores dos agentes.

O mecanismo geral pode ser sintetizado em duas direções complementares:

1. retornos econômicos e instituições influenciam as decisões de conversão ou conservação da vegetação e, portanto, a evolução do estoque ambiental; e
2. o estoque de vegetação pode alterar as condições biofísicas da produção e a resposta da produtividade agrícola a choques climáticos, afetando os resultados econômicos que fundamentam decisões subsequentes.

Essa relação envolve três dimensões transversais: a **endogeneidade ambiental**, pois economia e meio ambiente se afetam mutuamente; a **governança territorial**, uma vez que regras, fiscalização e incentivos operam sobre agentes e territórios heterogêneos; e a **intertemporalidade**, porque decisões presentes de uso da terra modificam condições ambientais relevantes para a produção futura.

## Estrutura prevista da tese

### Artigo 1 — Incentivos de mercado, fiscalização e conversão do uso da terra entre biomas: evidências de Mato Grosso, Brasil (2001–2024)

[Artigo em PDF](2_INTI/chapters/chap1/text/main.pdf) · [Projeto LaTeX](2_INTI/chapters/chap1/text/main.tex) · [Fluxograma em PDF](2_INTI/chapters/chap1/text/figuras/fluxograma_capitulo_1.pdf) · [Fluxograma editável no draw.io](2_INTI/chapters/chap1/text/figuras/fluxograma_capitulo_1.drawio)

A expansão das lavouras pode ocorrer sobre pastagens já formadas ou pela abertura de novas áreas. Para medir a conversão direta de vegetação nativa, o artigo distingue a lavoura da pastagem como primeiro uso observado após a abertura. Diante de uma mesma alta de preços, a conversão aumenta mais nos municípios de maior aptidão produtiva? Em que medida a fiscalização ambiental atenua essa diferença?

#### Hipóteses

Pela hipótese geral **H1**, a alta no preço de cada produto estimula a conversão de vegetação nativa para o uso correspondente. A magnitude dessa resposta depende de dois mecanismos.

- **H1a — Mercado e aptidão local.** Uma mesma alta de preço eleva mais a receita potencial por hectare onde a terra é mais apta ao cultivo. Espera-se, portanto, maior resposta da conversão nesses municípios.
- **H1b — Fiscalização ambiental.** Ao elevar o custo esperado da abertura irregular, a fiscalização atenua o diferencial de resposta aos preços entre municípios de maior e menor aptidão.

#### Dados e estratégia econométrica

O painel reúne **134 municípios e 2.767 pares município–ano** na Amazônia, no Cerrado e no Pantanal. Para cada destino, a taxa anual de conversão bruta corresponde à parcela da vegetação nativa do ano anterior que passou diretamente a lavoura ou pastagem, segundo o MapBiomas (Coleção 10.1).

O teste de H1a explora a interação entre o logaritmo do preço internacional real da soja ou do milho no ano anterior (Banco Mundial) e a aptidão municipal para o respectivo grão. A aptidão corresponde ao rendimento potencial padronizado em sequeiro sob alto nível de insumos (GAEZ v4). Os modelos incluem efeitos fixos de município e de bioma por ano, tendência por aptidão e anomalia de precipitação.

O teste de H1b acrescenta a interação tripla entre log-preço, aptidão e fiscalização registrada pelo IBAMA no ano anterior. Os autos de infração da categoria Flora delimitam uma amostra de **123 municípios e 1.125 pares município–ano**. O número de novos embargos e a área declarada nos termos permitem comparar esse recorte com o painel amplo.

#### Principais resultados

Para uma **alta de 10% no preço real do ano anterior**, comparam-se dois municípios do mesmo bioma predominante separados por um desvio-padrão de rendimento potencial do grão. A tabela apresenta a abertura adicional estimada no município mais apto por **10 mil hectares de vegetação nativa no início da transição**. Estima-se uma regressão para cada combinação de grão e destino.

| Grão (2001–2024) | Diferença de aptidão | Abertura para lavouras | Formação de pastagens |
| --- | ---: | ---: | ---: |
| Soja | 379,58 kg/ha | +0,81 ha | +3,06 ha |
| Milho | 778,52 kg/ha | +0,49 ha | +4,38 ha |

**H1a recebe respaldo parcial na agricultura.** Os intervalos de confiança de 95% para os diferenciais agrícolas incluem zero quando os erros são agrupados por município e ano. Em 2006–2024, esses diferenciais estaduais se aproximam de zero. Entre 2006 e 2011, nos primeiros anos da Moratória da Soja, as estimativas agrícolas para ambos os grãos são negativas na Amazônia e positivas no Cerrado. Essa comparação não isola o efeito do acordo.

**Na formação de pastagens, a associação com os preços dos grãos persiste em 2006–2024.** Essa exposição cruzada indica que o primeiro uso da terra aberta pode responder a incentivos de outra atividade. O teste de H1a para o preço da carne bovina exigiria uma medida comparável de aptidão pecuária.

**A evidência para H1b é inconclusiva.** Após o ajuste de Holm, nenhum dos 20 testes da interação tripla com agrupamento municipal indica atenuação estatisticamente significativa. Na aptidão média, mais autos de Flora associam-se a uma resposta menor da formação de pastagens aos preços dos grãos. Essa comparação complementar mantém a aptidão fixa. Os registros administrativos não permitem separar a dissuasão do direcionamento das ações a áreas sob maior pressão de abertura.

### Artigo 2 — H2: vegetação, clima e produtividade

O artigo investiga se o estoque prévio de vegetação modifica a resposta da produtividade agrícola aos choques climáticos em Mato Grosso. Seu projeto LaTeX está em `2_INTI/chapters/chap2/main.tex`.

**H2:** a resposta da produtividade agrícola aos choques climáticos varia, em magnitude economicamente relevante, conforme o estoque de vegetação previamente existente no território.

- **H2-a:** a magnitude dessa modificação é heterogênea entre biomas.

Não se impõe previamente que a vegetação atenue os efeitos dos choques. A estratégia prevê interações entre clima e vegetação anterior, efeitos fixos e análises de heterogeneidade e robustez. A anterioridade da vegetação não resolve, por si só, sua endogeneidade.

Os artigos examinam elos complementares da relação entre economia e meio ambiente. Sua separação permite explicitar os problemas de mensuração e identificação de cada mecanismo; não equivale à estimação conjunta de todo o circuito de retroalimentação.

### Artigo 3 — a definir

O terceiro artigo, cuja realização e escopo ainda estão em aberto, é pensado como uma investigação teórica de natureza dedutiva, voltada à formulação de proposições econômicas e ao exame de suas implicações a partir de pressupostos explícitos. Sua execução está condicionada ao que artigos 1 e 2 demonstrarão, bem como a articulação teórica e empírica entre eles.

## Organização do repositório

| Diretório                 | Conteúdo                                                                           |
| -------------------------- | ----------------------------------------------------------------------------------- |
| `1_SUYANA/`              | Materiais históricos da etapa de elaboração do projeto de pesquisa               |
| `2_INTI/`                | Materiais da fase atual de pesquisa e da qualificação                             |
| `2_INTI/chapters/chap1/text/` | Artigo 1, bibliografia, tabelas, figuras e fluxograma |
| `2_INTI/chapters/chap1/stats/` | Preparação dos dados, análise descritiva e modelos econométricos do Artigo 1 |
| `2_INTI/chapters/chap2/` | Artigo relativo a H2 e bibliografia própria                                        |


Cada artigo tem um projeto LaTeX independente, com configuração ABNT. Para compilar, execute o comando na pasta que contém o respectivo `main.tex`, em `2_INTI/chapters/chap1/text/` para o Artigo 1 ou em `2_INTI/chapters/chap2/` para o Artigo 2.

```powershell
latexmk -pdf -synctex=1 -interaction=nonstopmode -halt-on-error main.tex
```

O histórico de evolução dos arquivos versionados pode ser consultado diretamente nos registros de commits do repositório.

## Transparência e Política de Uso de Inteligência Artificial

Em conformidade com as melhores práticas acadêmicas e com o arcabouço regulatório brasileiro vigente para a educação superior e a pesquisa científica — em especial as **Diretrizes para a Utilização da Inteligência Artificial na Educação Brasileira** do Ministério da Educação e do Conselho Nacional de Educação (**Parecer CNE/CP nº 15/2026** e **Resolução CNE/CP nº 1, de 11 de novembro de 2026**) e as normas de integridade científica do CNPq (**Portaria CNPq nº 2.664/2026** e **Portaria CNPq nº 3.004/2026**) —, bem como com orientações universitárias de boas práticas científicas e diretrizes editoriais internacionais, adota-se neste repositório uma política estrita de uso auxiliar, supervisionado e transparente de ferramentas computacionais e de inteligência artificial (IA).

Sob esses princípios, aplicam-se integralmente a este trabalho as seguintes salvaguardas:

- **Autoria intelectual exclusiva:** a concepção científica da pesquisa, a formulação do problema e das hipóteses, o desenho empírico e econométrico, a escolha das fontes, a interpretação econômica dos resultados e a redação substantiva dos argumentos são de autoria exclusiva do pesquisador, sob orientação acadêmica. Sistemas de IA não constituem autores nem coautores do trabalho.
- **Suporte estritamente auxiliar e validação humana integral:** ferramentas de IA foram utilizadas exclusivamente como apoio técnico e linguístico ao pesquisador, abrangendo organização e depuração de código, formatação e verificação em LaTeX, revisão gramatical e de clareza textual e checagens técnicas de consistência interna entre texto, tabelas e referências. Todo conteúdo passou por leitura crítica, conferência independente e aprovação final do autor.
- **Integridade dos dados, referências e reprodutibilidade:** é vedado o emprego de IA para gerar, simular ou alterar dados brutos, resultados estatísticos e estimativas econométricas, introduzir referências bibliográficas não verificadas ou substituir o julgamento científico humano. As bases de dados, rotinas computacionais, saídas econométricas e fontes bibliográficas permanecem documentadas e auditáveis neste repositório e nos acervos complementares indicados acima.
- **Responsabilidade e proteção de dados:** o autor responde integralmente pela exatidão, originalidade e conformidade ética e jurídica do conteúdo apresentado, inclusive quanto à proteção e privacidade de dados nos termos da Lei Geral de Proteção de Dados (LGPD).

<!-- ***
SUYANA : Esperança
INTI   : Sol
KILLA  : Lua
-->
