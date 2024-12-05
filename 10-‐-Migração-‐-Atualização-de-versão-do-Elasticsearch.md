## Introdução 


| **Alterações Principais**                                                      | **Versão 8.12**                                                                                      | **Versão 8.15**                                                                                      |
|--------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|
| **Atualizações de Core**                                                       | Integração com Apache Lucene 9.9 para maior desempenho.                                              | Implementação de vetores de bits, aceleração SIMD e quantização int4 para busca vetorial.            |
| **Novos Recursos**                                                             | Melhorias no ES|QL, incluindo funcionalidades para consulta e edição direta no Dashboard.                       | Introdução do tipo de campo `semantic_text` para buscas semânticas e geração de embeddings.          |
| **Correções de Bugs**                                                          | Solução de problemas em agregações, autenticação, autorização e estabilidade geral.                  | Resolução de falhas relacionadas a agregações, ES|QL e outros componentes.                            |

## Previsão das alterações 8.16

| **Melhorias**                                | **Descrição**                                                                                                                      |
|----------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|
| **Better Binary Quantization (BBQ)**         | Introdução de uma técnica avançada de quantização vetorial que oferece até 32 vezes mais compressão sem comprometer a precisão.     |
| **Inference API**                            | Disponibilidade geral do Inference API, permitindo acesso robusto a modelos de IA para buscas semânticas e recursos de inteligência. |
| **Reciprocal Rank Fusion (RRF)**             | Implementação para uso em produção, permitindo a combinação de métodos de busca para resultados mais precisos e relevantes.        |
| **Melhorias no Kibana Discover**             | Adaptação dinâmica de tabelas de dados no Discover com base no tipo de informação analisada, facilitando a exploração de dados.    |
