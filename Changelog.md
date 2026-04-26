# Changelog

Todas as mudanças relevantes do projeto são documentadas aqui.

O formato segue [[Keep a Changelog](https://keepachangelog.com/pt-BR/1.0.0/)](https://keepachangelog.com/pt-BR/1.0.0/).

---

## [Não lançado]

### Em desenvolvimento
- Sessão de 15 dias para usuários com PWA instalado
- Auto de Exibição e Apreensão (documento PCDoc)
- Requisição de Corpo de Delito (documento PCDoc)
- Declaração de Ausência de Lesões (documento PCDoc)
- Termo de Entrega de Menor (documento PCDoc)
- Autorização de Busca Pessoal (documento PCDoc)
- Autorização de Busca em Veículo (documento PCDoc)
- Busca global no app
- Histórico de documentos gerados (localStorage)

---

## [1.1.0] — Abril 2026

### Adicionado
- **FONAR** — Formulário Nacional de Avaliação de Risco (Resolução Conjunta CNJ/CNMP nº 5/2020) com 27 perguntas, 4 blocos temáticos, cabeçalho oficial PCSP e rodapé institucional
- **Página "Sobre"** com apresentação do projeto, funcionalidades, informações sobre o desenvolvedor e link para o repositório
- **Política de segurança** (`SECURITY.md`) com instruções para reporte responsável de vulnerabilidades
- **Wiki** do projeto no GitHub com documentação completa
- **Domínio próprio** `plantaocheck.com.br` configurado no GitHub Pages
- **Remetente de e-mail com domínio próprio** `noreply@plantaocheck.com.br`

### Melhorado
- **Autenticação** migrada de EmailJS para Resend (primário) + Brevo (fallback) via Cloudflare Worker, eliminando problemas de CORS e melhorando a velocidade de entrega
- **FONAR** — espaçamento interno reduzido para melhor aproveitamento da página impressa; `page-break-inside: avoid` nas perguntas e no rodapé
- **Representação Criminal** — novo fluxo com 3 caminhos: representa agora / não representa + autoria conhecida / não representa + autoria desconhecida
- **Fotografias de Lesões** — dois caminhos: lesões aparentes (autoriza fotografação) ou sem lesões (prejudicada + orientação IML)
- **Vida Pregressa** — campos fechados convertidos para radio buttons; opção "outros" em "onde reside" com campo de texto livre; botão de compartilhamento via WhatsApp
- **Desaparecimento** — ícone atualizado para 🫥
- **Todos os documentos** — `page-break-inside: avoid` no rodapé da unidade para evitar quebra de página indesejada

### Corrigido
- Loop de redirecionamento entre `index.html` e `app.html` causado por script de redirect incondicional
- Acentuação incorreta nos modelos de texto (NÃO sem til nos radio buttons)
- Botão "Gerar documento" do FONAR não funcionava

---

## [1.0.0] — Janeiro 2026

### Adicionado
- Estrutura inicial do app com autenticação OTP via EmailJS
- Checklists de ocorrência por tipo
- Relatório do plantão
- Rotina do plantão
- Orientações gerais e Tabela IC/IML
- Modelos de e-mail institucionais
- Quesitos periciais (manual PCSP)
- Legislação com busca
- Pré-atendimento
- Documentos oficiais: Autorização de Sangue, Autorização de Celular, Autorização de Entrada em Residência
- Documento de Troca de Plantão com modal dinâmico, lista de trocas e assinaturas
- Modelos de texto: Captura de Procurado, Autorização de Contato, Fotografias, Representação Criminal, Medida Protetiva, TCO, Vida Pregressa, Desaparecimento
- Links úteis: BNMP, Córtex, Infoseg, Muralha Paulista, TJ-SP, Unidades PC-SP
- PWA com Service Worker e manifest
- Tema claro/escuro
- Integração com Supabase para dados do plantão