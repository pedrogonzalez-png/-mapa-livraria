# Versão 1.4.3 — estante 07 corrigida

- T/U/V/W/X/Y conforme captura; Y até 14% e Z até 30% da quarta prateleira. Restante identificado como literatura nacional (NAC), não como letra N nem posição de literatura estrangeira.
- Migração única da estante 07 de seis prateleiras, com histórico; demais estantes e catálogo preservados.

# Versão 1.4.2 — estantes 06 e 07

- Adiciona duas estantes de literatura estrangeira, seis prateleiras cada, com limites aproximados pelas fotos e marcadores físicos. Letras finais não legíveis e área de transição para nacional permanecem sem classificação, sem inventar posições.
- A rotina existente de novas estantes padrão adiciona as duas aos mapas instalados sem sobrescrever estantes existentes ou duplicar números.

# Versão 1.4.1 — estante 05 completa

- Estante 05, literatura estrangeira: M 200, N 294, O 315, P 450, Q 477, R 600, a partir da foto fornecida. Limites aproximados e letras P/Q/R inferidas pela sequência e lombadas.
- Migração única da configuração original incompleta, com histórico; estantes editadas manualmente, excluídas e demais dados são preservados.

# Versão 1.4.0 — organização automática por categoria

- Modo padrão no scanner geral: categoria e regra (sobrenome ou título), sem exigir prateleira.
- Categorias personalizadas, organização alfabética, sugestões calculadas conforme mapa atual e filtro de catálogo.
- Localização física confirmada continua disponível; sugestões nunca são convertidas em estoque ou posição confirmada.
- ISBNs e posições antigas preservados; novas categorias exportadas e mescladas com o catálogo.
- Sobrenome inferido dos metadados; pode exigir correção manual. Ordenação de mangás usa título com ordem numérica quando volume consta no título.

# Versão 1.3.1 — cadastro em lote

- ISBN e posição salvos imediatamente; consulta de títulos em fila independente, sem bloquear a câmera.
- Navegação entre prateleiras em um toque, local mantido durante a sessão e ao reabrir o scanner no mesmo uso do app.
- Contador de novas localizações, últimas leituras, vibração e lista de ISBNs colados.
- Consulta coletiva de títulos pendentes; retomada ao reconectar ou abrir scanner. Sem duplicar título/localização.
- Dados existentes e contrato de integração preservados. Câmera e APIs reais ainda precisam de validação no Android.

# Versão 1.3.0 — catálogo e scanner ISBN

- Leitura EAN-13 pela câmera quando BarcodeDetector estiver disponível, entrada manual alternativa.
- Cadastro local contínuo; consulta Open Library e Google Books; ISBN pendente se não identificado.
- Pesquisa por título, autor e ISBN, localizações múltiplas, bancada/estoque, navegação à prateleira.
- Catálogo local separado do mapa e do estoque oficial. Exportação/importação por mesclagem, sem sincronização automática entre aparelhos.
- Câmera, APIs reais e instalação Android ainda precisam ser testadas no dispositivo.

# Versão 1.2.0 — histórico do mapa

- Histórico local de até 30 alterações, limitado também pelo tamanho dos dados.
- Registra edições salvas, criação/exclusão de estantes, importação, reset e restauração.
- Restaura o mapa inteiro anterior à alteração; registra o estado atual para permitir reversão.
- Mantém mapas existentes e o mesmo armazenamento; não registra edições antigas retroativamente.
- Backup exporta o mapa, não o histórico local. Se o armazenamento falhar, o mapa anterior é mantido.
- Testes de lógica com armazenamento simulado; instalação Android ainda não verificada.

# Versão 1.1.0 — revisão de interface

- Interface editorial com tema claro/escuro conforme o sistema.
- Busca por inicial com prateleiras nos resultados, seletor A–Z expansível e limpeza de pesquisa.
- Edição por arraste ou limites numéricos e botões de ajuste.
- Mantém a chave de armazenamento `livraria.mapa.v1` e as estantes iniciais.
- Cache versionado inclui a folha de estilos; alterações do mapa permanecem locais.

Referências de design:
- https://www.nngroup.com/articles/ten-usability-heuristics/
- https://support.google.com/accessibility/android/answer/7101858
- https://www.w3.org/WAI/WCAG22/Understanding/dragging-movements

Validação: sintaxe JavaScript verificada; teste de instalação e interação em Android ainda necessário.
