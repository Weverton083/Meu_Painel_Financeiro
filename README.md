# 💰 Meu Painel Financeiro Pro

![Status](https://img.shields.io/badge/Status-Em%20Produ%C3%A7%C3%A3o-10b981?style=for-the-badge)
![Front-end](https://img.shields.io/badge/Front--end-HTML5%20%7C%20CSS3%20%7C%20JS-4f46e5?style=for-the-badge)
![Back-end](https://img.shields.io/badge/Nuvem-Google%20Firebase-f97316?style=for-the-badge)
![Deploy](https://img.shields.io/badge/Hospedagem-GitHub%20Pages-0f172a?style=for-the-badge)

Um ecossistema completo, responsivo e inteligente para gestão financeira pessoal na nuvem. Construído com interface moderna estilo *fintech*, autenticação segura de usuários e sincronização em tempo real com **Google Firebase**, hospedado diretamente no **GitHub Pages**.

---

## ✨ Principais Funcionalidades

O sistema foi projetado para oferecer controle total do dinheiro tanto no computador quanto no celular:

- **🔐 Autenticação Segura Multi-usuário:** Tela exclusiva de login, criação de conta e recuperação de senha por e-mail via **Firebase Auth** (cada usuário acessa apenas os próprios dados).
- **☁️ Metas Mensais na Nuvem:** Defina limites de gastos para cada categoria e acompanhe barras de progresso inteligentes (verde, alerta amarelo em 80% e vermelho ao estourar). Suas metas ficam salvas no **Firestore** e sincronizam entre celular e PC.
- **🗂️ 17 Categorias Completas (Padrão Pro):** Divisão automática no formulário entre **13 categorias de Saídas** (Moradia, Mercado, Delivery, Transporte, Cartão, Saúde, Cuidados, Educação, Lazer, Família/Pets, Dívidas/Impostos, Investimentos e Outros) e **4 categorias de Entradas** (Salário, Renda Extra, Rendimentos e Outras Entradas).
- **🪄 Preenchimento Inteligente:** Ao digitar a descrição (ex: *"iFood"*, *"Mercado"*, *"Gasolina"*, *"Farmácia"* ou *"Salário"*), o sistema identifica automaticamente se é Entrada ou Saída e seleciona a categoria certa sozinho.
- **📊 Gráfico de Rosca Dinâmico:** Visualização clara da distribuição das despesas do mês com **Google Charts**, adaptada automaticamente ao tema claro ou escuro.
- **👁️ Modo Privacidade ("Olhinho"):** Esconda todos os saldos e valores sensíveis da tela com um clique para usar o aplicativo em locais públicos com segurança.
- **📆 Controle por Competência e Navegação Rápida:** Lance contas no mês de referência desejado (ótimo para faturas de cartão ou contas adiantadas) e navegue entre os meses com um clique nas setas `<` e `>`.
- **⚡ Gestão em Um Clique:** Alterne o status entre `⏳ Pendente` e `✅ Pago`, pesquise lançamentos em tempo real, filtre por pílulas rápidas ou edite registros sem recarregar a página.
- **🌙 Dark Mode & Experiência Mobile:** Tema claro/escuro com memória de preferência, relógio digital integrado e botão flutuante (`+`) no celular para lançamentos rápidos.

---

## 🛠️ Tecnologias Utilizadas

- **Front-end:** HTML5, CSS3 (Variáveis dinâmicas, CSS Grid & Flexbox) e JavaScript (ES6 Modules)
- **Autenticação:** Firebase Authentication (E-mail e Senha)
- **Banco de Dados em Nuvem:** Google Cloud Firestore (NoSQL em tempo real)
- **Gráficos & Visual:** Google Charts API, Phosphor Icons e Google Fonts (*Poppins*)
- **Hospedagem:** GitHub Pages

---

## 🏗️ Arquitetura do Sistema

O projeto utiliza uma arquitetura **Serverless Single-Page (SPA)** concentrada no arquivo `index.html`:

1. **Interface & Lógica (`index.html` no GitHub):** Entrega instantânea da interface visual, cálculos de resumo mensal, filtros de busca e compatibilidade automática com históricos antigos.
2. **Motor na Nuvem (`Firebase`):**
   - Coleção `lancamentos`: Armazena todas as entradas e saídas vinculadas ao `uid` único de cada usuário.
   - Coleção `usuarios`: Guarda as metas personalizadas de orçamento por categoria de cada conta.

---

## ⚙️ Como Configurar / Replicar o Projeto

Caso queira rodar sua própria instância deste painel:

1. Faça um **Fork** ou baixe o arquivo `index.html` deste repositório.
2. Acesse o [Console do Firebase](https://console.firebase.google.com/) e crie um novo projeto.
3. No menu **Authentication**, ative o provedor **E-mail/senha**.
4. No menu **Firestore Database**, crie o banco de dados e configure as regras de segurança (*Rules*) permitindo leitura e escrita apenas para usuários autenticados (`request.auth != null`).
5. Nas configurações do projeto no Firebase, registre um **App da Web** e copie o objeto `firebaseConfig`.
6. Substitua os dados do bloco `firebaseConfig` dentro do arquivo `index.html`.
7. Publique no **GitHub Pages** (menu *Settings > Pages* do seu repositório) e acesse pelo navegador no PC ou celular!

---

*Desenvolvido com foco em simplicidade, velocidade e educação financeira no dia a dia.* 🚀
