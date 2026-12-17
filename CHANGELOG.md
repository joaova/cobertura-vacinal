# Log de Alterações

Registro das alterações solicitadas a partir de 17/12/2026.

## 2026-12-17
- Criado `CHECKLIST.md` com os documentos de referência atuais (`pitch_final.pdf` e `artigo.pdf`), erros já identificados nos slides (afirmação incorreta sobre 3FN e QR code apontando para rede local), publicação do Streamlit e gravação do vídeo da apresentação final.
- Criado `CHANGELOG.md` para registrar o histórico das novas alterações solicitadas.
- Implementada a geração automática do banco SQLite no startup do Streamlit (`app/common.py`: `exige_banco()` executa `vacina_sarampo.etl.carga.construir_banco` com lock e escrita atômica via arquivo temporário caso `db/projeto_sarampo_vacina.db` não exista).
- Adicionado teste de regressão em `tests/test_cache.py` cobrindo a geração automática do banco (`83 passed`).
- Aplicativo publicado e funcionando no Streamlit Community Cloud (`https://cobertura-vacinal.streamlit.app/`), link adicionado ao `CHECKLIST.md` e ao `README.md`.
- Parte 1 da `CHECKLIST.md` (publicação e validação do Streamlit) marcada como concluída.
- Solicitada revisão completa do artigo (`Entregas/artigo_atualizado/`) comparando com a estrutura atual do aplicativo Streamlit, avaliando coesão, correção textual/técnica e referências.
- Aplicadas todas as correções aprovadas de alinhamento entre código/Streamlit e artigo:
  - Removida menção incorreta a "3FN" em `app/paginas/dados.py`, `vacina_sarampo/schema.sql` e `README.md`.
  - Corrigido o cálculo do ranking acumulado em `app/paginas/casos.py` (mantém todos os anos do intervalo para calcular a incidência acumulada sobre a população média do período e exibir a população do último ano selecionado) + teste de regressão em `tests/test_app.py`.
  - Atualizada legenda da sidebar (`app/main.py`) e padronizada referência à versão do Python (`requirements.txt`, `README.md`).
- Enriquecidas e padronizadas as referências em `Entregas/artigo_atualizado/referencias.bib` e `fontes_verificadas.csv`: adicionados 3 artigos revisados por pares (Sato 2018; Arroyo et al. 2020; Domingues et al. 2020), anos datados nas documentações técnicas, proteção de maiúsculas (`PET-Saúde Digital`, `Nota Técnica`, `Nota Técnica Conjunta`), correção da ordem do subtítulo em `nota344` e padronização de `Disponível em:`.
- Revisado `Entregas/artigo_atualizado/artigo.tex` (alinhamento com deploy em `https://cobertura-vacinal.streamlit.app/`, 84 testes, startup automático + leitura somente leitura, dependência transitiva `sigla_uf -> regiao`, ranking acumulado corrigido, coesão, literatura científica, tipografia LaTeX e `\label`/`\ref`) e recompilado `Entregas/artigo_atualizado/artigo.pdf` sem avisos ou erros (`84 passed`).
- Reorganizada a estrutura do repositório e removidos arquivos antigos não utilizados:
  - `Entregas/artigo_atualizado/` movido para `Entregas/artigo/` (removidos `comparacao_e_pareceres.csv`, `LEIA-ME.txt` e `__pycache__`).
  - `Entregas/apresentacao_progresso/pitch/` movido para `Entregas/pitch/` com `gerar_pitch.py`, `gerar_apresentacao.py` e `qr-cobertura-vacinal.png`.
  - Removidos artefatos obsoletos (`ENTREGA 1`, `Apresentação1.pdf`, `proposta_artigo_anteprojeto.pdf`, `artigo_anteprojeto.pdf`, `Avaliacoes_do_artigo_anteprojeto.txt`, `Template_SBC/`, `apresentacao_progresso/` antigo).
  - Caminhos atualizados em `gerar_pitch.py`, `gerar_apresentacao.py`, `gerar_figuras.py`, `README.md` e `CHECKLIST.md`.
