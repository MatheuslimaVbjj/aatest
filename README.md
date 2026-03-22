# Andreia Alves — Website

Site profissional de manicure e pedicure premium em Sintra.

## Tecnologias

- **React 19** + **TypeScript**
- **Vite** — bundler
- **TailwindCSS v4** — estilos
- **shadcn/ui** — componentes UI
- **Framer Motion** — animações
- **Wouter** — routing

## Como executar localmente

```bash
# Instalar dependências
npm install
# ou
pnpm install

# Iniciar servidor de desenvolvimento
npm run dev
# ou
pnpm dev
```

O site estará disponível em `http://localhost:3000`.

## Build para produção

```bash
npm run build
# ou
pnpm build
```

Os ficheiros de produção serão gerados na pasta `dist/`.

## Deploy no Vercel

1. Fazer fork/upload deste repositório no GitHub
2. Aceder a [vercel.com](https://vercel.com) e importar o repositório
3. Configurar:
   - **Framework Preset**: Vite
   - **Root Directory**: `.` (raiz)
   - **Build Command**: `vite build`
   - **Output Directory**: `dist`
4. Clicar em **Deploy**

## Estrutura do Projeto

```
andreia-alves-website/
├── client/
│   ├── index.html
│   ├── public/
│   └── src/
│       ├── main.tsx          — Entry point
│       ├── App.tsx           — Componente raiz
│       ├── index.css         — Estilos globais
│       ├── components/       — Componentes da página
│       │   ├── Navbar.tsx
│       │   ├── HeroSection.tsx
│       │   ├── AboutSection.tsx
│       │   ├── ServicesSection.tsx
│       │   ├── DifferentialsSection.tsx
│       │   ├── GallerySection.tsx
│       │   ├── ExperienceSection.tsx
│       │   ├── TestimonialsSection.tsx
│       │   ├── BookingSection.tsx
│       │   ├── FAQSection.tsx
│       │   ├── CTASection.tsx
│       │   ├── Footer.tsx
│       │   ├── WhatsAppFloat.tsx
│       │   └── ui/           — Componentes shadcn/ui
│       ├── pages/
│       │   ├── Home.tsx
│       │   └── NotFound.tsx
│       ├── contexts/
│       ├── hooks/
│       └── lib/
├── package.json
├── vite.config.ts
├── tsconfig.json
└── .gitignore
```
