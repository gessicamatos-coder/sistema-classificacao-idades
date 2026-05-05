# 🎂 Sistema de Classificação - Maior ou Menor de Idade

Um sistema web interativo para cadastrar pessoas e classificá-las automaticamente como maiores ou menores de idade. Ideal para festas, eventos ou controle de participantes!

## ✨ Funcionalidades

- **Cadastro de pessoas**: Nome e idade com validação
- **Classificação automática**: Usa IF/ELSE para determinar maior/menor de idade
- **Listas separadas**: Maiores 🎉 e Menores 🧸 em colunas diferentes
- **Estatísticas em tempo real**: 
  - Quantidade de maiores
  - Quantidade de menores
  - Total de convidados
- **Feedback visual**: 
  - Mensagem personalizada para cada cadastro
  - Cores diferentes para cada categoria
  - Efeito de confete ao cadastrar maior de idade
- **Persistência na sessão**: Enquanto não recarregar a página
- **Botão para limpar**: Remove todos os convidados de uma vez
- **Design responsivo**: Funciona em celular, tablet e computador

## 🛠️ Tecnologias

- HTML5 semântico
- CSS3 (Flexbox, Grid, animações keyframes, gradientes)
- JavaScript puro (Array methods, manipulação do DOM)
- Design responsivo com Media Queries

## 🎮 Como usar

1. Digite seu nome e idade
2. Clique em "Verificar e Adicionar" ou tecle Enter
3. Veja a classificação aparecer
4. Acompanhe as listas e estatísticas atualizadas

## 📋 Estrutura visual
Classificador de Idades │
├─────────────────────────────────────┤
│ [Nome] [Idade] [Verificar] │
├─────────────────────────────────────┤
│ Resultado: João tem 25 anos... │
├──────────────┬──────────────────────┤
│ Maiores 🎉 │ Menores 🧸 │
│ • João 25 │ • Ana 15 │
│ • Maria 30 │ • Lucas 12 │

## 🎨 Cores e feedback

| Categoria | Cor | Ícone |
|-----------|-----|-------|
| Maior de idade | Verde (#2ecc71) | 🎉 |
| Menor de idade | Vermelho (#e74c3c) | 🧸 |

## 🔧 Validações implementadas

- Nome não pode estar vazio
- Idade deve ser entre 0 e 120 anos
- Confirmação antes de limpar todos os dados

## 📱 Responsividade

- Desktop: layout com 2 colunas
- Mobile: layout empilhado (1 coluna)
