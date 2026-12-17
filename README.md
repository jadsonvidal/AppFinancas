# Minhas finanças

App de finanças pessoais com lista de desejos, feito para usar no iPhone como app da Tela de Início (PWA).

- Lançamentos de receitas e despesas por categoria, com repetição semanal, mensal ou anual.
- Saldo do mês e gastos por categoria.
- Lista de desejos com preço, prioridade, categoria, quanto já foi guardado e quanto falta.
- Os dados ficam só no aparelho (localStorage). Use "Fazer backup" para salvar uma cópia.

## Instalar no iPhone

1. Abra o endereço do app no **Safari**.
2. Toque em **Compartilhar** → **Adicionar à Tela de Início**.

## Arquivos

- `index.html`: o app inteiro (tela, estilo e código).
- `manifest.webmanifest`: nome, cores e ícones do app instalado.
- `sw.js`: guarda os arquivos para o app abrir sem internet. Ao alterar o app, aumente a `VERSAO` nele.
- `icons/`: ícones.
