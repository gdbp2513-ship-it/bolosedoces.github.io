# 🚀 Como colocar o site Bolos e Doces Deiia Cakes no GitHub e online

## Passo 1: Criar conta no GitHub

1. Acesse: https://github.com/signup
2. Preencha:
   - **Email**: Seu email
   - **Senha**: Crie uma senha segura
   - **Nome de usuário**: Ex: `deiacakes` ou `bolosdeiiacakes`
3. Confirme o email

## Passo 2: Criar repositório no GitHub

1. Acesse: https://github.com/new
2. Preencha:
   - **Repository name**: `bolos-deiia-cakes`
   - **Description**: `Site oficial da Bolos e Doces Deiia Cakes`
   - Marque: **Public** ✅
   - **NÃO** marque "Add README" (já temos um)
3. Clique em **Create repository**

## Passo 3: Enviar código para GitHub

Após criar o repositório, o GitHub mostrará uma página com comandos. **Copie e cole estes comandos no PowerShell** (substitua `SEU-USUARIO` pelo seu usuário do GitHub):

```powershell
# Adicionar repositório remoto
git remote add origin https://github.com/SEU-USUARIO/bolos-deiia-cakes.git

# Renomear branch para main
git branch -M main

# Enviar código
git push -u origin main
```

**Exemplo com usuário `deiacakes`:**
```powershell
git remote add origin https://github.com/deiacakes/bolos-deiia-cakes.git
git branch -M main
git push -u origin main
```

O GitHub pedirá login:
- **Username**: Seu usuário do GitHub
- **Password**: Use um **Personal Access Token** (não a senha)

### Como criar Personal Access Token:

1. Acesse: https://github.com/settings/tokens
2. Clique em **Generate new token (classic)**
3. Nome: `Bolos Deiia Cakes`
4. Marque: `repo` (todas as opções)
5. Clique em **Generate token**
6. **COPIE O TOKEN** (só aparece uma vez!)
7. Use esse token como senha no PowerShell

## Passo 4: Publicar site online (GRÁTIS)

### Opção A: Vercel (Recomendado) ⚡

1. Acesse: https://vercel.com/signup
2. Clique em **Continue with GitHub**
3. Autorize o Vercel
4. Clique em **Import Project**
5. Selecione o repositório `bolos-deiia-cakes`
6. Clique em **Deploy**

**Pronto!** Em 1 minuto seu site estará em:
`https://bolos-deiia-cakes.vercel.app`

### Opção B: Netlify 🌐

1. Acesse: https://app.netlify.com
2. Clique em **Add new site** → **Import an existing project**
3. Escolha **GitHub**
4. Selecione `bolos-deiia-cakes`
5. Clique em **Deploy**

**Pronto!** Seu site estará em:
`https://bolos-deiia-cakes.netlify.app`

### Opção C: GitHub Pages 📄

1. No repositório GitHub, vá em **Settings**
2. No menu lateral, clique em **Pages**
3. Em **Source**, selecione: `main` branch
4. Clique em **Save**

**Pronto!** Seu site estará em:
`https://SEU-USUARIO.github.io/bolos-deiia-cakes`

## Passo 5: Domínio próprio (Opcional)

### Registrar domínio:
- **Registro.br**: https://registro.br (para .com.br) - R$ 40/ano
- **GoDaddy**: https://godaddy.com.br
- **HostGator**: https://hostgator.com.br

### Conectar domínio ao Vercel/Netlify:

**No Vercel:**
1. Vá em **Settings** → **Domains**
2. Adicione: `deiacakes.com.br`
3. Configure os DNS no Registro.br conforme instruções

**No Netlify:**
1. Vá em **Domain settings**
2. Clique em **Add custom domain**
3. Siga as instruções de DNS

## 📋 Checklist final

Antes de colocar online, verifique:

- ✅ Todas as 9 fotos de bolos estão na pasta
- ✅ WhatsApp: (19) 99799-0976 está correto
- ✅ WhatsApp Curso: (19) 99930-9131 está correto
- ✅ Email: gdbp2513@gmail.com está correto
- ✅ Instagram: @deiia_cakes está correto
- ✅ Favicon aparece na aba do navegador
- ✅ Botões flutuantes funcionam
- ✅ Mapa está correto (Jardim Ouro Verde, Campinas)
- ✅ Todos os links abrem em nova aba

## 🆘 Problemas comuns

**Erro ao fazer push:**
- Use Personal Access Token em vez de senha
- Verifique se o repositório está público

**Site não aparece:**
- Aguarde 5-10 minutos para propagar
- Limpe o cache do navegador (Ctrl + F5)

**Fotos não aparecem:**
- Verifique se os nomes estão corretos: bolo1.jpg até bolo10.jpg
- Não use vírgula no nome: bolo10.jpg (não bolo10,jpg)

## 📱 Testar site

Depois de publicar, teste:
1. Abra no celular e computador
2. Clique em todos os botões de WhatsApp
3. Teste o botão do Instagram
4. Verifique o mapa
5. Teste os botões flutuantes

## 💡 Dicas

- O site atualizará automaticamente quando você fizer push no GitHub
- Você pode editar direto no GitHub (não recomendado)
- Mantenha backups das fotos originais
- Compartilhe o link nas redes sociais

---

**🎉 Parabéns! Seu site estará online e acessível do mundo todo!**

**Precisa de ajuda?** Entre em contato comigo através do histórico desta conversa.
