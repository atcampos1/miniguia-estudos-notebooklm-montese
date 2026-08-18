# 🎖️ Caderno Temático NotebookLM: A Batalha de Montese (Abril de 1945)

> **Projeto prático desenvolvido para o Desafio de Projeto da DIO (Digital Innovation One).**
> **Tema:** Análise Historiográfica e Militar da Batalha de Montese na Segunda Guerra Mundial usando Inteligência Artificial e Curadoria de Fontes Oficiais.

---

## 📌 1. Contexto e Objetivos

### Contexto Histórico
A **Batalha de Montese**, travada entre 14 e 17 de abril de 1945 na Itália, foi o combate mais sangrento e decisivo enfrentado pela Força Expedicionária Brasileira (FEB) na Segunda Guerra Mundial. Inserida na **Ofensiva da Primavera (Operação Grapeshot)** do 15º Grupo de Exércitos Aliados, a tomada de Montese tinha como objetivo estratégico romper as posições da Linha Gengis Khan, fixar as tropas alemãs da 114ª *Jäger-Division* e proteger o flanco do IV Corpo de Exército dos Estados Unidos na progressão rumo ao Vale do Pó.

### Objetivos do Caderno no NotebookLM
* **Curadoria Histórica Rígida:** Centralizar e analisar fontes primárias e oficiais do Exército Brasileiro (AHEX/BIBLIEx) e do Exército dos EUA (CMH).
* **Mitigação de Alucinações de IA:** Documentar o processo de engenharia de prompts para correção de inconsistências históricas (identificação precisa de oficiais, unidades e locais exatos de combate).
* **Miniguia de Estudo:** Disponibilizar resumo executivo militar, glossário tático e um conjunto de prompts reutilizáveis para apoiar revisões sobre o tema.

---

## 📚 2. Curadoria de Fontes Oficiais (9 Fontes)

O caderno temático no **NotebookLM** foi alimentado com 9 fontes oficiais e historiograficamente validadas (5 documentos em PDF e 4 URLs públicas):

### 📄 Documentos em PDF (Acervo Histórico e Bibliográfico)
1. **A FEB - Memórias de um Conflito**
2. **As Vitórias da FEB - Do Vale do Rio Serchio ao Vale do Rio Po**
3. **Mascarenhas - O Líder da Vitória**
4. **O 1° ESQUADRÃO DE RECONHECIMENTO MECANIZADO DA FEB**
5. **O Dia a Dia da FEB na 2° Guerra Mundial**

