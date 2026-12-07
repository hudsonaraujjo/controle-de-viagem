# Controle de Viagem — PWA

Aplicativo web instalável (PWA) para Android, com armazenamento local.

## Recursos da versão inicial
- Cadastro de viagens e veículo.
- Registro de abastecimentos (litros, valor, odômetro, combustível e modo de uso).
- Registro de recargas elétricas (kWh, valor e odômetro).
- Resumo de gastos, distância, consumo médio estimado em km/L e custo por km.
- Exportação dos lançamentos em CSV.
- Backup e restauração em JSON.
- Interface responsiva e cache offline.

## Como instalar no Android
1. Publique o conteúdo desta pasta em um serviço de hospedagem estática com HTTPS (por exemplo, GitHub Pages, Netlify ou outro).
2. Abra o endereço publicado no Chrome do Android.
3. Use o menu do Chrome > **Instalar app** ou **Adicionar à tela inicial**.

O PWA não pode ser instalado diretamente abrindo o `index.html` localmente: a instalação exige hospedagem HTTPS (ou localhost para testes).

## Privacidade e backup
Os registros ficam no `localStorage` do navegador, neste aparelho. Limpar os dados do navegador pode apagar os lançamentos. Use **Baixar backup** regularmente. Para transferir para outro aparelho, baixe o backup e use **Restaurar backup** no outro dispositivo.

## Observação sobre o cálculo
O consumo médio de combustível é uma estimativa: soma os quilômetros entre abastecimentos consecutivos e divide pelo total de litros lançados. Para maior precisão, registre abastecimentos completos de forma consistente. Recargas entram no total de despesas e no custo por km, mas não são convertidas em km/L.
