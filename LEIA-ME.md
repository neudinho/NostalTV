# NostalTV hospedada — GitHub + Netlify (atualiza sozinha)

Arquivos desta pasta:
- `index.html` — a NostalTV completa em um arquivo só
- `netlify.toml` — faz o celular sempre buscar a versão mais nova (sem cache velho)

## Passo a passo no celular (uma vez só)

### 1. Criar o repositório no GitHub
1. Abra github.com e entre na sua conta
2. Toque no `+` e em "New repository"
3. Nome: `nostaltv` — deixe Public — toque em "Create repository"
4. Toque em "uploading an existing file"
5. Envie o `index.html` e o `netlify.toml` desta pasta
6. Toque em "Commit changes"

### 2. Ligar o Netlify no GitHub
1. Abra app.netlify.com e entre (pode entrar com o GitHub)
2. Toque em "Add new site" > "Import an existing project" > "GitHub"
3. Autorize e escolha o repositório `nostaltv`
4. Não mude nada nas configurações — toque em "Deploy"
5. Em cerca de 1 minuto sai o link, tipo `https://nostaltv-123.netlify.app`
6. Em "Site configuration" > "Change site name", troque para um nome seu, ex.: `nostaltv-penaforte`

### 3. Como atualizar depois (automático)
1. Altere o `index.html` no GitHub (ou me peça a alteração aqui e eu te mando o arquivo novo)
2. Salve com "Commit changes"
3. O Netlify publica sozinho em cerca de 1 minuto
4. Quem abrir o link já vê a versão nova — ninguém reinstala nada

### Ícone na tela inicial (igual a app)
1. Abra o link no Chrome do celular
2. Toque nos três pontinhos > "Adicionar à tela inicial"
3. Pronto: abre igual a app e atualiza sozinho ao abrir

## Avisos honestos
- Precisa de internet para abrir e atualizar
- Os vídeos continuam vindo do YouTube, igual a agora
- Se um dia quiser, dá para colocar um domínio próprio (pago) no lugar do endereço do Netlify