### 🌐 Links e Repositórios Web (URLs)
| Fonte / Documento | Instituição / Plataforma | Link de Acesso |
| :--- | :--- | :--- |
| **Eventos - Campanhas** | Exército Brasileiro (DPHC) | [https://www.eb.mil.br/web/campanhas/feb/feb-eventos](https://www.eb.mil.br/web/campanhas/feb/feb-eventos) |
| **Batalha de Montese: A última grande vitória da FEB** | História Militar em Debate | [https://historiamilitaremdebate.com.br/batalha-de-montese-a-ultima-grande-vitoria-da-feb/](https://historiamilitaremdebate.com.br/batalha-de-montese-a-ultima-grande-vitoria-da-feb/) |
| **History of the IV Corps, 1941-1945 (World War II Operational Documents)** | Ike Skelton Combined Arms Research Library (CARL) / US Army | [https://cgsc.contentdm.oclc.org/digital/collection/p4013coll8/id/4296/](https://cgsc.contentdm.oclc.org/digital/collection/p4013coll8/id/4296/) |
| **O dever cívico-militar de exaltar a Batalha de Montese** | Blog do Exército Brasileiro | [https://eblog.eb.mil.br/w/o-dever-c%C3%ADvico-militar-de-exaltar-a-batalha-de-montese](https://eblog.eb.mil.br/w/o-dever-c%C3%ADvico-militar-de-exaltar-a-batalha-de-montese) |

---

## 🧪 3. Engenharia de Prompts e "Cicatrizes" de Aprendizado (Troubleshooting)

Análise de divergências históricas identificadas em modelos genéricos de IA e corrigidas com o suporte das fontes oficiais carregadas:

* **Comandante no Assalto Urbano:** Atribuição errônea do comando interno do ataque corrigida para o **Major Ítalo Conti** (Comandante do 3º Batalhão do 11º RI).
* **Local do Tombamento do Sgt. Max Wolff Filho:** Local da emboscada em patrulha no dia 12 de abril de 1945 precisado como **Riva di Biscia** (ou Biscaia).
* **Vincular do Tenente Apollo Miguel Rezk:** Confirmação de sua atuação no **1º Regimento de Infantaria (1º RI - Regimento Sampaio)** na sustentação de posições laterais.
* **Emprego dos Blindados da FEB:** Registro do uso da **1ª Esquadrilha de Reconhecimento** (Cap. Plínio Pitaluga) com veículos **M8 Greyhound** (destaque para o "Vira Mundo") e semilagartas **M3/M3A1**.

---

## 📖 4. Miniguia de Estudo (Entrega Final)

### A. Cronologia Tática Resumida
* **12 de Abril (Pré-Ofensiva):** Morte do Sgt. Max Wolff Filho em patrulha de reconhecimento em *Riva di Biscia*.
* **14 de Abril (Assalto Inicial):**
  * **09h00:** Preparação intensiva de fogo da Artilharia Divisionária.
  * **11h30 / 13h30:** Progressão a pé do 11º RI sob pesado bombardeio de morteiros e fuzilaria inimiga.
  * **15h00:** Combate urbano edificação por edificação em Montese. Tombam o Ten. Ary Rauen e o Asp. Francisco Mega.
* **15 de Abril (Contra-Ataques Alemães):** Reação alemã contida com apoio do 6º RI e dos blindados M8 Greyhound da 1ª Esquadrilha de Reconhecimento.
* **16 e 17 de Abril (Consolidação):** Varredura da área urbana, captura de 453 prisioneiros de guerra (POWs) e liberação dos eixos rumo a Zocca, Vignola e Fornovo di Taro.

### B. Saldo Oficial da Batalha
| Força Militar | Mortos | Feridos | Desaparecidos / Prisioneiros | Total de Baixas |
| :--- | :--- | :--- | :--- | :--- |
| **1ª DIE (FEB - Brasil)** | 43 | 373 | 10 | **426 baixas** |
| **Wehrmacht (Alemanha)** | ~497 (estimado) | — | 453 Prisioneiros (POW) | **~950 fora de combate** |

### C. Glossário Tático Militar
* **1ª DIE:** 1ª Divisão de Infantaria Expedicionária.
* **M8 Greyhound:** Veículo blindado leve sobre rodas (6x6) equipado com canhão de 37mm.
* **Linha Gengis Khan:** Sistema defensivo fortificado alemão nos Apeninos.
* **Cota:** Ponto topográfico de elevação estratégica (ex: Cota 747, Cota 927).

### D. Prompts Reutilizáveis no NotebookLM
```text
PROMPT 1: "Com base no PDF 'Mascarenhas - O Líder da Vitória' e na obra 'A FEB - Memórias de um Conflito', sintetize as decisões de comando tomadas para o ataque a Montese."

PROMPT 2: "Utilizando o PDF 'O 1° ESQUADRÃO DE RECONHECIMENTO MECANIZADO DA FEB', descreva as ações dos blindados M8 Greyhound durante a consolidação das ruas de Montese."

PROMPT 3: "Cruze as informações do PDF 'O Dia a Dia da FEB na 2° Guerra Mundial' com a URL 'História Militar em Debate' e apresente uma linha do tempo detalhada dos dias 14 e 15 de abril de 1945."
