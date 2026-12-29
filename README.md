# AM Arquitetura — Portfólio Internacional

Site portfólio minimalista para a **AM Arquitetura** (Moçambique · Portugal · Brasil · Internacional), pronto para publicação imediata no **GitHub Pages** sem necessidade de build ou servidor.

## O que está incluído

- `index.html` — Site completo e autónomo (logótipo e estilos incluídos, filtros por categoria e país, alternador de idiomas **PT / EN / ES**, formulário de contacto e painel de administração oculto).
- `.nojekyll` — Garante que o GitHub Pages serve o site diretamente sem processamento Jekyll.
- `.gitignore` — Regras padrão para ignorar ficheiros temporários e de sistema.
- `CNAME.example` — Exemplo caso pretenda ligar um domínio próprio no futuro (renomeie para `CNAME` e coloque o seu domínio).

## Como publicar no GitHub Pages

### Opção 1 — Pela interface web do GitHub (mais simples)
1. Crie um novo repositório público no GitHub (por exemplo: `am-arquitetura`).
2. Clique em **Add file → Upload files** e envie todos os ficheiros desta pasta (`index.html`, `README.md`, `.nojekyll`, `.gitignore`).
3. Vá a **Settings → Pages**.
4. Em **Source**, escolha **Deploy from a branch**, selecione `main` e `/ (root)`, e clique em **Save**.
5. Em cerca de 1 minuto o site ficará online em `https://SEU-USUARIO.github.io/am-arquitetura/`.

### Opção 2 — Via linha de comandos (Git)
```bash
git init
git add .
git commit -m "Versão inicial do site AM Arquitetura"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/am-arquitetura.git
git push -u origin main
```

## Painel de Administração (Oculto)

O painel de gestão **não aparece** para os visitantes do site. Para abrir:
- Clique **5 vezes rápidas** no logótipo **AM Arquitetura**; ou
- Pressione **`Ctrl + Shift + A`** (Windows/Linux) ou **`Cmd + Shift + A`** (Mac); ou
- Aceda diretamente com **`#admin`** no final do endereço do site.

**Palavra-passe inicial:** `am2026` *(recomenda-se alterar imediatamente em **Definições & Backup**).*

### Nota importante sobre dados e backup
Como o site funciona diretamente no navegador (sem base de dados externa), os projetos, textos e imagens adicionados no painel são guardados no `localStorage` do navegador onde os editou. Use sempre **Exportar Dados (.json)** no separador **Definições & Backup** para guardar uma cópia de segurança ou importar os projetos noutro computador/telemóvel.
