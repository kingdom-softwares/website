# 🏰 Kingdom Softwares - Official Website

> **[Acesse o site online](https://kingdomsoftwares.com.br)**

Este repositório contém o código-fonte da Landing Page oficial da **Kingdom Softwares**. O projeto foi desenvolvido com foco absoluto em **Core Web Vitals**, utilizando arquitetura de ilhas (Islands Architecture) para garantir zero JavaScript desnecessário no cliente.

## ⚡ Tech Stack

A stack foi escolhida para maximizar performance e DX (Developer Experience):

- **Framework:** [Astro](https://astro.build/) (Foco em conteúdo estático)
- **Estilização:** [Tailwind CSS v4](https://tailwindcss.com/)
- **Linguagem:** TypeScript
- **Ícones:** [Lucide Astro](https://lucide.dev/)
- **Runtime/Package Manager:** [Bun](https://bun.sh/)

## 🎨 Design System

O projeto utiliza o **Tailwind v4** com configuração de variáveis CSS nativas (`@theme`).

| Cor | Hex | Uso |
| :--- | :--- | :--- |
| **Primary** | `#CCFF00` (Neon Lime) | CTAs, Destaques, Ícones principais |
| **Secondary** | `#00FFFF` (Cyan) | Automação, Tecnologia, Gradientes |
| **Background** | `#121212` (Dark) | Fundo global |
| **Surface** | `#1E1E1E` (Dark Grey) | Cards, Menus, Seções |

## 🚀 Funcionalidades

- **Glassmorphism & Neon:** UI moderna com efeitos de blur e bordas brilhantes.
- **Bento Grid:** Layout de diferenciais responsivo e assimétrico.
- **Dark Mode Nativo:** Identidade visual "Cyberpunk/Clean".
- **Zero-JS Default:** JavaScript é carregado apenas onde há interatividade (Navbar, Marquee).

## 🛠️ Instalação e Uso

Certifique-se de ter o **Bun** (ou Node.js) instalado.

1. **Clone o repositório:**
   ```bash
   git clone https://github.com/kingdom-softwares/website.git
   cd website
   ```

2. **Instale as dependências:**
    ```bash
    bun install
    # ou npm install
    ```

3. **Rode o servidor de desenvolvimento:**
    ```bash
    bun dev
    # ou npm run dev
    ```
    O site estará disponível em `http://localhost:4321`.

## 📂 Estrutura de Pastas

```text
src/
├── components/    # Componentes UI (Hero, Navbar, Services...)
├── layouts/       # Layout base (Head, Meta tags, Fontes)
├── pages/         # Rotas do site (index.astro)
├── styles/        # CSS Global (Configuração do Tailwind v4)
└── data/          # (Opcional) Dados estruturados para i18n ou listas
```

## 🚢 Deploy

O projeto é otimizado para deploy em Edge Networks:
**Vercel**: Conecte o repositório e selecione o preset "Astro".
**Cloudflare Pages**: Build command: `bun run build`, Output directory: `dist`.

---

Desenvolvido com 💚 por [Douglas Maia](https://douglasmaia.dev.br).
