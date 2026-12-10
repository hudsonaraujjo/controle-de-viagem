# Controle de Viagem — versão 2

Aplicativo PWA simples para organizar viagens independentes e abastecimentos.

## Arquivos
- `index.html`: aplicativo.
- `manifest.webmanifest`: configuração de instalação PWA.
- `sw.js`: cache e funcionamento offline.
- `icon-192.png` e `icon-512.png`: ícones.

## Publicação no GitHub Pages
1. Abra o repositório `controle-de-viagem`.
2. Em **Code**, use **Add file > Upload files**.
3. Envie os cinco arquivos desta pasta para a raiz do repositório, substituindo os arquivos de mesmo nome quando solicitado.
4. Clique em **Commit changes**.
5. Aguarde a execução verde em **Actions** e abra o endereço do Pages.

## Recursos
- Histórico de viagens independentes.
- Cadastro de veículos e associação do veículo à viagem.
- O nome/modelo/placa do veículo fica congelado na viagem para preservar o histórico.
- Registro, edição e exclusão de abastecimentos.
- Quilometragem inicial do trecho preenchida a partir do fim do trecho anterior.
- Cálculo de km rodado, valor pago, preço médio por litro, km/L, custo/km e km por real.
- Relatório em tabela, exportação CSV e impressão/Salvar como PDF.
- Backup e restauração JSON.
- Dados locais no navegador; sem login e sem nuvem.

## Importante
Os dados da versão anterior não são apagados automaticamente, mas a versão 2 usa uma nova chave local. Faça backup de dados importantes antes de trocar a versão. Para dados novos, use o botão **Baixar backup** periodicamente.
