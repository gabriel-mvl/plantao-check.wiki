# Visão Geral

## O que é o PlantãoCheck

O PlantãoCheck é uma ferramenta digital de apoio ao plantão policial, desenvolvida com foco nos profissionais da **Polícia Civil do Estado de São Paulo (PCSP)**. Reúne num único lugar recursos que normalmente ficam espalhados entre papéis, PDFs, anotações e sistemas diferentes.

O app foi criado em 2026 por **Gabriel Vital**, escrivão de polícia e desenvolvedor, a partir da experiência direta no trabalho de plantão.

---

## Para quem é

- Escrivães de Polícia
- Investigadores de Polícia
- Agentes Policiais
- Delegados de Polícia
- Profissionais de outras instituições de segurança pública que lidam com boletins de ocorrência e documentos similares

O acesso é restrito a e-mails institucionais `.gov.br`.

---

## Funcionalidades

### Plantão
- **Checklist de ocorrência** — procedimentos por tipo (flagrante, vítima, TCO etc.) com suporte a observações
- **Relatório do plantão** — registro dos BOs do turno para impressão
- **Rotina do plantão** — checklist de procedimentos obrigatórios do turno
- **Orientações gerais** — referência rápida de regras e procedimentos
- **Tabela IC / IML** — natureza e objetivo das requisições periciais

### Ferramentas
- **Modelos de e-mail** — comunicações institucionais preenchíveis
- **Quesitos periciais** — manual PCSP por tipo de crime
- **Legislação** — artigos de lei com busca rápida
- **Pré-atendimento** — formulário de triagem antes da lavratura

### Documentos Oficiais
Gerados com cabeçalho oficial PCSP, prontos para impressão:
- Autorização de Coleta de Sangue
- Autorização de Extração de Celular
- Autorização de Entrada em Residência
- FONAR (Formulário Nacional de Avaliação de Risco)
- Troca de Plantão

### Modelos de Texto
Textos gerados automaticamente para inserção em BOs:
- Captura de Procurado
- Autorização de Contato
- Fotografias de Lesões
- Representação Criminal
- Medida Protetiva (Lei Maria da Penha)
- Lavratura de TCO
- Vida Pregressa (art. 6º, IX, CPP)
- Histórico de Desaparecimento de Pessoa

### Links Úteis
Acesso direto a BNMP, Córtex, Infoseg, Muralha Paulista, TJ-SP e Unidades PC-SP.

---

## Autenticação

O acesso ao app é protegido por autenticação via código OTP:

1. Usuário informa e-mail `.gov.br`
2. Um código de 6 dígitos é enviado para o e-mail
3. Usuário digita o código e acessa o app
4. Sessão dura 8 horas (localStorage)

O envio de e-mail é feito via **Cloudflare Worker** que atua como proxy seguro para o **Resend** (com fallback para o **Brevo**), mantendo as chaves de API fora do repositório público.

---

## Limitações conhecidas

- O app é otimizado para uso online; o modo offline é parcial (apenas arquivos estáticos em cache)
- O banco de dados (Supabase) requer conexão para salvar plantões
- O PWA no iOS pode ter comportamento diferente do Android em algumas situações