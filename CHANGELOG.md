# Log de Alterações

Registro das alterações solicitadas a partir de 17/12/2026.

## 2026-12-17
- Criado `CHECKLIST.md` com os documentos de referência atuais (`pitch_final.pdf` e `artigo.pdf`), erros já identificados nos slides (afirmação incorreta sobre 3FN e QR code apontando para rede local), publicação do Streamlit e gravação do vídeo da apresentação final.
- Criado `CHANGELOG.md` para registrar o histórico das novas alterações solicitadas.
- Implementada a geração automática do banco SQLite no startup do Streamlit (`app/common.py`: `exige_banco()` executa `vacina_sarampo.etl.carga.construir_banco` com lock e escrita atômica via arquivo temporário caso `db/projeto_sarampo_vacina.db` não exista).
- Adicionado teste de regressão em `tests/test_cache.py` cobrindo a geração automática do banco (`83 passed`).
