# Neide Guimarães Imóveis - Site Premium

Website premium desenvolvido com **Next.js 14+ (App Router)** e **Tailwind CSS**, com gerenciamento de conteúdo via **Decap CMS**.

## 🚀 Tecnologias

- **Framework:** Next.js 14 (App Router)
- **Estilização:** Tailwind CSS
- **CMS:** Decap CMS (antigo Netlify CMS)
- **Conteúdo:** Markdown (filesystem)
- **Ícones:** Google Material Icons
- **Fontes:** DM Sans & Playfair Display

## 🛠️ Instalação e Execução Local

1. **Instale as dependências:**
   ```bash
   npm install
   ```

2. **Execute o servidor de desenvolvimento:**
   ```bash
   npm run dev
   ```

3. **Acesse:**
   - Site: [http://localhost:3000](http://localhost:3000)
   - Painel Admin: [http://localhost:3000/admin](http://localhost:3000/admin) (em produção requer autenticação)

## 📦 Deploy (Produção)

Este projeto foi configurado para ser implantado preferencialmente na **Netlify** para compatibilidade total com o Decap CMS (Git Gateway).

### Passo a Passo no Netlify:

1. Suba este código para um repositório no **GitHub**.
2. Crie uma conta na [Netlify](https://www.netlify.com/).
3. Clique em **"Add new site"** > **"Import an existing project"**.
4. Conecte ao seu GitHub e selecione o repositório `neide-guimaraes-imoveis`.
5. **Configurações de Build:**
   - **Build command:** `npm run build`
   - **Publish directory:** `.next` (ou deixe o padrão do Netlify detectar `out` ou `.next` automaticamente)
   
   *Nota: Se o Netlify sugerir o plugin "Next.js Runtime", aceite-o.*

6. **Configurar Identidade (Login do CMS):**
   - Após o site ser criado, vá em **Site Configuration** > **Identity**.
   - Clique em **"Enable Identity"**.
   - Em **Registration preferences**, deixe como "Invite only" (para segurança) ou "Open" se preferir.
   - Vá em **Services** > **Git Gateway** e clique em **"Enable Git Gateway"**.

7. **Acessando o Admin:**
   - Acesse `seu-site.netlify.app/admin`.
   - Você precisará convidar a si mesmo via aba Identity se definiu "Invite only".

## 📝 Gerenciamento de Conteúdo

O site possui as seguintes coleções configuráveis via `/admin`:

- **Páginas:** Home, Sobre, Contato (textos, imagens, SEO).
- **Imóveis:** Cadastro completo de imóveis (venda/aluguel).
- **Depoimentos:** Adicionar/Remover avaliações de clientes.
- **Configurações Globais:** Telefone, WhatsApp, CRECI, Cidade Padrão.

## 📂 Estrutura de Pastas Importantes

- `src/app`: Rotas e páginas do Next.js.
- `src/components`: Componentes React reutilizáveis.
- `content`: Arquivos Markdown gerados pelo CMS (banco de dados).
- `public/uploads`: Imagens enviadas pelo CMS.
- `public/admin`: Configuração do Decap CMS (`config.yml`).

---
Desenvolvido para Neide Guimarães Imóveis.
