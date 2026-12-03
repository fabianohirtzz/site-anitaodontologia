# Site Dra. Anita Nogiri — Odontologia

Reconstrução do zero do site **anitaodontologia.com.br** (Dra. Anita Nogiri Makowiecky, dentista).
Projeto da Freela In Home. Responder sempre em pt-BR.

## Briefing (em construção)
- **Site atual:** https://anitaodontologia.com.br/ (aproveitar conteúdo, cruzando com a ata da reunião)
- **Doctoralia:** https://www.doctoralia.com.br/perfil/anita-nogiri-makowiecky (dados + avaliações)
- **Ata da reunião:** `docs/ata-reuniao.md` (03/11/2026). Base do site para apresentação até 10/11; tráfego pago a partir de 05/12
- **Agendamento:** WhatsApp com robô (igual Pereira Oliveira). NÃO usar agendamento do Doctoralia
- **Avaliações:** exibidas separadas. Google: 4,9 com 36 avaliações (`data/avaliacoes-google.json`; a ata dizia 5.0/71, estava errado). Doctoralia: 5,0 com 232 (`data/avaliacoes.json`). NUNCA exibir as marcadas `suspeita: true` (Marcos Arnoldo com vídeo de riacho; José Aldo 1 estrela)
- **Imagens IA:** usar `GeminiWrapper` de `E:/Freela In Home/posts-project/vocical/gerador/gemini_wrapper.py` carregando o `.env` de lá (NÃO copiar a chave para este repo público). Script local em `tools/imagens/`. Nunca gerar "paciente" ou "resultado"
- **Serviços:** resumidos em UMA página de procedimentos, abordando um pouco cada um. As páginas longas de captação por procedimento ficam para DEPOIS, quando iniciar o tráfego pago (dezembro). Ela NÃO é especialista em implantodontia: nunca usar "especialista em implantes". Destacar facetas de porcelana e de resina
- **Mapa de páginas (aprovado):** Início, Sobre, Procedimentos (1 página, 10 procedimentos da ata com âncoras; SEM os extras do Doctoralia), Resultados, Blog, Contato, Links (bio). Ver `docs/cruzamento-e-mapa.md`
- **Horário:** segunda a sexta, 09:00 às 19:00
- **Redes (ícones):** Instagram @draanitanogiri, Facebook /consultorioanitanogiri, Google Meu Negócio (https://share.google/ItDjzE6pBWaWPDW2j), Doctoralia
- **Formação:** Odontologia UFPR (2000), especialista em Dentística Restauradora UFPR (2009), CRO-SC 10010. Atende em português e inglês. Só particular (PIX, cartões, transferência, dinheiro)
- **Contato:** WhatsApp (48) 99145-0038, tel (48) 3030-0038, anita@anitaodontologia.com.br, Rod. João Paulo, 695, sala 203, João Paulo, Florianópolis/SC, 88030-300
- **Cores da marca:** `#89c6cc` (turquesa claro, traço do dente) e `#00565d` (petróleo, nome). Assinatura: "Odontologia Integrada"
- **Logo:** `assets/logo/` (logo-colorido.png, logo-branco.png 250x100; favicon.png 512). Ideal ter SVG exportado do .ai
- **Blog:** sim, no mesmo modelo do site do Dr. Márcio (`E:\Clientes\Marcio Dermato\site-marciodermato`: `blog/<slug>/index.html` + gerador em `tools/blog`)
- **Galeria:** o site atual não tem foto real de procedimento (placeholders + banco). Fotos reais só do consultório (baixa res, melhorar com IA). Antes e depois virão do iCloud
- **Logo vetorial:** `E:\Clientes\Dra. Anita Nogiri\Logo\logo dra anita.ai`

## Stack
- HTML/CSS/JS estático (mesmo padrão do site do Márcio), sem build obrigatório
- Preview: GitHub Pages em `fabianohirtzz/site-anitaodontologia` (com `noindex` até produção)

## Regras de copy (padrão Freela)
- Sem travessões, sem emojis, números concretos
- Odontologia: respeitar regras do CFO para publicidade (sem promessa de resultado, sem preço como chamariz, antes/depois só conforme norma vigente)

## Estrutura
- `docs/` levantamentos, ata, specs
- `data/` dados estruturados (avaliações etc.)
- `assets/original/` imagens extraídas do site atual (brutas)
- `assets/` imagens tratadas para o site

## Estado atual
- Fase: 3. Build. Layout aprovado pela Dra. (11/11). Todas as páginas prontas (11/11): home, sobre, procedimentos, resultados (placeholders até as fotos do iCloud), contato, blog (3 posts), links
- NO AR desde 30/11/2026 em https://anitaodontologia.com.br (HostGator, servidor br514.hostgator.com.br, conta cPanel compartilhada com OUTROS sites de pousadas: mexer só em `/anitaodontologia.com.br/`). Todo push em main publica por FTPS (secrets FTP_* no GitHub). Site antigo movido para `/anitaodontologia-antigo-2026-11-30/` no servidor (fora da pasta pública) e copiado em `../backup-site-antigo-2026-11-30/` (5.083 arquivos; o blog antigo era WordPress fora do ar). GitHub Pages segue como prévia com noindex
- Endereços sem .html desde 30/11 (/sobre, /procedimentos, /blog/): os arquivos continuam sobre.html etc. e o `.htaccess` serve o limpo e manda 301 do .html; links internos, canonical e sitemap já usam o limpo. A lista do blog é `blog/index.html` (gerada por tools/blog.py)
- PENDENTE PUBLICAR (01/12): seção "Odontologia digital" da home (scanner intraoral Aidite Rapid 5) pronta no branch `odontologia-digital` (commits 4c06d36 e ca3bc15), entre Sobre e Resultados, + pergunta no FAQ (visível e JSON-LD) + linha no llms.txt. Publicar SÓ quando o Fabiano avisar que o scanner chegou: `git merge odontologia-digital` no main e push (publica sozinho). Fotos originais em `../fotos-scanner-2026-12-01/` (10.webp usada, recortada sem fundo com rembg isnet; 12.jpg é o Rapid 3, não usar). A prévia do GitHub Pages está apontando para o branch odontologia-digital desde 01/12: depois do merge, voltar a fonte do Pages para main (gh api -X PUT repos/fabianohirtzz/site-anitaodontologia/pages -f "source[branch]=main" -f "source[path]=/")
- Falta na produção: `config.local.php` no servidor com a service key do Supabase (sem ela os cliques não gravam), Search Console + sitemap, conversão do Google Ads (conta da Dra.) em `AnRastreio.ADS` + tag gtag. Depois: plano da Fase 2 (telas do painel). Revisão dos artigos pela Dra.
- Reunião 18/11 (textos aplicados em 24/11, commit 54d9f31). Pendente: fotos novas de casos (prótese, restaurações, lentes, mais implante/prótese), fotos de resinas e do scanner intraoral (chega em dezembro), nova foto da Dra. para o topo (a atual, feita por IA, alterou o dente do lado direito), troca das imagens IA de lentes, restaurações, implantes e extrações, data do recesso (21 ou 22/12) para os cards, link online da revista de 2011. Ela faz clínica geral; implante (irmão) e canal (colega especialista) são feitos por parceiros no consultório. Blog: 2 posts por semana com base em artigos do PubMed
- Painel: spec `docs/superpowers/specs/2026-11-16-painel-design.md`. Supabase = projeto compartilhado do HD360 (`euzmbswywwhmicjlszqw`), tabelas `an_*` isoladas por `an_usuarios` (teste: `supabase/tests/isolamento.sql`). Google Ads na conta da Dra.
- Rastreio (17/11): `js/rastreio.js` põe "(ref. NNNNN)" no texto do WhatsApp e avisa `clique.php` → `an_cliques` com origem. Segredos só em `config.local.php` no servidor (modelo: `config.local.example.php`). Testes: `php tests/run.php` e `python -m unittest tests/test_producao.py`
- Produção: o repo mantém noindex (GitHub Pages = prévia); `.github/workflows/publicar.yml` (manual) roda `tools/producao.py` na cópia e sobe por FTPS. `.htaccess` com 301 do site antigo (PHP: /sobre, /procedimentos, /galeria/*, /contato, /agende)
- Build: header/footer em `partials/` → `python tools/partials.py` (também atualiza blog/<slug>/ com ../../); avaliações da home → `python tools/avaliacoes.py`
- Blog: posts em `conteudo/blog/posts.json` + `conteudo/blog/<slug>.html` → `python tools/blog.py` (gera blog/index.html, posts, sitemap.xml e roda partials). Capas IA: `python -I tools/imagens/gerar.py <saida.webp> <w> <h> "<prompt>"` (Gemini, com crédito desde 05/11)
- REGRA Google Ads saúde (igual ao site do Dr. Márcio): as palavras "antes" e "depois" são PROIBIDAS em todo o conteúdo publicado (texto, títulos, alt, aria, meta, JSON-LD, comentários, classes, nomes de arquivo), inclusive em uso temporal. Usar "primeiro", "em seguida", "ao final", "prévio". Casos: "registro fotográfico 1/2", "comparar os dois registros"
- Casos reais (16/11): `assets/img/casos/caso-NN-a.webp` / `-b.webp` (8 casos), alinhados por `tools/imagens/alinhar_casos.py`. Fotos originais do Drive em `../fotos-drive-2026-11-16/` (fora do repo). Componente `.registro` (comparador de arrastar) em resultados.html e na home
- Fotos do consultório (17/11): 24 originais em `../fotos-consultorio-2026-11-17/` (fora do repo, com backup das antigas em `backup-site/`). Escolhidas por nitidez/exposição: 112 sala-1, 103 recepcao, 131 sala-2, 144 escritorio, 141 sala-3, 105 recepcao-2 (reserva). Tratamento + compressão: `python -I tools/imagens/tratar_consultorio.py <origem> assets/img` (WebP 1600px, 70 a 150 KB)
- Topo da home (03/12): dra-anita-hero.webp (foto nova de terno claro, original em ../fotos-dra-2026-12-03/), recortada no formato da moldura 4:4,6
- Fotos da Dra. (16/11): dra-anita-blazer (topo Sobre), -lupas (Sobre consultório), -planejamento (topo Resultados), -sorriso (Links e autor do blog), -mesa (reserva)
- SEO/GEO: cada página com title/description/canonical/OG, JSON-LD (Dentist, Person, FAQPage, BreadcrumbList, BlogPosting), caixa `.resposta` (resposta direta) e `llms.txt` na raiz
- Logo: `assets/logo/logo.svg` (vertical), `logo-horizontal.svg` (menu), `dente.svg` (elemento gráfico), versões brancas. Extraídos do .ai via PyMuPDF
- Fotos: `assets/img/*.webp`. Upscale fiel via Fal ESRGAN (`tools/imagens/upscale.py`). Gemini e OpenAI do gerador da Vocical estão SEM crédito (05/11)
- Obs.: repo antigo `site-anitaodontologia-travado` ficou corrompido no GitHub (503); recriado. Excluir o travado manualmente
