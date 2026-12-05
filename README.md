# Mapa da Livraria — v1.0.0

PWA estática, sem dependências, login ou banco de dados remoto. As cinco estantes iniciais têm seis prateleiras cada. As proporções foram estimadas a partir das fotos. F/G na estante 02 e J/K na 03 foram inferidas pela ordem alfabética; a parte não mapeada da 05 está em cinza.

## Usar no Arch Linux

Extraia o ZIP, entre na pasta `livraria-app` e execute:

```bash
python -m http.server 8080
```

No computador, abra http://localhost:8080. Para uso instalado no Android, publique os arquivos em um serviço estático HTTPS, por exemplo GitHub Pages. Abra a URL HTTPS no Chrome do celular e use o menu > Instalar aplicativo / Adicionar à tela inicial. A primeira abertura precisa de internet. Depois, o service worker mantém os arquivos do aplicativo disponíveis offline.

## Editar

Abra uma estante e toque em Editar. Arraste as divisões brancas entre prateleiras ou dentro delas. Altere letras, número, categoria e quantidade de prateleiras. Salve ao final. Para mapear o cinza, adicione divisões e selecione as letras. Use Nova estante para adicionar as fotos futuras. A busca considera a primeira letra do texto informado, de acordo com a organização por autor da loja; não consulta títulos ou estoque.

## Publicar atualizações

Mantenha a mesma URL de hospedagem. Ao mudar os arquivos, incremente `CACHE` em `sw.js` e a versão no rodapé de `index.html`; publique todos os arquivos no mesmo local. O app verifica a atualização ao voltar à tela; quando uma nova versão estiver disponível, aparece o botão Atualizar. As estantes salvas são mantidas via localStorage. Novas estantes iniciais com IDs inéditos são incorporadas na abertura (não substitui estantes existentes nem recria estantes iniciais excluídas). Não é sincronização entre dispositivos: exporte/importar JSON para transferir dados. Faça backups antes de limpar dados do navegador.

Para teste sem hospedagem, o HTML pode ser aberto localmente; a persistência de arquivos locais varia conforme navegador e o service worker só funciona em HTTPS ou localhost. O modo instalado deve ser validado no celular após publicação.
