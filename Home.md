<html>
<body>
<!--StartFragment--><html><head></head><body><h1>PlantãoCheck — Wiki</h1>
<p>Bem-vindo à documentação do <strong>PlantãoCheck</strong>, uma ferramenta de apoio ao plantão policial desenvolvida por e para profissionais da segurança pública.</p>
<hr>
<h2>Navegação rápida</h2>

Página | Conteúdo
-- | --
Visão Geral | O que é o app, para quem é, como funciona
Arquitetura | Estrutura de arquivos, motores, fluxo de dados
Deploy e Configuração | Como hospedar, configurar e atualizar
Guia de Contribuição | Como contribuir com código, bugs ou sugestões
Changelog | Histórico de versões e mudanças


<hr>
<h2>Visão rápida</h2>
<p>O PlantãoCheck é uma <strong>Progressive Web App (PWA)</strong> construída com HTML, CSS e JavaScript puro, sem frameworks. É hospedada no GitHub Pages e não requer backend próprio — a autenticação é feita via código OTP enviado por e-mail, e os dados de plantão são armazenados no Supabase.</p>
<h3>Stack</h3>
<pre><code>Frontend    → HTML + CSS + JS (sem frameworks)
Hospedagem  → GitHub Pages
Auth        → OTP via e-mail (Cloudflare Worker → Resend/Brevo)
Banco       → Supabase
PWA         → Service Worker + Web App Manifest
</code></pre>
<h3>Acesso</h3>
<p>O app está disponível em:</p>
<ul>
<li><strong>Domínio próprio:</strong> https://plantaocheck.com.br</li>
<li><strong>GitHub Pages:</strong> https://gabriel-mvl.github.io/plantao-check</li>
</ul>
<p>O acesso é restrito a e-mails com domínio <code>.gov.br</code>.</p>
<hr>
<h2>Licença</h2>
<p>MIT — veja o arquivo <a href="https://claude.ai/blob/main/LICENSE">LICENSE</a> para detalhes.</p></body></html><!--EndFragment-->
</body>
</html># PlantãoCheck — Wiki

Bem-vindo à documentação do **PlantãoCheck**, uma ferramenta de apoio ao plantão policial desenvolvida por e para profissionais da segurança pública.

---

## Navegação rápida

| Página | Conteúdo |
|--------|----------|
| [[Visão Geral](https://claude.ai/chat/Vis%C3%A3o-Geral)](Visão-Geral) | O que é o app, para quem é, como funciona |
| [[Arquitetura](https://claude.ai/chat/Arquitetura)](Arquitetura) | Estrutura de arquivos, motores, fluxo de dados |
| [[Deploy e Configuração](https://claude.ai/chat/Deploy-e-Configura%C3%A7%C3%A3o)](Deploy-e-Configuração) | Como hospedar, configurar e atualizar |
| [[Guia de Contribuição](https://claude.ai/chat/Contribui%C3%A7%C3%A3o)](Contribuição) | Como contribuir com código, bugs ou sugestões |
| [[Changelog](https://claude.ai/chat/Changelog)](Changelog) | Histórico de versões e mudanças |

---

## Visão rápida

O PlantãoCheck é uma **Progressive Web App (PWA)** construída com HTML, CSS e JavaScript puro, sem frameworks. É hospedada no GitHub Pages e não requer backend próprio — a autenticação é feita via código OTP enviado por e-mail, e os dados de plantão são armazenados no Supabase.

### Stack

```
Frontend    → HTML + CSS + JS (sem frameworks)
Hospedagem  → GitHub Pages
Auth        → OTP via e-mail (Cloudflare Worker → Resend/Brevo)
Banco       → Supabase
PWA         → Service Worker + Web App Manifest
```

### Acesso

O app está disponível em:
- **Domínio próprio:** https://plantaocheck.com.br
- **GitHub Pages:** https://gabriel-mvl.github.io/plantao-check

O acesso é restrito a e-mails com domínio `.gov.br`.

---

## Licença

MIT — veja o arquivo [[LICENSE](https://claude.ai/blob/main/LICENSE)](../blob/main/LICENSE) para detalhes.