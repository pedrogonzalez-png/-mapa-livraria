# Contrato de futura integração com estoque

A aplicação não usa a API privada da loja hoje. Os providers públicos em books.js apenas identificam ISBNs, sem acesso a inventário. Dados locais: chave `livraria.catalogo.v1`, ISBN-13 normalizado como chave de edição, título/autor/editora e lista de localizações identificadas por tipo + shelfId + row. Mapa e histórico seguem na chave `livraria.mapa.v1`. Localização é observação física, nunca quantidade ou disponibilidade oficial.

Para conectar uma API oficial autorizada: criar um adaptador de leitura no backend, manter credenciais exclusivamente no servidor, mapear IDs/SKUs da loja por unidade e vincular por ISBN exato quando disponível. Produtos sem ISBN e múltiplos SKUs por ISBN exigem identificadores externos próprios. Manter estoque/quantidade e data da consulta em coleção separada; não substituir localizações nem títulos corrigidos manualmente sem revisão. Não deduzir estoque/bancada pela ausência de leitura. Resolver divergências com confirmação humana. Não enviar dados de clientes ou vendas. GitHub Pages não executa backend nem protege chaves privadas. A integração depende de documentação e autorização do dono.

## Organização automática (1.4)
`groups` é uma lista opcional de categoria local, regra de ordenação e data, por ISBN. Sugestões são calculadas a partir dos segmentos atuais do mapa e não gravadas como localização física. A categoria oficial futura deve ser mantida em dados de integração separados; não sobrescrever categorias locais automaticamente.
