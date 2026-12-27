# Finanças Pessoais — Edição Comercial (White-Label)

Aplicativo web completo (Desktop e Mobile / PWA) de **Gestão Financeira Pessoal e Plano de Saída de Dívidas ("Modo Resgate")**, pronto para uso individual ou distribuição como produto digital.

## Principais Recursos

- **Início Zerado + Onboarding Inicial:** no primeiro acesso, um modal limpo pede o nome do usuário, permite ativar ou desativar o **cálculo automático de Dízimo (10%)** e escolher entre **Começar do Zero** ou **Explorar com Dados Fictícios de Exemplo**.
- **Configurações e Privacidade Local (⚙️):** botão de engrenagem no topo para editar nome, ligar/desligar o módulo de Dízimo a qualquer momento, exportar/importar backup em JSON, carregar dados de exemplo ou limpar todos os dados. Todos os dados ficam salvos localmente no navegador do dispositivo (`localStorage`).
- **Login e Cadastro por Nome e Telefone:** acesso local com senha/PIN (hash SHA-256 no navegador) ou entrada rápida sem cadastro.
- **5 Módulos Integrados:**
  1. **Início (Raio-X do Mês):** saldo real, entradas × saídas, maiores ralos, Dízimo 10% (opcional), Caminho para o Azul e isolamento automático de movimentações RDB.
  2. **Contas & Limites:** contas fixas mensais (Pago/Pendente) e tetos de gasto por categoria com alertas em verde, amarelo e vermelho.
  3. **Economia (Simulador):** simulação dinâmica de economia em transporte e alimentação com previsão de quitação de dívidas urgentes.
  4. **Dívidas & Cronograma Futuro:** dívidas urgentes e parcelas programadas com curva de alívio mês a mês.
  5. **Lançamentos & Importação Inteligente:** lançamentos diários + importador de extrato CSV/texto isolando automaticamente *Aplicação RDB* e *Resgate RDB*.
- **Modo Privacidade (1 clique):** oculta instantaneamente todos os valores financeiros na tela.

## Como instalar no celular (PWA)

1. Abra o link do aplicativo no navegador do celular (Chrome no Android ou Safari no iPhone).
2. Toque no menu do navegador e escolha **Adicionar à tela inicial** (*Instalar aplicativo*).
3. Para transferir seus dados entre celular e computador, abra **Configurações (⚙️)** e use **Exportar Backup (JSON)** / **Importar Backup (JSON)**.
