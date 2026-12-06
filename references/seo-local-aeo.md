# Checklist de entrega: SEO local, AEO e llms.txt

Todo projeto entregue por esta skill termina com estes 6 itens conferidos. Cada item tem status **✅ feito e validado**, **⚠️ depende do usuário** ou **➖ não se aplica (motivo)**. Nunca marcar ✅ sem a validação descrita.

| # | Item | Quem faz |
| --- | --- | --- |
| 1 | `sitemap.xml` enviado no Search Console | A skill gera e valida; o envio é manual |
| 2 | `robots.txt` configurado | A skill |
| 3 | Title e meta description em cada página | A skill |
| 4 | Keywords reais da região | A skill, com dados vindos do usuário |
| 5 | Conteúdo estruturado pra AEO | A skill |
| 6 | `llms.txt` na raiz do site | A skill |

## 1. sitemap.xml enviado no Search Console

**Implementar**

- Usar o gerador nativo da stack quando existir (`app/sitemap.ts` no Next.js, `@astrojs/sitemap`, plugin de SEO no WordPress). Em HTML puro, criar `sitemap.xml` na raiz.
- Listar só URLs canônicas, absolutas, com HTTPS, que respondem 200 e são indexáveis. Nada de staging, 404, redirect ou página com `noindex`.
- `lastmod` só com data real de alteração; se não houver, omitir.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://www.exemplo.com.br/</loc>
  </url>
  <url>
    <loc>https://www.exemplo.com.br/servicos</loc>
  </url>
</urlset>
```

**Validar**

- Abrir `https://dominio/sitemap.xml` após o build/deploy: XML válido, sem URL quebrada.
- Conferir que o mesmo endereço aparece na linha `Sitemap:` do `robots.txt`.

**Envio no Search Console (manual, ⚠️ depende do usuário)**

A skill não tem acesso à conta Google. Entregar este passo a passo:

1. Verificar a propriedade em search.google.com/search-console (de preferência "Domínio", por registro TXT no DNS).
2. Menu **Sitemaps** > informar `sitemap.xml` > **Enviar**.
3. Conferir se o status fica "Sucesso" e quantas URLs foram descobertas.
4. Opcional: **Inspeção de URL** > "Solicitar indexação" na home e nas páginas principais.

Só marcar ✅ quando o usuário confirmar o envio.

## 2. robots.txt configurado

**Implementar**

```txt
User-agent: *
Allow: /

Sitemap: https://www.exemplo.com.br/sitemap.xml
```

- Bloquear apenas o que não deve ser rastreado (ex.: `/admin`, `/api`, área logada), nunca CSS, JS ou imagens necessários pra renderizar.
- Produção nunca com `Disallow: /`. Preview e staging com `noindex` (meta ou header `X-Robots-Tag`), não só com robots.txt.
- Decidir com o usuário se bots de IA (GPTBot, ClaudeBot, PerplexityBot, Google-Extended) podem rastrear. Padrão: liberar, já que o objetivo inclui AEO. Registrar a decisão no relatório.

**Validar**

- `https://dominio/robots.txt` responde 200, texto puro, com a linha `Sitemap:` absoluta.
- Nenhuma página importante bloqueada (relatório de robots.txt do Search Console ou teste manual das rotas).

## 3. Title e meta description em cada página

**Implementar**

- Listar **todas** as rotas indexáveis (inclusive páginas dinâmicas e de serviço), não só a home.
- Title único por página, até cerca de 60 caracteres, no formato `Serviço principal em Cidade | Marca` quando fizer sentido.
- Description única por página, entre 120 e 160 caracteres, com o benefício, a keyword principal e uma chamada pra ação.
- Usar a API de metadados da stack (`metadata`/`generateMetadata` no Next.js, `<Head>`, plugin de SEO no WordPress).

**Validar**

- Tabela no relatório: rota | title | nº de caracteres | description | nº de caracteres.
- Nenhum title ou description duplicado, vazio ou genérico ("Home", "Página inicial").

## 4. Keywords reais da região

**Coletar com o usuário antes de escrever** (nunca inventar):

- cidade, bairros e região atendida;
- serviços ou produtos principais, com os nomes que os clientes usam;
- dados reais, quando houver: consultas do Search Console, Google Keyword Planner, Google Trends, sugestões do autocomplete, Perfil da Empresa no Google.

