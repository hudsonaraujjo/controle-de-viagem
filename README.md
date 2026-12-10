# TripFuel 3.5

Atualização visual da tela de abertura e dos ícones do aplicativo.

## Publicação no GitHub Pages
1. Faça backup dos dados no TripFuel antes de atualizar.
2. No repositório `controle-de-viagem`, abra **Code > Add file > Upload files**.
3. Envie todos os arquivos desta pasta para a raiz do repositório, substituindo os arquivos de mesmo nome.
4. Clique em **Commit changes** e aguarde a publicação do GitHub Pages.
5. No Android, feche o TripFuel completamente e abra novamente com internet para receber a atualização. Se continuar mostrando a versão anterior, feche e abra o app mais uma vez após alguns instantes.

## O que mudou
- Tela de abertura ocupa toda a área disponível, sem limitar largura ou altura do contêiner.
- Arte vertical mantida em sua proporção original, preenchendo a tela com `object-fit: cover`. Em telas com proporções diferentes, pode haver um corte mínimo nas extremidades para eliminar as bordas.
- Ícones Android atualizados com as imagens oficiais enviadas.
- Cache PWA atualizado para `tripfuel-v3-5-cache`.
- Arquivo de dados/localStorage e cálculos do aplicativo preservados; não houve alteração na lógica de viagens ou abastecimentos.
