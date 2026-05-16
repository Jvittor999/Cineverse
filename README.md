# 🎬 CineVerse

Uma plataforma de streaming pessoal extremamente bonita e moderna, construída com **Next.js 15**, **TailwindCSS** e **Framer Motion**. Integração completa com a API do **TMDB** para catálogo e **VidSrc** para reprodução.

![CineVerse](https://image.tmdb.org/t/p/original/8b8R8l88Qje9dn9OE8PY05Nxl1X.jpg)

---

## ✨ Funcionalidades

- 🎭 **Hero banner** com rotação automática e filmes em destaque
- 🔥 **Categorias horizontais** com scroll suave (Trending, Ação, Terror, Sci-Fi, Comédia...)
- 🎬 **Página de detalhes** com backdrop, pôster, elenco, avaliação, trailer do YouTube
- ▶️ **Player integrado** via VidSrc (filmes e séries com IDs do TMDB)
- 📺 **Seleção de temporadas e episódios** para séries
- ⏭️ **Próximo episódio** com um clique
- 🔍 **Busca em tempo real** com resultados instantâneos
- ❤️ **Minha Lista** — favoritos salvos no `localStorage`
- 🕐 **Continuar assistindo** — histórico local com progresso
- 💀 **Skeleton loading** em todas as telas
- 📱 **100% responsivo** para mobile
- 🌑 **Dark mode** elegante e premium
- 🪟 **Header glassmorphism** transparente que muda ao rolar
- 🎞️ **Animações suaves** com Framer Motion

---

## 🛠️ Tecnologias

| Tecnologia | Versão | Uso |
|---|---|---|
| Next.js | 15.x | Framework principal (App Router) |
| React | 19.x | UI |
| TypeScript | 5.x | Tipagem |
| TailwindCSS | 3.x | Estilos |
| Framer Motion | 11.x | Animações |
| React Icons | 5.x | Ícones |
| Axios | 1.x | Requisições HTTP |
| TMDB API | v3 | Catálogo de filmes/séries |
| VidSrc | — | Player de streaming |

---

## 🚀 Como instalar e rodar

### 1. Clone ou baixe o projeto

```bash
# Se tiver git
git clone <url-do-repo> cineverse
cd cineverse

# Ou descompacte o .zip e entre na pasta
cd cineverse
```

### 2. Instale as dependências

```bash
npm install
```

### 3. Configure a API Key do TMDB

#### 3.1. Crie sua conta no TMDB
Acesse [https://www.themoviedb.org](https://www.themoviedb.org) e crie uma conta gratuita.

#### 3.2. Gere sua API Key
1. Vá em **Conta → Configurações → API**
2. Clique em **Criar** e preencha o formulário (uso pessoal)
3. Copie a **API Key (v3 auth)**

#### 3.3. Crie o arquivo `.env.local`
Na raiz do projeto, crie o arquivo `.env.local`:

```bash
cp .env.local.example .env.local
```

Edite o `.env.local` e adicione sua chave:

```env
NEXT_PUBLIC_TMDB_API_KEY=sua_api_key_aqui
NEXT_PUBLIC_TMDB_BASE_URL=https://api.themoviedb.org/3
NEXT_PUBLIC_TMDB_IMAGE_BASE=https://image.tmdb.org/t/p
```

### 4. Inicie o servidor de desenvolvimento

```bash
npm run dev
```

Acesse **[http://localhost:3000](http://localhost:3000)** 🎉

---

## 📦 Build para produção

```bash
npm run build
npm start
```

---

## 🌐 Deploy na Vercel

1. Crie uma conta em [vercel.com](https://vercel.com)
2. Importe o projeto
3. Em **Environment Variables**, adicione:
   - `NEXT_PUBLIC_TMDB_API_KEY` = sua chave
   - `NEXT_PUBLIC_TMDB_BASE_URL` = `https://api.themoviedb.org/3`
   - `NEXT_PUBLIC_TMDB_IMAGE_BASE` = `https://image.tmdb.org/t/p`
4. Clique em **Deploy**

---

## 📁 Estrutura do Projeto

```
cineverse/
├── src/
│   ├── app/                        # Next.js App Router
│   │   ├── layout.tsx              # Layout raiz (Header + Footer)
│   │   ├── page.tsx                # Página inicial
│   │   ├── loading.tsx             # Loading global
│   │   ├── error.tsx               # Error boundary global
│   │   ├── not-found.tsx           # Página 404
│   │   ├── globals.css             # Estilos globais + Tailwind
│   │   ├── favorites/
│   │   │   └── page.tsx            # Página "Minha Lista"
│   │   ├── movie/[id]/
│   │   │   ├── page.tsx            # Detalhes do filme
│   │   │   ├── loading.tsx
│   │   │   └── error.tsx
│   │   ├── tv/[id]/
│   │   │   ├── page.tsx            # Detalhes da série
│   │   │   ├── loading.tsx
│   │   │   └── error.tsx
│   │   ├── search/
│   │   │   └── page.tsx            # Busca
│   │   └── watch/
│   │       ├── movie/[id]/page.tsx # Player de filmes
│   │       └── tv/[id]/page.tsx    # Player de séries
│   │
│   ├── components/
│   │   ├── layout/
│   │   │   ├── Header.tsx          # Navbar com busca em tempo real
│   │   │   └── Footer.tsx
│   │   ├── ui/
│   │   │   ├── Hero.tsx            # Banner principal com auto-play
│   │   │   ├── MediaRow.tsx        # Linha horizontal de cards
│   │   │   ├── MediaCard.tsx       # Card individual
│   │   │   ├── MediaDetail.tsx     # Página de detalhes completa
│   │   │   ├── ContinueWatching.tsx # Histórico local
│   │   │   ├── FavoritesClient.tsx # Lista de favoritos
│   │   │   ├── SearchClient.tsx    # Busca em tempo real
│   │   │   ├── SkeletonCard.tsx    # Loading skeleton
│   │   │   └── RatingBadge.tsx     # Badge de avaliação
│   │   └── player/
│   │       ├── VidSrcPlayer.tsx    # Player principal (iframe VidSrc)
│   │       ├── TrailerModal.tsx    # Modal YouTube
│   │       ├── EpisodeSelector.tsx # Seletor de episódios
│   │       ├── WatchMovieClient.tsx# Tela de assistir filme
│   │       └── WatchTVClient.tsx   # Tela de assistir série
│   │
│   ├── lib/
│   │   ├── tmdb.ts                 # Funções da API TMDB + axios
│   │   └── storage.ts              # localStorage (favoritos + histórico)
│   │
│   └── types/
│       └── index.ts                # Tipos TypeScript
│
├── public/
│   └── placeholder.jpg             # Imagem placeholder
│
├── .env.local.example              # Exemplo de variáveis de ambiente
├── next.config.ts                  # Config Next.js (domínios de imagem)
├── tailwind.config.ts              # Tema personalizado
├── tsconfig.json
└── package.json
```

---

## 🎮 Como usar

### Navegação
- **Início** — Browse por categorias, Hero com destaques
- **Filmes** — `/search?type=movie`
- **Séries** — `/search?type=tv`
- **Busca** — Clique na lupa no header e busque em tempo real
- **Minha Lista** — Ícone de coração no header

### Assistir
- Clique em **Assistir** em qualquer card ou página de detalhes
- Para séries: navegue entre temporadas/episódios no painel lateral
- Use **Próximo episódio** para avançar automaticamente

### Favoritos
- Clique no botão **+ Minha Lista** em qualquer filme/série
- Acesse em `/favorites`

### Trailer
- Na página de detalhes, clique em **Ver Trailer** (abre modal YouTube)

---

## ⚠️ Avisos Importantes

> **Este projeto é para uso pessoal apenas.**
> - O streaming via VidSrc depende da disponibilidade do serviço externo
> - Alguns conteúdos podem não estar disponíveis no VidSrc
> - Este produto usa a API do TMDB mas não é endossado ou certificado pelo TMDB
> - Todo o conteúdo pertence aos seus respectivos proprietários

---

## 🐛 Solução de Problemas

### "Nenhum filme aparece na tela"
→ Verifique se o `.env.local` existe e tem a `NEXT_PUBLIC_TMDB_API_KEY` correta

### "Player não carrega"
→ O VidSrc é um serviço externo. Tente atualizar a página. Alguns conteúdos podem não estar disponíveis.

### Erro de build TypeScript
→ Rode `npm run lint` para ver erros específicos

### Imagens não carregam
→ Verifique se `next.config.ts` tem `image.tmdb.org` na lista de domínios permitidos

---

## 📝 Licença

Projeto para uso pessoal. Dados fornecidos por [TMDB](https://www.themoviedb.org). Streaming por [VidSrc](https://vidsrc.to).
