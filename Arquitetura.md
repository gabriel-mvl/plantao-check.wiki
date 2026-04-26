<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Arquitetura</h1>
<h2>Estrutura de arquivos</h2>
<pre><code>plantao-check/
├── index.html              # Tela de login (OTP)
├── app.html                # Aplicação principal
├── sobre.html              # Página sobre o projeto
├── pre-atendimento.html    # Formulário de pré-atendimento
├── manifest.json           # Configuração PWA
├── sw.js                   # Service Worker
├── SECURITY.md             # Política de segurança
├── README.md               # Documentação principal
├── css/
│   └── style.css           # Estilos globais (tema claro/escuro)
├── js/
│   ├── app.js              # Lógica principal
│   ├── auth.js             # Autenticação OTP
│   ├── artigos.js          # Base de dados legislativa
│   ├── checklists.js       # Checklists + referências (REFERENCIAS)
│   ├── pcsp-doc.js         # Motor de documentos oficiais (PCDoc)
│   ├── pcsp-units.js       # Unidades da PCSP
│   ├── quesitos.js         # Quesitos periciais
│   ├── supabase.js         # Integração Supabase
│   └── templates.js        # Modelos de texto (TEMPLATES)
└── icons/
    ├── icon-192.png
    └── icon-512.png
</code></pre>
<hr>
<h2>Motores principais</h2>
<h3>Motor PCDoc (<code>pcsp-doc.js</code>)</h3>
<p>Responsável por todos os documentos oficiais imprimíveis. Cada documento é um objeto registrado em <code>PCSP_DOCS</code>:</p>
<pre><code class="language-js">PCSP_DOCS.meuDocumento = {
  id: 'meuDocumento',
  titulo: 'Nome do Documento',
  subtitulo: 'Subtítulo',
  campos: [
    { id: 'campo1', label: 'Label', placeholder: 'Ex: valor', required: false },
    { id: 'campo2', label: 'Select', type: 'select', options: [...] },
    { id: 'campo3', label: 'Toggle', type: 'toggle' },
  ],
  gerar: function(campos, u) {
    // retorna HTML do corpo do documento
    return '&lt;p&gt;Conteúdo...&lt;/p&gt;';
  }
};
</code></pre>
<p><strong>Tipos de campo suportados:</strong></p>
<ul>
<li><code>text</code> (padrão) — campo de texto livre</li>
<li><code>select</code> — lista suspensa</li>
<li><code>toggle</code> — checkbox on/off</li>
<li><code>radio</code> — botões de opção</li>
<li><code>multiselect</code> — seleção múltipla com checkboxes</li>
<li><code>address</code> — campos de endereço com lookup de CEP (ViaCEP)</li>
</ul>
<p>Documentos com lógica complexa (ex: Troca de Plantão) usam <code>customModal: true</code> e implementam seu próprio modal.</p>
<p>O cabeçalho e rodapé PCSP são gerados automaticamente por <code>_headerHtml(u)</code> e <code>_footerHtml(u)</code> a partir dos dados da unidade selecionada.</p>
<hr>
<h3>Motor de Templates (<code>templates.js</code>)</h3>
<p>Responsável pelos modelos de texto para boletins de ocorrência. Cada template é registrado em <code>TEMPLATES</code>:</p>
<pre><code class="language-js">TEMPLATES.meuTemplate = {
  title: 'Nome do Modelo',
  fields: [
    { id: 'campo1', label: 'Label', placeholder: 'Ex: valor' },
    { id: 'campo2', label: 'Radio', type: 'radio', options: [...] },
    { id: 'campo3', label: 'Condicional', showIf: { field: 'campo2', value: 'sim' } },
  ],
  generate: function(f) {
    // retorna string de texto puro
    return 'Texto gerado com ' + f.campo1;
  }
};
</code></pre>
<p><strong>Recursos:</strong></p>
<ul>
<li><code>showIf</code> — visibilidade condicional de campos</li>
<li><code>renderAsHtml: true</code> — quando o texto gerado contém HTML</li>
<li>Todos os acentos em strings JS usam unicode escapes (<code>\u00e3</code>, <code>\u00e9</code> etc.)</li>
</ul>
<hr>
<h2>Fluxo de autenticação</h2>
<pre><code>[index.html]
    │
    ├─ Usuário informa e-mail .gov.br
    │
    ├─ auth.js chama sendCodeEmail(email, code)
    │       │
    │       └─ POST para Cloudflare Worker
    │                   │
    │                   ├─ tenta Resend API
    │                   └─ fallback: Brevo API
    │
    ├─ Usuário digita código de 6 dígitos
    │
    ├─ auth.js valida código (localStorage)
    │
    └─ Redireciona para app.html
              │
              └─ app.js verifica sessão
                    ├─ válida → renderiza app
                    └─ inválida → redireciona para index.html
</code></pre>
<hr>
<h2>Infraestrutura</h2>

Serviço | Função | Plano
-- | -- | --
GitHub Pages | Hospedagem do frontend | Gratuito
Cloudflare Workers | Proxy de e-mail (esconde chaves de API) | Gratuito (100k req/dia)
Resend | Envio de e-mail transacional (primário) | Gratuito (3.000/mês)
Brevo | Envio de e-mail transacional (fallback) | Gratuito (300/dia)
Supabase | Banco de dados (plantões e histórico) | Gratuito


<hr>
<h2>Service Worker</h2>
<p>O <code>sw.js</code> implementa cache estratégico para funcionamento parcial offline:</p>
<ul>
<li><strong>Arquivos estáticos</strong> (HTML, CSS, JS, ícones): cache-first com fallback para rede</li>
<li><strong>Domínios externos</strong> (Supabase, Resend, Brevo, Cloudflare, CDNs): não interceptados — passam diretamente para o browser</li>
</ul>
<p>A versão do cache é controlada pela constante <code>CACHE_NAME</code>. Ao atualizar, incremente a versão para forçar a reinstalação do SW nos clientes.</p>
<hr>
<h2>Dados e privacidade</h2>
<ul>
<li><strong>Sessão:</strong> armazenada em <code>localStorage</code> com expiração de 8 horas</li>
<li><strong>Plantões:</strong> salvos no Supabase por e-mail do usuário</li>
<li><strong>Pendências OTP:</strong> armazenadas temporariamente em <code>localStorage</code> (expiram em 15 minutos)</li>
<li><strong>Documentos e textos gerados:</strong> não são armazenados em nenhum servidor — ficam apenas no dispositivo do usuário</li>
</ul></body></html><!--EndFragment-->
</body>
</html>