# Líder Treinamento e Consultoria - Segurança e Medicina do Trabalho

Website institucional moderno para a **Líder Treinamento e Consultoria**, focado em serviços de Segurança do Trabalho, Medicina Ocupacional, Treinamentos em Normas Regulamentadoras (NRs) e Gestão de Eventos para o e-Social (S-2210, S-2220, S-2240).

---

## 🚀 Tecnologias Utilizadas

- **React 19**
- **Vite 6**
- **TypeScript**
- **Tailwind CSS v4**
- **Lucide React** (Ícones)
- **Motion** (Animações suaves)

---

## 📦 Como Rodar Localmente

1. Clone o repositório:
```bash
git clone <URL_DO_REPOSITORIO>
cd lider-treinamento-consultoria
```

2. Instale as dependências:
```bash
npm install
```

3. Inicie o servidor de desenvolvimento:
```bash
npm run dev
```

4. Acesse `http://localhost:3000` no seu navegador.

---

## 📤 Como Subir para o GitHub

Caso vá criar o repositório do zero na sua conta do GitHub:

1. Crie um novo repositório no GitHub (ex: `lider-treinamento-consultoria`).
2. No terminal do seu projeto local:

```bash
git init
git add .
git commit -m "feat: site institucional completo da Líder Treinamento e Consultoria"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/lider-treinamento-consultoria.git
git push -u origin main
```

*(Dica: Você também pode usar a função de **Export / GitHub Export** diretamente na interface do AI Studio se preferir).*

---

## ⚡ Como Fazer Deploy na Vercel

O projeto já possui o arquivo `vercel.json` configurado para garantir compatibilidade total e roteamento correto no ecossistema da Vercel.

1. Acesse **[vercel.com](https://vercel.com/)** e faça login (pode usar sua conta do GitHub).
2. Clique no botão **"Add New..."** > **"Project"**.
3. Selecione o repositório `lider-treinamento-consultoria` da sua conta do GitHub.
4. A Vercel detectará automaticamente as configurações:
   - **Framework Preset**: Vite
   - **Build Command**: `npm run build`
   - **Output Directory**: `dist`
5. Clique em **"Deploy"**.

Em menos de 1 minuto, seu site estará no ar com HTTPS gratuito e performance otimizada!
