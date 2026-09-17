# Sistema ERP (Protótipo)

Protótipo de tela de um sistema de gestão comercial genérico, feito com **HTML, CSS e JavaScript puro** (sem framework). O objetivo é mostrar como seria a interface de um ERP: tela de login, menu principal e telas de cadastro (categorias, clientes, produtos e usuários).

> ⚠️ **Este projeto é apenas um protótipo visual.** Não existe conexão com banco de dados nem com um servidor. Nenhuma informação digitada é salva de verdade — os dados somem quando a página é atualizada.

## Telas do sistema

| Arquivo | O que é |
|---|---|
| `index.html` | Tela de login |
| `esqueci-senha.html` | Tela de recuperação de senha |
| `menu.html` | Painel inicial, com acesso rápido aos módulos |
| `categorias.html` | Cadastro de categorias |
| `clientes.html` | Cadastro de clientes |
| `produtos.html` | Cadastro de produtos |
| `usuarios.html` | Cadastro de usuários |
| `style.css` | Estilo visual usado por todas as telas |

## Como funciona (por dentro)

Como não há banco de dados, cada formulário usa um pequeno script no próprio arquivo `.html` só para simular o comportamento:

- Nos cadastros (categorias, clientes, produtos, usuários), ao clicar em **Gravar** aparece a mensagem "gravado com sucesso" — mas nada é realmente salvo em lugar nenhum.
- Na tela de **login**, o botão **Entrar** apenas leva para o `menu.html`, sem checar usuário e senha.
- Na tela de **Esqueci minha senha**, o script só confere se os dois campos de senha digitados são iguais.

## Como visualizar

Basta abrir o arquivo `index.html` em qualquer navegador. Como as páginas se ligam por links relativos (`href="menu.html"`, por exemplo), é importante manter todos os arquivos na mesma pasta.

## Próximos passos (sugestão)

Para deixar de ser um protótipo e virar um sistema funcional, os próximos passos seriam:
- Conectar os formulários a um banco de dados real (ex: Supabase, Firebase, MySQL);
- Guardar e validar usuário/senha de verdade no login;
- Impedir o acesso às telas internas sem login (autenticação).
