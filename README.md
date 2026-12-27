# Finanças Pessoais — Modo Resgate

Aplicativo web completo (Desktop e Mobile / PWA) de **Gestão Financeira Pessoal, Dízimo (10%) e Saída de Dívidas**, com tela de **Login e Cadastro por Nome e Telefone**, tema claro (*Light Mode*) leve e otimizado para celular, persistência local no navegador (`localStorage`) e botão de **Modo Privacidade** com 1 clique.

## Funcionalidades

- **Login e Cadastro (Nome + Telefone):** acesso protegido localmente com senha/PIN (hash SHA-256 no navegador), máscara automática de telefone brasileiro e opção de acesso rápido sem cadastro.
- **Início (Resumo do Mês):** visão rápida de quanto entrou, quanto saiu, saldo real do mês, **Dízimo (10% sobre entradas reais)** com controle de entrega, **Caminho para o Azul**, isolamento automático de movimentações RDB e gráficos de entradas × saídas e maiores ralos.
- **Contas & Limites:** controle de contas fixas mensais (Pago/Pendente) e limites de gasto por categoria com alertas visuais (verde até 75%, amarelo até 99%, vermelho ao estourar).
- **Economia (Simulador):** simulação de migração Uber/99 → ônibus e redução de Delivery, recalculando em qual mês as dívidas urgentes serão zeradas.
- **Dívidas & 2027:** dívidas separadas em *Pagar Primeiro (Urgentes)* e *Parcelas Programadas*, abatimento total ou parcial e cronograma visual mês a mês (Jan–Out/2027).
- **Lançamentos:** registro rápido de entradas (Transferência PJ / Pix Terceiros), saídas e RDB, além de **Importar Extrato (CSV ou texto)** ignorando automaticamente *Resgate RDB* e *Aplicação RDB* nos totais reais.
- **Modo Privacidade & Backup:** oculta todos os valores financeiros com 1 clique e permite exportar/importar backup em JSON a qualquer momento.

## Como usar no celular (como aplicativo)

1. Abra o link do **GitHub Pages** no navegador do celular (Chrome no Android ou Safari no iPhone).
2. Toque no menu do navegador e escolha **Adicionar à tela inicial** (*Instalar aplicativo*).
3. Como os dados ficam salvos no `localStorage` do aparelho, use **Exportar Backup (JSON)** e **Importar Backup (JSON)** sempre que quiser sincronizar os dados entre o notebook e o celular.