**Implementar**

- Uma keyword principal por página (ex.: "dentista em Mogi das Cruzes"), mais variações naturais.
- Posicionar a keyword no title, na H1, na description, no primeiro parágrafo, em um H2 e no `alt` de uma imagem relevante, sem repetição forçada.
- Página de serviço por serviço principal quando houver conteúdo real pra isso.
- Dados de NAP (nome, endereço, telefone) idênticos no site, no Perfil da Empresa no Google e no JSON-LD `LocalBusiness` (ou subtipo, como `Dentist`, `LegalService`, `BeautySalon`).
- A meta tag `keywords` é ignorada pelo Google: não conta como entrega deste item.

**Validar**

- Mapa no relatório: página | keyword principal | onde aparece | fonte da keyword.
- Se não houver dado de volume de busca, dizer isso; nunca inventar números de volume.

## 5. Conteúdo estruturado pra AEO

AEO (Answer Engine Optimization) é deixar o conteúdo fácil de ser citado como resposta por buscadores e assistentes de IA.

**Implementar**

- Seção de perguntas frequentes com perguntas reais dos clientes do usuário. H2/H3 em forma de pergunta; a primeira frase da resposta responde direto (40 a 60 palavras), o resto detalha.
- Blocos objetivos: listas, passos numerados, tabelas de preço/horário/comparação quando houver dado real.
- Informações-chave em texto HTML visível, não só em imagem: o que faz, pra quem, onde, preço ou faixa (se o usuário quiser publicar), horário, como contratar.
- JSON-LD compatível com o conteúdo visível: `Organization` ou `LocalBusiness`, `WebSite`, `FAQPage` (só com as mesmas perguntas e respostas da página), `Service`, `BreadcrumbList`.
- O Google exibe rich result de FAQ só pra um grupo restrito de sites; usar o `FAQPage` pela clareza pros buscadores, sem prometer estrela ou snippet expandido.
- Autoria e data quando houver artigo/blog (`author`, `datePublished`, `dateModified`).

**Validar**

- JSON-LD sem erro no Teste de pesquisa aprimorada do Google e no validator.schema.org.
- Todo dado do JSON-LD aparece também no conteúdo visível.
- Cada página importante responde, no próprio texto, às perguntas "o que é", "pra quem", "onde" e "como contratar".

## 6. llms.txt na raiz do site

`llms.txt` é uma proposta de padrão (llmstxt.org) pra resumir o site em Markdown pra modelos de linguagem. Não é um fator de ranqueamento do Google e não há garantia de que todo assistente de IA leia o arquivo; tratar como complemento de baixo custo.

**Implementar**

Arquivo `llms.txt` servido em `https://dominio/llms.txt` (em Next.js, dentro de `public/`), em Markdown:

```markdown
# Nome da Marca

> Resumo em 1 ou 2 frases: o que faz, pra quem e onde atende.

Informações essenciais: cidade/região, contato oficial, horário de atendimento.

## Serviços

- [Serviço A](https://www.exemplo.com.br/servico-a): descrição curta
- [Serviço B](https://www.exemplo.com.br/servico-b): descrição curta

## Institucional

- [Sobre](https://www.exemplo.com.br/sobre): história e equipe
- [Contato](https://www.exemplo.com.br/contato): formas de contato

## Optional

- [Blog](https://www.exemplo.com.br/blog): artigos
```

- Só informações verdadeiras e públicas, as mesmas do site. Nada de dado interno, preço não publicado ou contato pessoal.
- Links absolutos pras páginas canônicas.

**Validar**

- `https://dominio/llms.txt` responde 200 com `Content-Type` de texto.
- Todos os links do arquivo respondem 200.
- Conteúdo coerente com title, description e JSON-LD.

## Bloco do relatório final

Incluir no relatório, sempre, este bloco preenchido:

```text
Checklist SEO local / AEO
✅|⚠️|➖ sitemap.xml enviado no Search Console
✅|⚠️|➖ robots.txt configurado
✅|⚠️|➖ título e descrição meta em cada página
✅|⚠️|➖ keywords reais da região
✅|⚠️|➖ conteúdo estruturado pra AEO
✅|⚠️|➖ llms.txt na raiz do site
```

Ao lado de cada ⚠️ ou ➖, explicar em uma linha o motivo e o próximo passo.
