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
