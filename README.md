# 🚀 Portfólio — Luan Campos

Meu portfólio de desenvolvedor: apresentação, habilidades, projetos com demo e código, e contato.

**Site:** https://portfolio2-theta-umber.vercel.app

## 🛠️ Tecnologias

- **React 19** + **TypeScript**
- **Vite**
- **Tailwind CSS**
- ESLint
- Deploy na **Vercel**

## ✨ Como foi feito

- **Conteúdo separado do layout:** os projetos e as habilidades ficam em arquivos de dados tipados (`src/data/projects.ts` e `src/data/skills.ts`). Para incluir um projeto novo, basta adicionar um item, sem mexer nos componentes.
- **Seções independentes:** Hero, Sobre, Habilidades, Projetos e Contato são componentes próprios, montados em uma página única com navegação por âncoras.
- **Responsivo e mobile-first**, com Tailwind.
- **Contato sem backend:** o formulário monta o e-mail com nome, e-mail e mensagem e abre no cliente de e-mail do visitante.

## 🗂️ Estrutura

```
src/
├── components/   # Navbar, Footer
├── sections/     # Hero, About, Skills, Projects, Contact
└── data/         # projects.ts, skills.ts — conteúdo do site
```

## ▶️ Como rodar

```bash
npm install
npm run dev
npm run build
```
