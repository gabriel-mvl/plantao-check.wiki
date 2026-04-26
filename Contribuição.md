# Guia de Contribuição

Obrigado pelo interesse em contribuir com o PlantãoCheck! Este é um projeto de código aberto mantido por um desenvolvedor individual, então toda ajuda é bem-vinda.

---

## Como contribuir

### Reportando bugs

1. Verifique se o bug já foi reportado nas [[Issues](https://claude.ai/issues)](../../issues)
2. Se não, abra uma nova issue com:
   - Descrição clara do problema
   - Passos para reproduzir
   - Comportamento esperado vs. comportamento atual
   - Screenshot se aplicável
   - Dispositivo e browser usados

### Sugerindo funcionalidades

Abra uma issue com o label `enhancement` descrevendo:
- O problema que a funcionalidade resolveria
- Como você imagina que funcionaria
- Se é algo específico da PCSP ou geral para agentes de segurança pública

### Contribuindo com código

1. Faça um fork do repositório
2. Crie uma branch para sua feature: `git checkout -b feature/nome-da-feature`
3. Faça suas alterações seguindo as convenções abaixo
4. Teste localmente abrindo o `app.html` diretamente no browser (ou via Live Server)
5. Abra um Pull Request descrevendo o que foi feito e por quê

---

## Convenções de código

### JavaScript

- **Sem frameworks** — o projeto usa JS puro para manter a leveza e a simplicidade
- **`var` em vez de `const/let`** nos arquivos de dados globais (`templates.js`, `checklists.js`) para garantir escopo global no browser sem módulos ES
- **Unicode escapes** para acentos em strings JS: `\u00e3` (ã), `\u00e9` (é), `\u00e7` (ç) etc. — evita problemas de encoding
- **Funções prefixadas** por módulo: `berm_`, `bera_`, `beri_` etc. para evitar colisões

### Motor PCDoc

Ao adicionar um novo documento:

```js
PCSP_DOCS.meuDoc = {
  id: 'meuDoc',
  icone: '📄',
  titulo: 'Nome do Documento',
  subtitulo: 'Subtítulo opcional',
  campos: [
    { id: 'campo1', label: 'Label', placeholder: 'Exemplo', required: false },
  ],
  gerar: function(campos, u) {
    return '<p>Corpo do documento em HTML.</p>';
  },
};
```

- A função `gerar` deve retornar **apenas o corpo** — cabeçalho e rodapé são gerados automaticamente
- Campos opcionais devem ter `required: false`
- Use `PCDoc._docHtml(u, titulo, corpo)` somente se precisar sobrescrever o layout padrão

### Motor de Templates

Ao adicionar um novo modelo de texto:

```js
TEMPLATES.meuTemplate = {
  title: 'Nome do Modelo',
  fields: [
    { id: 'campo', label: 'Label', placeholder: 'Exemplo' },
  ],
  generate: function(f) {
    return 'Texto gerado: ' + (f.campo || '[...]');
  },
};
```

- A função `generate` deve retornar **texto puro** (sem HTML)
- Campos não preenchidos devem retornar `[...]`
- Use `showIf: { field: 'id', value: 'valor' }` para visibilidade condicional

### CSS

- Estilos globais em `css/style.css` usando variáveis CSS (`--accent`, `--bg-card` etc.)
- Estilos específicos de documentos impressos devem ser **inline** no HTML gerado (para garantir fidelidade na impressão)
- Suporte obrigatório aos temas claro e escuro via variáveis

---

## O que não aceito

- Dependências externas sem discussão prévia (o projeto é propositalmente sem npm/bundler)
- Alterações no conteúdo jurídico (artigos, quesitos, templates) sem referência à norma oficial
- Dados reais de ocorrências ou pessoas nos exemplos de código

---

## Dúvidas

Abra uma issue com o label `question` ou entre em contato pelo e-mail disponível no perfil do GitHub.