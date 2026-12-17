# Checklist — Entrega Final (Projeto BD)

## Documentos de referência atuais
- **Slides (pitch atual):** `Entregas/pitch/pitch_final.pdf`
- **Artigo (versão final atual):** `Entregas/artigo/artigo.pdf`
- **Aplicativo publicado:** https://cobertura-vacinal.streamlit.app/

## Pendências

### 1. Publicação do aplicativo Streamlit
- [x] Preparar o projeto para deploy (inicialização automática do banco SQLite via ETL em `app/common.py`).
- [x] Subir o app Streamlit para acesso público pela professora (Streamlit Community Cloud: https://cobertura-vacinal.streamlit.app/).
- [x] Validar funcionamento completo na URL pública (todas as páginas, gráficos e exportações).

### 2. Revisão do artigo (`artigo.tex` / `artigo.pdf`) e alinhamento com o Streamlit
- [x] **App/Código — 3FN:** corrigir menção a "3FN" em `app/paginas/dados.py`, `vacina_sarampo/schema.sql` e `README.md` para alinhar ao artigo.
- [x] **App/Código — Ranking acumulado:** corrigir o cálculo acumulado em `app/paginas/casos.py` (incluir todos os anos do intervalo na população de referência e calcular incidência acumulada sobre a população média/pessoa-ano sem descartar anos sem casos) e adicionar teste de regressão.
- [x] **App/Código — Rodapé da sidebar:** atualizar `"versão inicial"` em `app/main.py` e padronizar menção à versão do Python em `requirements.txt` / `README.md`.
- [x] **Referências (`referencias.bib`):** adicionar 3 artigos científicos revisados por pares (Sato 2018; Arroyo et al. 2020; Domingues et al. 2020) e atualizar `fontes_verificadas.csv`.
- [x] **Referências (`referencias.bib`):** substituir `s.d.` por ano datado nas documentações com versão (SQLite, Streamlit, SciPy), proteger capitalização (`{PET-Saúde Digital}`, `{Nota Técnica}`, `{Nota Técnica Conjunta}`), corrigir ordem do subtítulo em `nota344` e padronizar `Disponível em:`.
- [x] **Artigo — Alinhamento com o app:** atualizar publicação em nuvem (`https://cobertura-vacinal.streamlit.app/`), número de testes aprovados, descrição do ETL automático no startup + leitura somente leitura, menção à dependência transitiva `sigla_uf -> regiao`, correção do ranking acumulado e clareza na soma das 4 tabelas principais (`61.333`).
- [x] **Artigo — Coesão e padrão publicável:** remover frases com tom de resposta a parecer (linhas 114, 143, 175, 187, 247, 251), integrar breve contextualização de trabalhos relacionados/literatura científica, corrigir tipografia (`$-0{,}158$`, `\sum_{m=1}^{M}`, simetria Resumo × Abstract, nomes dos autores, `\label`/`\ref` nas seções).
- [x] **Artigo — Compilação e verificação:** recompilar `artigo.pdf` com `pdflatex` + `bibtex` sem erros nem referências indefinidas e rodar toda a suíte `pytest`.

### 3. Correções nos slides (`pitch_final.pdf`)
- [x] Corrigir a afirmação incorreta de que o banco de dados está na **3FN** (atualizado nos slides, no Streamlit, em `schema.sql` e no `README.md`).
- [x] Revisar os slides em busca de outros eventuais erros ou inconsistências com o artigo e com o banco atual (adaptado para apresentação final de 15 min com demonstração, 14 slides, backup preservado em `Entregas/pitch/pitch_anterior_backup.pdf`).
- [x] Gerar novo QR code apontando para a URL pública do Streamlit (`https://cobertura-vacinal.streamlit.app/`) e substituir o QR code antigo (que apontava para rede local).

### 4. Apresentação final
- [ ] Gravar o vídeo da apresentação final usando os slides atualizados e o app publicado.

---

> O histórico das alterações solicitadas a partir de agora é registrado em [CHANGELOG.md](CHANGELOG.md).
