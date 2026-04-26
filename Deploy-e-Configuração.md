<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Deploy e Configuração</h1>
<h2>Requisitos</h2>
<p>Nenhuma dependência de build ou instalação local. O projeto é HTML/CSS/JS puro — basta um editor de texto e acesso ao GitHub.</p>
<hr>
<h2>Hospedagem no GitHub Pages</h2>
<ol>
<li>Faça um fork ou clone do repositório</li>
<li>Vá em <strong>Settings → Pages</strong></li>
<li>Em <strong>Source</strong>, selecione <code>Deploy from a branch</code> → branch <code>main</code> → pasta <code>/ (root)</code></li>
<li>O app ficará disponível em <code>https://SEU-USUARIO.github.io/plantao-check/</code></li>
</ol>
<h3>Domínio personalizado</h3>
<p>Para usar um domínio próprio (ex: <code>plantaocheck.com.br</code>):</p>
<ol>
<li>Em <strong>Settings → Pages → Custom domain</strong>, insira seu domínio</li>
<li>No DNS do seu domínio, adicione:</li>
</ol>

Tipo | Nome | Valor
-- | -- | --
A | @ | 185.199.108.153
A | @ | 185.199.109.153
A | @ | 185.199.110.153
A | @ | 185.199.111.153
CNAME | www | SEU-USUARIO.github.io


<ol start="3">
<li>Aguarde a propagação e marque <strong>Enforce HTTPS</strong> no GitHub</li>
</ol>
<hr>
<h2>Configuração do Cloudflare Worker</h2>
<p>O Worker atua como proxy de e-mail, mantendo as chaves de API fora do repositório.</p>
<h3>1. Criar o Worker</h3>
<ol>
<li>Acesse <a href="https://dash.cloudflare.com/">dash.cloudflare.com</a> → <strong>Workers &amp; Pages → Create</strong></li>
<li>Escolha <strong>Start with Hello World</strong></li>
<li>Dê o nome <code>plantaocheck-email</code> e clique em <strong>Deploy</strong></li>
<li>Em <strong>Settings → Variables and Secrets</strong>, adicione:
<ul>
<li><code>RESEND_API_KEY</code> (secret) — chave da API do Resend</li>
<li><code>BREVO_API_KEY</code> (secret) — chave da API do Brevo (fallback)</li>
</ul>
</li>
</ol>
<h3>2. Código do Worker</h3>
<p>Substitua o código padrão pelo código disponível na <a href="https://claude.ai/blob/main/README.md#cloudflare-worker">documentação do projeto</a>.</p>
<blockquote>
<p><strong>Importante:</strong> atualize o valor de <code>Access-Control-Allow-Origin</code> para o domínio do seu deploy.</p>
</blockquote>
<hr>
<h2>Configuração do Resend</h2>
<ol>
<li>Crie uma conta em <a href="https://resend.com/">resend.com</a></li>
<li>Adicione e verifique seu domínio em <strong>Domains</strong></li>
<li>Gere uma API Key em <strong>API Keys</strong></li>
<li>Adicione a chave como secret <code>RESEND_API_KEY</code> no Cloudflare Worker</li>
</ol>
<hr>
<h2>Configuração do Brevo (fallback)</h2>
<ol>
<li>Crie uma conta em <a href="https://app.brevo.com/">app.brevo.com</a></li>
<li>Adicione e verifique seu domínio em <strong>Senders, Domains &amp; IPs → Domains</strong></li>
<li>Crie um remetente verificado em <strong>Senders</strong></li>
<li>Gere uma API Key em <strong>SMTP &amp; API → API Keys</strong></li>
<li>Adicione a chave como secret <code>BREVO_API_KEY</code> no Cloudflare Worker</li>
</ol>
<hr>
<h2>Configuração do Supabase</h2>
<ol>
<li>Crie um projeto em <a href="https://supabase.com/">supabase.com</a></li>
<li>Copie a <strong>URL</strong> e a <strong>anon key</strong> do projeto</li>
<li>Edite o arquivo <code>js/supabase.js</code> e substitua as credenciais</li>
<li>Configure as tabelas conforme o schema do projeto</li>
</ol>
<hr>
<h2>Configuração da autenticação</h2>
<p>Em <code>js/auth.js</code>, a única configuração necessária é a URL do Cloudflare Worker:</p>
<pre><code class="language-js">const WORKER_URL = 'https://plantaocheck-email.SEU-SUBDOMINIO.workers.dev';
</code></pre>
<hr>
<h2>Atualizando o app</h2>
<p>Todo push para a branch <code>main</code> dispara o deploy automático no GitHub Pages. Não há processo de build.</p>
<h3>Após atualizações significativas</h3>
<p>Incremente a versão do cache no <code>sw.js</code> para forçar a reinstalação nos clientes:</p>
<pre><code class="language-js">const CACHE_NAME   = 'plantaocheck-v11'; // incrementar
const CACHE_STATIC = 'plantaocheck-static-v11';
</code></pre></body></html><!--EndFragment-->
</body>
</html># Deploy e Configuração

