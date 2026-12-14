# Portfólio profissional — Jean Barbosa

Site estático em HTML e CSS, preparado para publicação no GitHub Pages. O conteúdo foi baseado no perfil e nos projetos públicos de [JTBCode86](https://github.com/JTBCode86).

## Visualizar

Abra `index.html` no navegador. Não há dependências de instalação ou etapa de compilação. As fontes são carregadas do Google Fonts; fontes locais alternativas são usadas caso não estejam disponíveis.

## Publicar no GitHub Pages

1. No GitHub, crie um repositório **público** chamado `JTBCode86.github.io`, sem inicializá-lo com README, licença ou `.gitignore`.
2. No PowerShell, dentro desta pasta, execute:

   ```powershell
   git init -b main
   git add index.html style.css README.md
   git commit -m "Create professional portfolio"
   git remote add origin https://github.com/JTBCode86/JTBCode86.github.io.git
   git push -u origin main
   ```

3. No repositório, acesse **Settings → Pages**. Em **Build and deployment**, selecione **Deploy from a branch**, escolha a branch `main` e a pasta `/ (root)` e salve.
4. Aguarde a publicação e acesse <https://jtbcode86.github.io/>. A aba **Actions** e a página **Settings → Pages** mostram o andamento e possíveis erros.

Se o repositório já existir, não o sobrescreva: integre estes arquivos ao conteúdo existente antes de enviar as alterações. A publicação depende das permissões da conta e das configurações do GitHub Pages.
