# Neide Guimarães Imóveis — Site Premium

Website premium desenvolvido com Next.js 14+ (App Router) e Tailwind CSS, com gerenciamento de conteúdo via Decap CMS.

---

## 🚀 Tecnologias
- Framework: Next.js 14 (App Router)
- Estilização: Tailwind CSS
- CMS: Decap CMS (antigo Netlify CMS)
- Conteúdo: Markdown (filesystem)
- Ícones: Google Material Icons
- Fontes: DM Sans & Playfair Display

---

## 🛠️ Instalação e Execução Local

Instale as dependências:
```bash
npm install
Execute o servidor de desenvolvimento:

bash
Copiar código
npm run dev
Acesse:

Site: http://localhost:3000

Admin: http://localhost:3000/admin

📦 Deploy (Produção)
Este projeto foi configurado para Netlify, garantindo compatibilidade total com o Decap CMS (Git Gateway).

Passo a passo:
Suba este código para um repositório no GitHub.

Crie uma conta na Netlify.

Clique em Add new site → Import an existing project.

Conecte ao GitHub e selecione o repositório.

Build:
Build command: npm run build

Publish directory: .next

Aceite o plugin Next.js Runtime se o Netlify sugerir.

🔐 Configuração do CMS (Netlify Identity)
Vá em Site Configuration → Identity

Clique em Enable Identity

Em Registration preferences, use Invite only (recomendado)

Em Services → Git Gateway, clique em Enable

Acesse:

arduino
Copiar código
https://seusite.netlify.app/admin
📝 Gerenciamento de Conteúdo
Gerenciável via /admin:

Home — textos e imagens editáveis com layout protegido

Sobre

Contato

Imóveis — cadastro completo (venda/aluguel)

Depoimentos

Configurações Globais — telefone, WhatsApp, CRECI, cidade

📂 Estrutura Importante
src/app — rotas e páginas

src/components — componentes reutilizáveis

content — conteúdo Markdown (banco de dados)

public/uploads — imagens do CMS

public/admin — configuração do Decap CMS

Desenvolvido para Neide Guimarães Imóveis.