## Requisitos

Nenhuma dependência de build ou instalação local. O projeto é HTML/CSS/JS puro — basta um editor de texto e acesso ao GitHub.

---

## Hospedagem no GitHub Pages

1. Faça um fork ou clone do repositório
2. Vá em **Settings → Pages**
3. Em **Source**, selecione `Deploy from a branch` → branch `main` → pasta `/ (root)`
4. O app ficará disponível em `https://SEU-USUARIO.github.io/plantao-check/`

### Domínio personalizado

Para usar um domínio próprio (ex: `plantaocheck.com.br`):

1. Em **Settings → Pages → Custom domain**, insira seu domínio
2. No DNS do seu domínio, adicione:

| Tipo | Nome | Valor |
|------|------|-------|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | SEU-USUARIO.github.io |

3. Aguarde a propagação e marque **Enforce HTTPS** no GitHub

---

## Configuração do Cloudflare Worker

O Worker atua como proxy de e-mail, mantendo as chaves de API fora do repositório.

### 1. Criar o Worker

1. Acesse [[dash.cloudflare.com](https://dash.cloudflare.com/)](https://dash.cloudflare.com) → **Workers & Pages → Create**
2. Escolha **Start with Hello World**
3. Dê o nome `plantaocheck-email` e clique em **Deploy**
4. Em **Settings → Variables and Secrets**, adicione:
   - `RESEND_API_KEY` (secret) — chave da API do Resend
   - `BREVO_API_KEY` (secret) — chave da API do Brevo (fallback)

### 2. Código do Worker

Substitua o código padrão pelo código disponível na [[documentação do projeto](https://claude.ai/blob/main/README.md#cloudflare-worker)](../blob/main/README.md#cloudflare-worker).

> **Importante:** atualize o valor de `Access-Control-Allow-Origin` para o domínio do seu deploy.

---

## Configuração do Resend

1. Crie uma conta em [[resend.com](https://resend.com/)](https://resend.com)
2. Adicione e verifique seu domínio em **Domains**
3. Gere uma API Key em **API Keys**
4. Adicione a chave como secret `RESEND_API_KEY` no Cloudflare Worker

---

## Configuração do Brevo (fallback)

1. Crie uma conta em [[app.brevo.com](https://app.brevo.com/)](https://app.brevo.com)
2. Adicione e verifique seu domínio em **Senders, Domains & IPs → Domains**
3. Crie um remetente verificado em **Senders**
4. Gere uma API Key em **SMTP & API → API Keys**
5. Adicione a chave como secret `BREVO_API_KEY` no Cloudflare Worker

---

## Configuração do Supabase

1. Crie um projeto em [[supabase.com](https://supabase.com/)](https://supabase.com)
2. Copie a **URL** e a **anon key** do projeto
3. Edite o arquivo `js/supabase.js` e substitua as credenciais
4. Configure as tabelas conforme o schema do projeto

---

## Configuração da autenticação

Em `js/auth.js`, a única configuração necessária é a URL do Cloudflare Worker:

```js
const WORKER_URL = 'https://plantaocheck-email.SEU-SUBDOMINIO.workers.dev';
```

---

## Atualizando o app

Todo push para a branch `main` dispara o deploy automático no GitHub Pages. Não há processo de build.

### Após atualizações significativas

Incremente a versão do cache no `sw.js` para forçar a reinstalação nos clientes:

```js
const CACHE_NAME   = 'plantaocheck-v11'; // incrementar
const CACHE_STATIC = 'plantaocheck-static-v11';
```