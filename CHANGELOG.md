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
- Atualizados os slides da apresentação final para o formato de 15 minutos com demonstração (`Entregas/pitch/apresentacao_pitch.tex` e `Entregas/pitch/pitch_final.pdf`):
  - Preservada cópia do PDF anterior em `Entregas/pitch/pitch_anterior_backup.pdf` para comparação.
  - Gerado novo QR code (`Entregas/pitch/qr-cobertura-vacinal.png`) apontando para `https://cobertura-vacinal.streamlit.app/`.
  - Corrigidas todas as inconsistências (removida menção a 3FN estrita, atualizados título/data para apresentação final, 84 testes aprovados, deploy em nuvem e ranking acumulado concluídos, referências alinhadas ao `referencias.bib`).
  - Adicionados slides de Decisões de Modelagem e Qualidade de Dados (BD), Resultados com figuras do artigo (cobertura histórica 2015–2026, casos × incidência 2019 e sensibilidade metodológica) e Demonstração da Plataforma (5 min + QR code), compilados com 0 *Overfull vbox* (14 slides 16:9).
  - Atualizado `Entregas/pitch/roteiro_pitch.txt` com cronograma detalhado de 15 minutos (slides + passo a passo da demonstração).
- Removido o Slide 6 (*Decisões de modelagem e qualidade de dados*) de `Entregas/pitch/apresentacao_pitch.tex` a pedido do usuário (mantida a nota técnica no rodapé do Slide 5 e no artigo); recompilado `pitch_final.pdf` (13 slides) e atualizado `roteiro_pitch.txt`.
- Ajustes solicitados nos slides finais (`Entregas/pitch/apresentacao_pitch.tex` e `pitch_final.pdf`): Slide 9 agora exibe somente o gráfico de casos × incidência (2019), sem sensibilidade/exploração; Slide 10 agora mostra apenas *Pendências e limites de interpretação*; slide com QR code + link (`https://cobertura-vacinal.streamlit.app/`) simplificado e movido para o final (Slide 13, após Referências).
- Conferido `Entregas/pitch/roteiro_pitch.txt` (13 slides + demo de 5 min = 15:00 exatos) e removidas versões antigas dos slides (`pitch_anterior_backup.pdf`, `apresentacao_pitch.pptx`, `apresentacao_pitch.pdf` duplicado, `fundos/`, manifestos e scripts antigos).
- Atualizado `Entregas/pitch/roteiro_pitch.txt` com a divisão entre os 3 apresentadores (Apresentador 1: Slides 1–7; Apresentador 2: Slides 8–13; Apresentador 3: demonstração da aplicação ao final, após o Slide 13).
